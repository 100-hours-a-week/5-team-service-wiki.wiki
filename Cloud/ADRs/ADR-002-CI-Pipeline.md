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
  - Backend: Spring Boot (Java 17), Gradle
  - Frontend: Next.js (React), npm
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

**"GitHub Actions 기반 자동화된 지속적 통합 파이프라인 구축"**

#### CI 도구 선택
**GitHub Action**

## CI 도구 선정 기준

1. **운영 효율성**
    
    CI 인프라 자체의 구축·운영·유지보수에 소요되는 관리 비용을 최소화하고, 엔지니어링 리소스를 서비스 개발과 아키텍처 개선에 집중할 수 있어야 한다.
    
2. **개발 워크플로우 연속성**
    
    코드 저장소 및 협업 도구와 단절 없이 연동되어, 개발·리뷰·배포 과정이 하나의 일관된 흐름으로 유지될 수 있어야 한다.
    
3. **보안성 및 자격 증명 관리 방식**
    
    고정된 클라우드 자격 증명 노출 위험을 최소화하고,보안적인 사고 가능성을 구조적으로 줄일 수 있어야 한다.
    
4. **구축 속도 및 확장성**
    
    초기 파이프라인을 신속하게 구성할 수 있으며, 프로젝트 규모 확장 시에도 유연하게 기능을 추가·확장할 수 있어야 한다.

## CI 도구 서비스의 주요 특징


구분 | GitHub Actions | Jenkins | GitLab CI/CD
-- | -- | -- | --
운영 방식 | Managed (완전 관리형) | Self-hosted (직접 구축) | 사용자 관리 또는 Managed
인프라 공수 | Serverless 형태 | 서버 유지보수 필수 | 설치 및 관리 필요
인증 보안 | OIDC (ID 기반 임시 권한) | Secret Key (고정 키 관리) | 환경 변수 기반
GitHub 통합 | 네이티브 (PR/이벤트 연동) | 별도 플러그인 연동 필요 | 저장소 이전 필수 
리소스 비용 | 사용량 기반 (서버 불필요) | 상시 인스턴스 비용 발생 | 인스턴스 혹은 플랜 비용


## github action을 사용했을 때 얻을 수 있는 점들

- **인프라 운영 부담 제거:**
  - GitHub Actions는 별도의 CI 서버를 직접 구축·운영해야 하는 Jenkins와 달리 관리형(Serverless) CI 환경을 제공한다.
  - 지금 단일 인스턴스로 빅뱅 배포를 하고 있기 때문에 메모리 관리가 타이트한 상황에서 많은 메모리 용량을 차지 하는 jenkins까지 서버로 띄운다면은 운영의 어려움을 겪을 수 있다. 
  - 표 [jenkins 메모리 사용량]

    상태 | 최소 권장 | 실무 권장 (Small) | 비고
    -- | -- | -- | --
    유휴 상태 (Idle) | 약 512MB ~ 1GB | 1GB 이상 | JVM 기본 할당량 및 플러그인 로드용
    빌드 실행 시 (Active) | 1.5GB ~ 2GB | 4GB 이상 | Next.js 빌드, Gradle/Maven 빌드 시 급증

  - CI 서버 운영, OS 업데이트, 플러그인 관리가 필수적인 Jenkins 대비 인프라 관리 포인트를 제거함으로써 엔지니어링 리소스를 아키텍처 개선과 서비스 안정화에 집중할 수 있다.

- **개발 흐름과의 자연스러운 통합:**
  - PR(Pull Request) 기반 개발 흐름에서는 GitHub Actions가 GitHub 저장소와 결합되어 있다
  - Jenkins는 외부 CI 대시보드를 병행해야 하고, GitLab CI/CD는 GitLab 중심 워크플로우에 최적화되어 있어 현재 GitHub 기반 개발 프로세스에서는 GitHub Actions가 가장 자연스럽다.


- **보안 모델의 구조적 우위:**
  - CI 서버에 클라우드 자격 증명을 저장해야 하는 Jenkins 환경과 비교했을 때, GitHub Actions는 OIDC 기반 임시 토큰 인증을 기본 지원한다.
  - 이를 통해 고정된 Access Key 관리 없이도 안전한 클라우드 접근이 가능하며,서버 침해 시 자격 증명이 함께 노출될 수 있는 구조적 위험을 제거한다.

## github action을 사용했을 때 한계와 리스크 및 대응
- **소스 코드 저장소 종속성:**
  - 한계 및 리스크 : GitHub Actions는 GitHub 저장소에 종속되어 있으며, SCM을 GitLab 등으로 이전할 경우 기존 CI 파이프라인을 재사용할 수 없다.
  - 다른 도구 사용의 이점 : Jenkins는 GitHub, GitLab, Bitbucket, SVN 등 다양한 SCM을 하나의 CI로 통합할 수 있다.
  - 대응 전략 : 본 프로젝트는 GitHub 기반 단일 저장소 운영을 전제로 하므로 SCM 종속성은 수용 가능한 한계로 판단하였다.

- **폐쇄망 및 에어갭 환경 대응:**
  - 한계 및 리스크 : GitHub Actions는 Control Plane이 GitHub 클라우드에 존재하므로 완전 폐쇄망 환경에서는 사용이 불가능하다.
  - 다른 도구 사용의 이점 : Jenkins/GitLab CI는 인터넷이 차단된 환경에서도 운영이 가능하다.
  - 대응 전략 : 본 프로젝트는 퍼블릭 클라우드 환경을 전제로 하므로 폐쇄망 미지원은 고려 대상에서 제외하였다.

- **파이프라인 로직 표현력:**
  - 한계 및 리스크 : YAML 기반 파이프라인은 복잡한 조건 분기나 동적 로직 구현에 한계가 있다.
  - 다른 도구 사용의 이점 : Jenkins는 Groovy 기반으로 복잡한 파이프라인 로직을 코드 수준에서 제어할 수 있다.
  - 대응 전략 : 본 프로젝트의 CI 흐름은 단순한 빌드·테스트·배포 구조이므로 YAML 기반 GitHub Actions로 충분하다고 판단하였다.

- **서비스 가용성 의존도:**
  - 한계 및 리스크 : GitHub Actions는 GitHub 플랫폼에 종속된 SaaS CI 도구로, GitHub 자체 장애 발생 시 CI/CD 파이프라인 전체가 중단되어 긴급 배포가 불가능한 리스크가 존재한다.
  - 다른 도구 사용의 이점 : Jenkins 및 GitLab CI는 자체 인프라(On-premise 또는 클라우드)에 CI 서버를 직접 운영할 수 있어, 외부 플랫폼 장애와 무관하게 배포 파이프라인의 가용성을 독립적으로 유지할 수 있다.
  - 대응 전략 : 본 프로젝트에서는 GitHub Actions 장애 상황을 대비하여,CI/CD 파이프라인을 우회해 운영 서버에 직접 배포할 수 있는
긴급 수동 배포 가이드 및 스크립트를 별도로 관리한다. 이를 통해 CI 도구 장애 시에도 서비스 복구가 가능하도록 한다.

## github action채택 최종 근거
- 리소스 최적화: 현재 운영 서버의 메모리 제약 상황에서 Jenkins와 같은 무거운 자가 관리형(Self-hosted) CI 도구는 서비스 안정성을 저해하는 리스크가 됩니다.
- 보안 및 신뢰성: OIDC 기반 인증을 통해 Access Key 노출 위험을 원천 차단함으로써, 보안 운영 부담 없이 안전한 배포 환경을 구축할 수 있습니다.
- 성장성: 추후 프로젝트 규모가 커지더라도 GitHub Actions의 다양한 Marketplace 액션과 확장 기능을 통해 유연하게 대응 가능하며, 관리 포인트가 늘어나지 않는다는 점이 가장 큰 이점입니다.

**우리 팀의 현재 기술 부채를 최소화하고 개발 본연의 업무에 집중하기 위해 GitHub Actions를 표준 CI 도구로 채택했다.**


#### CI 파이프라인 트리거 조건
- **main 브랜치** push 시: 전체 빌드 + 테스트 + 정적 분석 + 산출물 저장
- **Pull Request** 생성/업데이트 시: 동일한 검증 프로세스 (병합 전 품질 게이트)
- **feature/* 브랜치** push 시: 빌드 + 테스트만 수행 (경량 검증)

---

### **4. CI Pipeline Design (파이프라인 설계)**

#### 파이프라인 플로우 다이어그램

```mermaid
graph TB
    A[Developer Push/PR] --> B{Trigger Condition}
    B -->|main branch| C[Full Pipeline]
    B -->|PR to main| C
    B -->|feature branch| D[Light Pipeline]

    C --> E[Code Checkout]
    E --> F[Setup Environment]
    F --> G1[Backend Build]
    F --> G2[Frontend Build]

    G1 --> H1[Backend Test]
    G2 --> H2[Frontend Test]

    H1 --> I1[Backend Static Analysis]
    H2 --> I2[Frontend Lint/Format]

    I1 --> J1[Upload Backend JAR]
    I2 --> J2[Upload Frontend Build]

    J1 --> K{All Success?}
    J2 --> K

    K -->|Yes| L[Success Notification]
    K -->|No| M[Failure Notification]

    style A fill:#e1f5ff
    style K fill:#fff4e6
    style L fill:#d4edda
    style M fill:#f8d7da
```

#### 파이프라인 단계 (Stages)

```
1. Code Checkout (코드 체크아웃)
   ↓
2. Dependency Installation (의존성 설치)
   ↓
3. Build (빌드) - Backend & Frontend 병렬 실행
   ↓
4. Test (테스트) - 단위 테스트 + 커버리지
   ↓
5. Static Analysis (정적 분석) - Lint, Checkstyle
   ↓
6. Artifact Storage (산출물 저장) - JAR, .next/
   ↓
7. Notification (알림) - 디스코드
```

#### 각 단계별 세부 사항

**Stage 1: Code Checkout**
- Git 레포지토리에서 최신 코드 체크아웃
- 서브모듈이 있을 경우 함께 체크아웃

**Stage 2: Dependency Installation**
- Backend: Gradle 의존성 설치 (`./gradlew build --no-daemon`)
- Frontend: npm 의존성 설치 (`npm ci`)
- 캐싱 전략:
  - Gradle 캐시: `~/.gradle/caches`, `~/.gradle/wrapper`
  - npm 캐시: `~/.npm`
  - 예상 빌드 시간 단축: 30~40%

**Stage 3: Build**
- **Backend**: Spring Boot 애플리케이션 빌드
  - 명령어: `./gradlew build --no-daemon -x test`
  - 빌드 성공 조건: 컴파일 에러 없음
  - 산출물: `build/libs/*.jar`
- **Frontend**: Next.js 애플리케이션 빌드
  - 명령어: `npm run build`
  - 빌드 성공 조건: TypeScript 타입 에러 없음
  - 산출물: `.next/` 디렉토리

**Stage 4: Test**
- **단위 테스트 (Unit Test)**:
  - Backend: `./gradlew test` (JUnit 5)
  - Frontend: `npm test` (Jest)
- **통합 테스트 (Integration Test)**: Phase 2에서 추가 예정
- **테스트 커버리지 목표**:
  - MVP 단계: 40% 이상 (점진적 증가)
  - 장기 목표: 60% 이상
- **실패 조건**: 하나라도 테스트 실패 시 파이프라인 중단
- **테스트 결과 리포트**: GitHub Actions Summary에 표시

**Stage 5: Static Analysis (정적 분석)**
- **코드 스타일 검사**:
  - Backend: Checkstyle (Google Java Style Guide 기반)
  - Frontend: ESLint + Prettier
- **코드 품질 분석**: Phase 3에서 추가 예정 (SonarQube 검토 중)
- **보안 취약점 스캔**: Phase 3에서 추가 예정 (Snyk 또는 OWASP Dependency Check)

**Stage 6: Artifact Storage**
- 빌드 산출물 저장
  - Backend JAR: GitHub Actions Artifacts
  - Frontend 빌드: GitHub Actions Artifacts
- 보관 기간: 30일 (GitHub Actions 기본값)
- 용도: CD 파이프라인 구축 시 활용 (ADR-003)

**Stage 7: Notification**
- 빌드 성공/실패 알림
- 알림 채널: 디스코드 (팀 개발 채널)
- 알림 내용:
  - 빌드 상태 (Success/Failure)
  - 커밋 정보 (작성자, 메시지)
  - 실패 시 로그 링크
  - 소요 시간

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
  - 현재 예상 사용량: 월 80~160분 (주 1~2회 배포 × 8~10분)
  - 배포 빈도 증가 시 (주 5회 이상) 유료 전환 필요 ($0.008/분)
  - 월 2,000분 초과 시 추가 비용: 약 $10~20/월 예상

> ⚠️ 본 결정은
>
>
> **장기적 개발 효율성을 위한 선제적 투자**
>

---

### **7. Implementation Plan (구현 계획)**

#### Phase 1: 기본 CI 파이프라인 구축 (1주차)
- [ ] CI 도구 셋업 및 레포지토리 연동
- [ ] Backend 빌드 자동화
- [ ] Frontend 빌드 자동화
- [ ] 기본 알림 설정 (디스코드/슬랙)

#### Phase 2: 테스트 자동화 (2주차)
- [ ] 단위 테스트 통합
- [ ] 테스트 커버리지 리포트 생성
- [ ] PR 체크 연동 (테스트 통과 시에만 병합 가능)

#### Phase 3: 정적 분석 및 품질 검사 (3주차)
- [ ] 린트 검사 추가
- [ ] 코드 스타일 검사 추가
- [ ] [선택] 보안 취약점 스캔 추가

#### Phase 4: 최적화 및 모니터링 (4주차)
- [ ] 빌드 시간 최적화 (캐싱 전략)
- [ ] 빌드 통계 대시보드 구축
- [ ] 팀 교육 및 문서화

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
- ADR-004: 무중단 배포 전략 수립 (Blue-Green / Rolling Update)

---

### **13. Configuration Specifications (설정 명세)**

#### CI 설정 파일 위치
- **파일명**: `.github/workflows/ci.yml`
- **레포지토리 경로**: `<repository-root>/.github/workflows/ci.yml`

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

jobs:
  build-and-test:
    runs-on: ubuntu-latest

    steps:
      # Stage 1: Code Checkout
      - name: Checkout code
        uses: actions/checkout@v4

      # Stage 2: Setup Java & Gradle Cache
      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'
          cache: 'gradle'

      # Stage 3: Build
      - name: Grant execute permission for gradlew
        run: chmod +x ./backend/gradlew

      - name: Build with Gradle
        run: |
          cd backend
          ./gradlew build --no-daemon -x test

      # Stage 4: Test
      - name: Run tests
        run: |
          cd backend
          ./gradlew test --no-daemon

      - name: Publish test results
        uses: EnricoMi/publish-unit-test-result-action@v2
        if: always()
        with:
          files: backend/build/test-results/**/*.xml

      # Stage 5: Static Analysis (선택사항)
      - name: Run Checkstyle
        run: |
          cd backend
          ./gradlew checkstyleMain checkstyleTest
        continue-on-error: true

      # Stage 6: Upload Artifacts
      - name: Upload JAR artifact
        if: success()
        uses: actions/upload-artifact@v4
        with:
          name: backend-jar
          path: backend/build/libs/*.jar
          retention-days: 30

      # Stage 7: Notification (Discord)
      - name: Notify Discord on failure
        if: failure()
        uses: sarisia/actions-status-discord@v1
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK }}
          status: ${{ job.status }}
          title: "Backend CI Failed"
          description: "Build or tests failed. Check logs for details."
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

jobs:
  build-and-test:
    runs-on: ubuntu-latest

    steps:
      # Stage 1: Code Checkout
      - name: Checkout code
        uses: actions/checkout@v4

      # Stage 2: Setup Node & npm Cache
      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '18'
          cache: 'npm'
          cache-dependency-path: frontend/package-lock.json

      # Stage 2: Install Dependencies
      - name: Install dependencies
        run: |
          cd frontend
          npm ci

      # Stage 3: Build
      - name: Build Next.js app
        run: |
          cd frontend
          npm run build
        env:
          NODE_ENV: production

      # Stage 4: Test
      - name: Run tests
        run: |
          cd frontend
          npm test -- --coverage

      - name: Upload coverage reports
        uses: codecov/codecov-action@v3
        with:
          files: frontend/coverage/lcov.info
          flags: frontend

      # Stage 5: Lint & Format Check
      - name: Run ESLint
        run: |
          cd frontend
          npm run lint

      - name: Check Prettier formatting
        run: |
          cd frontend
          npm run format:check

      # Stage 6: Upload Artifacts
      - name: Upload build artifacts
        if: success()
        uses: actions/upload-artifact@v4
        with:
          name: frontend-build
          path: frontend/.next/
          retention-days: 30

      # Stage 7: Notification
      - name: Notify Discord on failure
        if: failure()
        uses: sarisia/actions-status-discord@v1
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK }}
          status: ${{ job.status }}
          title: "Frontend CI Failed"
```

#### 환경 변수 및 시크릿 관리

**GitHub Secrets 설정 필요 항목**:
- `DISCORD_WEBHOOK`: 디스코드 웹�훅 URL (알림용)
- `CODECOV_TOKEN`: (선택) Codecov 토큰 (커버리지 리포트용)

**설정 방법**:
1. GitHub Repository → Settings → Secrets and variables → Actions
2. "New repository secret" 클릭
3. Name과 Value 입력 후 저장

**환경 변수 (공개 가능)**:
```yaml
env:
  NODE_ENV: production
  JAVA_VERSION: '17'
```

---

### **Related Documents**

- 👉 **[ADR-001: Big Bang 배포 전략](./ADR-001-Big-Bang.md)**
- 👉 **[CI Pipeline 설정 가이드](링크)** (구현 후 작성)
- 👉 **[테스트 작성 가이드](링크)** (필요 시 작성)
