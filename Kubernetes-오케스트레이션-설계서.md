# **Kubernetes 오케스트레이션 설계서**

**독토리 서비스 인프라 고도화 — 운영 신뢰성 중심 설계**

작성일: 2026-03-03 | 대상: 엔지니어링 팀

---

## **1. 문서 목적**

우리 독서토론 서비스의 핵심은 즉각적인 처리 속도보다 신뢰성 있는 검증 경험이다. 사용자가 독후감을 제출하고, AI 검증을 거쳐, 모임에 참여하는 흐름이 끊기지 않아야 한다. 토론이 끝난 뒤 채팅방 요약이 제때 반영되어야 모임의 마무리가 완성된다.

본 문서는 현재 인프라 구조의 한계를 서비스 관점에서 진단하고, 사용자·트래픽 증가 상황에 대응하기 위한 Kubernetes 오케스트레이션 설계 방향을 제시한다. Kubeadm 기반 클러스터 초안을 중심으로 도입 근거·설계 명세·운영 정책·실행 계획을 통합적으로 다룬다.

---

## **2. 현재 구조 요약 (As-Is)**

| 항목 | 내용 |
| --- | --- |
| 운영 방식 | 서비스별 EC2 인스턴스 운영 |
| 네트워크 | prod VPC `vpc-0e83a399bbd0d8708` (10.1.0.0/16) |
| 데이터베이스 | RDS MySQL `doktori-prod-mysql` (MultiAZ=false) |
| 컨테이너 운영 | Docker 이미지·컨테이너 기반 실행 중. 서비스 단위 오케스트레이션 표준 부재 |
| 확장 방식 | ASG 적용 진행 중. 현재는 인스턴스 증설·조정 자동화가 부분 적용된 상태 |

### **2.1 서비스 관점 현재 구조**

**서비스 구성**

- **prod-api** — 모임 생성·조회·참여, 독후감 제출 진입점 담당
- **prod-ai** — 독후감 검증(`/ai/book-reports/{id}/validate`), 추천 배치 수행
- **prod-chat** — API와 분리된 런타임·포트의 독립 서비스

**사용자 여정**

**모임 탐색·참여 → 독후감 제출 → AI 검증 → 승인·알림 → 채팅 참여**

**운영 단위 특성**

서비스 실행은 Docker 컨테이너 단위지만, 확장·복구 운영 단위는 여전히 EC2 인스턴스 중심이다. ASG가 부재한 상황에서 트래픽 급증 시 서비스별 자동 확장보다 수동 대응 비중이 높다.

### **2.2 3-Tier 관점 현재 구조**

| 계층 | 구성 요소 |
| --- | --- |
| Presentation Tier | prod-nginx, prod-front |
| Application Tier | prod-api, prod-ai, prod-chat |
| Data Tier | RDS MySQL |

**한계:** 계층 구분은 되어 있으나, 계층 간 배포·복구·확장을 통일하는 오케스트레이션 계층이 없다.

---

## **3. 현재 구조의 한계 (신뢰성 관점)**

### **3.1 신뢰형 워크플로우 병목**

우리 서비스의 핵심은 필수 프로세스의 신뢰성이다. 대표적인 필수 경로는 두 가지다.

> **필수 경로 ①** 독후감 제출 → 검증·상태 반영
> 
> 
> **필수 경로 ②** 토론 종료 → 채팅방 요약 생성·반영
> 

두 경로 중 하나라도 흔들리면 사용자 신뢰가 직접적으로 하락한다. 우리 서비스는 약속 기반 모임이므로, 평균 응답 지연보다 실패 시 정합성 보장과 복구 일관성이 더 중요하다.

**실제 리스크**

- Gemini 호출 실패·지연 시 검증 상태 반영이 늦어질 수 있다.
- Runpod 기반 부가 기능 호출이 집중될 때 공용 자원(스레드·커넥션·네트워크)을 점유하면, Gemini 검증도 간접 지연·오류가 발생할 수 있다.
- 채팅방 요약 생성·반영이 실패하거나 지연되면 모임 마무리 흐름이 끊기고 운영 신뢰가 저하된다.
- 재시도·실패 처리 방식이 일관되지 않으면 사용자 입장에서 제출 결과가 불확실해진다.
- 복구 기준이 명확하지 않으면 장애 시 운영자 대응 시간의 편차가 커진다.

### **3.2 사용자·트래픽 증가 시 한계**

채팅 서비스는 트래픽 급증 시 가장 먼저 체감 품질이 무너질 수 있는 경로다. 약속 시간 전후로 동시 접속이 집중되는 특성 때문에, 일반 API보다 실시간 안정성이 더 중요하다.

| 리스크 영역 | 구체 내용 |
| --- | --- |
| 채팅 중심 트래픽 | 동시 접속 급증 시 지연·메시지 불안정·재시도 증가. 채팅 품질 저하 → 모임 진행 품질 저하 → 사용자 이탈 |
| 채팅 연계 필수 경로 | 요약 생성·반영 지연 시 모임 마무리 경험 파괴. 실시간 부하와 후처리 경합으로 지연 편차 심화 |
| 운영 관점 | chat 독립 확장·복구 기준 미흡. 장애 격리 체계 미비로 타 서비스 전파 가능. 공통 롤링·롤백 표준 강제 어려움 |

---

## **4. 오케스트레이션 필요성 평가**

### **4.1 왜 오케스트레이션이 필요한가**

현재 구조는 Docker 컨테이너 기반 실행은 갖추고 있으나, 서비스 단위 확장·자동 복구·장애 격리 체계가 부재하다. 이는 약속 기반 모임 서비스에서 두 가지 문제로 직결된다.

| 현재 구조(인스턴스 중심)의 서비스 한계 | 오케스트레이션(클러스터) 도입의 서비스 이익 |
| --- | --- |
| 피크 시간 채팅 동시접속 급증 → 서버 병목 → 참여 경험 즉시 저하 | 워크로드 단위 분리로 필수 경로 우선 보호 |
| 검증·요약 경로 지연 → 모임 준비·마무리 품질 하락 | 자동 재스케줄로 노드 장애에도 흐름 지속 |
| 장애 영향 범위 광범위 → 부분 장애가 전체 체감 장애로 번짐 | 필요한 서비스만 수평 확장해 체감 성능·안정성 확보 |
|  | 핵심 여정(제출→검증→참여, 채팅→요약반영)의 단절 최소화 |

신뢰형 서비스에서는 평균 응답 속도보다 복구 가능성과 파이프라인 연속성이 더 중요하다. api·ai·chat의 리소스·실패 패턴이 다르므로, 서비스 단위 운영 정책이 필요하다.

### **4.2 컨테이너·ASG vs 오케스트레이션 비교**

| 서비스 상황 | 컨테이너·ASG만 사용 시 한계 | 오케스트레이션 적용 시 보완점 |
| --- | --- | --- |
| api 피크 트래픽 급증 | 인스턴스 단위 증설 중심, 서비스별 세밀 제어 제한 | 서비스 단위 오토스케일 + readiness 제어 |
| ai 외부 의존성 지연·오류 | 인스턴스 생존과 서비스 품질 저하를 분리 관리하기 어려움 | 워크로드별 프로브·재시작·격리 정책 적용 |
| 추천 배치 + 실시간 요청 동시 실행 | 동일 자원 경합 통제가 어려움 | 배치(CronJob)와 요청 경로 분리 |
| 서비스별 상이한 배포 요구 | 공통 롤링·롤백 표준 강제가 어려움 | 선언형 배포 정책으로 일관성 확보 |

### **4.3 Kubeadm vs EKS 선택**

| 항목 | Kubeadm | EKS (Managed) |
| --- | --- | --- |
| 제어 수준 | 높음 — 직접 구성 | 중간 — Managed Control Plane |
| 운영 난이도 | 높음 (업그레이드·백업·CP 관리 직접) | 상대적으로 낮음 |
| 학습·내부 검증 | 유리 | 유리 |
| 프로덕션 안정성 확보 속도 | 느릴 수 있음 | 상대적으로 빠름 |
| 팀 숙련도 낮을 때 리스크 | 장애 대응 난이도 높음 | 낮음 |
| **권고** | **PoC·학습 단계에 적합** | **운영 서비스 단계에 우선 고려** |

### **4.4 Kubeadm 선택 이유**

1. 현재 단계에서의 목적 적합성
    - 지금 단계의 목적은 "최종 운영 플랫폼 확정"보다 "신뢰형 워크플로우를 보호하는 운영 정책 검증"이다.
    - Kubeadm은 Kubernetes의 기본 모델을 그대로 따르면서도 구성 요소를 직접 설계할 수 있어, 운영 기준을 팀이 직접 검증하기에 맞다.
2. 조직 맞춤형 커스터마이징 가능성
    - 배포 파이프라인, 관측 스택, 보안 정책을 조직 운영 방식에 맞게 단계적으로 붙일 수 있다.
    - 필요한 부분부터 도입하는 방식이 가능해 초기 구축 부담을 통제하기 쉽다.
3. 서비스 관점 이점
    - `api`, `chat`은 kubeadm에서 서비스 단위로 운영하며, 필수 경로 우선 정책을 실제로 실험할 수 있다.
    - `ai-worker`는 EC2 서버의 Docker 이미지 운영으로 분리해 chat과의 자원 경합을 차단하고, 장애 전파 범위를 축소할 수 있다.
    - `fe`는 S3/CloudFront로 분리해 클러스터가 핵심 실시간 경로 보호에 집중하도록 할 수 있다.
4. EKS 대비 선택 논리
    - EKS는 운영 안정화 속도에 유리하지만, 초기 학습/내부 검증 단계에서는 제어 범위와 실험 유연성 측면에서 Kubeadm이 유리할 수 있다.
    - 본 문서에서 Kubeadm 선택은 "영구 고정"이 아니라 "검증 단계의 실용적 선택"으로 정의한다.
5. 운영 역량 전제와 한계
    - 운영팀의 Kubernetes 숙련도가 높다면 kubeadm은 필요한 기능을 정밀하게 구성하면서도 안정적으로 운영할 수 있는 실무형 선택지다.
    - 다만 컨트롤 플레인 운영, 버전 업그레이드, 백업/복구를 직접 책임져야 하므로 숙련도와 자동화가 부족하면 장기적으로는 EKS가 더 현실적일 수 있다.

---

## **5. 서비스 배치 결정(워크로드 배치 전략)**


![kubeadm-architecture_v2]
<img width="1200" height="900" alt="k8s arch_v2" src="https://github.com/user-attachments/assets/c63d7577-34b4-48ab-8980-eb10ab6f3260" />


이 장에서는 "무엇을 어디에 둘지"를 먼저 확정한다. 이후 6장에서 이 결정을 반영해 클러스터 구성을 설계한다.

### **5.1 FE — S3/CloudFront(클러스터 외부)**

**결정**

FE는 kubeadm 클러스터에 배치하지 않고 S3 + CloudFront로 제공

**결정 근거**

- **CSR 중심 구조** — App Router 사용, 데이터 패칭/인증 로직이 주로 `use client` + 브라우저 fetch로 동작. SSR은 파라미터 파싱 수준의 얇은 서버 컴포넌트 위주 → 서버 런타임 의존도 낮음
- **서버 세션/서버 리다이렉트 비의존** — 로그인/인증이 FE 서버 세션 또는 서버 리다이렉트를 필수로 요구하지 않음. 브라우저 쿠키 포함 호출로 토큰 갱신/획득 가능
- **병목 가능성 낮음** — 트래픽 증가 시 FE SSR CPU 병목 가능성 낮고, 병목 후보는 API/Chat/AI 경로가 우선
- **운영 복잡도 절감** — FE를 클러스터에서 제외하면 노드 자원/배포 정책/Ingress 라우팅/스케일링 튜닝 부담이 줄어 "필수 경로 보호"에 집중 가능

**적용 방식**

- **정적 자산** — S3 배포 + CloudFront 캐시
- **라우팅** — CloudFront에서 `/api/*`, `/ws/*`(또는 `/chat/*`)는 ALB(클러스터)로 전달, 나머지는 S3로 제공

**재검토 트리거**

- SSR 비중이 커져 FE 서버 CPU 병목이 실측으로 확인될 때
- FE 서버 세션/서버 리다이렉트가 필수 요구사항으로 바뀔 때
- Edge로 대체 불가한 서버 전용 기능이 FE에 추가될 때

### **5.2 API — kubeadm 포함(CronJob 기반 정시 배치)**

**결정**

- `api`는 kubeadm 클러스터에 포함한다.
- 정시 배치 성격의 작업(예: 미팅 스케줄러)은 API Deployment와 분리해 Kubernetes CronJob으로 운영한다.

**결정 근거**

- **핵심 사용자 여정의 진입점** — 모임 생성/참여, 독후감 제출 등 “제출→검증→상태 반영” 경로의 관문으로 장애/지연 시 사용자 신뢰 하락 영향이 가장 큼
- **서비스 단위 확장/복구 필요** — 인스턴스(ASG) 중심 확장만으로는 서비스 단위 HPA, readiness 기반 트래픽 차단, 롤링 업데이트 안정성 확보가 제한됨. Pod 단위 운영으로 “필수 경로 연속성”을 정책으로 강제할 필요가 있음
- **런타임 비정상 상태(살아있지만 장애) 대응 필요** — 스레드 고갈, 커넥션 풀 고갈, GC 지연 등으로 “프로세스는 살아있지만 서비스 품질이 붕괴”하는 상태를 readiness/liveness로 감지·교체(오토힐링)할 수 있어야 함
- **작업 성격 기반 분리** — 사용자 요청 경로(API)와 정시 배치(CronJob)는 실행 특성이 달라 분리 운영 시 장애 영향 범위를 줄이기 쉽다.
- **운영 표준의 일관 강제 필요** — Deployment/HPA/Probe/PDB/requests-limits/PriorityClass 등을 템플릿으로 표준화해 배포·복구·확장 기준을 코드(선언형)로 유지할 필요가 있음

**초기 정책(요약)**

- **API Deployment(유저 트래픽)**
    - replicas: `2~4` (HPA)
    - RollingUpdate: `maxUnavailable=0`, `maxSurge=1`
    - PDB: (PoC) `minAvailable=1` → (운영준비) `minAvailable=2`
    - PriorityClass: `high`
    - readiness/liveness: 필수
- **정시 배치(CronJob)**
    - 기본 운영: API Deployment와 분리된 CronJob
    - 중복 실행 방지: `concurrencyPolicy: Forbid`
    - 실패 제어: `backoffLimit`, `activeDeadlineSeconds` 설정

---

### **5.3 CHAT — kubeadm 포함**

**결정**

- `chat`은 kubeadm 클러스터에 포함한다.
- `api`와 분리된 Deployment/HPA/배포 정책을 적용해 **실시간 경로의 안정성(연결 유지/지연 최소화)** 을 우선 보호한다.

**결정 근거**

- **실시간 경로 특성(WS/SSE)** — WebSocket/SSE는 장기 연결 기반이라, 지연/끊김이 곧바로 사용자 체감 품질 저하로 이어짐. 배포/장애 상황에서도 연결 안정성을 최우선으로 보장해야 함
- **피크 패턴이 뚜렷함** — 모임 시작/종료 전후 동시 접속이 집중될 가능성이 높아, 일반 API와 다른 스케일/복구 정책(HPA 기준, 드레인, maxUnavailable=0)이 필요함
- **무중단 롤링을 위한 제어점이 필요** — 연결이 유지되는 상태에서 Pod 교체가 일어나므로, `preStop` 드레인, readiness 제외, `maxUnavailable=0` 같은 정책이 사실상 필수임
- **장애 격리 필요** — chat은 트래픽/연결 특성이 달라 부하가 커지면 API/DB까지 영향을 줄 수 있음. Pod 단위 분리 + 리소스 정책으로 **chat 장애가 api 경로로 전파되지 않도록** 설계해야 함
- **관측/운영 기준 분리 필요** — chat은 RPS보다 “활성 연결 수, 연결 유지율, 끊김률, 이벤트 루프 지연” 같은 지표가 중요하므로, 별도 운영 기준을 강제할 수 있는 오케스트레이션 계층이 필요함

**초기 정책(요약)**

- replicas: `2~4` (HPA)
- RollingUpdate: `maxUnavailable=0`, `maxSurge=1`
- PDB: `minAvailable=1` (운영준비 단계에서 여건에 따라 상향)
- PriorityClass: `high` (api와 동급)
- readiness/liveness: 필수 + `preStop` 드레인(예: 15~30초) 적용
- HPA 기준: CPU + (가능하면) Pod당 활성 연결 수 기반 확장

---

### **5.4 AI-WORKER — EC2(Docker) 분리 운영(클러스터 외부)**

**결정**

AI-WORKER는 kubeadm 클러스터에 포함하지 않고 EC2 서버에서 Docker 이미지로 분리 운영한다.

kubeadm 클러스터에는 api/chat 중심의 핵심 실시간 경로만 배치하여, 노드 자원 경합으로 인한 신뢰성 저하를 차단한다.

**결정 근거**

- **RunPod Serverless 특성상 모델 로딩이 필수이며 메모리 비용이 큼** — RunPod Serverless는 요청 처리 전에 Canana 모델 로딩 과정이 필요하고, 이 로딩만으로 약 2.27GB 메모리가 사용됨. 즉, ai-worker는 구조적으로 "가벼운" 워크로드가 아니라 기본적으로 무거운 런타임 특성을 가짐
- **공용 워커 노드 자원 사용 시 핵심 실시간 경로(특히 chat)에 부정적 영향 가능** — chat은 WebSocket/SSE 기반으로 동시 접속 증가 시 체감 품질이 즉시 하락하는 민감 경로. ai-worker가 동일 워커 노드에서 실행될 경우 CPU/메모리/네트워크 등 공용 자원을 사용하며, chat 지연 증가, 연결 불안정, 재시도 증가로 이어져 서비스 신뢰성 목표와 충돌할 수 있음
- **신뢰성 목표 관점에서 AI는 격리(Blast Radius 최소화)가 우선** — 서비스의 핵심 목표는 평균 성능보다 필수 경로 연속성(제출→검증→상태반영, 채팅→요약반영) 유지. AI 호출 지연/실패는 불가피하므로, 이를 kubeadm 클러스터의 핵심 경로와 분리해 장애 전파를 최소화하는 설계가 합리적
- **EC2 분리를 통해 운영 단위가 명확해지고, 확장/제어 전략을 AI 특성에 맞게 독립 적용 가능** — ai-worker는 레플리카 확장보다 동시성 상한(in-flight) + 타임아웃/서킷브레이커/재시도 상한이 핵심. EC2로 분리하면 ai-worker의 리소스/스케일 정책을 클러스터와 독립적으로 운영하여, k8s 노드 자원 잠식 없이 AI 비용/실패율/지연을 별도 정책으로 통제 가능

---

## **6. Kubeadm 클러스터 설계(클러스터 구성)**

5장의 배치 결정을 반영해, 이 장은 "클러스터가 어떻게 생겼는지"만 다룬다.

### **6.1 노드 구성(1CP + 2W 시작, 확장 전략)**

| 역할 | 노드명(예시) | 주요 책임 |
| --- | --- | --- |
| Control Plane × 1 | k8s-master | API Server, etcd, Scheduler, Controller Manager |
| Worker NodePool × 1 | general-pool (worker 2대 시작) | api, chat Pod 스케줄링 |

**왜 1 Master + 2 Worker로 시작하는가**

1. 제어면 안정성 우선
   - Control Plane은 사용자 트래픽 처리와 분리해 클러스터 제어 기능(API/스케줄링/상태조정)의 안정성을 우선 확보한다.
2. 최소 가용성 확보
   - Worker 2대로 시작하면 노드 장애/배포 상황에서도 핵심 서비스(api/chat)의 최소 replica를 유지하기 쉽다.
3. 초기 운영 복잡도 통제
   - NodePool을 단일 `general-pool`로 두어 운영 난이도를 낮추고, 관측 데이터 확보 후 확장한다.
4. 현재 배치 전략과의 정합성
   - AI-WORKER는 EC2(Docker)로 분리되어 클러스터 자원을 점유하지 않으므로, 초기에는 api/chat 중심의 2-worker 구성이 합리적이다.
5. 확장 기준 명확화
   - 포화 징후(CPU/메모리/연결수) 관측 시 worker를 우선 수평 증설하고, 필요 시 워크로드 전용 노드풀 분리를 검토한다.

### **6.2 네트워크/CNI**

**결정**

CNI는 `Calico`를 채택한다.

- Pod CIDR: `192.168.0.0/16`
- Service CIDR: `172.16.0.0/16`
- 기존 prod VPC(`10.1.0.0/16`)와 CIDR가 겹치지 않도록 분리 설계

**비교**

| 항목 | Calico | Cilium | Flannel |
| --- | --- | --- | --- |
| NetworkPolicy 지원 | 네이티브 (L3/L4) | 네이티브 (L3/L4/L7) | 미지원 (별도 플러그인 필요) |
| 성능 오버헤드 | 낮음 (iptables/eBPF 선택) | 낮음 (eBPF 기반) | 낮음 (VXLAN 단순 오버레이) |
| 운영 복잡도 | 중간 | 높음 (커널 버전 의존, 학습 곡선) | 낮음 |
| 관측성 | 기본 | 우수 (Hubble 내장) | 제한적 |
| 커뮤니티/문서 | 성숙 | 성숙 (성장 중) | 성숙 |
| kubeadm 호환성 | 우수 | 우수 (커널 5.10+ 권장) | 우수 |

**결정 근거**

1. **NetworkPolicy 기반 격리가 필수** — api/chat/api-worker 간 불필요한 통신을 차단하고 네임스페이스 단위 정책을 강제하는 것이 신뢰성 설계의 기본 전제다. Flannel은 NetworkPolicy를 자체 지원하지 않으므로 제외
2. **운영 복잡도 우선** — Cilium의 L7 정책·Hubble 관측성은 매력적이나, eBPF 기반 구성은 커널 버전 의존성과 디버깅 난이도가 높다. 현재 팀 숙련도와 kubeadm 직접 운영 부담을 고려하면 Calico의 iptables 모드가 초기 안정성 확보에 유리
3. **kubeadm 생태계 검증** — Calico는 kubeadm 공식 문서에서 1순위로 안내되는 CNI이며, 트러블슈팅 레퍼런스가 풍부

**재검토 트리거**

- L7 수준 NetworkPolicy(HTTP 메서드/경로 기반 차단)가 필요해질 때
- 네트워크 관측성(Hubble 수준)이 운영 필수 요건이 될 때
- 클러스터 규모가 커져 eBPF 기반 데이터플레인의 성능 이점이 실측으로 유의미해질 때

### **6.3 진입점 아키텍처(Gateway API + NGINX Gateway Fabric)**

#### **6.3.1 트래픽 진입 표준: Ingress vs Gateway API**

**결정**

클러스터 진입점 표준으로 `Gateway API`를 채택한다. Ingress 리소스는 사용하지 않는다.

**비교**

| 항목 | Ingress | Gateway API |
| --- | --- | --- |
| 상태 | GA (v1.19~) — 사실상 레거시 | GA (v1.0, 2023~) — Kubernetes 공식 후속 표준 |
| 라우팅 표현력 | 호스트/경로 기반. 고급 기능은 구현체별 annotation 의존 | HTTPRoute/GRPCRoute/TLSRoute 등 typed route로 표준화 |
| 구현체 종속성 | annotation이 구현체마다 다름 → 교체 시 manifest 전면 수정 | GatewayClass 교체만으로 구현체 전환 가능 |
| 역할 분리 | 단일 리소스에 인프라·앱 설정 혼재 | Gateway(인프라) / Route(앱) 분리 → 권한 위임 가능 |
| WebSocket/SSE | annotation으로 활성화 (구현체 의존) | HTTPRoute 표준 스펙으로 지원 |
| 트래픽 분할 | 미지원 (annotation 또는 별도 CRD) | HTTPRoute `backendRefs` weight로 표준 지원 |
| TLS 종료 | Ingress 리소스 내 설정 | Gateway `listeners`에서 선언적 설정 |

**결정 근거**

1. **레거시 부재** — 신규 kubeadm 클러스터이므로 기존 Ingress manifest가 없다. 마이그레이션 부담 없이 Gateway API를 바로 적용할 수 있는 최적 시점
2. **구현체 이식성** — Gateway API는 GatewayClass를 교체하는 것만으로 NGINX → Envoy, Traefik 등으로 전환할 수 있다. 특정 구현체의 annotation에 종속되지 않으므로, 향후 요구사항 변화 시 전환 비용이 낮음
3. **필요 기능이 GA 범위 안에 있음** — 호스트/경로 라우팅, 트래픽 분할(카나리), 헤더 매칭, TLS 종료, HTTP→HTTPS 리다이렉트 — 모두 HTTPRoute GA 스펙으로 지원됨. 현재 단계에서 Gateway API가 커버하지 못하는 기능 요구가 없음
4. **역할 분리** — Gateway(인프라)와 HTTPRoute(서비스 단위)를 분리해 관리할 수 있어, 서비스별 라우팅 변경이 인프라 설정에 영향을 주지 않음

#### **6.3.2 Gateway API 구현체 선택**

**결정**

Gateway API 구현체로 `NGINX Gateway Fabric`을 채택한다.

**비교**

| 항목 | NGINX Gateway Fabric | Envoy Gateway | Traefik | Kong Gateway | Istio Gateway |
| --- | --- | --- | --- | --- | --- |
| Gateway API 준수 | GA conformant | GA conformant | GA conformant (v3.1+) | GA conformant | GA conformant |
| 데이터플레인 | NGINX | Envoy | Traefik 자체 | Kong (NGINX 기반) | Envoy |
| HTTP/WebSocket/SSE | 네이티브 지원 | 네이티브 지원 | 네이티브 지원 | 네이티브 지원 | 네이티브 지원 |
| gRPC/고급 L7 | 기본 수준 | 우수 | 기본 수준 | 우수 | 우수 |
| 리소스 풋프린트 | 경량 | 중간 | 경량 | 중간~무거움 | 무거움 (사이드카/ambient) |
| 운영 복잡도 | 낮음 | 중간 | 낮음 | 중간 | 높음 (서비스 메시 전제) |
| 팀 친숙도 | **높음** (기존 NGINX 운영 경험) | 낮음 | 낮음 | 낮음 | 낮음 |
| 커뮤니티/성숙도 | F5 공식, 성숙 | CNCF, 성장 중 | 성숙 | 성숙 (Enterprise 중심) | 성숙 |

**결정 근거**

1. **팀 친숙도** — 현재 팀이 NGINX 기반 리버스 프록시를 운영해 왔으므로, 디버깅·설정·트러블슈팅에서 학습 곡선이 가장 낮음
2. **트래픽 특성 적합성** — 우리 서비스 트래픽은 HTTP REST + WebSocket + SSE가 전부다. Envoy가 강점을 가지는 gRPC 스트리밍, 고급 L7 필터 체인, xDS 동적 설정 같은 기능이 현재 필요하지 않다. 이 트래픽 프로파일에서 NGINX와 Envoy의 성능 차이는 유의미하지 않음
3. **Gateway API 이식성이 보험** — Gateway API를 채택했기 때문에, 향후 Envoy Gateway나 다른 구현체로 전환이 필요해지더라도 GatewayClass + 구현체만 교체하면 된다. HTTPRoute manifest는 그대로 유지되므로 초기 선택의 잠금(lock-in) 리스크가 낮음
4. **리소스 효율** — NGINX Gateway Fabric은 Envoy 대비 메모리 풋프린트가 작고, Istio처럼 사이드카/ambient 계층을 요구하지 않아 2대 워커 노드 구성에서 자원 부담이 적음

#### **6.3.3 ALB Ingress Controller 미채택 사유**

AWS Load Balancer Controller(ALB 모드)는 검토 대상에 포함했으나 채택하지 않는다.

| 사유 | 설명 |
| --- | --- |
| **kubeadm 호환성** | AWS Load Balancer Controller는 EKS 환경에 최적화되어 있다. kubeadm 클러스터에서는 IAM 자격 증명 구성, VPC/서브넷 태깅, Cloud Controller Manager 설정 등 추가 작업이 필요하며, 공식 지원 범위 밖의 운영 부담이 발생한다 |
| **아키텍처 중복** | ALB는 L7 로드밸런서이므로, 클러스터 내부 Gateway(L7)와 기능이 중복된다. NLB(L4) + 클러스터 내부 Gateway(L7)로 계층을 분리하는 것이 역할이 명확하고 디버깅이 용이하다 |
| **비용 구조** | IngressGroup 미사용 시 Ingress 리소스마다 ALB가 생성되어 기본 비용(~$16.2/월·개)이 누적된다. IngressGroup으로 통합할 수 있으나, 이 경우에도 kubeadm 호환성 문제는 해소되지 않는다. NLB 1대 + NGINX Gateway Fabric(워커 노드 기존 자원 활용)이 비용 효율적이다 |
| **설계 목적과의 충돌** | kubeadm 선택의 목적은 Kubernetes 표준 객체로 운영 원칙을 학습·검증하는 것이다(4.4절). AWS 전용 컨트롤러 의존은 이 목적과 충돌하며, EKS 전환 시 오히려 재설계가 필요해질 수 있다 |

#### **6.3.4 최종 트래픽 경로**

```
사용자 → CloudFront ─┬─ /*, 정적 자산 ──→ S3 (FE)
                      │
                      └─ /api/*, /ws/* ──→ NLB (L4)
                                            │
                                            ▼
                                     NGINX Gateway Fabric (L7)
                                       ├─ /api/* ──→ api-svc (ClusterIP:8080)
                                       └─ /ws/*  ──→ chat-svc (ClusterIP:8081)
```

**진입점 정책(요약)**

| 항목 | 내용 |
| --- | --- |
| 외부 LB | NLB (L4, TCP/TLS) |
| TLS 종료 | NLB 또는 Gateway `listeners`에서 종료 (단일 지점) |
| 클러스터 내부 라우팅 | Gateway → HTTPRoute → ClusterIP Service |
| WebSocket 업그레이드 | HTTPRoute 표준 스펙으로 처리 (별도 annotation 불필요) |
| 카나리 배포 | HTTPRoute `backendRefs` weight 기반 트래픽 분할 |

**재검토 트리거**

- gRPC 스트리밍, 고급 L7 필터(요청 변환, 속도 제한 등)가 필요해져 NGINX Gateway Fabric으로 충족이 안 될 때
- EKS 전환 시 ALB + AWS Gateway API Controller 조합 재평가
- 서비스 메시(mTLS, 분산 트레이싱) 요구가 생길 때 Istio/Cilium 기반 재검토

### **6.4 기본 리소스 구조(Namespace/Label/Service)**

- Namespace: `prod`(또는 `doktori`) 단일 시작
- 공통 Label: `app`, `component`, `tier`, `env`, `version`
- Service:
- `api-svc` (ClusterIP, 8080)
- `chat-svc` (ClusterIP, 8081)

### **6.5 운영 정책(Probe/Rolling/PDB/Priority/ResourceQuota/LimitRange)**

- Probe:
    - `api/chat`에 readiness/liveness 적용
    - startupProbe는 기동 시간 긴 프로세스에 선택 적용
- Rolling:
    - `maxUnavailable=0`, `maxSurge=1`
- PDB:
    - `api` 최소 가용 우선 보장
    - `chat` 최소 가용 보장
- Priority:
    - `api/chat` 우선 보호
- ResourceQuota/LimitRange:
    - 네임스페이스 기본 request/limit 강제
    - 과대 리소스 점유 방지

### **6.6 오토스케일(HPA api/chat 우선, CA는 성숙 단계)**

- HPA 1순위: `api`, `chat`
- CA(Cluster Autoscaler)는 운영 성숙 단계에서 도입

### **6.7 Kubeadm 초기화/조인 명세(예시)**

**Control Plane 초기화**

```bash
sudo kubeadm init \
  --apiserver-advertise-address=10.1.10.11 \
  --pod-network-cidr=192.168.0.0/16 \
  --service-cidr=172.16.0.0/16 \
  --cri-socket=unix:///run/containerd/containerd.sock
```

**Worker 조인 토큰 생성**

```bash
sudo kubeadm token create --print-join-command
```

**Worker 노드 조인(예시)**

```bash
sudo kubeadm join 10.1.10.11:6443 \
  --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash>
```

**운영 메모**

- 토큰/해시는 보안 정보로 취급하고 문서에는 마스킹된 예시만 기록한다.
- CNI(Calico) 적용 후 `kubectl get nodes`가 `Ready` 상태인지 확인한다.

### **6.8 노드 간 통신 방식(운영 관점)**

1. 제어면 통신
- worker의 kubelet은 control plane API Server(`:6443`)와 통신해 스케줄링/상태 보고를 수행한다.
- Scheduler/Controller Manager는 API Server를 통해 desired state를 조정한다.

2. 데이터면 통신
- Pod-to-Pod 통신은 CNI(Calico)가 담당한다.
- ClusterIP(`api-svc`, `chat-svc`)는 kube-proxy를 통해 Pod Endpoint로 라우팅된다.

3. 이름 해석 및 서비스 디스커버리
- CoreDNS가 서비스 이름(`api-svc.prod.svc.cluster.local`) 해석을 제공한다.
- 애플리케이션은 고정 IP 대신 Service DNS를 우선 사용한다.

4. 외부 트래픽 경로
- `User -> CloudFront -> ALB -> Ingress -> api/chat Service -> Pod`
- 프라이빗 노드의 외부 아웃바운드는 NAT 경로를 사용한다.

### **6.9 장애 시 재시작/복구 정책**

- Pod 재시작:
  - Deployment Pod는 `restartPolicy: Always`로 노드/컨테이너 장애 시 자동 복구
- 프로브 기반 복구:
  - `livenessProbe` 실패 시 컨테이너 재시작
  - `readinessProbe` 실패 시 트래픽 제외(장애 전파 최소화)
- 롤링/가용성:
  - `maxUnavailable=0`, `maxSurge=1`, PDB로 배포 중 가용성 유지
- 배치 작업 복구:
  - CronJob은 `backoffLimit`, `activeDeadlineSeconds`로 재시도/실행 시간 상한 제어
- 운영 기준:
  - CrashLoopBackOff 5분 이상 지속 시 알림 및 롤백/이미지 핫픽스 판단

---

## **7. 워크로드 설계**

클러스터 내부 대상은 `api`, `chat`로 한정한다.

### **7.1 컴포넌트 역할/통신**

1. `api` (Spring Boot)
    - 역할: 핵심 비즈니스 API, 인증/DB 반영
    - 통신: `api -> DB`, `api -> ai-worker(EC2 Docker)`
2. `chat` (WebSocket/SSE)
    - 역할: 실시간 연결 유지
    - 통신: `chat -> api`(필요 시)
3. 정시 배치(CronJob)
    - 역할: 시간 기반 작업 실행(예: 매 1시간 미팅 스케줄러)
    - 통신: `cronjob -> DB`, `cronjob -> 내부 큐/브로커(있다면)`

외부 AI 경로:

- `api -> ai-worker(EC2 Docker) -> RunPod`

### **7.2 최소 스펙/정책 표(초기값)**

| 컴포넌트 | replicas (min/max) | requests / limits | HPA 기준 | 주요 정책 |
| --- | --- | --- | --- | --- |
| api | 2 / 4 | `cpu 300m / 800m`, `mem 512Mi / 1GB` | CPU 60% | PDB `minAvailable: 2`, `maxUnavailable: 0` |
| chat | 2 / 4 | `cpu 300m / 1c`, `mem 512Mi / 1.5GB` | CPU 60% 또는 연결수 기반 | PDB `minAvailable: 1`, `maxUnavailable: 0` |

**복제본/스펙 산정 근거(초기값)**

- `api 2~4`:
  - 기본 2개로 무중단 배포와 최소 가용성 확보, CPU 60% 초과 구간에서 최대 4개까지 확장
- `chat 2~4`:
  - 연결 유지 경로 보호를 위해 기본 2개 유지, 피크(동시 접속 증가) 시 4개까지 확장
- 리소스 기준:
  - `request`는 최소 보장치(스케줄링 기준), `limit`은 최대 사용 상한으로 설정
  - chat은 지연 민감 경로라 api 대비 높은 상한(1c/1.5GB)으로 버스트 대응

### **7.3 배포/복구 컨트롤러(Deployment/CronJob 등)**

- Deployment: `api`, `chat`
- 롤링: `maxUnavailable=0`, `maxSurge=1`
- CronJob: 클러스터 내부 정시 배치에 적용(예: 미팅 스케줄러 1시간 주기)
- 권장값: `concurrencyPolicy: Forbid`, `startingDeadlineSeconds: 180`, `backoffLimit: 2`

### **7.4 포트/볼륨 구성 명세(초기안)**

| 컴포넌트 | 컨테이너 포트 | Service 포트 | 볼륨 구성 | 비고 |
| --- | --- | --- | --- | --- |
| api | 8080 | 8080 (ClusterIP) | `emptyDir`(임시), 로그는 stdout | 상태 데이터는 RDS 사용 |
| chat | 8081 | 8081 (ClusterIP) | `emptyDir`(임시) | 세션 고정 저장소 미사용 |

### **7.5 deployment.yml 예시(api)**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
  namespace: prod
  labels:
    app: doktori
    component: api
spec:
  replicas: 2
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0
      maxSurge: 1
  selector:
    matchLabels:
      component: api
  template:
    metadata:
      labels:
        app: doktori
        component: api
    spec:
      priorityClassName: high-priority
      containers:
        - name: api
          image: ghcr.io/doktori/api:2026.03.05
          ports:
            - containerPort: 8080
          envFrom:
            - configMapRef:
                name: api-config
            - secretRef:
                name: api-secret
          resources:
            requests:
              cpu: "300m"
              memory: "512Mi"
            limits:
              cpu: "800m"
              memory: "1Gi"
          readinessProbe:
            httpGet:
              path: /actuator/health/readiness
              port: 8080
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /actuator/health/liveness
              port: 8080
            periodSeconds: 10
```

### **7.6 deployment.yml 예시(chat)**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: chat
  namespace: prod
spec:
  replicas: 2
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0
      maxSurge: 1
  selector:
    matchLabels:
      component: chat
  template:
    metadata:
      labels:
        app: doktori
        component: chat
    spec:
      containers:
        - name: chat
          image: ghcr.io/doktori/chat:2026.03.05
          ports:
            - containerPort: 8081
          resources:
            requests:
              cpu: "300m"
              memory: "512Mi"
            limits:
              cpu: "1"
              memory: "1536Mi"
```

### **7.7 cronjob.yml 예시(미팅 스케줄러)**

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: meeting-scheduler-hourly
  namespace: prod
spec:
  schedule: "0 * * * *"
  concurrencyPolicy: Forbid
  startingDeadlineSeconds: 180
  jobTemplate:
    spec:
      backoffLimit: 2
      activeDeadlineSeconds: 900
      template:
        spec:
          restartPolicy: OnFailure
          containers:
            - name: meeting-scheduler
              image: ghcr.io/doktori/api:2026.03.05
              command: ["java","-jar","app.jar","--job=meeting-scheduler"]
```

---

## **8. GitOps/배포 고도화(ArgoCD + Helm)**

### **8.1 현재 배포 상황(As-Is)**

- 현재는 Docker 이미지 빌드 후 운영자가 서버/클러스터에 수동 반영하는 비중이 높다.
- 서비스별 배포 절차가 분산되어 있어 환경별 설정 차이와 누락 가능성이 존재한다.
- 장애/회귀 발생 시 "어느 커밋이 어떤 설정으로 반영됐는지" 추적이 느릴 수 있다.
- 본 장의 GitOps 범위는 kubeadm 내부 워크로드(`api/chat`)이며, `ai-worker`는 EC2 Docker 운영 경로에서 별도로 관리한다.

### **8.2 왜 ArgoCD가 필요한가**

- PR 머지 후에도 실제 클러스터 상태가 Git 상태와 달라질 수 있는데, ArgoCD가 이를 감시하고 동기화해 drift를 줄인다.
- 서비스 단위(`Application`) 배포 상태를 UI/이벤트로 확인할 수 있어 운영 가시성이 높아진다.
- Sync 정책을 통해 수동 승인 배포와 자동 복구(self-heal)를 단계적으로 적용할 수 있다.

### **8.3 변경 후 배포 파이프라인**

1. 개발자가 기능 브랜치에서 코드/Helm values 수정 후 PR 생성
2. 리뷰/검증 통과 후 `main` 머지
3. CI가 이미지 빌드/푸시 후 Helm 값(태그) 업데이트
4. ArgoCD가 `main` 기준으로 `api/chat` Application 동기화
5. 배포 후 상태(Healthy/Synced), 이벤트, 롤백 이력 확인

### **8.4 전환 절차(현재 수동 배포 -> GitOps)**

1. 1단계: 매니페스트/Helm 정리
- 기존 수동 배포 옵션을 Helm values로 수집하고 `dev/prod` 값 분리

2. 2단계: CI 연결
- 이미지 빌드/푸시 자동화 및 values의 이미지 태그 갱신 자동화

3. 3단계: ArgoCD 연결
- `api/chat` Application 등록 후 초기 sync는 `manual`로 운영

4. 4단계: 안정화 후 자동화 확대
- 운영 지표 안정 시 `auto-prune/self-heal` 단계적 활성화
- 롤백 표준 절차를 Runbook으로 고정

### **8.5 운영 모델(Helm + ArgoCD)**

- Helm:
  - `api`, `chat`를 각각 chart(values 분리)로 관리
  - 환경별 값(`values-dev.yaml`, `values-prod.yaml`) 분리
- ArgoCD:
  - `Application` 단위로 서비스별 동기화
  - 브랜치 전략: `main`(배포 기준), PR 머지 후 동기화
  - sync policy: 운영은 기본 `manual`, 검증 후 `auto-prune/self-heal` 단계적 적용

### **8.6 기대 효과**

- 기존 Docker 수동 배포 대비 배포 이력/롤백/드리프트 추적이 명확해짐
- 선언형 스펙 기반으로 운영 표준 재현성 확보

---

## **9. 적용 순서(우선 적용 순서)**

1. `Namespace`, `Label/Selector`, `Service`, `Deployment(api/chat)`
2. `Probe`, `PDB`, `PriorityClass`, `ResourceQuota/LimitRange`
3. `kubeadm init/join` 실행 및 CNI(Calico) 적용
4. CronJob(정시 배치) 등록 및 중복 실행 방지 정책(`concurrencyPolicy: Forbid`) 적용
5. `HPA(api/chat)` 적용 후 메트릭 기반 튜닝
6. Helm chart 정리 -> ArgoCD Application 연결
7. 운영 성숙 후 `CA` 도입 검토

---

## **12. 운영 시나리오**

### **12.1 노드 장애 시 서비스 유지 시나리오**

1. worker-1 장애 발생
2. 해당 노드 Pod가 NotReady로 전환
3. Kubernetes가 worker-2에 대체 Pod 재스케줄
4. readiness 통과 Pod만 Service Endpoint에 재편입
5. 사용자 체감은 일시 지연 후 정상화(전체 중단 방지)

### **12.2 롤링 업데이트 시나리오(api)**

1. 새 이미지 배포 시작(`maxUnavailable=0`, `maxSurge=1`)
2. 신규 Pod 기동 -> readiness 통과
3. 기존 Pod 순차 종료
4. 실패 시 `kubectl rollout undo`로 이전 Revision 복귀
5. 목표: 10분 내 롤백 완료

---
