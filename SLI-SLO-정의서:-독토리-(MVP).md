# **SLI/SLO 정의서: 독토리 (MVP)**

# 1. 서비스 개요 (Service Overview)

## 1.1 배경 및 목적

- **배경**: 독서 모임 커뮤니티 서비스(Doktori)의 MVP 런칭 단계로, 핵심 기능의 안정성을 확보하여 초기 사용자 신뢰를 구축하기 위함.
- **아키텍처 특이사항**:
  - **Ingress**: **Nginx** (Reverse Proxy). 단일 진입점에서 라우팅 처리.
  - **하이브리드 구조 프론트** : 진입은 SSR, 페이지 이동 후 상호작용은 CSR
  - **독후감 검증**: 실시간 API 호출 방식 (Google API Proxy).
  - **모임 추천**: 7일 주기 배치 작업 (Batch Job).
- **목적**:
  - 사용자 경험에 치명적인 영향을 주는 장애를 사전에 감지하고 대응.
  - 개발 속도(Feature)와 안정성(Reliability) 사이의 의사결정 기준(Error Budget) 수립.
  - 팀 내부에서 '정상 상태'에 대한 합의된 기준 마련.

---

## 1.2. 서비스 범위 및 경계 (Service Scope & Boundaries)

### 1.2.1 포함 (In-Scope)

- **대상 시스템**: 
  - 프론트 SSR 서버 (Next.js)
  - 백엔드 API 서버 (Spring Boot)
  - AI Server (Fast API)
  - 메인 RDBMS (MySQL)
- **측정 위치**: Nginx 수준의 인바운드/아웃바운드 트래픽.
- **대상 기능**:
  - 모임 조회 및 상세 정보 확인 (화상 링크 노출).
  - 모임 참여 신청 및 승인 프로세스.
  - 모임 개설 프로세스.
  - 독후감 제출 및 검증 (Google API 연동 동기 프로세스)

### 1.2.2 제외 (Out-of-Scope)

- **외부 의존성**
  - 화상 회의 툴(Zoom, Google Meet) 자체의 장애.
  - 카카오 도서 검색 API 장애 (Fail-over 처리가 되어있지 않다고 가정 시, 측정에서 제외하거나 별도 지표로 관리).
  - Google API 자체의 전면 장애(Global Outage)로 인한 실패
- **비동기/부가 기능**
  - 추천 알고리즘 배치 작업(7일).
  - 단순 정적 리소스(이미지) 로딩 실패.
- **클라이언트 리소스**
  - 사용자 기기 성능.
  - 브라우저 렌더링 속도.

---

# 2. 핵심 사용자 여정 (Critical User Journeys, CUJs)

서비스의 본질적 가치인 **"모임 탐색 → 참여 → 독서 인증(AI) → 모임 활동"** 의 흐름을 보장하기 위해 우선순위를 선정함.

## 2.1 MVP User Journeys

### 📚 Doktori MVP 유저 저니 (User Journey Map)

| 단계 (Stage) | 사용자 목표 (User Goal) | 주요 행동 (Key Actions) | 핵심 시스템 상호작용 (API/DB) | 실패 시 영향도 (Impact) |
| :--- | :--- | :--- | :--- | :--- |
| **접근 및 인증**</br>(Onboarding) | 서비스를 이용하기 위해</br>로그인하고 세션을 유지함 | • 카카오 소셜 로그인 시도<br>• 자동 로그인(토큰 갱신) | **[POST]** `/auth/login/kakao`<br>**[POST]** `/auth/tokens`<br>*(Table: users)* | **Critical (P0)**<br>모든 서비스 이용 불가.<br>신규/기존 유저 전면 차단. |
| **탐색 및 가입**<br>(Discovery) | 참여 가능한 독서 모임을<br>찾고 신청함 | • 모임 목록 조회 (필터링)<br>• 모임 상세 확인<br>• 참가 신청 (등록) | **[GET]** `/meetings`<br>**[GET]** `/meetings/{id}`<br>**[POST]** `/meetings/{id}/participations`<br>*(Table: meetings, meeting_members)* | **High (P1)**<br>신규 유입 차단.<br>비즈니스 기회(매출/리텐션) 손실. |
| **모임 관리**<br>(Hosting) | (모임장) 새로운 독서 모임을<br>개설하고 모집함 | • 책 검색 (카카오 API)<br>• 이미지 업로드<br>• 모임 생성 (일정/인원 설정) | **[GET]** `/books` (External)<br>**[POST]** `/uploads/presigned-url`<br>**[POST]** `/meetings`<br>*(Table: meetings, books)* | **Medium (P2)**<br>콘텐츠 공급 지연.<br>당장 일반 유저 이용에는 지장 없음. |
| **활동 준비**<br>(Retention) | 내가 가입한 모임 일정을<br>확인하고 준비함 | • 내 모임 리스트 조회<br>• 이번 주 읽을 책/진도 확인 | **[GET]** `/users/me/meetings`<br>**[GET]** `/users/me/meetings/{id}`<br>*(Table: meeting_members)* | **Critical (P0)**<br>유저가 약속된 시간에<br>접속 경로를 찾지 못함 (컴플레인 급증). |
| **과제 수행**<br>(Activity) | 모임 참가를 위해<br>독후감을 제출하고 검증받음 | • 해당 회차 독후감 작성<br>• AI 검증 요청 및 결과 확인 | **[POST]** `/meeting-rounds/{id}/book-reports`<br>**[GET]** `/meeting-rounds/.../book-reports/me`<br>*(Table: book_reports, AI-FastAPI 연동)* | **High (P1)**<br>모임 참여 조건 미달 발생.<br>AI 장애 시 '모임장에게 직접 제출' 처리 등 우회 가능. |

---
## 우선순위 별 CUJ 

### 1.3.2 [0순위] 접근 및 인증

모든 서비스 이용의 전제 조건입니다. 신규 로그인뿐만 아니라, 기존 로그인 사용자의 **세션 유지(토큰 갱신)** 가 포함되는 과정

<details>
<summary><b>🔍 [Flow] 인증 프로세스 시퀀스 다이어그램 (Click)</b></summary>

```mermaid
sequenceDiagram
    autonumber
    actor User as 사용자
    participant Client as FE (Web)
    participant Server as BE (API)
    participant Kakao as 카카오 API
    participant DB as User DB

    Note over User, DB: 1. 소셜 로그인 시도
    User->>Client: 카카오 로그인 버튼 클릭
    Client->>Kakao: 인가 코드 요청
    Kakao-->>Client: 인가 코드 발급
    Client->>Server: POST /auth/login/kakao
    
    activate Server
    Server->>Kakao: 액세스 토큰 요청/검증
    Kakao-->>Server: 유저 정보 반환
    Server->>DB: 사용자 조회 및 갱신 (Upsert)
    DB-->>Server: 결과 반환
    Server-->>Client: 200 OK (JWT Access/Refresh Token)
    deactivate Server

    Note over User, DB: 2. 접속 유지 (토큰 갱신)
    User->>Client: 앱/웹 재진입
    Client->>Server: POST /auth/tokens
    activate Server
    Server->>Server: 토큰 유효성 검증
    Server-->>Client: 200 OK (New Access Token)
    deactivate Server

```

</details>

- **개요**: 사용자가 카카오 계정으로 로그인하거나, 앱 사용 중 만료된 토큰을 자동으로 갱신하여 접속 상태를 유지하는 과정.
- **사용자 목표**: 서비스에 진입하여 내 계정으로 활동할 수 있는 상태가 된다.
- **비즈니스 중요도**: Critical.
  - 로그인이 불가능하면 [1, 2, 3, 5순위]의 핵심 기능(참여, 제출, 가입) 접근이 원천 차단됨.

- **핵심 API**:
  - `POST /auth/login/kakao` : 카카오 인가 코드를 받아 서비스 토큰 발급.
  - `POST /auth/tokens` : 액세스 토큰 갱신 (가장 높은 호출 빈도, 가용성 핵심).

### 1.3.3 [1순위] 내 모임 접근 및 활동
<details>
<summary><b>🔍 [Flow] 모임 진입 시퀀스 다이어그램 (Click)</b></summary>

```mermaid
sequenceDiagram
    autonumber
    actor User as 사용자
    participant Client as FE (Web)
    participant Server as BE (API)
    participant DB as Member DB

    User->>Client: '내 모임' 메뉴 진입
    Client->>Server: GET /users/me/meetings
    
    activate Server
    Server->>DB: 내 모임 목록 조회 (Query)
    Note right of DB: 조건: status=ONGOING, TODAY
    DB-->>Server: 모임 데이터 반환
    Server-->>Client: 200 OK (JSON List)
    deactivate Server

    Client->>Client: 데이터 검증 (Link Not Null?)
    
    alt 링크 존재 (Happy Path)
        Client->>User: '입장하기' 버튼 활성화
    else 링크 없음 (Data Error)
        Client->>User: 🚨 버튼 비활성화 (장애 인지)
    end

```

</details>

- **개요**: 가입한 사용자가 모임 당일이나 평소에 자신의 모임 정보를 확인하고 화상 외의에 진입하는 과정.
- **사용자 목표**: 내가 가입한 모임의 일정을 확인하고, 약속한 시간에 모임(화상 링크)에 진입한다.
- **비즈니스 중요도**: **Critical**. 모임 시간에 접속이 안되면 사용자는 바로 이탈하며, 재방문율에 직접적인 영향이 있음
- **실패 시 영향**: 사용자 이탈, 컴플레인 증가, 서비스 신뢰도 즉시 하락.

- **핵심 API**:
  - `GET /users/me/meetings` (내 모임 목록 - status=ONGOING/TODAY)
  - `GET /users/me/meetings/{meetingId}` (모임 링크 및 D-day 확인)

### 1.3.4 [2순위] 독서 모임 탐색 및 가입

<details>
<summary><b>🔍 [Flow] 가입 트랜잭션 시퀀스 다이어그램 (Click)</b></summary>

```mermaid
sequenceDiagram
    autonumber
    actor User as 사용자
    participant Client as FE (Web)
    participant Server as BE (API)
    participant DB as Meeting DB

    User->>Client: 모임 상세 페이지 조회
    Client->>Server: GET /meetings/{id}
    Server-->>Client: 200 OK
    
    User->>Client: '참여하기' 클릭
    Client->>Server: POST /meetings/{id}/participations
    
    activate Server
    Server->>DB: Transaction Start
    Server->>DB: 정원 체크 (Lock)
    Server->>DB: 참여자 Insert
    DB-->>Server: Commit
    Server-->>Client: 200 OK (가입 완료)
    deactivate Server
    
    Client->>User: 가입 완료 모달 노출

```

</details>

- **개요**: 사용자가 서비스에 유입되어 자신이 원하는 모임을 찾고, 참여 신청을 완료하는 과정.
- **사용자 목표**: 자신의 관심사(장르, 일정)에 맞는 독서 모임을 발견하고 멤버가 된다.
- **비즈니스 중요도**: **High**. 이 여정이 막히면 신규 유저 유입과 리텐션 사이클이 0이 됨.
- **실패 시 영향**: 비즈니스 기회 손실.

- **핵심 API**:
  - `GET /meetings` (목록 조회)
  - `GET /meetings/{meetingId}` (상세 조회)
  - `POST /meetings/{meetingId}/participations` (참여 요청)

### 1.3.5 [3순위] 독후감 작성 및 AI 검증

<details>
<summary><b>🔍 [Flow] 독후감 제출 시퀀스 다이어그램 (Click)</b></summary>

```mermaid
sequenceDiagram
    autonumber
    actor User as 사용자
    participant Client as FE (Web)
    participant Server as BE (API)
    participant AI as AI Server
    participant DB as Report DB

    User->>Client: 독후감 작성 및 제출
    Client->>Server: POST /book-reports
    
    activate Server
    Server->>AI: 독후감 텍스트 검증 요청
    AI-->>Server: 검증 결과 (Pass/Fail) 반환
    
    alt 검증 통과
        Server->>DB: 독후감 저장
        Server-->>Client: 200 OK (제출 완료)
    else 검증 실패/AI 에러
        Server-->>Client: 4xx/5xx (재시도 안내 or 우회)
    end
    deactivate Server

```

</details>

- **개요**: 사용자가 독서를 수행했음을 증명하는 과정(핵심 차별화 포인트).
- **사용자 목표**: 책을 읽은 뒤 독후감을 제출하고, AI를 통해 제대로 읽은 후 제출한 독후감인지 검증받는다.
- **비즈니스 중요도**: **Medium**. 서비스 품질(Quality)의 척도이나 생존 조건은 아님.
- **실패 시 영향**: AI 응답 지연 시 안내 메시지 노출 또는 모임장 검증으로 우회(Fail-open) 가능.

- **핵심 API (System Boundaries)**:
  - `POST /meeting-rounds/{roundId}/book-reports` (AI 검증 트리거)
  - `GET /meeting-rounds/{roundId}/book-reports/me` (결과 조회)

### 1.3.6 [4순위] 독서 모임 개설

<details>
<summary><b>🔍 [Flow] 모임 생성 시퀀스 다이어그램 (Click)</b></summary>

```mermaid
sequenceDiagram
    autonumber
    actor User as 모임장
    participant Client as FE (Web)
    participant Server as BE (API)
    participant External as 외부 API (Kakao/S3)
    participant DB as Meeting DB

    User->>Client: 도서 검색
    Client->>Server: GET /books
    Server->>External: 카카오 책 검색 요청
    External-->>Server: 결과 반환
    Server-->>Client: 200 OK
    
    User->>Client: 대표 이미지 업로드
    Client->>Server: POST /presigned-url
    Server-->>Client: URL 발급
    Client->>External: S3 이미지 Put
    
    User->>Client: 모임 최종 개설
    Client->>Server: POST /meetings
    Server->>DB: 모임 정보 Insert
    Server-->>Client: 200 OK (개설 완료)

```

</details>

- **개요**: 콘텐츠 공급자(모임장)가 모임을 생성하는 과정.
- **사용자 목표**: 자신이 모임장이 되어 읽고 싶은 책으로 모임을 만들고 모집을 시작한다.
- **비즈니스 중요도**: **Medium-High**. 콘텐츠(모임) 생성이 끊기면 서비스 지속 가능성위협
- **실패 시 영향**: 콘텐츠 공급 지연. (단, 이미 만들어진 모임은 돌아가므로 당장 서비스가 멈춰 보이진 않음)

- **핵심 API**
  - `GET /books` (도서 검색 - 외부 카카오 API 의존성 있음, 실패 시 UX 치명적)
  - `POST /uploads/presigned-url` (이미지 업로드 URL 발급)
  - `POST /meetings` (모임 생성)


---

## 3. 서비스 수준 지표 (SLI)

## 감시 대상 범위

MVP 운영 효율화를 위해 아래 기준에 따라 모니터링 대상을 선별

| 우선순위 | CUJ (핵심 유저 여정) | SLI 포함 여부 | 판단 근거 |
| --- | --- | --- | --- |
| **0순위** | **접근 및 인증** | **✅ 포함** | 로그인/토큰 갱신 불가 시 서비스 진입 자체가 차단됨. |
| **1순위** | **내 모임 진입** | **✅ 포함** | 약속된 시간에 접속 불가 시 즉각적인 이탈 발생. |
| **2순위** | **모임 탐색 및 가입** | **✅ 포함** | 가입 트랜잭션 실패 시 비즈니스 기회 손실. |
| 3순위 | 독후감 작성/AI 검증 | ❌ 제외 | AI 장애 발생 시 '직접 제출' 등으로 우회 가능 (Fail-Open). |
| 4순위 | 모임 개설 | ❌ 제외 | 사용 빈도가 낮고, 공급자(모임장) 대상 기능으로 파급력이 제한적임. |

---

현재 개발 단계가 MVP인 점과 단일 인스턴스의 한정된 자원을 사용한다는 점을 고려하여 아래와 같은 선정 기준을 제시함.

1. 서비스 중요도: 모든 에러를 감시하지 않고, 비즈니스 생존(신뢰)에 직결된 **상위 3개 핵심 여정(Rank 0~2)** 만 집중 모니터링
2. 전체 시스템 단위의 Latency: 단일 서버 아키텍처 특성상, 성능 지표(Latency)는 개별 API가 아닌 전체 시스템 단위로 통합 관리.
3. 민감성: 변화 감지에 둔감한 '성공률' 대신, 즉각적인 스파이크(Spike) 감지가 가능한 **'에러율'** 을 지표로 채택.



### 3.1 SLI 요약표

| ID | 지표명 | 측정 대상 (Scope) | 측정 방식 (Metric) | 비고 |
| --- | --- | --- | --- | --- |
| **SLI-01** | **로그인 가용성** | `POST /auth/*` | **Error Count** (5xx + 401) | 인증 서버 및 소셜 로그인 연동 상태 측정. |
| **SLI-02** | **모임 진입 안정성** | `GET /users/me/meetings` | **Error Count** (5xx + Link Null) | 모임 시간 준수 여부를 결정하는 핵심 경로 측정. |
| **SLI-03** | **가입 신뢰성** | `POST /.../participations` | **Error Count** (5xx) | 매출 및 모임 활성화와 직결된 트랜잭션 측정. |
| **SLI-04** | **글로벌 응답 지연** | **Global (All Traffic)** | **Latency P95** (ms) | 단일 인스턴스 자원 고갈 및 과부하 상태 측정. |

### 3.2 SLI 상세 정의

#### SLI-01: 로그인 가용성 (Auth Availability)

* **정의**: 사용자가 서비스 진입을 위해 수행하는 인증 과정의 실패 횟수를 측정함.
* **대상 API**: `POST /auth/login/kakao`, `POST /auth/tokens`
* **계산식**:
  $$Count(HTTP\ 5xx) + Count(HTTP\ 401)$$

* **특이사항**: 카카오 OAuth 의존성을 고려하여, 시스템 로직 파손 시 급증하는 `401 Unauthorized`를 에러로 포함함.

#### SLI-02: 모임 진입 안정성 (Meeting Entry Reliability)

* **정의**: 사용자가 약속된 시간에 화상 회의 링크를 획득하는 과정의 실패 횟수를 측정함.
* **대상 API**: `GET /users/me/meetings`
* **계산식**:
  $$Count(HTTP\ 5xx) + Count(Body.link\ is\ NULL)$$

* **특이사항**: API 상태 코드가 200이어도 `link` 필드가 비어있으면 기능적 실패로 간주하여 카운트함.

#### SLI-03: 가입 트랜잭션 신뢰성 (Participation Reliability)

* **정의**: 사용자의 신규 모임 참여 신청 트랜잭션이 실패한 횟수를 측정함.
* **대상 API**: `POST /meetings/{meetingId}/participations`
* **계산식**:
  $$Count(HTTP\ 5xx)$$


#### SLI-04: 글로벌 응답 지연 (Global Latency)

* **정의**: 시스템 전체 요청에 대한 응답 시간 중 상위 95% 지점을 측정함.
* **대상 API**: **All Traffic** (Nginx Access Log 기준)
* **계산식**:
  $$P95(request\_time)$$

---

## 4. 서비스 수준 목표 (SLO)

MVP 단계의 리소스 제약과 "핵심 경험 보장"이라는 원칙에 따라 현실적인 목표 수준을 설정함. 이를 초과하여 **에러 예산(Error Budget)** 이 소진될 경우 롤백을 수행함.

### 4.1 가용성 목표 (Availability Targets)

평상시(Low Traffic)의 소수 에러에 과민 반응하지 않고, 부하 테스트(High Traffic) 시의 대량 에러 오탐을 방지하기 위해 **절대 건수(Count)와 비율(Rate)의 AND 조건**을 적용함.

| 지표 ID | 목표 수준 (Target) | 위반 판단 기준 (Threshold) | 위반 시 조치 |
| :--- | :--- | :--- | :--- |
| **SLI-01**<br>(로그인) | **가용성 99.0% 이상** | **Error Count ≥ 10**<br>AND<br>**Error Rate ≥ 10%** | **[즉시 롤백]**<br>진입 불가 시 사용자 이탈율 100%에 육박하므로 즉시 복구. |
| **SLI-02**<br>(모임 진입) | **가용성 99.0% 이상** | **Error Count ≥ 5**<br>AND<br>**Error Rate ≥ 5%** | **[즉시 롤백]**<br>시간 민감성(Time-Sensitive) 서비스 특성상 가장 엄격하게 대응. |
| **SLI-03**<br>(가입) | **가용성 95.0% 이상** | **Error Count ≥ 5**<br>AND<br>**Error Rate ≥ 5%** | **[롤백 검토]**<br>트랜잭션 오류 지속 시 롤백 권장. |

#### 📉 [참고] 가용성(%)에 따른 허용 다운타임 (Error Budget)
MVP 단계에서는 **99.0% (하루 약 14분 장애 허용)** 수준을 현실적인 목표로 권장함.

| 가용성 (Availability) | 일간 허용 장애 시간 | 월간 허용 장애 시간 | 비고 |
| :--- | :--- | :--- | :--- |
| **99.9%** (Three Nines) | 약 1분 26초 | 약 43분 | 현재 달성하기 어려운 목표. |
| **99.0%** (Two Nines) | **약 14분 24초** | **약 7시간 18분** | **[MVP 권장 목표]** 배포 실패 시 10분 내 롤백하면 달성 가능. |
| **95.0%** | 약 1시간 12분 | 약 36시간 | 다소 불안정함. 잦은 장애 허용. |
| **90.0%** (One Nine) | 약 2시간 24분 | 약 73시간 (3일) | 서비스 운영 불가 수준. |

### 4.2 성능 목표 (Latency Target)

한국 사용자의 이탈 임계치와 단일 서버 환경을 고려하여 목표를 설정함.

| 지표 ID | 목표 수준 (Target) | 위반 판단 기준 (Threshold) | 위반 시 조치 |
| :--- | :--- | :--- | :--- |
| **SLI-04**<br>(응답 지연) | **P95 < 3,000ms** | **P95 Latency > 3,000ms**<br>(5분간 지속 시) | **[롤백 검토]**<br>일시적 스파이크는 무시하되, 5분 이상 지속 시 과부하(Capacity Issue)로 판단. |
---

## 5. 배포 파이프라인 테스트 전략 (CD Testing Strategy)

SLO를 위협하는 결함이 포함된 코드가 운영 환경(Production)에 노출되는 것을 방지하기 위해, 배포 파이프라인(GitHub Actions/Jenkins 등) 내에 **SLI 연계 스모크 테스트(Smoke Test)** 를 의무화함.

### 5.1 테스트 매핑 요약 (SLI Alignment)

복잡한 시나리오 테스트보다는 **"핵심 기능 생존 여부"** 확인에 집중.

| 단계 | 테스트 유형 | 검증 대상 SLI | 통과 기준 (Pass Criteria) | 비고 |
| --- | --- | --- | --- | --- |
| **Post-Deploy** <br>(배포 직후) | **Smoke Test**<br> (API Health Check) | **SLI-01** (로그인) <br>**SLI-02** (모임 진입) | • HTTP 200 OK<br>• `body.link` Not Null | 운영 DB에 영향 없는 읽기(GET) 위주 검증. |
| **Post-Deploy**<br>(배포 직후) | **Warm-up**<br> (Latency Check) | **SLI-04** (성공 응답 속도) | • P95 < 2,000ms <br>(목표치보다 보수적 설정) | 콜드 스타트 방지 및 응답 속도 스파이크 감지. |

### 5.2 상세 테스트 시나리오

#### 1) 로그인 및 인증 검증 (Verify SLI-01)

* **목적**: 인증 서버 로직이나 카카오 API 연동 설정이 깨지지 않았는지 확인.
* **방법**: 사전에 발급된 **테스트용 Long-lived Refresh Token**을 사용하여 토큰 갱신 API를 호출.
* **실행 커맨드 (예시)**:

  ```bash
  # 토큰 갱신 API 호출 (401 발생 시 즉시 실패 처리)
  curl -f -X POST /auth/tokens -d '{"refreshToken": "TEST_TOKEN"}'

  ```


#### 2) 핵심 데이터 정합성 검증 (Verify SLI-02)

* **목적**: API가 200을 뱉더라도, 중요 데이터(Link)가 `null`로 내려오는 논리적 버그(Logical Bug) 감지.
* **방법**: 테스트 계정의 '내 모임 목록'을 조회하고 `zoomLink` 필드 존재 여부 파싱.
* **스크립트 로직**:

  > 1. `GET /users/me/meetings` 호출
  > 2. JSON 응답 파싱
  > 3. List가 비어있지 않은지 확인
  > 4. 첫 번째 아이템의 `link` 필드가 `null`이나 빈 문자열(`""`)이 아닌지 검증.

#### 3) 기본 성능 스캔 (Verify SLI-04)

* **목적**: 무거운 쿼리 변경이나 Nginx 설정 실수로 인한 Latency 폭증 방지 (초기 설정 실수 방지용 본격적인 부하 테스트가 아님)
* **방법**: 가벼운 부하(VUser 5~10명)로 메인 페이지/모임 목록 API를 30초간 호출 (k6, JMeter 등 활용).
* **차단 기준**: 
  - 초기 5초(Warm-up 구간)를 제외한 나머지 구간의 P95 Latency < 2.0s.
  - (운영 목표 3.0s보다 빡빡하게 잡아서, 트래픽이 없을 때조차 느리면 즉시 롤백)

---

### 5.3 롤백 트리거 (Automated Rollback)

위 테스트 중 하나라도 실패(Fail)할 경우, CD 파이프라인은 다음 절차를 자동으로 수행해야 함.

1. **Stop Routing**: Nginx가 새 버전의 인스턴스로 트래픽을 보내지 않도록 차단.
2. **Revert**: 이전 버전의 컨테이너/인스턴스로 롤백.
3. **Alert**: Discord 배포 채널에 **"🚨 배포 스모크 테스트 실패: 롤백됨"** 알림 전송.

---

## 6. 운영 및 에러 버짓 정책 (Operational Policies)

MVP 단계의 특성(빠른 반복 개발 및 배포)을 고려하여, **"사전 예방(CI)"** 과 **"배포 직후 안전장치(Post-Deploy Safety)"** 를 강화하는 실용적인 운영 정책을 수립한다.

### 6.1 에러 버짓 소진 시 규칙 (Budget Exhaustion Policy)

에러 버짓이 고갈되었다는 것은 시스템이 **"더 이상의 모험(빠른 배포)을 감당할 수 없음"** 을 의미한다.

* **[Warning] 잔여 예산 20% 미만**:
    * 개발 팀 리드에게 즉시 공유.
    * 신규 기능(Feature) 개발보다 **안정성 개선(Bug Fix, Tech Debt)** 태스크의 우선순위를 높일 것을 권고.
* **[Critical] 잔여 예산 0% 도달 (고갈)**:
    * **원칙적 배포 동결 (Freeze)**: 긴급 보안 패치 및 장애 복구를 제외한 정기 배포 중단.
    * **예외 승인 (Escalation)**: 비즈니스상 필수적인 배포의 경우, **책임자(CTO/Lead)의 승인 및 배포 직후 모니터링 강화** 를 조건으로 제한적 허용.
    * **회고 (Review)**: 다음 스프린트 계획 시 버짓 소진 원인 분석(Post-mortem) 및 재발 방지 대책 수립 필수.

### 6.2 릴리즈 게이트 (Release Gate)

현재는 **개발 속도(Agility)**와 **리소스 효율**을 최우선으로 하여 별도의 Staging 환경 없이 **Dev → Prod(운영)** 직배포 전략을 채택한다. 이에 따른 리스크는 **CI 파이프라인 통과**와 **배포 직후 스모크 테스트**로 관리한다.

1.  **Dev 환경 검증 (Pre-Check)**
    * 모든 변경 사항은 Dev 서버에서 기능 동작이 100% 확인된 후 Main 브랜치로 병합(Merge)되어야 한다.
2.  **CI 파이프라인 통과 (Build Gate)**
    * GitHub Actions 등 CI 도구에서 **빌드(Build)** 및 **단위 테스트(Unit Test)**가 성공해야 배포 트리거가 가능하다.
3.  **운영 스모크 테스트 통과 (Deploy Gate)**
    * 운영 배포 직후, **[5. 배포 파이프라인 테스트 전략]**에 정의된 스모크 테스트(Smoke Test)가 자동으로 실행되어야 한다.
    * **Fail Action**: 테스트 실패 시 사람의 개입 없이 **즉시 이전 버전으로 자동 롤백(Auto-Rollback)** 되어야 한다.

> **💡 [참고] 인프라 진화 로드맵 (Infrastructure Evolution)**
> * **1단계 (Current - MVP)**: `Local` → `Dev` → `Prod`
>     * **전략**: 배포 피로도를 줄이고 속도에 집중. 대신 **Blue/Green 배포**(즉시 롤백 환경)와 **Feature Flag**를 적극 활용하여 안전망 확보.
> * **2단계 (Future - Stabilization)**: `Local` → `Dev` → `Staging` → `Prod`
>     * **도입 시점**: DB 스키마 변경이 잦아져 마이그레이션 리허설이 필요하거나, 외부(3rd Party) 연동 복잡도가 증가하여 격리된 테스트 환경이 필수적인 시점에 도입 예정.

---
## 별도 문서 작성 예정
## 7. 모니터링 및 알림 (Monitoring & Alerting)

### 7.1 Dashboard

* **도구**: Grafana / Datadog / AWS CloudWatch
* **링크**: [[Doktori_Grafana(로그인 필요))](http://dev.doktori.kr:3003/d/spring_boot_modern/dev-doktori-backend?orgId=1&from=now-30m&to=now&timezone=browser&var-application=&var-instance=localhost:8081&var-hikaricp=HikariPool-1&refresh=5s)]
* **구성 요소**:
* 최상단: 현재 SLO 달성률 및 잔여 에러 버짓 (Burn Rate).
* 중단: CUJ별 RPS(요청 수), Error Rate, Latency(P95, P99).
* 하단: 인프라 메트릭 (CPU, Memory, DB Connection Pool).
  
  > <img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/4d13c1f2-6472-4efc-a3de-1b47237ccf10" />


### 7.2 Alerting 정책 (SLO 기반)

*전통적인 임계치(Threshold) 방식이 아닌, 에러 버짓 소진 속도(Burn Rate) 기반 알림 권장.*

### !참고! 팀원 협업 후 확정 예정
| 구분 | 조건 (Condition) | 알림 채널 | 대응 수준 |
| --- | --- | --- | --- |
| **Page (긴급)** | **Burn Rate 14.4x** (2시간 내 버짓 2% 소진) | 전화 | 즉시 대응 (새벽 포함) |
| **Ticket (주의)** | **Burn Rate 6x** (6시간 내 버짓 5% 소진) | Discord | 업무 시간 내 대응 |
| **Log (참고)** | 단순 에러 스파이크 | Discord | 주간 리뷰 |

---

## 8. 기타 (ETC)

### 8.1 예외/제외 규칙 (Exceptions)

* 사전에 공지된 정기 점검 시간(Maintenance Window) 동안 발생한 에러는 집계에서 제외.
* 클라이언트(앱)의 잘못된 요청(400 Bad Request)은 가용성 실패로 간주하지 않음.
* 공격성 트래픽(DDoS)으로 인한 차단 건은 제외.

### 8.2 변경 관리 (Change Management)

* **문서 버전**: v1.0
* **최종 수정일**: 2026-01-26
**작성자**: vani.kim(김정빈)
* **수정 이력**:
* v1.0: 최초 작성 (MVP 기준 CUJ 정의).



### 8.3 Runbook (장애 대응 매뉴얼)

* 장애 발생 시 다음 문서를 참조하여 대응함.
* 링크: `[작성중]` (예: DB Connection Full 시 대응법, 배포 롤백 절차 등)

```

```