# 독토리 – 카오스 엔지니어링 / 장애 주입 전략

# **📘 ADR (Architecture Decision Record)**

> ### 문서 목적
> 이 문서는 독토리 인프라의 복원력(Resilience)을 검증하기 위한
> **장애 주입(Fault Injection) 시나리오와 도구 선택**을 기록한다.

---

# **ADR-007: Fault Injection 전략 및 시나리오 설계**

### **Status and Related Link**

- **✅ Accepted** (채택됨)
- [SLI/SLO 정의서 v2](https://github.com/100-hours-a-week/5-team-service-wiki/wiki/Cloud/SLI-SLO-정의서-v2)
- [부하테스트 스크립트](https://github.com/100-hours-a-week/5-team-service-cloud/tree/main/load-tests)

---

## **1. Context (현재 상황과 제약)**

### 1.1 인프라 현황
- **플랫폼**: Kubeadm기반 Kubernetes(AWS)
- **서비스 구성**: API Server (8080) + Chat Server (8081) + Nginx + MySQL + RabbitMQ
- **오토스케일링**: HPA (API: min 2 / max 4, Chat: min 2 / max 4, CPU 60% threshold)
- **모니터링**: Prometheus + Grafana + Alloy + Loki (알림 구성 완료)
- **배포**: Blue/Green (GitHub Actions + SSM)

### 1.2 검증 필요성
- k8s 전환 후 self-healing, HPA, 멀티 노드 HA가 실제로 동작하는지 **실증 필요**
- SLO v2에서 정의한 목표값이 장애 상황에서도 유지되는지 확인

### 1.3 제약 조건
- 프로젝트 잔여 기간: ~1주일
- AWS 계정 예산: ~$1,000 (인프라용)
- 프로덕션 환경에서 실행 (별도 스테이징 없음) → **가드레일 필수**

---

## **2. Decision (의사결정)**

### 2.1 도구 선택

#### 비교 검토

| 도구 | 유형 | k8s 지원 | 비용 | 에이전트 필요 | 가드레일 |
|------|------|---------|------|-------------|---------|
| **Chaos Mesh** | k8s CRD 기반 | 네이티브 | 무료 | 불필요 (CRD) | duration, pause 지원 |
| **AWS FIS** | AWS 관리형 | EKS Pod 지원 | $0.10/실험분 | 불필요 (ephemeral container) | stop condition 지원 |
| **Litmus** | k8s CRD 기반 | 네이티브 | 무료 | ChaosAgent 필요 | probe 기반 |
| **Chaos Monkey (Spring Boot)** | 앱 레벨 | 앱 내장 | 무료 | 코드 수정 필요 | 앱 설정으로 제어 |

#### 결정

- **Chaos Mesh** — Pod kill, 네트워크 지연, CPU stress 등 k8s 레벨 실험 전담
- **AWS FIS** — 노드 종료, AZ 장애 등 인프라 레벨 실험에만 사용

#### 선택 근거
1. Chaos Mesh는 YAML 선언형으로 실험 정의 → Git 관리 가능, 재현성 보장
2. 에이전트리스 → 서비스 코드 수정 불필요
3. Chaos Mesh Dashboard로 실험 상태 실시간 확인
4. AWS FIS는 EC2/노드 레벨 조작에만 필요 (k8s 내부는 Chaos Mesh가 더 세밀)
5. Litmus 대비 설치가 간단하고 CRD만으로 동작

---

## **3. Fault Injection 시나리오**

### 3.1 시나리오 개요

| ID | 시나리오 | 레이어 | 도구 | SLO 연관 | 우선순위 |
|----|---------|--------|------|---------|---------|
| FI-1 | API Pod 강제 종료 | k8s Pod | Chaos Mesh | SLO-1 | P0 |
| FI-2 | Chat Pod 강제 종료 | k8s Pod | Chaos Mesh | SLO-3 | P0 |
| FI-3 | API↔DB 네트워크 지연 | Network | Chaos Mesh | SLO-2 | P0 |
| FI-4 | CPU Stress (HPA 트리거) | Resource | Chaos Mesh | SLO-1,2 | P1 |
| FI-5 | 워커 노드 장애 | Infra | AWS FIS | SLO-1,3 | P1 |
| FI-6 | RabbitMQ 장애 | k8s Pod | Chaos Mesh | 보조 지표 | P2 |

---

### FI-1: API Pod 강제 종료

**가설**: API Pod 1개가 죽어도 k8s가 자동 재시작하고, 다른 Pod가 트래픽을 받아 SLO-1 (99.5%) 유지

**실험 설계**:
```yaml
apiVersion: chaos-mesh.org/v1alpha1
kind: PodChaos
metadata:
  name: fi-1-api-pod-kill
  namespace: chaos-testing
spec:
  action: pod-kill
  mode: fixed-percent
  value: '50'
  selector:
    namespaces:
      - doktori
    labelSelectors:
      app: doktori-api
  duration: '30s'
```

**관측 지표**:
| 지표 | 출처 | 성공 기준 |
|------|------|----------|
| Pod restart 시간 | `kube_pod_container_status_restarts_total` | < 60초 |
| 5xx 발생 구간 | `http_server_requests_seconds_count{status=~"5.."}` | < 30초 |
| HPA replica 변화 | `kube_horizontalpodautoscaler_status_current_replicas` | 스케일아웃 트리거 확인 |
| SLO-1 error budget 소모 | Grafana SLO 대시보드 | 7일 budget 0.5% 이내 |

**가드레일**: duration 30초, 부하 테스트 중이 아닌 안정 상태에서 먼저 실행

---

### FI-2: Chat Pod 강제 종료 (WebSocket 복원력)

**가설**: Chat Pod 사망 → WebSocket 끊김 → 클라이언트 재연결 → 새 Pod에서 메시지 이력 복구. 메시지 유실 0건 (DB 영속화)

**실험 설계**:
```yaml
apiVersion: chaos-mesh.org/v1alpha1
kind: PodChaos
metadata:
  name: fi-2-chat-pod-kill
  namespace: chaos-testing
spec:
  action: pod-kill
  mode: fixed
  value: '1'
  selector:
    namespaces:
      - doktori
    labelSelectors:
      app: doktori-chat
  duration: '30s'
```

**관측 지표**:
| 지표 | 출처 | 성공 기준 |
|------|------|----------|
| SLO-3 Chat probe | `probe_success{instance=~".*chat-health.*"}` | 3분 이내 복구 |
| WebSocket reconnect | `chat_ws_connect_total{result="success"}` | 재연결 성공률 > 90% |
| 메시지 유실 | DB 영속 메시지 count 비교 | 유실 0건 |
| SSE 재연결 | 대기실 SSE 재구독 | 자동 복구 |

**검증 포인트**: 인메모리 STOMP 브로커 한계를 DB 영속화로 보완하는 아키텍처가 실제로 동작하는지

---

### FI-3: API↔DB 네트워크 지연 주입

**가설**: DB 응답 200ms 지연 시에도 HikariCP 커넥션 풀이 버티고, API P95가 SLO-2 (1,000ms) 이내

**실험 설계**:
```yaml
apiVersion: chaos-mesh.org/v1alpha1
kind: NetworkChaos
metadata:
  name: fi-3-db-latency
  namespace: chaos-testing
spec:
  action: delay
  mode: all
  selector:
    namespaces:
      - doktori
    labelSelectors:
      app: doktori-api
  delay:
    latency: '200ms'
    jitter: '50ms'
    correlation: '50'
  direction: to
  externalTargets:
    - 'mysql-host'    # DB 엔드포인트
  duration: '5m'
```

**관측 지표**:
| 지표 | 출처 | 성공 기준 |
|------|------|----------|
| HikariCP active | `hikaricp_connections_active` | < max pool (60) |
| HikariCP pending | `hikaricp_connections_pending` | = 0 |
| API P95 latency | `http_server_requests_seconds_bucket` | ≤ 1,000ms |
| Tomcat busy threads | `tomcat_threads_busy_threads` | < max (100) |
| 5xx 발생 | `http_server_requests_seconds_count{status=~"5.."}` | 0건 |

**단계적 실행**: 100ms → 200ms → 500ms 순으로 증가시키며 임계점 탐색

---

### FI-4: CPU Stress (HPA 트리거 검증)

**가설**: CPU 80% 점유 → HPA가 60% threshold 초과 감지 → 2분 이내 스케일아웃 → latency 정상화

**실험 설계**:
```yaml
apiVersion: chaos-mesh.org/v1alpha1
kind: StressChaos
metadata:
  name: fi-4-cpu-stress
  namespace: chaos-testing
spec:
  mode: all
  selector:
    namespaces:
      - doktori
    labelSelectors:
      app: doktori-api
  stressors:
    cpu:
      workers: 2
      load: 80
  duration: '5m'
```

**관측 지표**:
| 지표 | 출처 | 성공 기준 |
|------|------|----------|
| HPA replicas | `kube_horizontalpodautoscaler_status_current_replicas` | 2 → 3~4 스케일아웃 |
| 스케일아웃 소요시간 | HPA 이벤트 타임스탬프 | < 2분 |
| Pod CPU | `container_cpu_usage_seconds_total` | stress 중 80%+ |
| API latency | `http_server_requests_seconds_bucket` | 스케일아웃 후 P95 < 1,000ms |

---

### FI-5: 워커 노드 장애

**가설**: 워커 노드 1대 종료 → Pod가 다른 노드로 재스케줄링 → 서비스 중단 < 2분

**실험 설계**: AWS FIS 사용
```json
{
  "description": "FI-5: Worker node termination",
  "targets": {
    "workerNode": {
      "resourceType": "aws:ec2:instance",
      "selectionMode": "COUNT(1)",
      "resourceTags": {
        "eks:nodegroup-name": "doktori-workers"
      }
    }
  },
  "actions": {
    "stopNode": {
      "actionId": "aws:ec2:stop-instances",
      "parameters": {
        "startInstancesAfterDuration": "PT5M"
      },
      "targets": {
        "Instances": "workerNode"
      }
    }
  },
  "stopConditions": [
    {
      "source": "aws:cloudwatch:alarm",
      "value": "arn:aws:cloudwatch:...:alarm:doktori-critical"
    }
  ]
}
```

**관측 지표**:
| 지표 | 출처 | 성공 기준 |
|------|------|----------|
| Pod 재스케줄링 시간 | k8s events | < 2분 |
| 서비스 가용성 | SLO-1, SLO-3 | 유지 |
| PDB 준수 | `kubectl get pdb` | minAvailable 충족 |

---

### FI-6: RabbitMQ 장애 (비동기 격리 검증)

**가설**: RabbitMQ 다운 → 알림만 지연, 핵심 기능(API/Chat)은 정상 동작 (장애 격리)

**실험 설계**:
```yaml
apiVersion: chaos-mesh.org/v1alpha1
kind: PodChaos
metadata:
  name: fi-6-rabbitmq-kill
  namespace: chaos-testing
spec:
  action: pod-kill
  mode: fixed
  value: '1'
  selector:
    namespaces:
      - doktori
    labelSelectors:
      app: rabbitmq
  duration: '30s'
```

**관측 지표**:
| 지표 | 출처 | 성공 기준 |
|------|------|----------|
| API SLO-1 | 5xx 비율 | 99.5% 유지 |
| Chat SLO-3 | probe | 99.0% 유지 |
| 알림 DLQ | RabbitMQ metrics | DLQ 적재 후 복구 시 재처리 |
| API 에러 로그 | Loki | RabbitMQ connection refused만, 5xx 아님 |

---

## **4. 실행 계획**

### 4.1 타임라인

| 일차 | 작업 | 비고 |
|------|------|------|
| D+0 | Chaos Mesh 설치 + namespace 구성 | helm install |
| D+1 | FI-1 (API Pod Kill) + FI-4 (CPU Stress) | self-healing + HPA 검증 |
| D+2 | FI-3 (DB 지연) + FI-6 (RabbitMQ) | 장애 격리 검증 |
| D+3 | FI-2 (Chat Kill) + FI-5 (노드 장애) | HA 검증 |
| D+4~6 | **부하 + FI 동시 실행** | k6 stress 상태에서 FI 주입 |

### 4.2 가드레일 원칙

1. **모든 실험에 duration 설정** — 무한 장애 방지
2. **stop condition 연결** — CloudWatch/Grafana 알림 임계값 초과 시 자동 중단
3. **한 번에 하나의 FI만 실행** — 복합 장애는 개별 검증 후 마지막에
4. **실험 전후 스냅샷** — Grafana 스크린샷 + k6 결과 저장
5. **롤백 계획** — `kubectl delete` 또는 Chaos Mesh Dashboard에서 즉시 중단

### 4.3 결과 기록 형식

각 FI 실행 후 아래 형식으로 기록:

```markdown
## FI-X 실행 결과
- 실행 시각: YYYY-MM-DD HH:MM
- 가설: (원문)
- 결과: ✅ 검증됨 / ❌ 실패
- 관측값: (지표별 실측치)
- Grafana 스크린샷: (링크)
- 발견사항: (예상과 다른 점)
- 후속 조치: (필요 시)
```

---

## **5. 참고 사례**

| 기업 | 시나리오 | 도구 | 핵심 성과 |
|------|---------|------|----------|
| Netflix | 인스턴스/AZ/리전 랜덤 종료 | Chaos Monkey/Gorilla/Kong | 비계획 장애 45% 감소 |
| AWS | 노드 부분 장애, Pod 네트워크 지연 | AWS FIS (에이전트리스) | EKS 복원력 공식 검증 프레임워크 |
| AWS | ALB weighted routing으로 부분 에러 주입 | FIS + ALB | 간헐적 장애(partial failure) 테스트 |
| 올리브영 | API 응답 null 주입 → 프론트 렌더링 실패 발견 | Application-level FI | 실제 장애 이력 기반 시나리오 설계 |
| Google Cloud | 네트워크 파티션, 리소스 고갈, 프로세스 킬 | 오픈소스 recipe | 체계적 레시피 기반 접근 |
| e-commerce (학술) | Pod 종료, 노드 장애, 지연 주입 | Chaos Mesh + Litmus | 복구 속도 32% 향상 |

---

## **6. 리스크 및 대응**

| 리스크 | 영향 | 대응 |
|--------|------|------|
| FI 중 실제 사용자 영향 | 서비스 일시 장애 | 트래픽 적은 시간대(새벽) 실행 또는 사전 공지 |
| Chaos Mesh CRD가 삭제 안 됨 | 장애 지속 | `kubectl delete` 수동 삭제 + Dashboard 모니터링 |
| FI와 부하 테스트 동시 실행 시 예측 불가 | 서비스 완전 다운 | 개별 검증 완료 후에만 복합 실행, stop condition 필수 |
| 노드 종료 후 Pod 재스케줄링 실패 | 서비스 복구 불가 | PDB 사전 설정, 다른 노드에 충분한 리소스 확보 |