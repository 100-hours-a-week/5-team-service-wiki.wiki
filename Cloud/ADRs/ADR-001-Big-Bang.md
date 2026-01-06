# 독토리 – 배포와 개발 환경 구축

# **📘 ADR (Architecture Decision Record)**

> ### 문서 목적
> 이 문서는 “우리가 왜 이 선택을 했는지”를 기록하여
> 반복 논의·감정적 판단·오버엔지니어링을 줄이기 위한
> 
> 
> **의사결정 로그**
> 

---

## **ADR-001: Big Bang 방식 수작업 배포 전략**

### **Status**

- **✅ Accepted** (채택됨)
- Review Trigger: 아래 조건 충족 시 재검토

---

### **1. Context (현재 상황과 제약)**

#### 서비스 특성
- **프로젝트**: Doctori (독서 토론 모임 온라인 플랫폼)
- **비즈니스 모델**: 온라인 독서 토론 모임 매칭 및 관리 서비스
- **단계**: MVP / 초기 런칭 전

#### 예상 사용자 규모 및 트래픽 패턴

**초기 런칭 후 (MVP 버전)**:
- **MAU: 30~50명** (안정적 사용자층)
  - 독토리 서비스의 핵심 경험은 **모임**
  - MVP 검증을 위해서 최소 5개의 모임이 필요
  - 모임당 6명 이하의 인원이 있다고 하고 도서구매 부담/시간 부담 때문에 이탈률이 **약 50%**라고 가정할 경우 5개의 모임을 위해서 최소 30~50명 필요함
- DAU: ~15명
  - 독서 진도율 확인을 5개의 모임에서 3명씩(50%) 진행한다고 하면 약 15명의 인원이 들어옴
- Peak 동시 접속: 20~30명 (평일 저녁 7 ~ 9시, 주말 오후 2 ~ 4시)
  - 타겟 유저를 고려했을 경우 모임끼리 비슷한 시간대에 모임일이 겹칠 가능성이 높음
  - 3팀 이상이 겹친다고 가정하면 peak time의 유저는 20~30명

**트래픽 특성**:
- **시간대별 편차 큼**: 평일 낮 거의 없음 → 평일 저녁/주말 오후 집중
- **배포 시간대 선택 가능**: 평일 오전 10 ~ 11시 또는 새벽 2 ~ 4시 (거의 무트래픽)
- **세션 길이**: 평균 15~20분 (도서 탐색 → 토론 주제 확인 → 모임 신청)
- **급격한 트래픽 증가 가능성 낮음**:
  - 서비스 특성상 점진적 성장 예상
  - 바이럴 리스크 낮음 (네트워크 효과 제한적)

#### 인력/시간 제약
- **팀 구성**: 백엔드 2 / 프론트 1 / AI 1 / Cloud 2
- **현재 우선순위**: 일주일 이내 빠른 기능 검증 및 사용자 피드백 수집

#### 목표
- **Time to Market 최적화**: 배포 복잡도보다 기능 출시 속도 우선
- **기능 검증에 리소스 집중**
<img width="1029" height="552" alt="스크린샷 2026-01-07 오전 12 49 20" src="https://github.com/user-attachments/assets/29c2a260-bb96-47f3-964f-d2ac5ebed396" />

### **인프라 구조**
- **Cloud** AWS
  - cloud 담당 인원들의 학습 곡선이 가장 적고, 가장 빠르게 인프라를 구성할 수 있기 때문에 선택하였습니다.

- **VPC** 
    - 초기 단계에서는 단일 Public Subnet 구조를 채택하여 네트워크 구성 및 운영 복잡도를 최소화하였습니다.
- **Route 53**: 
    - 사용자가 입력한 도메인을 EC2의 탄력적 IP(EIP)와 매핑하여 안정적인 서비스 접속 경로를 제공합니다.
- **Main Server**
  - **웹 서버 (Next.js)**: React 기반의 프론트엔드
  - **메인 서버 (Spring Boot)**: Java 기반의 백엔드 API 서비스
  - **NGINX**: 리버스 프록시로서 80(HTTP)/443(HTTPS) 요청을 수신하여 적절한 서비스 포트로 전달합니다.
    - `/` (Root) 요청 → Next.js (Port 3000)
    - `/api` 요청 → Spring Boot (Port 8080)
    - url에서 포트를 노출하지 않을 수 있음
    - SSL 종단
  - **Database (MySQL)**
    - 관계형 데이터베이스
  
  - 퍼블릭 서브넷에 위치한 단일 EC2 인스턴스에서 서비스의 핵심 구성 요소를 통합 운영합니다.
  - 인스턴스 스펙 : AWS `t3.medium`(intel, vCPUs: 2, Memory(GiB): 4.0,
$0.026/m) + EBS(SSD, 50GB gp3)
    - 서비스 특성상 MVP 단계에서 급격한 트래픽 증가가 일어날 가능성 적음
    - 추가적인 설정없이 구성 요소들을 배포할 수 있는 정도의 스펙
    - SpringBoot, Next.js, MySQL, Nginx를 단일 인스턴스에 배포 시 아래와 같은 메모리 사용량 예상
    
      | 컴포넌트 | 예상 메모리 사용량(최소~권장) | 
      |------|--------|
      | SpringBoot | 512MB~1GB(JVM 옵션 커스텀) |
      | Next.js | 500~800MB |
      | MySQL   | 512~1GB   |
      | Nginx   | ~50MB     |
      | OS(Linux) | ~500MB  |
      | 합계 |약 2.1GB ~ 3.4GB|

  - 서버의 다운을 방지하기 위한 Swap Memory 설정 : 2~4GB 권장
  - EBS는 DB가 사용하는 양 + 로그 + Swap 공간 및 비용을 고려하여 약 50GB(약 $0.08 × 50GB = 약 $4.00)

### **한달 기준 예상 비용**
- EC2 (`t3.medium`):시간당 $0.026 × 730시간 = 약 $19.00
- EBS : $0.08 × 50GB = 약 $4.00
- Elastic IP (공인 IP):시간당 $0.005 × 730시간 = 약 $3.65
- 데이터 전송료 (Data Transfer): 초기라 트래픽이 적다면 거의 0원에 가깝지만, 여유 있게 $1.00 잡음.

👉 총 예상 비용: 약 $26.65 (한화 약 38,000원 ~ 40,000원)

---

### **2. Problem Statement (해결하려는 문제)**

**"검증 속도의 병목: 배포 프로세스 부재로 인한 시장 진입 지연 위험"**
- 배포 표준의 부재: 배포 표준의 부재: 현재 명확히 정의된 배포 파이프라인이 없어, 기능 개발이 완료되었음에도 실제 사용자에게 전달되는 과정이 불투명하고 개발자 개인의 판단에 의존하고 있습니다.
- 검증의 지연: 우리 서비스는 초기 단계로써 **'빠른 기능 검증(MVP)'** 과 **'시장 반응 조사'** 가 생존의 핵심입니다. 하지만 배포 절차의 복잡성이나 모호함이 오히려 기능 출시를 막는 병목(Bottleneck)이 되고 있습니다.
- 결론: 완벽한 무중단 배포보다, **"지금 당장 코드를 서버에 올릴 수 있는 가장 빠른 방법"** 을 정의하지 않으면 서비스 런칭 타이밍을 놓칠 위험이 있습니다.

---

### **3. Decision (우리가 선택한 방향)**

**"전략적 선택: 속도를 위한 빅뱅 배포(Big Bang Deployment)"**
- **Big Bang Deployment + Makefile 기반 배포**를 1단계 전략으로 채택
- GitHub main 브랜치를 기준으로:
    - 운영 서버에서 직접 pull & restart
- 배포는 **저트래픽 시간대**에 수행 (평일 오전 10 ~ 11시 또는 새벽 2 ~ 4시)
- Makefile 통합 스크립트 기반 자동화

#### 배포 프로세스

- RunBook 확인 : **[Runbook: Big Bang Deployment 실행 가이드](https://github.com/100-hours-a-week/5-team-service-wiki/wiki/Runbook-Big-Bang-Deployment)** 

---

### **4. Rationale (왜 이 선택이 합리적인가)**

우리는 **"현재 단계에서의 기술적 완벽함"** 보다 **"비즈니스 생존과 속도"** 를 우선순위에 두어 빅뱅 배포를 채택

**① Time-to-Market 최적화 (속도)**
- 파이프라인 구축 비용 제거: 현재 단계에서 CI/CD 파이프라인을 구축하는 데 소요되는 시간(약 3~5일 예상)은 핵심 기능 개발을 지연시키는 **오버 엔지니어링(Over-engineering)** 에 해당합니다.

- 즉시 실행 가능성: 별도의 학습이나 도구 설정 없이, 이미 익숙한 수작업 배포를 통해 기능 구현 즉시 사용자 피드백을 수집하는 것이 비즈니스 가치 창출에 유리합니다.

**② ROI(투자 대비 효과) 기반 비용 효율성**
- **인프라 비용 Zero**: 무중단 배포나 고가용성(HA) 아키텍처를 위해 필요한 추가 서버 및 로드 밸런서 비용을 절감하고, 이를 초기 마케팅이나 운영 비용으로 전환합니다.

- **다운타임의 전략적 수용**:
  - **현재 영향도 (MVP 단계)**: 배포 시간대(평일 오전 10~11시) 동시 접속자 ~0명 → 다운타임 영향 제로
  - **런칭 후 영향도 (MAU 30~50명)**:
    - 배포 시간대 동시 접속자: 평균 1~2명
    - 주간 배포 빈도: 1~2회
    - **월간 총 다운타임**: 약 10~20분 (전체 사용 시간의 0.05% 미만)
  - **비즈니스 임팩트 분석**:
    - 독서 모임 특성상 '실시간성' 요구 낮음 (모임 예약 및 토론 주제 선택은 비동기 작업)
    - 사용자 이탈 위험 최소 (5분 다운타임 후 재접속 시 서비스 정상)
    - **결론**: 무중단 배포 구현 비용($50 ~ 100/월 + 구축 3 ~ 5일) 대비 효과 미미

**③ 운영 민첩성 및 디버깅 용이성 (Operational Agility)**

- 짧은 피드백 루프 (Short Feedback Loop): 로드밸런서나 오토스케일링 그룹의 상태를 기다릴 필요 없이, 배포 직후 즉각적인 결과 확인이 가능합니다. 이는 MVP 단계의 빠른 '배포-검증-수정' 사이클을 가속화합니다.

- 직관적인 트러블슈팅: 단일 서버 환경이므로 에러 추적을 위해 분산 로그 시스템(Distributed Tracing)을 구축할 필요가 없습니다. 단순한 콘솔 로그 확인만으로도 가장 확실하고 빠르게 원인을 파악할 수 있습니다.

**④ 인프라 아키텍처와의 기술적 적합성 (Architectural Fit)**

- 단일 인스턴스 환경의 제약: 현재는 비용 최적화를 위해 단일 인스턴스(Single Instance) 전략을 취하고 있습니다. 무중단 배포(Blue-Green 등)는 필연적으로 2배의 인프라 리소스와 로드밸런서(L4/L7) 구성을 요구합니다. 

- 오버 엔지니어링 방지: 배포 방식 때문에 인프라 복잡도를 높이는 것은 '주객전도(Tail wagging the dog)'입니다. 현재의 인프라 규모와 비용 구조에는 Big Bang 배포가 기술적으로 가장 자연스럽고 합리적인 선택입니다.


---

### **5. Trade-offs (우리가 인지한 한계)**

- 배포 중 짧은 다운타임 발생 가능(약 5분)
- 배포 담당자의 수동 개입 필요
- 휴먼 에러 가능성 존재

> ⚠️ 본 결정은
> 
> 
> **이 한계를 인지한 상태에서의 전략적 선택**
> 

---

### **6. Capacity Limits & Scale-up Strategy (용량 한계 및 확장 전략)**

현재의 **`Single Instance (t3.medium)`** 아키텍처가 버틸 수 있는 **이론적/경험적 한계**와, 다음 단계(Scale-up/out)로 넘어가야 하는 **구체적인 신호**를 정의합니다.

#### **6.1 Current Infrastructure Limits (현재 아키텍처의 한계점)**

**`t3.medium`** (2 vCPU, 4GB RAM)에 WAS, Web Server, DB가 공존하는 환경에서의 병목 지점 예측:

* **예상 최대 동시 접속자 (Concurrent Users):** 약 **30~50명**
* *근거*: Spring Boot(Tomcat 쓰레드)와 Next.js(SSR 연산)가 CPU를 공유하며, DB I/O 발생 시 CPU Credit 소모 가속화.

* **Critical Bottleneck (주요 병목 구간):** **Memory (RAM)**
* *상세*: JVM(Heap), Node.js, MySQL Buffer Pool이 4GB 메모리를 경쟁. 트래픽 피크 시 Swap 메모리 사용량이 급증하며 급격한 성능 저하(Latency Spike) 발생 가능성 높음.

* **Secondary Bottleneck:** **CPU Credits (T3 Burstable)**
* 지속적인 요청 발생 시 `CPU Credit` 고갈로 인한 강제 성능 제한(Baseline 성능으로 저하) 발생 가능.

#### **6.2 User Scenario & Capacity Analysis (사용자 시나리오 기반 용량 분석)**

단일 API 호출이 아닌, 실제 사용자의 서비스 이용 흐름(User Journey)을 기반으로 수용 가능한 트래픽 규모를 산정함.

- Target Scenario: [탐색-가입 흐름] Home(목록 조회) → Detail(상세 조회) → Join(가입 신청)

- Assumptions (MVP 기준):
  - Session Duration: 평균 40초 체류
  - Avg Requests per User: 4.6회 (전환율 고려 시 유저 1인당 평균 발생 API 수)
  - Server Throughput: 50 RPS (t3.medium, DB Connection 15개 기준)

- Capacity Estimation:

  - Max Concurrent Users (최대 동시 접속자): 약 400~430명
  - Bottleneck Point: 참여하기(Join) 요청이 몰리는 순간. 조회(Read)는 버티더라도, meeting_member 테이블의 Write Lock 경합으로 인해 순간적인 DB 커넥션 풀 고갈(Connection Pool Exhaustion)이 발생할 수 있음.

<details>
<summary>👉 <strong>[Click] 상세 용량 산정 근거 (Calculation Logic)</strong></summary>

<br>

**1. 기본 가정 (Assumptions)**
- **Server Spec:** AWS `t3.medium` (2 vCPU, 4GB RAM)
- **Bottleneck Resource:** DB Connection Pool (Max 15)
  - *이유: 단일 서버에서 WAS와 DB가 자원을 공유하므로 Context Switching 비용 최소화를 위해 보수적 설정*
- **Avg Latency:** 0.3 sec (Query Tuning 적용 기준)

**2. 서버 처리량 (Server Throughput)**
서버가 1초에 처리할 수 있는 최대 API 요청 수 (RPS)
> **Formula:** `Max Connections / Avg Latency`
> **Calculation:** `15 / 0.3 = 50 RPS`

**3. 사용자 시나리오 부하 (User Request Pattern)**
MVP 핵심 시나리오(탐색~신청) 기준 1인당 평균 발생 요청 수
- **Scenario:** Home(리스트 조회, 100명 진입) → Detail(모임 상세 조회,50명 전환, 5 API) → Join(모임 참여, 10명 전환, 1 API)
- **Avg Requests:** 4.6 Requests / User
  - *Home (2 req) + Detail (5 req × 50%) + Join (1 req × 10%)*
- **Avg Session Time (유저가 평균적으로 머무는 시간):** 40 sec

**4. 동시 접속자 수 한계 (Capacity Limit)**
- **User Request Rate (1인당 초당 요청):** `4.6 req / 40 sec = 0.115 RPS/User`
- **Max Concurrent Users(최대 동시 접속 유저):**
> **Formula:** `Server Throughput / User Request Rate`
> **Calculation:** `50 RPS / 0.115 RPS ≈ 434 Users`

**5. 결론**
이론상 약 **430명**의 활성 사용자(Active Users) 수용 가능.
단, 배포 직후나 마감 임박 등 트래픽 스파이크를 고려하여 **안전 임계치(Safety Margin 70%)인 300명**을 실질적 한계로 정의함.

</details>

#### **6.3 Scale-up Triggers (인프라 확장/변경 신호)**

단순히 "느려지면"이 아닌, **모니터링 지표 기반의 명확한 교체 기준**을 설정합니다. 다음 중 하나가 **주 2회 이상** 발생 시 아키텍처 변경(ADR-Next)을 실행합니다.

| 구분 | 모니터링 지표 (Threshold) | 의미 | 대응 전략 (Next Action) |
| --- | --- | --- | --- |
| **Memory** | **Swap 사용률 > 40% 지속** | 물리 메모리 부족으로 인한 Disk I/O(Thrashing) 발생 시작 | **1단계: DB 분리 (RDS 도입)**<br> <br>가장 메모리를 많이 점유하는 DB를 우선 분리 |
| **CPU** | **CPU Credit Balance < 20%** | T3 인스턴스의 버스트 크레딧 고갈 임박 | **2단계: 인스턴스 Scale-up**<br><br>(`t3.medium` → `t3.large` or `c5.large`) |
| **Latency** | **API 응답 시간(p99) > 2.0s** | 사용자 경험을 해치는 수준의 지연 발생 | **3단계: 로드밸런서(ALB) 도입**<br><br>단일 서버 한계 도달, 다중 서버 구성 필요 |
| **DB** | **Disk Queue Depth > 10** | DB 처리 속도가 요청 속도를 따라가지 못함 | **RDS 도입 및 스토리지 최적화** |

---


### **7. Validation Plan (검증 계획)**

- 배포 매뉴얼(Runbook)을 기준으로
    - 서로 다른 팀원이 배포 수행
    - 동일 결과(정상 기동) 확인
- Health Check API 정상 응답 확인
- 배포 완료 후 디스코드 알림을 통해 공유

---

### **8. Impact (기대 효과)**

- 개발자는 기능 구현에 집중
- 배포 절차가 명확해져 팀 커뮤니케이션 비용 감소
- “지금 단계에서의 최적해”를 선택했다는 팀 합의 형성

---

### **9. Review Trigger (재검토 조건)**

아래 중 하나라도 충족 시 본 ADR 재검토:

**정량적 기준**:
- **주 배포 빈도 ≥ 주 3회**: 현재(주 1~2회)보다 빈번한 배포가 필요할 때
- **MAU ≥ 100명**: 현재 목표(30~50명)의 2배 이상 성장 시
- **Peak 동시 접속자 ≥ 20명**: 배포 시간대 회피가 어려워질 때

**정성적 기준**:
- **다운타임 민감도 증가**:
  - 사용자로부터 "서비스 접속 불가" 피드백 발생
  - 실시간 토론 채팅 등 시간 민감한 기능 추가
- **비즈니스 크리티컬 이벤트**:
  - 프로모션/이벤트로 인한 일시적 트래픽 증가 예상
  - 언론 보도 등으로 인한 바이럴 리스크

---

### **10. Next Step (후속 계획)**

- ADR-002: CI(지속적 통합) 도입 검토
- ADR-003: CD(지속적 배포) 도입 검토

---

### **Related Documents**

- 👉 **[Runbook: Big Bang Deployment 실행 가이드](https://github.com/100-hours-a-week/5-team-service-wiki/wiki/Runbook-Big-Bang-Deployment)**   