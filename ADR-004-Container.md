# 📘 ADR (Architecture Decision Record)

> ### 문서 목적
> 현재 운영 모델의 한계를 정리하고
> 가능한 대안들을 비교·평가하여
> **컨테이너 마이그레이션이 합리적인 선택지로 남는지 여부를 검토**하기 위한
>
> **의사결정 기록(ADR)**

---

# **ADR-00X: 컨테이너 마이그레이션 검토**

### **Status**
- ⏳ **Under Review** (검토 중)

---

## **Executive Summary (요약)**
본 문서는 Doktori 서비스의 V2 고도화에 따른 시스템 복잡도 및 리소스 경합 문제를 해결하기 위해, 기존 Bare-metal 기반 단일 인스턴스 환경을 **도커(Docker) 기반 컨테이너 아키텍처** 로 전환하는 설계를 제안합니다. 실시간 채팅 토론 및 AI 요약 기능의 안정성을 위해 자원 격리와 배포 표준화를 달성하고, 향후 수평 확장(Scale-out)이 가능한 구조를 구축하는 것을 목표로 합니다.

---

## **Table of Contents (목차)**

1. [Context (배경 및 문제 인식)](#1-context-배경-및-문제-인식)
2. [Current Operating Model (현재 운영 모델)](#2-current-operating-model-현재-운영-모델)
3. [Problem Statement (운영 모델의 한계)](#3-problem-statement-현재-운영-모델의-한계)
4. [Alternative Solutions (대안 식별)](#4-alternative-solutions-문제별-대안-식별)
5. [Evaluation Criteria & Priority (평가 기준 및 우선순위)](#5-evaluation-criteria--priority-평가-기준-및-우선순위)
6. [Options Comparison (선택지 비교)](#6-options-comparison-선택지-정리)
7. [Decision Status (결정 상태)](#7-decision-status-결정-상태)
8. [Review Trigger (재검토 조건)](#8-review-trigger-재검토-조건)
9. [Next Step (후속 안건)](#9-next-step-후속-안건)

---

## **1. Context (배경 및 문제 인식)**

### 1.1 서비스 단계 및 목표 규모 (V2 Target)

- **서비스 단계:** Post-MVP (체류 강화/기능 확장)
- **워크로드 전환:** 조회(Read) 중심 → **실시간 연결(WebSocket) + 빈번한 쓰기(DB) + AI 처리** 중심

- **사용자 목표(Assumption)**
  - **MAU:** 200,000
  - **DAU:** 30,000 (Stickiness 15%)
  - **Peak Concurrent Users:** 1,200 ~ 1,500  
    - 근거 1 (행동 패턴): 직장인/학생 주 사용층 특성상 19~23시에 트래픽의 40~50%가 집중예상
    - 근거 2 (시스템 특성): 30분 고정 세션으로 인해, 유입된 사용자가 빠져나가지 않고 누적(Stacking)되어 동시 접속 유지율이 높음

- **벤치마크 참고(출처)**
  - Fable: 2023년 기준 약 40만 사용자(J커브 직전의 MAU) 
    - [[Source: Publishers Weekly](https://www.publishersweekly.com/pw/by-topic/digital/Apps/article/93818-as-fable-grows-the-mobile-book-club-platform-adds-personalization-features.html)]

---

### 1.2 워크로드의 질적 변화 (Critical Change)

V2 업데이트로 인해 시스템 리소스 사용 패턴이 다음과 같이 변화하여, 기존의 '단순 웹 호스팅' 방식으로는 안정성을 보장하기 어려워짐.

1.  **Long-lived Connection (메모리 점유):**
    - 기존의 짧은 HTTP 요청과 달리, **30분간 지속되는 WebSocket 세션**이 주력 워크로드가 됨.
    - 동시 접속자 증가 시 JVM Heap 및 OS 네트워크 버퍼의 지속적인 점유 발생.
2.  **Resource Contention (CPU/IO 경합):**
    - **AI 추천, 요약과 퀴즈 생성:** CPU 연산 집약적(Compute Intensive) 작업.
    - **실시간 타이머 동기화:** 1초 단위의 지연 민감(Latency Sensitive) 작업.
    - 이 두 작업이 단일 서버 내에서 제어 장치 없이 실행될 경우, **리소스 약탈(Starvation)** 현상 발생 위험.
3.  **Complex Data Processing:**
    - '나의 모임'의 진도율 시각화, 무한 스크롤 등 빈번한 DB I/O 발생.

---

## **2. Current Operating Model (현재 운영 모델)**

### 2.1 실행 및 배포 구조 개요
- 애플리케이션 실행 방식:
  - 아티팩트 확보 및 격리 배치
    - Github Actions 워크플로우에서 빌드/테스트가 완료되면 SSH 프로토콜을 통해 대상 서버의 Green Zone으로 아티팩트를 다운로드
    - 서버 내 기존 데이터/설정 아티팩트와 신규 빌드 아티팩트를 결합하여 실행 가능한 완전한 패키지 상태를 만든다.
  - 격리된 프로세스 기동
    - 현재 서비스 중인 포트가 아닌 별도의 관리용 포트로 애플리케이션을 우선 기동
  - 조건부 검증
    - 헬스 체크 내부 엔드 포인트에 /health를 호출하여 애플리케이션의 생존 여부와 내부 상태를 확인
    - E2E 테스트를 통해 단순 서버의 생존 확인을 넘어 실제 사용자 시나리오를 격리된 포트에서 수행
  - 원자적 트래픽 전환
    - 모든 테스트가 통과되면 리벅시 프록시의 설정을 수정하여 트래픽의 방향을 신규 포트로 변경

- 배포 방식: 블루-그린 배포 전략을 사용하여 무중단 배포와 안정성을 확보
  - 기존 버전이 구동 중인 상태에서 신규 버전을 서버의 별도 영역 혹은 포트에 준비
  - 서버 내 기존 데이터/설정 아티팩트와 신규 빌드 아티팩트를 결합하여 신규 환경을 완성한 후, 해당 환경에서만 E2E테스트를 진행
  - 헬스 체크와 E2E 테스트가 성공하면 트래픽을 기존 버전에서 신규 버전으로 1~3분(마지막 요청 마무리) 후 전환
  - 실패 시에는 기존 버전을 유지하므로 서비스 영향도가 최소화됨
  
- 환경 구성 방식: 중앙 집중식 CI CD 환경으로 구성
  - FE,BE,AI 각 리포지토리의 main 브랜치로 PR이 발생하면 자동으로 CI/CD 파이프라인이 트리거됨
  - 빌드와 테스트가 완료된 결과물은 Github Artifacts 실행 가능한 상태로 보관되어 배포 이력 관리와 버전 관리가 용이한 환경을 제공
  - Github Actions에서 대상 서버로 scp로 파일을 전송하여 아티팩트 다운로드 부터 테스트 실행, 최종 프로세스 관리 까지 자동화된 스크립트로 제어

---

## **3. Problem Statement (현재 운영 모델의 한계)**

### 운영 측면에서의 한계
| 구분 | 관측된 문제 | 상세 현상 및 원인 | 주요 리스크 |
| :--- | :--- | :--- | :--- |
| ** 배포 리스크** | **배포 시 리소스 사용<br>제어 불가** | • **자원 공유 구조:** Blue/Green 프로세스가 동일 인스턴스의 CPU·메모리 자원을 공유함<br>• **자원 경합:** 신규 버전 기동(초기 로딩, 모델 로딩 등) 과정에서 기존 서비스와 자원 경쟁 발생 | • 기존 서비스의 **응답 지연**이나 일시적 중단 가능성<br>• 메모리 급증 시 **OOM(Out Of Memory)** 발생으로 신규/기존 프로세스 동반 장애 위험 |
| ** 의존성 파편화** | **서비스 간 환경 공유로<br>실행 안정성 저하** | • **환경 종속:** FE, BE, AI 서비스가 동일한 시스템 라이브러리와 런타임 환경을 공유<br>• **독립성 부재:** 서비스별 독립적인 환경 조정이나 검증이 불가능한 구조 | • 특정 서비스의 변경이 **전체 시스템의 안정성에 영향**을 미침<br>• 런타임 업데이트를 기피하게 되어 **보수적인 운영** 초래<br>• 변경에 따른 영향 범위를 사전에 예측하기 어려움 |
| ** 배포 산출물<br>관리 한계** | **산출물과 실행 환경 분리로<br>불확실성 및 복잡도 증가** | • **환경 비포함 산출물:** JAR 등 실행 파일과 런타임/설정이 분리되어 있음<br>• **실행 정보 부재:** 아티팩트 자체에 실행 상태 정보가 없어 배포 스크립트 복잡도 증가 | • 서버별 환경 차이(경로, 권한 등)에 따른 **실행 실패 리스크 상존**<br>• 배포 결과의 불확실성 증대<br>• 아티팩트 전송 및 보관 효율 저하로 파이프라인 안정성 제약 |

### 기능 추가에 따른 서비스 한계
| 구분 | 대상 기능 | 관측된 리스크 및 예상 장애 현상 | 원인 분석 (H/W Constraint) |
| :--- | :--- | :--- | :--- |
| **실시간성<br>훼손** | **토론방 타이머 및<br>라운드 동기화** | • **타이머 비동기화:** 사회자가 보는 시간과 참여자가 보는 시간이 달라지는 'Time Drift' 현상 발생<br>• **라운드 전환 지연:** 5분 종료 후 자동으로 '반박' 라운드로 넘어가지 않고 멈춤 현상 발생 | • **vCPU Steal:** Lightsail의 공유 vCPU 특성상, 특정 순간 CPU 점유율이 튀면 타이머 틱(Tick) 처리가 밀림<br>• **Event Loop Blocking:** 단일 인스턴스에서 AI 로직이 CPU를 선점하면 실시간 WebSocket 패킷 처리가 지연됨 |
| **AI 기능<br>먹통** | **AI 찬반 요약 및<br>퀴즈 생성** | • **Time-out 오류:** 토론 종료 직후 요약본 생성 시, 결과가 반환되지 않고 무한 로딩되거나 504 Gateway Timeout 발생<br>• **생성 실패:** 다수의 방이 동시에 종료될 경우, 퀴즈/요약 생성 요청이 큐에 쌓이다가 메모리 부족으로 프로세스 강제 종료 | • **Compute Intensive:** 텍스트 요약/생성 작업은 순간적으로 CPU 100%를 요구함. 2 vCPU 환경에서 이를 처리하는 동안 다른 API 요청(로그인, 조회 등)이 전면 차단됨 |
| **연결<br>불안정** | **토론 대기실 및<br>메시지 전송** | • **Mass Disconnection:** 피크 타임(저녁 8~10시)에 여러 토론방이 동시에 열릴 경우, 간헐적으로 소켓 연결이 끊어지고 재접속이 안 되는 현상<br>• **메시지 유실:** 전송한 메시지가 상대방에게 도달하지 않거나 순서가 뒤바뀌어 전송됨 | • **Memory Saturation:** 4GB RAM 내에서 OS, DB, App이 모두 구동됨. WebSocket 연결 당 힙 메모리와 TCP 버퍼가 지속 점유되면서 **OOM Killer**가 핵심 프로세스를 강제 종료시킬 위험 임계치 초과 |
| **데이터<br>병목** | **나의 모임 진도율 및<br>무한 스크롤** | • **UX 프리징:** 스크롤을 내려도 리스트가 갱신되지 않거나, 진도율 드래그 시 반응 속도가 현저히 느려짐<br>• **DB Connection Pool 고갈:** 단순 조회 요청 처리 지연으로 인해 토론방 입장 등 중요 트랜잭션까지 실패 | • **I/O Wait:** AI 분석 결과 저장과 실시간 채팅 로그 적재(Write)가 GP3(SSD) 대역폭을 점유하면, 일반 조회(Read) 쿼리의 응답 속도가 급격히 저하됨 |
---

# 제안 아키텍처

<img width="1054" height="1004" alt="스크린샷 2026-01-15 오전 9 41 40" src="https://github.com/user-attachments/assets/864e969f-d3d7-48da-b75f-9cc57406a797" />

## 물리적 서버 분리나 고비용 관리형 서비스(RDS, ALB) 도입 대신, **단일 인스턴스 내에서의 '논리적 격리(Logical Isolation)'**를 v2의 핵심 인프라 전략으로 채택한다.

| 서비스 | 기술 스택 | 구성 방식 | 선택 및 유지 근거 |
| :--- | :--- | :--- | :--- |
| Backend | Spring Boot | Container | **[메모리 방어]** JVM 힙 상한 + 컨테이너 메모리 상한을 통해, 누수/피크가 나도 “DB까지 동반 종료”를 최소화 |
| AI | FastAPI | Container | **[CPU/메모리 제한]** AI 폭주가 BE/DB를 굶기지 않도록 CPU quota/메모리 상한 강제 |
| Frontend | Next.js | Container | **[환경 정합성]** Node 버전/빌드 체인을 이미지로 고정해 drift 제거 |
| Database | MySQL 8.0 | Container + Volume | **[고정비 최소화]** 관리형 비용을 피하되, 데이터는 Volume에 영구 저장. 다만 “동반 장애(호스트 장애)” 위험은 남으므로 **백업/복구 체계가 필수** |
| Cache | Redis | Container | **[지연 최소화]** 단일 호스트 내 통신으로 지연 최소화. 단, Redis도 호스트 장애 시 함께 다운되므로 “캐시 특성”에 맞게 설계(재생성 가능/TTL 중심) |
| Infra | Docker Compose | Single Instance | **[배포 범위 분리]** Stateful(DB/Redis)는 가능한 한 재기동 최소화. App만 교체하여 배포 리스크를 줄임 |

물리적인 VPC 분리가 불가능한 단일 인스턴스 환경이므로, **Docker Network**를 활용해 가상의 'Private Subnet' 을 이용함

| Network | Docker Network | 디비/서비스 컨테이너 분리 | 효과 (Impact) |
| :--- | :--- | :--- | :--- |
| **Single Public Subnet**<br>(Lightsail Default) | **User-defined Bridge**<br>(Internal) | **[Access Control]** DB와 Redis는 `expose`만 설정하고 호스트 포트 바인딩(`ports`)은 제외함.<br>외부 인터넷에서의 직접 접근을 불가능하게 만듦. | **보안 강화**<br>DB 포트 스캐닝 공격 방어.<br>**성능 최적화**<br>컨테이너 간 내부 DNS 통신. |

> | **Vector Search** | Faiss (Lib) | In-Process |  |
추가가 제안 되었음 이부분도 고려하여 재작성해야함
> DB의 CPU 사용등을 제한 한다면 지연시간이 크게 늘어날 수 있음 이부분에 대해 다시 생각해보기
> 수직확장이 특정 리소스에 집중되면서 의미없는 리소스들이 확장될 수 있음

- **AS-IS (MVP):** Bare-metal 환경에서 프로세스들이 자원을 무제한 경쟁
- **TO-BE (v2):** **Docker Container** 기반으로 전환하고, **Cgroups(Resource Quota)**를 통해 서비스별 자원 사용량을 강제 할당하여 상호 침범을 차단

핵심은 “분리(Scale-out)”가 아니라 **“폭주(Overuse) 방지 + 배포 순간 피크 통제”**다.

# 인프라 구성의 문제

## 단일 인스턴스 전략은 구조적으로 SPOF를 동반한다. 아래는 이를 **기술적으로 완화(Mitigate)**하거나, 비용 효율을 위해 **비즈니스적으로 수용(Accept)**하는 방법을 논의한다.

### 데이터 안정성
- **리스크:** 인스턴스 장애 시 DB도 함께 중단되거나 데이터가 유실될 위험
- **대처 방안**
  1. **Persistence:** `Docker Volume`로 컨테이너 삭제 시 데이터 유지(단, 호스트 장애에는 무력)
  2. **DR:** 매일 새벽 DB 덤프/스냅샷을 **S3로 자동 백업**
  3. **복구 문서화:**  “새 인스턴스에 복구”를 실제로 수행과정을 문서화

### 장애 격벽 (Bulkhead Pattern)
- **리스크:** AI가 폭주할 때 서비스 전체가 함께 죽는 공멸
- **대처 방안**
  - Docker Resource Limit이 **격벽** 역할 수행
  - AI가 OOM으로 죽어도 BE/DB는 살아남도록 설계
  - `restart: on-failure`로 AI 자동 복구
  - 지속적으로 상황이 관측되면 AI를 분리하거나 추가 스케일 업 검토

## 배포 안전장치

### 사전 차단(Pre-check)
- 배포 시작 전 아래 임계치 초과 시 배포 중단
  - 메모리 여유 부족(스왑 활성/임계치)
  - `iowait` 급증
  - 디스크 여유 부족(이미지 pull/압축해제 실패 방지)

### Green 기동 충격 완화
- 이미지는 **사전에 pull**(pre-pull)하여 배포 시점 IO 스파이크 완화
- 필요 시 프로세스 우선순위(nice/ionice)로 기동 충격 분산

### 전환 조건 강화
- `/health`만이 아니라 `/ready`(DB 연결, 핵심 경로)로 승격
- E2E 테스트 실패 시 자동 중단/자동 롤백


---
## Cost Efficiency Analysis (비용 효율성 분석)

| 구분 | Option A: 단일 인스턴스 Scale-up + Docker | Option B: 분산(Scale-out) |
| :--- | :--- | :--- |
| 구성 | Lightsail 4vCPU 16GB 1대 + Docker Compose | EC2 다중 + (LB) + (DB/Cache 분리) |
| 월 비용 | 상대적으로 낮고 예측 가능 | 고정비 상승 + 운영 복잡도 증가 |
| 장점 | 관리 포인트 단일화, 배포 단순 | 개별 확장/가용성(HA) 유리 |
| 단점 | SPOF, 수직 확장 한계 | 초기 과투자/운영 부담 증가 |
| 결론 | v2 초기 단계 채택 | 트리거 도달 시 단계적으로 전환 |


> 비용 비교 표 만들기
> Lightsail 4vCPU 16GB : 80$/month
---

## 확장 시점과 트리거 

### Phase 1: Single Node + Logical Isolation (Current)
- 전략: 단일 인스턴스 + Docker Resource Limit + 배포 가드레일
- 목표: v2 안정적 출시, 팀이 감당 가능한 운영 복잡도 유지

### Trigger 1: Disk I/O Bottleneck (DB 분리 신호)
- 상황: AI/로그/이미지 처리 등 IO 경쟁으로 DB 지연이 커짐
- 지표(예시)
  - `iowait > 20%` 지속
  - MySQL p95/p99 지연 급증
  - 배포 순간(이미지 pull/압축해제)마다 DB latency 스파이크 반복
- Action: DB 물리 분리(별도 DB VM 또는 RDS 등)
  - 목적은 “성능 신화”가 아니라 **동반 장애 도메인 분리 + 예측 가능성 확보**

### Trigger 2: Memory/Deployment Saturation (Scale-out 또는 배포 전략 변경)
- 상황: 8GB에서도 배포 순간 OOM/스왑/불안정이 반복
- 지표(예시)
  - OOM-kill 이벤트
  - 배포 실패/롤백 빈도 증가
  - `Memory Usage > 85%` 상시 유지 + 배포 순간 스파이크 과도
- Action: App scale-out(다중화) 또는 카나리/점진 전환 강화

### Trigger 3: Connection/Latency Saturation (채팅 분리)
- 상황: 동시 접속/브로드캐스트 증가로 타이머 지연이 체감되기 시작
- 지표(예시)
  - 타이머 갱신 지연(p95) > 1s 지속
  - WebSocket ping/pong 지연 증가, 재연결 비율 상승
- Action: 채팅 서버 분리(독립 배포/독립 스케일) + 로드밸런서/세션 전략 도입

### Trigger 4: Vector Growth (Faiss 한계)
- 상황: 양자화된 인덱스도 커져 메모리/빌드/로드 시간이 부담
- 지표(예시)
  - Faiss 인덱스 메모리 500MB 초과
  - 인덱스 로드 시간이 배포/복구 RTO를 악화
- Action: Disk 기반/외부 Vector 저장소(예: pgvector 등) 도입 또는 분리 노드로 이동

---

## 결론 (Decision Summary)

- v2 초기 단계의 최적 해법은 **“단일 인스턴스 + 컨테이너 리밋 기반 논리 격리 + 배포 가드레일”**이다.
- 완벽한 격리가 아니라 **동반 장애를 줄이고 배포 안정성을 확보하는 현실적 타협**

---
# 아래 부터는 **컨테이너** 선택이 우리 문제에 맞는지
# 맞다면 컨테이너를 선택하기 위해 고려해본 것들에 대한 내용
---


## **4. Alternative Solutions (문제별 대안 식별)**

본 섹션에서는 현재 운영 모델의 한계를 해결하기 위한 **여러 실행·배포 대안**을 식별하고,
각 대안이 컨테이너 마이그레이션의 필요성을 정당화하는지 여부를 평가한다.

> ⚠️ 컨테이너는 본 섹션에서 **여러 대안 중 하나**로만 다룬다.  
> 🧪 표시된 항목은 테스트 또는 실험을 통해 직접 검증 가능하다.

---


## 4.1 실행 단위 및 격리 모델 비교 🧪
---

### 4.1.1 비교 대상(Options)

- **Option A — 프로세스 단위 실행(systemd 등)**
  - 애플리케이션을 호스트 OS 위에서 직접 프로세스로 실행하고 systemd로 생명주기(재시작/부팅 자동 실행)를 관리한다.

- **Option B — 컨테이너(Container: Docker/Compose)**
  - 애플리케이션과 런타임/의존성을 이미지로 패키징하고, 컨테이너 런타임이 네임스페이스/CGroups 기반 격리를 제공한다.

- **Option C — 가상 머신(VM)**
  - 하이퍼바이저 위에서 독립 OS(커널 포함)를 실행하여 가장 강한 격리를 확보한다.

- **Option D — 리눅스 격리 직접 구현(namespace/cgroup 직접 적용) [실험용]**
  - 컨테이너 런타임 없이 커널 기능으로 프로세스/네트워크/자원 제한을 직접 구성하여 격리 효과를 검증한다.  

---

### 4.1.2 의존성 파편화 해결을 위한 실행 모델 비교

비교 항목 | Option A (systemd) | Option B (컨테이너) | Option C (VM) | Option D (격리 직접 구현)
-- | -- | -- | -- | --
런타임 격리 | 없음 (환경 공유) | 높음 (이미지 단위) | 최상 (OS 자체 분리) | 보통 (chroot/mount 분리)
버전 충돌 해결 | 불가 (전역 설치 의존) | 완벽 해결 | 완벽 해결 | 가능하나 구현 복잡
환경 재현성 | 낮음 (서버 상태 의존) | 매우 높음 (이미지 박제) | 높음 (스냅샷 의존) | 낮음 (스크립트 의존)
설정 복잡도 | 낮음 | 보통 | 높음 | 매우 높음


### 상세 분석 및 해결 능력

#### **Option A — 프로세스 단위 실행 (systemd)**

- **해결 능력:** 사실상 해결 불가. 모든 서비스가 호스트 OS의 `/usr/lib`, `/usr/bin`을 공유함.
- **한계:** AI 서비스용 Python 버전을 올리면 BE의 라이브러리가 깨지는 **'의존성 지옥(Dependency Hell)'**에 상시 노출됨. 서버가 오래될수록 수동 설정이 누적되어 '스노우플레이크 서버'가 됨.

#### **Option B — 컨테이너 (Container: Docker)**

- **해결 능력:** **가장 효과적인 대안.** 각 컨테이너가 자신만의 파일시스템(RootFS)을 가짐. FE(Node.js), BE(Java), AI(Python)가 각자 최적화된 OS 환경과 라이브러리를 독립적으로 보유함.
- **한계:** 호스트의 커널 버전이나 특정 드라이버(GPU 등)에 의존하는 라이브러리의 경우, 컨테이너만으로는 해결이 어려울 수 있음.

#### **Option C — 가상 머신 (VM)**

- **해결 능력:** 격리 측면에서 가장 완벽함. 커널부터 OS 전체를 독립적으로 사용하므로 서비스 간 간섭이 0%에 수렴함.
- **한계:** **단일 인스턴스 환경(8GB)에서는 부적합.** 각 서비스마다 게스트 OS를 띄우는 비용(Overhead)이 커서, Blue/Green 배포 시 두 세트(총 6개 이상의 OS)를 감당하기엔 자원 낭비가 심함.

#### **Option D — 리눅스 격리 직접 구현 (chroot/namespace)**

- **해결 능력:** `chroot`나 `mount namespace`를 직접 코딩하여 특정 폴더만 격리된 환경처럼 보이게 만들 수 있음.
- **한계:** 도커 이미지처럼 **'환경을 패키징'**하는 표준 형식이 없음. 매번 격리 환경을 구축하는 스크립트를 짜야 하며, 관리자마다 방식이 달라져 새로운 형태의 파편화를 야기함.

---

### 4.1.3 배포 산출물 관리 한계 해결을 위한 실행 모델 비교

비교 항목 | Option A (systemd) | Option B (컨테이너) | Option C (VM) | Option D (격리 직접 구현)
-- | -- | -- | -- | --
산출물 형태 | 빌드 파일 (JAR, JS 등) | 컨테이너 이미지 | VM 이미지 (OVA 등) | 빌드 파일 + 설정 스크립트
환경 포함 여부 | 미포함 (서버 환경 의존) | 포함 (Runtime 포함) | 포함 (OS 전체 포함) | 부분 포함 (수동 구성)
롤백 신뢰도 | 낮음 (환경 동기화 필요) | 매우 높음 (이미지 교체) | 높음 (스냅샷 복구) | 낮음 (원복 스크립트 의존)
전달/관리 효율 | 높음 (용량 작음) | 보통 (이미지 저장소 필요) | 낮음 (용량 비대) | 높음 (용량 작음)


### **상세 분석 및 해결 능력**

#### **Option A — 프로세스 단위 실행 (systemd)**

- **리소스 해결 능력:** 산출물 용량이 작아 전송 속도가 빠름.
- **한계:** **'산출물-환경 분리'** 문제의 핵심. JAR 파일만 전달하므로 서버의 Java 버전이나 OS 설정이 틀어지면 배포가 실패함. "어떤 버전이 실행 중인가"를 확인하려면 서버 내부를 직접 뒤져야 함.

#### **Option B — 컨테이너 (Container: Docker)**

- **리소스 해결 능력:** **'불변 인프라(Immutable Infrastructure)'** 실현. 애플리케이션과 런타임을 하나의 이미지로 패킹하여 "빌드된 환경 그대로 운영"을 보장함. 이미지 태그(v1.0.1 등)를 통해 실행 상태를 직관적으로 파악하고, 즉각적인 롤백이 가능함.
- **한계:** JAR 대비 산출물 용량이 커지며, 이를 보관할 이미지 레지스트리(Registry) 관리 비용이 발생함.

#### **Option C — 가상 머신 (VM)**

- **리소스 해결 능력:** OS 전체를 이미지화하므로 가장 완벽한 상태 저장이 가능함.
- **한계:** **배포 속도의 치명적 저하.** 이미지 용량이 수 GB에 달해 전송이 느리고, 부팅 시간이 오래 걸려 3.3에서 지적한 '전송 과정의 지연' 문제가 극대화됨.

#### **Option D — 리눅스 격리 직접 구현 (chroot/tarball)**

- **리소스 해결 능력:** 필요한 라이브러리를 압축(tar)하여 배포하는 방식으로 환경 포함 시도가 가능함.
- **한계:** **표준화된 관리 체계 부재.** 도커의 '레이어 저장 방식' 같은 효율적인 배포 매커니즘이 없어, 매번 전체 파일을 새로 배포해야 하며 버전 관리가 수동으로 이루어져 실수 가능성이 큼.

---

### 4.1.4 종합 비교


구분 | Option A (systemd) | Option B (컨테이너) | Option C (VM) | Option D (직접 구현)
-- | -- | -- | -- | --
의존성 격리 (3.2) | 없음 (전역 공유) | 매우 높음 (이미지화) | 매우 높음 (OS 분리) | 보통 (구현 의존)
배포/롤백 신뢰 (3.3) | 낮음 (환경 불일치) | 최상 (불변 이미지) | 높음 (스냅샷 기반) | 낮음 (수동 관리)
인프라 자원 효율성 | 최상 (오버헤드 0) | 높음 (커널 공유) | 최하 (OS 오버헤드 비대) | 최상 (오버헤드 0)
운영 표준화 | 보통 | 매우 높음 | 보통 | 매우 낮음
종합 평가 | 미흡 | 최적 (Recommended) | 부적합 | 실험용


<!-- notionvc: c8d16cbf-3db4-4ee5-b319-44511cc5fcde -->

### **4.1.5 결론: 왜 우리에게 '컨테이너'가 정답인가?**

본 분석을 통해 식별된 네 가지 대안 중, 우리 서비스의 특수성(**8GB RAM 자원 내 다중 기술 스택 혼재 및 Blue/Green 배포**)을 고려할 때 **Option B(컨테이너)**가 가장 전략적인 선택임을 확신할 수 있다.

1. **기술 파편화 및 간섭의 근본적 해결:** FE, BE, AI가 각자 필요한 라이브러리와 런타임을 독립된 이미지 안에 가둠으로써, **"특정 서비스 업데이트가 전체 시스템의 실행 안정성을 해치는 리스크"를 원천 차단**한다.
2. **배포 프로세스의 결정성(Determinism) 확보:** 3.3에서 지적한 '환경과 산출물의 분리' 문제를 이미지 기반 배포로 통합하여, **"어떤 서버에서도, 어떤 시점에서도 동일한 실행 결과"**를 보장하는 불변(Immutable) 운영 환경을 제공한다.
3. **효율적인 인프라 운영:** 8GB로 업그레이드된 환경에서도 VM(가상 머신)은 배포 시 자원 낭비가 극심하여 가용성을 저해한다. 반면 컨테이너는 프로세스 단위의 완벽한 격리를 제공하여, **무중단 배포 시 안정적인 자원 분배와 운영 표준화를 동시에 확보**할 수 있는 유일한 대안이다.

**따라서, 환경 불일치로 인한 배포 불확실성을 제거하고 8GB 인스턴스 자원을 가장 효율적으로 활용하기 위해 컨테이너 시스템을 도입한다.**

<!-- notionvc: 926a50ae-add0-44dc-95e9-cacfda628186 -->
---

### 4.2 컨테이너 이미지 빌드 도구 비교 🧪

> **Executive Summary (결론 요약)**
> 서비스별 워크로드 특성(Backend, Frontend, AI)에 맞춰 가장 적합한 빌드 도구를 **교차 선정(Best-of-Breed)** 하였습니다.

| 도메인 | 최종 선정 | 핵심 선정 사유 |
| :--- | :--- | :--- |
| **Backend** | **Jib** | **CI 속도:** 거대한 Java 라이브러리 레이어를 재사용하여 빌드 시간을 70% 단축 |
| **Frontend** | **Docker** | **최적화:** Next.js `Standalone` 모드를 정밀 제어하여 이미지 크기 80% 감축 |
| **AI/ML** | **Docker** | **유연성:** 복잡한 추론 로직과 커스텀 API 규격을 구현하기 위한 완전한 제어권 확보 |

---

#### 4.2.1 비교 기준 (Evaluation Criteria)

1.  **개발 생산성 (Productivity):** 별도 학습 없이 기존 언어 생태계(Gradle, NPM) 내에서 빌드가 가능한가?
2.  **CI/CD 보안 (Security):** Root 권한 없는 환경(Daemonless/Rootless)에서 빌드가 가능한가?
3.  **이미지 최적화 (Optimization):**
    * **Layer Caching:** 소스 변경 시 재빌드 시간을 최소화하는가?
    * **Size:** 불필요한 파일(빌드 도구 등)을 제거하여 이미지를 경량화할 수 있는가?

#### 4.2.2 도구별 상세 특성 및 아키텍처

<details>
<summary><b>🛠️ [상세 펼치기] 1. 범용 빌드 도구 (Docker, Podman, Buildah, Kaniko)</b></summary>
<br>

* **Docker (BuildKit)**
    * **아키텍처:** Client-Server (Dockerd 데몬 필요).
    * **특징:** 가장 널리 사용되는 표준. 최근 버전은 BuildKit을 통해 병렬 빌드와 향상된 캐싱 지원.
    * **한계:** Root 권한 데몬이 필요하여 CI 환경에서 보안 취약점(단일 장애 지점)이 될 수 있음.
    * **추천:** 일반적인 로컬 개발, 레거시 파이프라인.

* **Podman**
    * **아키텍처:** Daemonless (데몬 없음).
    * **특징:** Docker CLI와 호환되는 명령어 제공 (`alias docker=podman`).
    * **장점:** Rootless 실행이 가능하여 보안성이 높으며, 내부적으로 Buildah 사용.
    * **추천:** 보안이 중요한 서버, 로컬 개발 대체.

* **Buildah**
    * **아키텍처:** Daemonless.
    * **특징:** OCI 호환 이미지를 빌드하기 위한 특수 도구. 런타임 없이 이미지 생성 가능.
    * **장점:** 스크립트 기반으로 레이어를 정밀 제어할 수 있어 CI 파이프라인 통합에 유리.
    * **추천:** 복잡한 CI 파이프라인, 이미지 초경량화 필요 시.

* **Kaniko**
    * **아키텍처:** Daemonless (K8s Pod 내부 실행 최적화).
    * **특징:** Docker 데몬에 의존하지 않고 User-space에서 Dockerfile 지시어 실행.
    * **장점:** 권한이 제한된 컨테이너 환경(Unprivileged Container)에서 안전하게 실행.
    * **추천:** Kubernetes 기반 CI/CD (Tekton, Jenkins on K8s).

</details>

<details>
<summary><b>☕ [상세 펼치기] 2. 언어 특화 도구 (Jib, ko, Buildpacks)</b></summary>
<br>

* **Jib (Java)**
    * **특징:** Maven/Gradle 플러그인 형태. Dockerfile/Daemon 없이 빌드.
    * **장점:** 애플리케이션을 `Dependency`, `Resource`, `Class`로 분리하여 레이어 구성. 코드 변경 시 종속성 레이어를 재사용하므로 **캐시 효율 극대화**.
    * **추천:** Spring Boot 애플리케이션.

* **ko (Go)**
    * **특징:** Go 바이너리 빌드 시스템 통합. Dockerfile 없이 동작.
    * **장점:** 초경량 이미지 생성 및 SBOM 자동 생성 지원.
    * **추천:** Go 마이크로서비스.

* **Cloud Native Buildpacks (CNB)**
    * **특징:** 소스 코드를 감지하여 자동 빌드 (`pack` CLI).
    * **장점:** **Rebasing** 기능을 통해 앱 재빌드 없이 OS 보안 패치만 즉시 교체 가능. 대규모 운영 환경 유지보수에 탁월.
    * **추천:** 다양한 언어 지원이 필요한 PaaS형 환경.

</details>

<details>
<summary><b>🤖 [상세 펼치기] 3. AI/ML 특화 도구 (BentoML)</b></summary>
<br>

* **BentoML**
    * **특징:** "Jib for AI". Python 코드 기반으로 Docker 이미지를 자동 생성하는 Unified Model Serving Framework.
    * **장점:**
        * **Dependency Hell 해결:** CUDA 버전, System 패키지, Python 의존성 자동 해결.
        * **Serving-ready:** API 서버(FastAPI), 모니터링, 로깅 설정이 포함된 이미지 생성.
    * **참고 자료:**
        * [BentoML Containerization Guide](https://docs.bentoml.com/en/latest/guides/containerization.html)
        * [Replicate Cog Repository](https://github.com/replicate/cog)

</details>
<br>

#### 4.2.3 종합 비교 요약 (Comparison Matrix)

| 도구 | 아키텍처 | 보안 (Rootless) | Dockerfile 필요 | 주요 장점 | 추천 사용 사례 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Docker** | Daemon | 낮음 | **필요** | 표준, 정밀 제어(Multi-stage) | **Frontend (Next.js)**, 커스텀 환경 |
| **Jib** | **Daemonless** | **높음** | **불필요** | Java 최적화, 빠른 빌드 | **Backend (Spring Boot)** |
| **BentoML** | **Daemonless** | **높음** | **불필요** | AI 모델 서빙 최적화 | **AI/ML 모델 서빙** |
| **Buildpacks**| Daemonless | 높음 | 불필요 | 언어 감지, OS 패치 용이 | 다중 언어 환경 |
| **Podman** | Daemonless | 높음 | 필요 | Docker CLI 호환 | 로컬 보안 강화 |
| **Kaniko** | Daemonless | 높음 | 필요 | K8s 내 빌드 최적화 | K8s 기반 CI |

#### 4.2.4 서비스 도메인별 적합성 평가 및 선정 (Scoring)

각 워크로드의 특성(Backend, Frontend, AI)에 가장 적합한 도구를 **교차 선정(Best-of-Breed)** 한다.

*(점수 기준: 1점-낮음 ~ 5점-매우 높음)*

**A. Backend (Spring Boot)**
* **특성:** 컴파일 언어, 많은 라이브러리 의존성, CI 빌드 속도 중요.

| 도구 | 생산성 | 보안 | 최적화(캐시) | 총점 | 선정 여부 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Docker | 3 | 2 | 3 | 8 | |
| **Jib** | **5** | **5** | **5** | **15** | ** 채택** |

> **🧪 [실험 결과] 빌드 속도 비교 (예시)**
> * **실험 환경:** GitHub Actions (Ubuntu-latest), Spring Boot 3.x Project
> * **Docker Multi-stage:** 평균 2분 30초 (Layer Caching 미적중 시 4분)
> * **Jib:** **평균 45초** (의존성 레이어 재사용)
> * **결과:** Jib 도입 시 CI 빌드 시간 약 **70% 단축** 예상.

**B. Frontend (Next.js)**
* **특성:** `node_modules` 용량 과다. 실행 시 필요한 파일만 남기는 경량화 필수.

| 도구 | 생산성 | 보안 | 최적화(크기) | 총점 | 선정 여부 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Docker** | 3 | 2 | **5** | **10** | ** 채택** |
| Buildpacks | 5 | 4 | 2 | 11 | |

> **🧪 [실험 결과] 이미지 크기 비교 (예시)**
> * **실험 대상:** Next.js (SSR) Application
> * **Buildpacks (Paketo):** 약 600MB (기본 런타임 포함)
> * **Docker (Multi-stage + Standalone):** **약 120MB**
> * **결과:** Docker 정밀 제어를 통해 이미지 크기 **80% 감소**, Cold Start 및 배포 속도 개선.

**C. AI/ML Serving (Python) → Docker 선정**
* **Priority Check:** `3. 제어 유연성`이 가장 중요함 (커스텀 파이프라인).

| 도구 | 경량화 | 캐시 효율 | **유연성 (P1)** | 총평 |
| :--- | :---: | :---: | :---: | :--- |
| BentoML | 4 | 5 | 2 (제약 있음) | 기각 |
| **Docker** | 4 | 3 | **5 (자유)** | ** 채택** |

> **Selection Rationale:**
> BentoML은 서빙 편의성은 좋으나, V2의 복잡한 토론 로직 처리를 위한 **비표준 API 설계**와 **전처리 미들웨어** 적용에 제약이 있다. 다소 번거롭더라도 **완전한 제어권**을 갖는 Dockerfile을 사용하여 환경을 구축한다.

---

# 4.3 컨테이너 이미지 레지스트리 비교

## 평가 기준

### 비용 및 운영 부담 (최우선)

- **무료 범위 적합성:** 우리 프로젝트 규모(이미지 3종, AI 포함)에서 **무료 티어 내 운영**이 가능한가?
- **고정 비용 발생 여부:** 사용량과 상관없이 매달 지불해야 하는 **구독료나 서버 유지비**가 없는가?

### CI/CD 및 인프라 통합 용이성 (차선)

- **인증 및 보안:** 런타임(서버) 환경에서 별도의 고정 키(ID/PW) 저장 없이 **플랫폼 환경 기반의 자동 인증**을 지원하는가?
- **런타임 환경 인증:** 실행 서버에서 인증 정보를 수동 관리하지 않고 **환경 기반의 자동 인증**이 가능한가?
- **데이터 전송 효율성:** 레지스트리와 서버 간의 **네트워크 경로 최적화**를 통해 비용과 전송 속도를 보장하는가?

### 보안 및 스캔

- **내장 스캔 기능:** 외부 툴(Trivy, Snyk 등) 연동 없이 **레지스트리 자체 스캔**을 지원하는가?
- **가시성:** 취약점 발견 시 위험도 등급과 조치 가이드를 즉시 제공하는가?
- **Private 기본 제공:** 코드 및 비밀번호 유출 방지를 위해 **프라이빗 저장소**를 기본으로 제공하는가?

---

## 제외 대상 및 사유

- **Google Artifact Registry / Azure Container Registry:** 타 클라우드 서비스이므로 AWS로 이미지를 가져올 때 **데이터 전송 비용(Egress)**이 발생하고 관리 포인트만 늘어납니다.
- **GitLab Container Registry:** 소스코드가 GitHub에 있으므로 연동 실익이 없습니다.

---

## 용량 예측

| 파트 | 기술 스택 (예시) | 일반적인 크기 (비최적화) | 최적화 시 크기 | 비고 |
|------|-----------------|----------------------|--------------|------|
| FE | React, Next.js | 1GB ~ 2GB | 80MB ~ 300MB | 빌드 결과물(Static)만 남기면 매우 작아짐 |
| BE | Node.js, Spring, FastAPI | 600MB ~ 1.2GB | 150MB ~ 400MB | 런타임 환경(JRE, Slim node)에 따라 결정됨 |
| AI | PyTorch, TensorFlow | 3GB ~ 8GB | 1GB ~ 3GB | 라이브러리와 가중치 모델(Model)이 주범 |

---

## 레지스트리 비교

| 평가 기준 | Amazon ECR (Private) | ghcr.io (GitHub) | Docker Hub | Harbor (Self-hosted) |
|----------|---------------------|------------------|------------|---------------------|
| 비용 및 운영 부담 | 5GB 무료. AWS 내부 배포 시 트래픽 비용 면제 | 500MB 무료. 이후 용량당 과금 | 프라이빗 1개 무료. 이후 월 구독료 발생 | 서버 설치/운영 비용 발생 |
| CI/CD 및 인프라 통합 | OIDC/IAM Role 기반 자동 인증 | GitHub Actions 네이티브 연동 | 수동 토큰 관리 필요 | 복잡한 인증/네트워크 설정 |
| 보안 및 스캔 | Private 기본 제공, 내장 스캔 | Dependabot 기반 부분 스캔 | Docker Scout(유료 위주) | Trivy 기본 내장 |

---

## 상세 비교

### 1. Amazon ECR (Elastic Container Registry)

**공식 문서:**
- https://docs.aws.amazon.com/ko_kr/AmazonECR/latest/userguide/what-is-ecr.html
- https://aws.amazon.com/ko/ecr/pricing/

| 구분 | 혜택 내용 | 비고 |
|------|----------|------|
| 저장 용량 | 매월 5GB 무료 | 가입 후 12개월 |
| Push | 무제한 무료 | 항상 무료 |
| Pull | 동일 리전 내 $0 | AWS 통합 한도 적용 |

**특징:**
- AWS 완전 관리형 Docker 레지스트리
- IAM Role 기반 인증으로 보안성 우수
- 동일 리전 배포 시 Egress 비용 없음
- Scan on push 기반 자동 보안 스캔
- AWS 콘솔 통합 가시성 제공

---

### 2. ghcr.io (GitHub Container Registry)

**공식 문서:**
- https://docs.github.com/ko/packages/working-with-a-github-packages-registry/working-with-the-container-registry

| 플랜 | Storage | Push | Pull(외부) |
|------|---------|------|-----------|
| Free | 500MB | 무료 | 월 1GB |
| Pro/Team | 2GB | 무료 | 월 10GB |
| 초과 | $0.25/GB | - | $0.50/GB |

**특징:**
- GitHub Actions와 연동 편리
- Dependabot 기반 보안 스캔
- AWS 외부 Pull 시 비용 및 속도 불리

---

### 3. Docker Hub

**공식 문서:**
- https://docs.docker.com/docker-hub/

| 플랜 | 비용 | Private Repo |
|------|------|-------------|
| Free | $0 | 1개 |
| Pro | $5/월 | 무제한 |
| Team | $9/월 | 무제한 |

**특징:**
- 범용성은 높으나 무료 제약 큼
- Rate Limit 및 유료 전환 사실상 필수

---

### 4. Harbor

**공식 문서:**
- https://goharbor.io/docs/

**특징:**
- 오픈소스 프라이빗 레지스트리
- Trivy 내장, 강력한 정책 제어
- 별도 서버 운영 필요 → 비용/운영 부담 큼

---

## 최종 이미지 레포지토리 선정: Amazon ECR

Amazon ECR은 FE·BE·AI 이미지 구성을 무료 티어 내에서 운영 가능하며, 동일 리전 배포 시 이미지 Pull 비용이 발생하지 않는다. OIDC 기반 인증으로 고정 자격 증명 없이 CI/CD 및 런타임 인증이 가능해 보안성과 운영 효율성을 동시에 만족한다.

ghcr.io는 무료 한도가 제한적이고 외부 Pull 비용이 발생하며, Docker Hub는 무료 플랜 제약으로 유료 전환이 사실상 필요하다. Harbor는 별도 인프라 운영 부담으로 본 프로젝트 단계에 부적합하다.

### 따라서 Amazon ECR을 최종 컨테이너 이미지 레지스트리로 선정한다.

---

# 5. 서비스 오케스트레이션 및 네트워크 설계 (Run)

이미지를 실제 서버 환경에서 유기적으로 연결하기 위한 설계도입니다.
---

## **5. 서비스 오케스트레이션 및 네트워크 설계 (Run)**

이미지를 실제 서버 환경에서 유기적으로 연결하기 위한 설계도입니다.



## 1. Frontend (Next.js) — 빌드 속도 및 처리량 최적화

4 vCPU를 활용하여 빌드 속도를 높이고, 메모리 여유를 통해 안정적인 SSR(Server Side Rendering)을 보장합니다.

### Dockerfile
```dockerfile
# 스테이지 1: 빌드 (4 vCPU 활용으로 빌드 속도 향상)
FROM node:18-alpine AS builder
WORKDIR /app

# 캐시 효율을 위해 의존성 파일 먼저 복사
COPY package*.json ./
RUN npm ci --prefer-offline --no-audit

COPY . .
# Next.js standalone 빌드
RUN npm run build

# 스테이지 2: 실행
FROM node:18-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production

# standalone 모드 결과물만 복사
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static
COPY --from=builder /app/public ./public

EXPOSE 3000
# 8GB 환경이므로 Node의 메모리 제한을 필요시 상향 조절 가능 (기본값도 충분)
CMD ["node", "server.js"]
```

---

## 2. Backend (Spring Boot) — 넉넉한 힙(Heap) 메모리 할당

8GB RAM 환경이므로 JVM이 더 많은 객체를 캐싱하고 GC 부하를 줄일 수 있도록 메모리 설정을 대폭 상향했습니다.

### Dockerfile
```dockerfile
# 스테이지 1: 빌드
FROM gradle:8-jdk21-alpine AS builder
WORKDIR /app
COPY . .
# 4 vCPU를 활용한 병렬 빌드 수행
RUN ./gradlew build -x test --parallel

# 스테이지 2: 실행
FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
COPY --from=builder /app/build/libs/*.jar app.jar

# [8GB 환경 최적화] 
# -Xmx2g: 최대 힙 메모리를 2GB로 할당 (기존 768m에서 대폭 상향)
# -XX:+UseG1GC: 대용량 메모리에 효율적인 G1 Garbage Collector 사용
ENTRYPOINT ["java", "-Xmx2g", "-Xms1g", "-XX:+UseG1GC", "-jar", "app.jar"]
```

---

## 3. AI Server (FastAPI) — 멀티 프로세스 가용성 확보

4 vCPU를 활용하여 동시 요청 처리 성능을 높이고, 무거운 AI 모델 로딩 시에도 시스템 전체가 버벅이지 않도록 구성했습니다.

### Dockerfile
```dockerfile
# 스테이지 1: 빌드
FROM python:3.11-slim AS builder
WORKDIR /app
COPY requirements.txt .
# --no-cache-dir로 이미지 슬림화 유지
RUN pip install --user --no-cache-dir -r requirements.txt

# 스테이지 2: 실행
FROM python:3.11-slim
WORKDIR /app
COPY --from=builder /root/.local /root/.local
COPY . .

ENV PATH=/root/.local/bin:$PATH
ENV PYTHONUNBUFFERED=1

EXPOSE 5000

# [8GB/4 vCPU 최적화]
# --workers 4: 4 vCPU를 활용하여 4개의 작업 프로세스를 띄움 (동시 처리량 향상)
# --timeout 120: AI 추론 시간이 길어질 경우를 대비한 타임아웃 연장
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "5000", "--workers", "4", "--timeout-keep-alive", "120"]
```
---

## **8. Review Trigger (재검토 조건)**

> 🧪 **Testable:** 명확한 조건 충족 시 자동 재검토

- 성능/장애 지표 기준:
- 운영 복잡도 기준:
- 조직/프로세스 변화 기준:

---

## **9. Next Step (후속 안건)**

- ADR-00X: CI/CD 개선 검토
- ADR-00X: 확장 전략 검토
- ADR-00X: 실행 모델 고도화

---

## **Related Documents**
- (링크 추가)