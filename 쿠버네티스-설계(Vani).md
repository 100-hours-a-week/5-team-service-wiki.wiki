# 독토리 쿠버네티스 설계안(vani)_검토중

> Status: Draft v0.1
> Author: 5th_Team_PJ / Infra
> Last Updated: 2026-03-04

---

## 1. Executive Summary

### Target Architecture

```
[TODO: 전체 아키텍처 구조도]

- 트래픽 흐름도 (Client → Route53 → [LB 미확정] → NGINX Ingress → Services)
- Ingress 앞단 LB 선택 결과 (Open Question 참조)
- 노드 그룹 배치도 (api-pool / chat-pool / infra-pool / batch-pool)
- 외부 의존성 연결도 (RDS, RunPod, FCM, S3, ECR)
- CI/CD 파이프라인 흐름도 (GitHub → Actions → ECR → ArgoCD → Cluster)
```

### Key Design Decisions

```
[TODO: 핵심 설계 결정 요약 테이블]

- 클러스터 구성 방식
- Chat 서버 스케일링 모델
- 메시징 인프라
- DB 확장 전략
- 모니터링 스택
- CI/CD 방식
- 마이그레이션 전략
```

---

## 2. Cluster Foundation

### 현재 상황
AWS EC2 기반 ALB + ASG 구성. API 서버와 Chat 서버 분리 운영, 프론트 별도 서빙, RDS MySQL 단일 인스턴스. docker-compose(dev) / 개별 컨테이너(prod) 배포.

### 한계
- ASG 기반 스케일링은 Pod 단위 제어 불가 (인스턴스 단위)
- 서비스별 독립 배포/롤백이 번거로움 (SSM 명령 기반)
- 리소스 활용 비효율 (인스턴스 내 여유 리소스 활용 어려움)
- 인프라를 코드로 선언적 관리 불가

### 대안

| 방식 | 특징 |
|------|------|
| EKS | 컨트롤 플레인 관리형, 빠른 구축, 학습 범위 제한 |
| kubeadm | 컨트롤 플레인 직접 운영, etcd/인증서 관리 포함, 학습 가치 높음 |
| k3s | 경량 K8s, 단일 바이너리, 프로덕션 레퍼런스 적음 |

### 선택: kubeadm on EC2
팀 학습 목적이 핵심 동기. 컨트롤 플레인 구성 요소(API Server, etcd, Scheduler, Controller Manager)를 직접 운영하면서 K8s 내부 동작을 이해하는 것이 EKS 위에서 kubectl만 사용하는 것과 질적으로 다른 경험.

### 트레이드오프
컨트롤 플레인 장애 시 자체 복구 책임. etcd 백업, 인증서 갱신, K8s 버전 업그레이드를 직접 수행해야 함. HA 구성 시 추가 비용 발생 (CP 노드 3대). 단일 CP로 시작하되, `--control-plane-endpoint`를 NLB 주소로 사전 설정하여 이후 HA 전환 시 클러스터 재구축 없이 확장 가능하도록 설계.

### 주요 설정
- Control Plane: 단일 노드, NLB endpoint 사전 설정
- Worker Nodes: 4개 노드 그룹 (api/chat/infra/batch), Label + Taint/Toleration 격리
- CNI: 미확정 (아래 Open Question 참조)
- Pod CIDR: VPC CIDR과 비겹침 대역
- Ingress: NGINX Ingress Controller 확정, 앞단 LB는 미확정 (아래 Open Question 참조)
- Secrets: External Secrets Operator → AWS Parameter Store → K8s Secret
- 환경 분리: dev/prod 클러스터 분리 (네임스페이스 분리 X)

### Open Question: Ingress 앞단 LB 선택

NGINX Ingress Controller 사용은 확정. Chat Pod 지정 라우팅은 패스 기반(`/ws/0`, `/ws/1`)으로 NGINX 기본 Ingress rule만으로 처리 가능하여 Lua 불필요. 미결정 사항은 NGINX Ingress 앞에 무엇을 둘 것인가.

| 방식 | 월 비용 | DDoS 방어 | TLS | 가용성 | 비고 |
|------|--------|-----------|-----|--------|------|
| ALB (AWS LB Controller) | $20~50 | Shield Standard | ACM 무료 | ALB HA 기본 | L7 중복 처리 (ALB+NGINX), 기존 ALB 운영 경험 활용 |
| NLB + NGINX | $20~40 | Shield Standard | cert-manager 필요 | NLB HA 기본 | L4 패스스루, 초저지연 불필요한 서비스에 오버스펙 |
| NGINX HostNetwork + EIP | ~$4 | 없음 | cert-manager 필요 | 노드 장애 = 다운 | 최저비용, NGINX 노드 2대 + Route53 멀티밸류로 HA 가능 |
| CloudFlare Proxy + NGINX HostNetwork | $0 | 기본 제공 | CF 무료 인증서 | CF HA + 노드 이중화 | Route53/ACM에서 전환 필요, WebSocket 프록시 지원 확인 필요 |

결정 기준: 비용 vs 가용성 vs 운영 복잡도. 추가 조사 후 확정.

### Open Question: CNI 선택

| CNI | NetworkPolicy | 복잡도 | 리소스 | 비고 |
|-----|--------------|--------|--------|------|
| Flannel | 미지원 | 매우 낮음 | 가벼움 | 설치 1줄, 현재 규모에 충분 |
| Calico | 지원 | 중간 | 중간 | 네임스페이스 간 트래픽 격리 필요 시 |
| Cilium | 지원 (eBPF) | 높음 | 무거움 | 대규모/고성능 환경용, 현 단계 오버스펙 |

현재 Doktori는 단일 팀 운영의 단일 서비스로 멀티테넌트가 아님. NetworkPolicy가 당장 필요한 시점이 아니므로 Flannel로 시작하는 것이 합리적이나, 추후 보안 요구사항 발생 시 CNI 교체 비용도 고려 필요. 추가 조사 후 확정.

---

## 3. Chat Server: Game Server Model

### 현재 상황
WebSocket/STOMP 기반 실시간 토론. 방당 3~6명, 세션 30분 제한, 방 이동 없음. Chat 서버 다중화 상태이나 인스턴스 간 메시지 동기화 방식 미확정.

### 한계
일반적인 Deployment + HPA + 로드밸런싱 패턴은 WebSocket 서비스에 부적합. 같은 방 참가자가 서로 다른 Pod에 분산되면 인스턴스 간 메시지 브로드캐스트를 위한 별도 동기화 계층(Redis Pub/Sub 등)이 필요해져 복잡도가 급격히 증가.

### 대안

| 방식 | 동기화 필요 | 복잡도 | Doktori 적합성 |
|------|-----------|--------|---------------|
| Redis Pub/Sub | 모든 메시지 | 높음 | 오버엔지니어링 |
| Game Server (방=Pod 고정) | 없음 | 낮음 | 30분+소규모방에 최적 |
| CRDT 기반 | 없음 | 매우 높음 | 불필요한 복잡도 |

### 선택: Game Server Model
Doktori의 토론 특성(30분 고정 세션, 3~6명, 방 이동 없음)이 게임 서버 모델에 정확히 부합. 같은 방 참가자를 반드시 같은 Pod에 배치하여 메시지 브로드캐스트를 Pod 로컬에서 완결. Redis Pub/Sub 계층 없이 아키텍처 단순화.

### 트레이드오프
Pod 장애 시 해당 Pod의 모든 활성 방이 영향받음. 이를 완화하기 위해 방 메타데이터와 참가자 세션을 DB에 persist하여, 클라이언트 재연결 시 다른 Pod에서 방 복구 가능하도록 설계. 또한 Pod 간 부하 분산이 Room Allocator 로직에 의존하므로, 배정 알고리즘의 품질이 중요.

### 주요 설정
- StatefulSet + Headless Service: 안정적 Pod ID (chat-0, chat-1, chat-2)
- Room Allocator: API 서버 내 구현, 각 Chat Pod `/admin/status` 직접 조회 방식
- NGINX Ingress 패스 기반 라우팅: `/ws/0` → chat-0 Service, `/ws/1` → chat-1 Service (Lua 불필요)
- 배포 전략: preStop hook으로 DRAINING 전환 → 신규 방 중단 → 기존 방 자연 종료 대기
- terminationGracePeriodSeconds: 1800 (30분)
- Pod 상태: AVAILABLE / FULL / DRAINING (커스텀 메트릭으로 노출)

---

## 4. Messaging Infrastructure

### 현재 상황
알림 발송은 단일 JVM 내 LinkedBlockingQueue(capacity 10,000)로 처리. 스케줄러 6개가 다양한 주기(매분~매일)로 알림 대상을 조회하여 큐에 적재, FCM으로 발송.

### 한계
- Pod 장애 시 큐 내 알림 전부 유실
- capacity 10,000은 대규모 알림 시 overflow
- 알림 발송 부하가 API 서버 성능에 영향
- K8s 다중 Pod 환경에서 스케줄러 중복 실행

### 대안

| 방식 | 처리량 | 리소스 | 학습 가치 |
|------|--------|--------|----------|
| Kafka | 초당 수백만 | 브로커 3대+ | 높음 |
| RabbitMQ | 초당 수만 | 단일 노드 가능 | 중간 |
| AWS SQS | 초당 수천~만 | 관리형 | 낮음 |
| Redis Streams | 초당 수십만 | Redis에 포함 | 중간 |

### 선택: RabbitMQ
Doktori의 알림 규모(피크 수십만 건/분)는 RabbitMQ로 충분. Kafka는 처리량은 압도적이나 브로커 3대 + ZooKeeper/KRaft 구성의 리소스 오버헤드가 현 단계에서 과도. spring-boot-starter-amqp 기반으로 기존 코드 변경 최소화. Management UI 기본 제공으로 운영 가시성 확보.

### 트레이드오프
Kafka 대비 메시지 재처리(offset 리셋)가 제한적이며, 처리량 상한이 낮음. 향후 이벤트 소싱이나 스트림 처리가 필요해지면 Kafka 전환을 검토해야 함. 단, 현재 요구사항에서 이는 오버엔지니어링.

### 주요 설정
- RabbitMQ Cluster Operator로 K8s 운영
- Exchange/Queue: notification.direct(push, scheduled), ai.direct(book-report, quiz, topic), chat.topic(events)
- 모든 큐에 DLQ 연결 (3회 재시도, 지수 백오프)
- Notification Worker: 별도 Deployment 3 Pod, prefetch=50, FCM 멀티캐스트 배치 발송
- AI Gateway: 별도 Deployment 2 Pod, RunPod 호출 중개
- 스케줄러 중복 방지: ShedLock (DB 기반 분산 락)

---

## 5. Data Layer

### 현재 상황
RDS MySQL 8.0 단일 인스턴스. 31 테이블, Flyway V1~V18. API/Chat/Scheduler 모두 동일 DB 접속. HikariCP 커넥션 풀.

### 한계
- 읽기/쓰기 부하가 단일 인스턴스에 집중 (읽기 비율 추정 8:2)
- K8s Pod 증가 시 커넥션 고갈 위험 (Pod 수 x poolSize > max_connections)
- messages 테이블이 전체 DB 볼륨의 대부분을 차지하게 될 전망 (append-only, 시계열)
- JWT refresh token, rate limiting이 DB 조회에 의존

### 선택

**Read Replica + 읽기/쓰기 분리**
AbstractRoutingDataSource 기반. @Transactional(readOnly=true) 자동 라우팅. 실시간성 필요한 조회(채팅 메시지)는 Primary 유지.

**Redis 캐싱 레이어 도입**
용도: 인증 세션(JWT refresh token TTL), API 응답 캐싱, Rate Limiting(INCR+EXPIRE), 알림 dedup, 실시간 상태(SSE 대기실, 투표 집계). 단일 Pod + AOF persistence로 시작.

**messages 테이블 확장 전략**
Phase 1: RDS 유지 + 월별 파티셔닝. Phase 2: 필요 시 MongoDB 분리 검토.

### 트레이드오프
Read Replica는 복제 지연(lag)으로 인해 쓰기 직후 읽기에서 데이터 불일치 가능. 서비스 특성에 따라 Primary/Replica 라우팅을 명시적으로 결정해야 함. Redis는 추가 인프라이나, 캐싱 목적이 주이므로 장애 시 DB 폴백으로 서비스 중단 없음.

### 주요 설정
- RDS: Primary + Read Replica, Pod별 HikariCP maximumPoolSize 보수적 설정
- Redis: Deployment replicas 1, maxmemory-policy allkeys-lru, AOF enabled
- 필요 시: Redis Sentinel(HA), ProxySQL(커넥션 프록싱)

---

## 6. Observability

### 현재 상황
Prometheus + Actuator 엔드포인트. 기본 JVM/HTTP 메트릭 수집. 별도 로그 수집 파이프라인 없음.

### 한계
- 앱 비즈니스 메트릭(활성 방 수, 알림 발송률 등) 미수집
- 로그가 각 인스턴스에 산재, 중앙 조회 불가
- 알럿 체계 부재

### 선택: Prometheus + Grafana + Loki + Alloy

kube-prometheus-stack으로 K8s 클러스터 모니터링 즉시 확보(node-exporter, kube-state-metrics, 기본 대시보드). ServiceMonitor로 앱 메트릭 자동 스크래핑. Alloy DaemonSet으로 로그 수집(Promtail deprecated 대체). Alloy는 메트릭/로그/트레이스를 단일 에이전트로 처리하여 향후 Tempo(트레이싱) 추가 시 별도 에이전트 불필요.

### 트레이드오프
ELK 대비 Loki는 전문 검색(full-text search)이 약함. 라벨 기반 필터링만 지원. 그러나 리소스 사용량이 현저히 낮고 Grafana 네이티브 통합이 돼서 단일 UI로 메트릭+로그 조회 가능.

### 주요 설정
- kube-prometheus-stack: Prometheus, Grafana, AlertManager, node-exporter, kube-state-metrics
- ServiceMonitor: doktori-api, doktori-chat, notification-worker 대상
- 커스텀 메트릭: RED(Rate/Errors/Duration) + USE(Utilization/Saturation/Errors) + 비즈니스(active_rooms, notification_sent, ai_task_duration)
- Alloy DaemonSet → Loki
- AlertManager → Discord (critical/warning 채널 분리)
- 핵심 알럿: API 에러율 5%+, Chat Pod 전체 DRAINING, 커넥션 30%+ 급감, DLQ 적체, DB 커넥션 80%+, Redis 메모리 90%+

---

## 7. CI/CD Pipeline

### 현재 상황
GitHub Actions CI. push → Gradle 빌드 → Docker ARM 이미지 → ECR push → SSM으로 EC2 배포. AWS OIDC 인증. Discord 알림.

### 한계
- SSM 기반 배포는 K8s 매니페스트 관리 불가
- 인프라 상태의 선언적 관리/drift 감지 부재
- 롤백이 수동 (이전 이미지로 재배포)

### 선택: GitHub Actions(CI 유지) + ArgoCD(CD 신규)

CI는 기존 파이프라인 활용. SSM 배포 대신 doktori-infra 레포의 Kustomize 이미지 태그를 업데이트하면 ArgoCD가 감지하여 클러스터에 적용. Git이 Single Source of Truth.

### 트레이드오프
ArgoCD 자체가 운영 대상 인프라. 레포 분리(앱/인프라)로 관리 포인트 증가. 그러나 Git 기반 배포 이력 추적, drift 자동 복구(selfHeal), UI 기반 롤백이 SSM 방식 대비 압도적으로 안정적.

### 주요 설정
- 레포 분리: doktori-backend(앱), doktori-infra(K8s 매니페스트)
- Kustomize: base(apps/) + overlays(dev/prod) 구조
- ArgoCD Sync: Dev Auto Sync + selfHeal, Prod Manual Sync(승인 후)
- 서비스별 배포: API RollingUpdate, Chat OnDelete/RollingUpdate+30분drain, Worker RollingUpdate(60s), Scheduler Recreate(1Pod)

---

## 8. Zero-Downtime Migration

### 전략: Strangler Fig Pattern

기존 prod를 유지하면서 K8s로 트래픽을 점진 이전. 양쪽이 같은 RDS를 공유하므로 데이터 동기화 불필요. 마이그레이션 기간 중 아키텍처 변경(RabbitMQ, Redis 등)은 분리하여 장애 원인 특정 용이하게 함.

### Phase 0: 클러스터 구축 (Week 1-2)
kubeadm 클러스터 구축, 기존 앱 코드 그대로 K8s 배포, 같은 VPC에서 RDS 접근 확보. Ingress 앞단 LB 구성 확정 후 적용. 인프라 변경 없이 동일 코드 운영.

### Phase 1: 내부 검증 
내부 도메인 연결, 전 엔드포인트 스모크 테스트, OAuth/WebSocket/알림/AI/S3 검증, 부하 테스트로 HPA/리소스/커넥션 풀 튜닝.

### Phase 2: API 전환 
Route53 가중치 라우팅으로 점진 전환 (10→30→50→80→100%). 사전에 TTL 60초로 변경. 즉시 롤백 가능(가중치 복원 1분 내).

### Phase 3: Chat 전환 
Room Allocator feature flag로 신규 방만 K8s 배정. 기존 EC2 활성 방은 자연 종료(max 30분). 세션 제한이 마이그레이션의 핵심 enabler.

### Phase 4: 정리 + 고도화
기존 인프라 정리, 이후 RabbitMQ/Redis/Read Replica 등 아키텍처 개선 순차 적용.

### 스케줄러 전환
ShedLock 사전 적용으로 EC2+K8s 양쪽에서 안전 공존. Phase 4에서 EC2 스케줄러 비활성화.

### 트레이드오프
마이그레이션 동안 양쪽 인프라 비용 이중 발생. 그러나 안전한 롤백을 보장하기 위해 기존 인프라를 K8s 100% 전환 후 최소 1주일 유지.