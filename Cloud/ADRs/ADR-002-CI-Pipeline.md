# 독토리 – CI(지속적 통합) 파이프라인 구축

# **📘 ADR (Architecture Decision Record)**

> ### 문서 목적
> 이 문서는 "우리가 왜 이 선택을 했는지"를 기록하여
> 반복 논의·감정적 판단·오버엔지니어링을 줄이기 위한
>
>
> **의사결정 로그**
>

---

## **ADR-002: CI(지속적 통합) 파이프라인 도입 전략**

### **Status**

- **🔄 Proposed** (제안됨)
- Review Trigger: ADR-001의 재검토 조건 충족 시 또는 개발 프로세스 개선 필요 시

---

### **1. Context (현재 상황과 제약)**

#### 서비스 현황
- **프로젝트**: Doctori (독서 토론 모임 온라인 플랫폼)
- **현재 배포 방식**: Big Bang Deployment ([ADR-001 참조](https://github.com/100-hours-a-week/5-team-service-wiki/wiki/ADR-001-Big-Bang))
- **단계**: MVP 단계 → 초기 사용자 피드백 수집 완료 후 개선 단계 진입 예정

#### 개발 환경 및 팀 구성
- **팀 구성**: 백엔드 2 / 프론트 1 / AI 1 / Cloud 2
- **레포지토리 구조**: GitHub (ADR-001에서 명시된 대로 GitHub 사용 중)
- **브랜치 전략**: GitHub Flow
  - `main`: 프로덕션 배포 브랜치
  - `feature/*`: 기능 개발 브랜치
  - PR을 통한 main 브랜치 병합
- **현재 배포 빈도**: 주 1~2회 (ADR-001 참조)
- **기술 스택**:
  - Backend: Spring Boot (Java 21), Gradle
  - Frontend: Next.js (React), npm
  - AI Server: FastAPI (Python 3.11), Poetry
  - Database: MySQL
  - Infrastructure: AWS EC2, NGINX

#### 현재 개발 프로세스의 문제점
- **수동 빌드 검증**: 로컬 환경에서만 빌드 테스트 → 환경 차이로 인한 배포 실패 위험
- **통합 지연**: 여러 개발자의 코드 병합 시 충돌 발견이 늦음
- **테스트 누락**: 수동 테스트 의존으로 인한 회귀 버그(Regression Bug) 발생 가능성
- **품질 관리 부재**: 코드 스타일, 정적 분석 등 일관된 품질 기준 부재

---

### **2. Problem Statement (해결하려는 문제)**

**"통합 과정의 불확실성: 배포 전 코드 품질 검증 부재로 인한 장애 위험 증가"**

- **빌드 실패의 늦은 발견**: 로컬에서는 정상 작동하나 서버 환경에서 빌드 실패하는 경우 발생
- **테스트 자동화 부재**: 기능 추가 시 기존 기능의 정상 작동 여부를 매번 수동으로 확인해야 함
- **코드 품질 일관성 부족**: 개발자마다 다른 코딩 스타일, 미검증된 코드의 main 브랜치 병합
- **배포 전 검증 단계 부재**: Pull Request(PR) 단계에서 자동화된 검증 없이 코드 리뷰에만 의존

**결론**: 현재 단계에서는 수동 프로세스로 관리 가능하나, 서비스 성장과 배포 빈도 증가 시 **자동화된 통합 검증 체계**가 필요함

---

### **3. Decision (우리가 선택한 방향)**


## 3.1 CI 도구 선정

1. **[최우선 순위]개발 워크플로우 연속성**
    
    코드 저장소 및 협업 도구와 단절 없이 연동되어, 개발·리뷰·배포 과정이 하나의 일관된 흐름으로 유지될 수 있어야 한다.

2. **[차순위]운영 효율성**
    
    CI 인프라 자체의 구축·운영·유지보수에 소요되는 관리 비용을 최소화하고, 엔지니어링 리소스를 서비스 개발과 아키텍처 개선에 집중할 수 있어야 한다.
    
3. **[후순위]구축 속도 및 확장성**
    
    초기 파이프라인을 신속하게 구성할 수 있으며, 프로젝트 규모 확장 시에도 유연하게 기능을 추가·확장할 수 있어야 한다.

4. **[보조순위]보안성 및 자격 증명 관리 방식**
    
    고정된 클라우드 자격 증명 노출 위험을 최소화하고,보안적인 사고 가능성을 구조적으로 줄일 수 있어야 한다.


## 3.2 CI 도구 서비스의 주요 특징



구분 | GitHub Actions | Jenkins | GitLab CI/CD | CircleCI
-- | -- | -- | -- | --
운영 방식 | Managed (완전 관리형) | Self-hosted (직접 구축) | Managed 또는 Self-hosted | Managed (SaaS)
인프라 공수 | Serverless 형태 | 서버 유지보수 필수 | 설치 및 관리 필요 | Serverless 형태
인증 보안 | OIDC (ID 기반 임시 권한) | Secret Key (고정 키 관리) | 환경 변수 기반  | OIDC 및 Context 지원
GitHub 통합 | 네이티브 (PR/이벤트) | 별도 플러그인 필요 | 저장소 이전 필수 | 외부 연동 (App/Webhook)
리소스 비용 | 사용량 기반 (서버 불필요) | 상시 인스턴스 비용 | 플랜 혹은 인스턴스 비용 | 크레딧 기반 사용량 결제


<!-- notionvc: 31e42cdf-f85b-48e4-ba91-b187f8465a16 -->

## 3.3 개발 워크플로우(Github) 연속성


도구 | 주요 특징 (GitHub 환경 기준)
-- | --
GitHub Actions | 컨텍스트 스위칭 제로. 별도 로그인이나 외부 사이트 이동 없이 PR 페이지 내에서 빌드 결과 확인, 로그 분석, 재실행이 모두 가능함. 
Jenkins | 도구 간 단절 발생. 빌드 상태 확인을 위해 Jenkins 서버(외부 UI)에 접속해야 함. Webhook 연동이 필수
GitLab CI/CD | 환경 이관 필수. GitHub 저장소를 미러링하거나 GitLab으로 완전히 옮겨야 최상의 경험 가능. 
CircleCI | 준수한 연동성. 외부 서비스임에도 GitHub App 연동이 잘 되어 있어 PR 피드백 속도가 빠름. 

### GitHub Actions

GitHub Actions는 GitHub에 네이티브로 통합된 CI 도구로,

Pull Request 화면 내부에서 빌드 상태 확인, 로그 조회, 재실행이 모두 가능하다.

코드 작성 → PR 생성 → CI 결과 확인 → 리뷰 진행의 전 과정이

단일 UI(GitHub) 내에서 완결되며, 별도의 도구 전환이 발생하지 않는다.

**특징**

- 빌드 실패 시 PR 타임라인 내에 즉시 실패 상태 표시
- 외부 사이트 이동 없이 빌드 로그 확인 가능

**출처**

- [[About status checks - GitHub Docs](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/collaborating-on-repositories-with-code-quality-features/about-status-checks)](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/collaborating-on-repositories-with-code-quality-features/about-status-checks)

---

### Jenkins

Jenkins는 GitHub와 연동하여 사용할 수 있으나,

GitHub와 Jenkins 양쪽에서 별도의 설정이 필요하다.

빌드 상세 로그 확인 및 재실행을 위해서는 Jenkins 전용 UI로 이동해야 하며,

Webhook 및 플러그인 설정 상태에 따라 연동 안정성이 영향을 받을 수 있다.

**특징**

- GitHub Webhook에 Jenkins 서버 주소 직접 등록
- Jenkins GitHub Plugin 설치 및 유지 필요

**출처**

- [[Jenkins GitHub Plugin Documentation](https://plugins.jenkins.io/github/)](https://plugins.jenkins.io/github/)

---

### GitLab CI/CD

GitHub 저장소를 유지한 채 GitLab CI/CD를 사용하려면

외부 저장소 연동을 위한 미러링 설정이 필요하다.

CI 실행은 가능하지만, 소스 관리(GitHub)와 CI 관리(GitLab)가 분리된 구조로 운영된다.

**특징**

- GitHub Personal Access Token(PAT) 등록 필요
- GitHub → GitLab 미러링 상태 관리 필요

**출처**

- [[GitLab Docs – CI/CD for external repositories](https://docs.gitlab.com/ee/ci/ci_cd_for_external_repos/)](https://docs.gitlab.com/ee/ci/ci_cd_for_external_repos/)

---

### CircleCI

CircleCI는 GitHub App 기반 연동을 제공하여 초기 연결은 비교적 간단하다.

PR 상태 요약은 GitHub에서 확인할 수 있으나,

상세 로그 분석이나 설정 변경을 위해서는 CircleCI 대시보드로 이동해야 한다.

**특징**

- GitHub OAuth 로그인 후 저장소 Follow 필요
- 상세 빌드 로그 확인 시 외부 대시보드 이동 필요

**출처**

- [[CircleCI Docs – GitHub App integration guide](https://www.google.com/search?q=https://circleci.com/docs/github-apps/)](https://www.google.com/search?q=https://circleci.com/docs/github-apps/)

---

### 종합 판단

GitHub를 중심으로 개발·리뷰가 이루어지는 현재 환경에서는,CI 도구가 해당 워크플로우를 끊지 않고 자연스럽게 이어주는지가 핵심 판단 기준이 된다.GitHub Actions는 PR 화면 내부에서 빌드 확인부터 로그 분석까지 가능해개발 흐름이 단일 UI 내에서 완결된다.
반면 Jenkins와 CircleCI는 외부 UI 이동이 필요하며,GitLab CI/CD는 미러링 기반의 이중 관리 구조가 요구된다.
따라서 개발 워크플로우 연속성 측면에서는 GitHub Actions가 가장 적합한 선택지로 판단된다.
## 3.4 운영 효율성

### GitHub Actions

- 인프라 구축 자체가 불필요함. YAML 파일 작성 즉시 GitHub 인프라에서 빌드 시작.
- Runner(빌드 머신)의 OS 업데이트, 보안 패치, 성능 튜닝을 GitHub이 전담함.
- 별도의 계정 관리나 서버 접속 권한 설정 없이 기존 GitHub Org 권한을 그대로 계승함.

**요금제별 비공개 저장소(Private) 제공량**
요금제 (Plan) | 월간 무료 실행 시간 (Minutes) | 기본 스토리지 (Storage) | 월 요금 (사용자당)
-- | -- | -- | --
Free (개인/조직) | 2,000분 | 500 MB | 무료 ($0)
Pro (개인용) | 3,000분 | 1 GB | $4
Team (조직용) | 3,000분 | 2 GB | $4
Enterprise | 50,000분 | 50 GB | $21


<!-- notionvc: 20192550-4f0a-4643-8b24-b358a67cacb3 -->
**아티팩트(Artifacts) 및 스토리지 규정**
구분 | 주요 내용 | 비고
-- | -- | --
보관 기간 (Retention) | 기본 90일 (1일~90일 사이 설정 가능) | 보관 기간이 지날 때까지 용량 차지함
초과 비용 | $0.25 / GB / 월 | 무료 할당량(500MB) 초과 시 발생
합산 방식 | 아티팩트 + 빌드 로그 + 캐시 용량 전체 합산 | 전체 합산이 500MB를 넘지 않아야 함
공유 범위 | 계정 내의 모든 비공개 저장소가 용량 공유 | 한 프로젝트에서 많이 쓰면 다른 쪽도 영향


<!-- notionvc: 4cabbd7f-3d20-4ae4-8f96-8c85c8b7da67 -->
- **출처:** [(https://github.com/pricing)](https://github.com/pricing) 및 (https://docs.github.com/en/actions/using-github-hosted-runners)

### Jenkins

- 서버 할당, Java 설치, Jenkins 패키지 관리, 방화벽 설정 등 초기 공수가 매우 큼.
- 수백 개의 플러그인 간 버전 충돌 및 보안 업데이트를 관리자가 수동으로 체크해야 함.
- 빌드 시 발생하는 CPU/RAM 부하가 서버 전체에 미치는 영향을 직접 모니터링하고 조절해야 함.
- GitHub과 서버 간의 통신(Webhook)이 끊기면 직접 로그를 뒤져 수동으로 복구해야 함.
- **출처:** [[Jenkins 공식 관리자 가이드](https://www.jenkins.io/doc/book/managing/)]

### GitLab CI/CD

- GitHub 소스를 GitLab으로 실시간 복제(Mirroring)하는 상태를 지속적으로 감시해야 함.
- 빌드를 수행할 'Runner'를 직접 등록하거나 GitLab의 공용 Runner 쿼터를 별도로 관리해야 함.
- 이슈는 GitHub, CI는 GitLab으로 관리 도구가 분산됨
- GitHub 접근을 위한 PAT(Personal Access Token)의 만료일을 관리하고 주기적으로 갱신해야 함.

요금제 (Plan) | 월 요금 (사용자당) | 무료 빌드 시간 (Minutes/mo) | 주요 특징 (GitHub 연동 시)
-- | -- | -- | --
Free | $0 | 400분 | 외부 저장소(GitHub) 미러링 지원
Premium | $29 | 10,000분 | 고도화된 보안 스캔, 빠른 코드 리뷰 도구
Ultimate | $99 | 50,000분 | 전사적 보안 대시보드, 규정 준수 관리


<!-- notionvc: 3b10fc08-1556-4767-a2cd-016901b4e4f6 -->
- **출처:** [[GitLab External Repositories 문서](https://docs.gitlab.com/ee/ci/ci_cd_for_external_repos/)]

### CircleCI

- Orbs'라는 패키지 시스템으로 Jenkins보다 설정은 쉽지만, CircleCI 전용 문법 학습이 필요함.
- 빌드 실패 시 GitHub이 아닌 CircleCI 대시보드로 이동해야 하므로 브라우저 탭 관리 및 컨텍스트 스위칭 발생.
- GitHub Org와 CircleCI 계정 간의 연동 권한(OAuth/GitHub App)을 정기적으로 점검해야 함.
- 사용량 기반 결제이므로, 예산을 초과하지 않도록 크레딧 소모량을 주기적으로 모니터링해야 함.

요금제 (Plan) | 월 기본 요금 | 무료 크레딧 (월) | 예상 빌드 시간 (Linux 기준)
-- | -- | -- | --
Free | $0 | 6,000 크레딧 | 약 600분 (Medium 사양)
Performance | $15 ~ | 30,000 크레딧+ | 팀 규모에 따른 동적 확장 가능
Scale | $2,000 ~ | 별도 협의 | 대규모 엔터프라이즈용 보안/관리


<!-- notionvc: 6f6ed769-9302-418a-8672-95873e6fb879 -->
- **출처:** [[CircleCI 공식 Orbs 레지스트리](https://circleci.com/developer/orbs)] 및 [[GitHub Integration 설정 가이드](https://www.google.com/search?q=https://circleci.com/docs/github-integration/)]

운영 효율성 관점에서 가장 중요한 기준은 CI 인프라 자체를 운영·관리하는 데 소요되는 추가 비용을 최소화하는 것이다.
GitHub Actions는 별도의 서버 구축이나 유지보수가 필요 없고, Runner 운영·보안 패치·권한 관리까지 GitHub가 전담하여 관리 부담이 거의 없다.
Jenkins는 높은 자유도를 제공하는 대신 서버 관리, 플러그인 충돌, 자원 모니터링 등 지속적인 운영 공수가 요구된다.
GitLab CI/CD는 GitHub를 유지할 경우 미러링 상태, Runner 관리, PAT 갱신 등 이중 관리 포인트가 발생한다.
CircleCI는 SaaS 형태로 운영은 편리하지만 외부 대시보드 관리와 사용량 기반 비용 모니터링이 필요해 완전한 무관리 환경은 아니다.

### 최종 CI 도구 산정 근거

운영 효율성과 개발 워크플로우 연속성 두 관점을 종합할 때, 본 프로젝트의 현재 제약 조건과 목표에 가장 부합하는 CI 도구는 GitHub Actions로 판단된다. GitHub Actions는 별도의 CI 인프라 구축·운영 없이도 안정적인 파이프라인을 제공하여, 제한된 인력 환경에서 운영 부담을 최소화한다. 또한 PR 기반 개발 흐름을 GitHub UI 내에서 완결시켜 개발·리뷰·빌드 과정의 단절을 발생시키지 않는다. 다만 향후 서비스 규모 확장이나 파이프라인의 복잡도가 증가할 경우, 보다 높은 커스터마이징 자유도를 제공하는 Jenkins로의 전환 또는 병행 운용 가능성도 열어두고 있다.

#### CI 파이프라인 트리거 조건
- **main 브랜치** push 시: 전체 빌드 + 테스트 + 정적 분석 + 산출물 저장
- **Pull Request** 생성/업데이트 시: 동일한 검증 프로세스 (병합 전 품질 게이트)
- **feature/* 브랜치** push 시: 빌드 + 테스트만 수행 (경량 검증)

---

### **4. CI Pipeline Design (파이프라인 설계)**

#### 파이프라인 플로우 다이어그램

```mermaid
graph TB
  %% 스타일 정의 (깔끔한 파스텔 톤)
  classDef startNode fill:#e1f5ff,stroke:#339af0,stroke-width:2px,rx:5,ry:5;
  classDef triggerNode fill:#fff4e6,stroke:#fcc419,stroke-width:2px,rx:5,ry:5;
  classDef stageNode fill:#fff,stroke:#ced4da,stroke-width:1px,rx:5,ry:5;
  classDef futureNode fill:#f8f9fa,stroke:#adb5bd,stroke-width:1px,stroke-dasharray: 5 5,color:#868e96;

  %% 시작점 및 트리거
  A[Developer Push/PR]:::startNode --> B{Trigger Condition}:::triggerNode

  %% 분기
  B -->|feature branch| LightStart
  B -->|PR or Main| FullStart

  %% --------------------------
  %% Light Pipeline (Feature - Fast)
  %% --------------------------
  subgraph LightPipeline [Light Pipeline - Fast]
    direction TB
    LightStart[Stage 1<br/>Code Checkout]:::stageNode
    D2[Stage 2<br/>Dep Install]:::stageNode
    D3[Stage 3<br/>Quality Gate]:::stageNode
    D4[Stage 4<br/>Build]:::stageNode
    D5[Stage 5<br/>Test]:::stageNode
    D6[Stage 7<br/>Noti - Discord]:::stageNode

    LightStart --> D2 --> D3 --> D4 --> D5 --> D6
  end

  %% --------------------------
  %% Full Pipeline (Initial Big Bang)
  %% --------------------------
  subgraph FullPipeline [Full Pipeline - Initial Big Bang]
    direction TB
    FullStart[Stage 1<br/>Code Checkout]:::stageNode
    C2[Stage 2<br/>Dep Install]:::stageNode
    C3[Stage 3<br/>Quality Gate]:::stageNode
    
    FullStart --> C2 --> C3

    %% 병렬 빌드 구간 (서브그래프로 묶어서 정렬)
    subgraph BuildStage [Stage 4 - Build]
      direction TB
      C4B[Backend Build<br/>Gradle build -x test]:::stageNode
      C4F[Frontend Build<br/>npm run build]:::stageNode
    end
    
    C3 --> C4B
    C3 --> C4F

    %% 병렬 테스트 구간
    subgraph TestStage [Stage 5 - Test]
      direction TB
      C5B[Backend Unit Tests<br/>+ Coverage]:::stageNode
      C5F[Frontend Unit Tests<br/>+ Coverage]:::stageNode
    end

    C4B --> C5B
    C4F --> C5F

    %% 아티팩트 및 알림
    C6[Stage 6<br/>Artifact Storage]:::stageNode
    C7[Stage 7<br/>Noti - Discord]:::stageNode

    C5B --> C6
    C5F --> C6
    C6 --> C7
  end

  %% --------------------------
  %% Future Expansion
  %% --------------------------
  subgraph Future [Future Expansion - Optional]
    direction TB
    F1[Parallelize: Quality Gate & Builds]:::futureNode
    F2[Add Sonar Analysis]:::futureNode
    F3[Add Security Scans SAST/SCA]:::futureNode
    F4[Artifact Promotion]:::futureNode
  end

  %% 미래 확장 연결 (점선)
  C7 -.-> F1

  %% 전체 영역 색상
  style LightPipeline fill:#f4fce3,stroke:#74b816,stroke-width:2px
  style FullPipeline fill:#e6f7ff,stroke:#339af0,stroke-width:2px
  style Future fill:#f8f9fa,stroke:#adb5bd,stroke-width:1px,stroke-dasharray: 5 5
  style BuildStage fill:#fff,stroke:none
  style TestStage fill:#fff,stroke:none
```

#### 파이프라인 단계 (Stages)

```
	1. Code Checkout (코드 체크아웃)
      ↓
  2. Dependency Installation (의존성 설치)
      ↓
  3. Quality Gate (빠른 품질 체크) - ESLint, Prettier check, Checkstyle, Typecheck optional
      ↓
  4. Build (빌드) - Backend & Frontend 병렬 실행
      ↓
  5. Test (테스트) - 단위 테스트 + 커버리지
      ↓
  6. Artifact Storage (산출물 저장) - Backend JAR, Frontend .next/
      ↓
  7. Notification (알림) - 디스코드
```

#### 각 단계별 세부 사항

**Stage 1: Code Checkout**
- Git 레포지토리에서 최신 코드 체크아웃
- PR 빌드일 경우 PR 소스 브랜치 기준으로 체크아웃


**Stage 2: Dependency Installation**
- Backend: Gradle 의존성 설치
	( `./gradlew --no-daemon dependencies` ), 가벼운 확인용, 다운로드가 완전히 보장되진 않을 수 있음
- Frontend: npm 의존성 설치 (`npm ci`)
- AI Server: Poetry 의존성 설치 (`poetry install`)
- 캐싱 전략:
  - Gradle 캐시: `~/.gradle/caches`, `~/.gradle/wrapper`
  - npm 캐시: `~/.npm`
  - Poetry 캐시: `~/.cache/pypoetry`
  - lockfile 기반 캐시 키 사용:
    - Backend: `**/*.gradle*, gradle-wrapper.properties`
    - Frontend: `package-lock.json`
    - AI Server: `poetry.lock`
  - 예상 빌드 시간 단축: 20~40%

Stage 3: Quality Gate (빠른 품질 체크)
- 목적: "빌드/테스트 전에 빨리 실패시키기"로 CI 낭비 최소화
- Backend
	- Checkstyle
	- 명령어 예시: `./gradlew checkstyleMain checkstyleTest --no-daemon`

-	Frontend
	- ESLint
	  - 명령어 예시: npm run lint
	-	Prettier 검사(수정 금지)
	  -	명령어 예시: `npm run format:check`
	-	TypeScript 타입체크(빌드 전에 명시적으로 돌리고 싶을 때)
	-	명령어 예시: `npm run typecheck`

- AI Server
	- Ruff (Python Linter)
	  - 명령어 예시: `poetry run ruff check .`
	- Black (Code Formatter 검사)
	  - 명령어 예시: `poetry run black --check .`
	- MyPy (타입 체크)
	  - 명령어 예시: `poetry run mypy .`

- 실패 조건: 하나라도 실패 시 파이프라인 중단
- 로컬 정책(권장)
	-	포맷/기본 린트는 pre-commit에서 자동 수정
	-	CI에서는 "검사만" 수행


**Stage 4: Build**
- **Backend**: Spring Boot 애플리케이션 빌드
  - 명령어: `./gradlew build --no-daemon -x test`
  - 빌드 성공 조건: 컴파일 에러 없음
  - 산출물: `build/libs/*.jar`
- **Frontend**: Next.js 애플리케이션 빌드
  - 명령어: `npm run build`
  - 빌드 성공 조건: 빌드 실패 없음(타입/번들 오류 포함)
  - 산출물: `.next/` 디렉토리
- **AI Server**: FastAPI 애플리케이션 검증
  - 명령어: `poetry run python -m py_compile app/main.py`
  - 빌드 성공 조건: Python 문법 오류 없음
  - 참고: FastAPI는 인터프리터 언어이므로 별도 빌드 산출물 없음

**Stage 5: Test(단위 테스트 + 커버리지)**
- **단위 테스트 (Unit Test)**:
  - Backend: `./gradlew test --no-daemon` (JUnit 5)
  - Frontend: `npm test` (Jest)
  - AI Server: `poetry run pytest --cov=app --cov-report=xml` (Pytest + Coverage)
- **통합 테스트 (Integration Test)**: 초기 빅뱅 단계에서는 mvp이후 단계에서 추가 예정
- **테스트 커버리지 목표**:
  - MVP 단계: 40% 이상 (점진적 증가)
  - 장기 목표: 60% 이상
- **실패 조건**: 하나라도 테스트 실패 시 파이프라인 중단
- **테스트 결과 리포트**: GitHub Actions Summary에 표시


**Stage 6: Artifact Storage (산출물 저장)**
- 저장 대상
	-	Backend JAR: build/libs/*.jar
	-	Frontend 빌드 결과: .next/
	-	AI Server: 소스 코드 스냅샷 (ai-server/)
- 저장 위치
	-	GitHub Actions Artifacts
-	보관 기간 (빅뱅 MVP 최적화)
	-	main 브랜치: 7일 (주 1-2회 배포로 충분)
  - PR/feature 브랜치: 업로드 안 함 (무료 티어 스토리지 절약)
- Artifact 명명 규칙
  - 커밋 SHA 포함: `{service}-{type}-{sha}`
  - 예: `backend-jar-abc1234`, `frontend-build-def5678`
-	용도
	-	초기: 배포 실패 시 원인 분석/재현
	-	이후: CD 파이프라인에서 동일 산출물로 배포
  - 목적: 배포 실패 시 '최근 성공 산출물'로 복구 가능하도록 제공

**Stage 7: Notification (알림)**
- 빌드 성공/실패 알림
- 알림 채널: 디스코드(팀 개발 채널)
- 알림 내용
	- 상태: Success/Failure
	-	대상: 브랜치/PR 번호
	-	커밋 정보: 작성자, 커밋 메시지, 커밋 해시
	-	실패 단계: 어느 Stage에서 실패했는지
	-	로그/런 링크: GitHub Actions Run 링크
	-	소요 시간: 총 실행 시간 및 주요 구간

---

### **5. Rationale (왜 이 선택이 합리적인가)**

#### ① 배포 안정성 향상 (Deployment Stability)
- 배포 전 자동화된 검증으로 프로덕션 장애 사전 방지
- 환경 차이로 인한 "내 컴퓨터에서는 되는데" 문제 해결

#### ② 개발 생산성 증대 (Development Productivity)
- 수동 빌드/테스트 시간 절약 → 기능 개발에 집중
- PR 단계에서 자동 검증으로 코드 리뷰 효율성 향상

#### ③ 코드 품질 일관성 (Code Quality Consistency)
- 정적 분석 도구로 일관된 코딩 스타일 유지
- 테스트 커버리지 측정으로 품질 지표 가시화

#### ④ 빠른 피드백 루프 (Fast Feedback Loop)
- 코드 푸시 후 8~10분 이내 빌드 결과 확인
- 문제 발견 → 수정 사이클 단축
- PR 단계에서 즉각적인 피드백으로 배포 전 품질 확보

#### ⑤ 점진적 도입 전략 (Incremental Adoption)
- CI 도입이 CD(지속적 배포)로의 자연스러운 전환 기반 마련
- 현재 Big Bang 배포 방식 유지하면서 통합 품질만 개선

---

### **6. Trade-offs (우리가 인지한 한계)**

- **초기 설정 비용**: CI 파이프라인 구축에 3~5일 소요 예상
  - Phase 1 완료까지 약 3일 (기본 빌드 + 테스트)
  - 전체 파이프라인 완성까지 4주 계획
- **빌드 시간 추가**: 자동화된 검증으로 피드백 시간 증가
  - 예상: 8~10분/회 (캐싱 적용 시)
  - 수동 검증 대비 시간 추가되나, 병렬 작업 가능으로 실질적 생산성 향상
- **학습 곡선**: 팀원들의 GitHub Actions YAML 문법 학습 필요
  - 예상 학습 시간: 2~3시간 (문서화 및 예제 제공)
- **무료 티어 제약**:
  - Private 레포지토리: 월 2,000분
  - 현재 예상 사용량: 월 80 ~ 160분 (주 1 ~ 2회 배포 × 8 ~ 10분)
  - 배포 빈도 증가 시 (주 5회 이상) 유료 전환 필요 ($0.008/분)
  - 월 2,000분 초과 시 추가 비용: 약 $10~20/월 예상

> ⚠️ 본 결정은
>
>
> **장기적 개발 효율성을 위한 선제적 투자**
>

---

### **8. Success Metrics (성공 지표)**

CI 도입 효과를 측정하기 위한 지표:

| 지표 | 현재 (CI 도입 전) | 목표 (CI 도입 후) | 측정 방법 |
| --- | --- | --- | --- |
| 배포 실패율 | 미측정 (추정 20~30%) | < 5% | GitHub 배포 로그 분석 |
| 버그 발견 시점 | 배포 후 (사용자 리포트) | PR 단계 | 테스트 실패 시점 추적 |
| 수동 빌드 검증 시간 | 15~20분/배포 | 0분 (자동화) | 개발자 작업 시간 측정 |
| 코드 리뷰 소요 시간 | 평균 2시간 | 평균 1시간 | PR 생성~병합 시간 |
| 빌드 성공률 | - | > 95% | GitHub Actions 통계 |

---

### **9. Validation Plan (검증 계획)**

- **파일럿 테스트**: 먼저 한 레포지토리(Backend 또는 Frontend)에 적용 후 효과 측정
- **팀 피드백 수집**: 2주간 사용 후 불편사항 및 개선점 수렴
- **점진적 확대**: 검증 완료 후 전체 레포지토리에 적용

---

### **10. Impact (기대 효과)**

- **개발자 경험 개선**: 수동 작업 감소로 인한 생산성 향상
- **코드 품질 향상**: 자동화된 검증으로 일관된 품질 유지
- **배포 신뢰도 증가**: 사전 검증으로 프로덕션 장애 감소
- **팀 협업 강화**: PR 단계에서 명확한 품질 기준 제시

---

### **11. Review Trigger (재검토 조건)**

아래 중 하나라도 충족 시 본 ADR 재검토:

**정량적 기준**:
- CI 빌드 시간이 15분을 초과하여 개발 흐름 방해
- 무료 티어 빌드 시간 소진으로 인한 비용 발생 (월 $20 이상)
- 테스트 실패율이 50% 이상 지속 (테스트 신뢰성 문제)
- 주 배포 빈도가 5회 이상으로 증가

**정성적 기준**:
- CD(지속적 배포) 도입 논의 시작
- 팀원 다수가 CI 파이프라인 개선 요청
- 새로운 CI 도구로의 마이그레이션 필요성 대두

---

### **12. Next Step (후속 계획)**

- ADR-003: CD(지속적 배포) 도입 검토

---

### **13. Configuration Specifications (설정 명세)**

#### CI 설정 파일 위치
- **파일명**: `.github/workflows/ci.yml`
- **레포지토리 경로**: `<repository-root>/.github/workflows/ci.yml`

#### MVP 단계 최적화 적용 사항

다음 개선사항들을 빅뱅 MVP 환경에 맞춰 적용했습니다:

**1. 중복 실행 방지 (concurrency)**
- PR 수정 시 이전 빌드를 자동 취소하여 무료 티어 2,000분 절약
- 예상 절감: 30-40% 빌드 시간 감소
- MVP 적합도: ⭐⭐⭐⭐⭐

**2. Working Directory 설정**
- `cd` 명령어 반복 제거로 가독성 향상 및 실수 방지
- 모든 step에서 자동으로 해당 디렉토리에서 실행
- MVP 적합도: ⭐⭐⭐⭐⭐

**3. PR HEAD SHA 체크아웃**
- PR의 실제 커밋을 체크아웃하여 정확한 테스트 보장
- 머지 커밋이 아닌 개발자가 작성한 실제 코드 검증
- MVP 적합도: ⭐⭐⭐⭐

**4. Artifact 정책 최적화**
- 보관 기간: 30일 → 7일 (빅뱅은 주 1-2회 배포로 충분)
- PR/Feature 브랜치: 업로드 안 함 (스토리지 절약)
- main 브랜치만 업로드하여 무료 500MB 한도 효율적 사용
- 이름에 커밋 SHA 포함하여 추적성 향상
- MVP 적합도: ⭐⭐⭐⭐⭐

**5. Node.js 버전 업그레이드**
- 18 → 20 (LTS 최신 버전, 18은 2025년 4월 EOL)
- MVP 적합도: ⭐⭐⭐⭐

**6. Discord 알림 개선**
- 실패 시 GitHub Actions Run 링크 직접 포함
- 빠른 문제 확인 및 디버깅 가능
- MVP 적합도: ⭐⭐⭐⭐

**보류 사항**
- **Artifact 자동 정리**: 주 1-2회 배포로 artifact 생성량 적어 현 단계에서는 불필요
- **Build + Test 통합**: Quality Gate는 유지 (빠른 실패 전략 중요)

---

#### 핵심 설정: Backend CI

```yaml
name: Backend CI

on:
  push:
    branches: [ main ]
    paths:
      - 'backend/**'
      - '.github/workflows/backend-ci.yml'
  pull_request:
    branches: [ main ]
    paths:
      - 'backend/**'

# 중복 실행 방지 (PR 수정 시 이전 빌드 취소로 무료 티어 절약)
concurrency:
  group: backend-ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  build-and-test:
    runs-on: ubuntu-latest

    # working directory 설정으로 cd 반복 제거
    defaults:
      run:
        working-directory: backend

    steps:
      # Stage 1: Code Checkout (PR의 실제 커밋 체크아웃)
      - name: Checkout code
        uses: actions/checkout@v4
        with:
          ref: ${{ github.event.pull_request.head.sha || github.sha }}

      # Stage 2: Setup Java & Gradle Cache
      - name: Set up JDK 21
        uses: actions/setup-java@v4
        with:
          java-version: '21'
          distribution: 'temurin'
          cache: 'gradle'

      - name: Grant execute permission for gradlew
        run: chmod +x ./gradlew

      - name: Install dependencies
        run: ./gradlew --no-daemon dependencies

      # Stage 3: Quality Gate (빠른 품질 체크)
      - name: Run Checkstyle
        run: ./gradlew checkstyleMain checkstyleTest --no-daemon

      # Stage 4: Build
      - name: Build with Gradle
        run: ./gradlew build --no-daemon -x test

      # Stage 5: Test
      - name: Run tests
        run: ./gradlew test --no-daemon

      - name: Publish test results
        uses: EnricoMi/publish-unit-test-result-action@v2
        if: always()
        with:
          files: backend/build/test-results/**/*.xml

      # Stage 6: Upload Artifacts (main 브랜치만, 7일 보관)
      - name: Upload JAR artifact
        if: success() && github.ref == 'refs/heads/main'
        uses: actions/upload-artifact@v4
        with:
          name: backend-jar-${{ github.sha }}
          path: backend/build/libs/*.jar
          retention-days: 7

      # Stage 7: Notification (Discord)
      - name: Notify Discord on failure
        if: failure()
        uses: sarisia/actions-status-discord@v1
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK }}
          status: failure
          title: "Backend CI Failed"
          description: "Check: ${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}"
```

#### 핵심 설정: Frontend CI

```yaml
name: Frontend CI

on:
  push:
    branches: [ main ]
    paths:
      - 'frontend/**'
      - '.github/workflows/frontend-ci.yml'
  pull_request:
    branches: [ main ]
    paths:
      - 'frontend/**'

# 중복 실행 방지 (PR 수정 시 이전 빌드 취소로 무료 티어 절약)
concurrency:
  group: frontend-ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  build-and-test:
    runs-on: ubuntu-latest

    # working directory 설정으로 cd 반복 제거
    defaults:
      run:
        working-directory: frontend

    steps:
      # Stage 1: Code Checkout (PR의 실제 커밋 체크아웃)
      - name: Checkout code
        uses: actions/checkout@v4
        with:
          ref: ${{ github.event.pull_request.head.sha || github.sha }}

      # Stage 2: Setup Node & Install Dependencies
      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
          cache-dependency-path: frontend/package-lock.json

      - name: Install dependencies
        run: npm ci

      # Stage 3: Quality Gate (빠른 품질 체크)
      - name: Run ESLint
        run: npm run lint

      - name: Check Prettier formatting
        run: npm run format:check

      - name: TypeScript type check
        run: npm run typecheck

      # Stage 4: Build
      - name: Build Next.js app
        run: npm run build
        env:
          NODE_ENV: production

      # Stage 5: Test
      - name: Run tests
        run: npm test -- --coverage

      - name: Upload coverage reports
        uses: codecov/codecov-action@v3
        with:
          files: frontend/coverage/lcov.info
          flags: frontend

      # Stage 6: Upload Artifacts (main 브랜치만, 7일 보관)
      - name: Upload build artifacts
        if: success() && github.ref == 'refs/heads/main'
        uses: actions/upload-artifact@v4
        with:
          name: frontend-build-${{ github.sha }}
          path: frontend/.next/
          retention-days: 7

      # Stage 7: Notification
      - name: Notify Discord on failure
        if: failure()
        uses: sarisia/actions-status-discord@v1
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK }}
          status: failure
          title: "Frontend CI Failed"
          description: "Check: ${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}"
```

#### 핵심 설정: AI Server CI

```yaml
name: AI Server CI

on:
  push:
    branches: [ main ]
    paths:
      - 'ai-server/**'
      - '.github/workflows/ai-server-ci.yml'
  pull_request:
    branches: [ main ]
    paths:
      - 'ai-server/**'

# 중복 실행 방지
concurrency:
  group: ai-server-ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  build-and-test:
    runs-on: ubuntu-latest

    # working directory 설정으로 cd 반복 제거
    defaults:
      run:
        working-directory: ai-server

    steps:
      # Stage 1: Code Checkout (PR의 실제 커밋 체크아웃)
      - name: Checkout code
        uses: actions/checkout@v4
        with:
          ref: ${{ github.event.pull_request.head.sha || github.sha }}

      # Stage 2: Setup Python & Poetry
      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'

      - name: Install Poetry
        uses: snok/install-poetry@v1
        with:
          version: '1.7.1'
          virtualenvs-create: true
          virtualenvs-in-project: true

      - name: Load cached venv
        id: cached-poetry-dependencies
        uses: actions/cache@v4
        with:
          path: ai-server/.venv
          key: venv-${{ runner.os }}-${{ hashFiles('**/poetry.lock') }}

      - name: Install dependencies
        if: steps.cached-poetry-dependencies.outputs.cache-hit != 'true'
        run: poetry install --no-interaction --no-root

      - name: Install project
        run: poetry install --no-interaction

      # Stage 3: Quality Gate (빠른 품질 체크)
      - name: Run Ruff (Linter)
        run: poetry run ruff check .

      - name: Run Black (Format Check)
        run: poetry run black --check .

      - name: Run MyPy (Type Check)
        run: poetry run mypy .
        continue-on-error: true  # 초기 단계에서는 경고만

      # Stage 4: Build (Syntax Check)
      - name: Python syntax check
        run: poetry run python -m py_compile app/main.py

      # Stage 5: Test
      - name: Run tests with coverage
        run: poetry run pytest --cov=app --cov-report=xml --cov-report=term

      - name: Upload coverage reports
        uses: codecov/codecov-action@v3
        with:
          files: ai-server/coverage.xml
          flags: ai-server

      # Stage 6: Upload Artifacts (main 브랜치만, 7일 보관)
      - name: Upload source snapshot
        if: success() && github.ref == 'refs/heads/main'
        uses: actions/upload-artifact@v4
        with:
          name: ai-server-snapshot-${{ github.sha }}
          path: |
            ai-server/app/
            ai-server/pyproject.toml
            ai-server/poetry.lock
          retention-days: 7

      # Stage 7: Notification
      - name: Notify Discord on failure
        if: failure()
        uses: sarisia/actions-status-discord@v1
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK }}
          status: failure
          title: "AI Server CI Failed"
          description: "Check: ${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}"
```

#### 환경 변수 및 시크릿 관리

**GitHub Secrets 설정 필요 항목**:
- `DISCORD_WEBHOOK`: 디스코드 웹훅 URL (알림용)

**설정 방법**:
1. GitHub Repository → Settings → Secrets and variables → Actions
2. "New repository secret" 클릭
3. Name과 Value 입력 후 저장

**환경 변수 (공개 가능)**:
```yaml
env:
  NODE_ENV: production
  JAVA_VERSION: '21'
  NODE_VERSION: '20'
  PYTHON_VERSION: '3.11'
```

---

### **Related Documents**

- 👉 **[ADR-001: Big Bang 배포 전략](./ADR-001-Big-Bang.md)**