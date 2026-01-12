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

## **📑 목차 (Table of Contents)**

1. [Context (현재 상황과 제약)](#1-context-현재-상황과-제약)
2. [Problem Statement (해결하려는 문제)](#2-problem-statement-해결하려는-문제)
3. [Decision (선택한 방향)](#3-decision-우리가-선택한-방향)
4. [CI Pipeline Design (파이프라인 설계)](#4-ci-pipeline-design-파이프라인-설계)
5. [Rationale (왜 이 선택이 합리적인가)](#5-rationale-왜-이-선택이-합리적인가)
6. [Trade-offs (인지한 한계)](#6-trade-offs-우리가-인지한-한계)
7. [Success Metrics (성공 지표)](#8-success-metrics-성공-지표)
8. [Validation Plan (검증 계획)](#9-validation-plan-검증-계획)
9. [Impact (기대 효과)](#10-impact-기대-효과)
10. [Review Trigger (재검토 조건)](#11-review-trigger-재검토-조건)
11. [Next Step (후속 계획)](#12-next-step-후속-계획)
12. [Configuration Specifications (설정 명세)](#13-configuration-specifications-설정-명세)
13. [Related Documents](#related-documents)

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

### **3. Decision (선택한 방향)**


## 3.1 CI 도구 선정

0. **선정 전제 조건** : 앞서 정의한 '통합 불확실성' 문제를 해결하기 위해, 후보 도구들은 기본적으로 다음 기능을 충족해야 한다.
  - 자동화된 빌드 및 테스트 실행 기능
  - PR 단계에서의 코드 검증 및 상태 리포팅 기능

> 모든 후보군이 위 기본 기능을 충족하기 때문에 우리 팀의 개발 환경과 운영 리소스를 고려하여 다음 우선순위에 따라 최종 도구를 선정한다.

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


## 3.3 개발 워크플로우(Github) 연속성

### 비교 요약 및 특징 요약

| 도구 | GitHub 통합 수준 | 컨텍스트 스위칭 | 추가 설정 필요 | 종합 평가 |
|------|-----------------|----------------|--------------|----------|
| **GitHub Actions** | 네이티브 통합 | ❌ 없음 | ❌ 불필요 | ⭐⭐⭐⭐⭐ |
| **CircleCI** | GitHub App 연동 | ⚠️ 로그 확인 시 | ✅ OAuth 연동 | ⭐⭐⭐⭐ |
| **Jenkins** | Webhook 기반 | ⚠️ 상세 확인 시 | ✅ Plugin + Webhook | ⭐⭐ |
| **GitLab CI/CD** | 미러링 필요 | ⚠️ 상시 이중 관리 | ✅ 미러링 설정 | ⭐⭐ |

도구 | 주요 특징 (GitHub 환경 기준)
-- | --
GitHub Actions | 컨텍스트 스위칭 제로. 별도 로그인이나 외부 사이트 이동 없이 PR 페이지 내에서 빌드 결과 확인, 로그 분석, 재실행이 모두 가능함. 
Jenkins | 도구 간 단절 발생. 빌드 상태 확인을 위해 Jenkins 서버(외부 UI)에 접속해야 함. Webhook 연동이 필수
GitLab CI/CD | 환경 이관 필수. GitHub 저장소를 미러링하거나 GitLab으로 완전히 옮겨야 최상의 경험 가능. 
CircleCI | 준수한 연동성. 외부 서비스임에도 GitHub App 연동이 잘 되어 있어 PR 피드백 속도가 빠름. 


---
### 도구별 상세 분석

#### 1. GitHub Actions (최적)

**워크플로우**
```
코드 작성 → PR 생성 → [GitHub UI 내] CI 결과 확인 → 리뷰 → 머지
```

**핵심 특징**
- PR 타임라인에 빌드 상태 즉시 표시
- 동일 화면에서 로그 조회 및 재실행
- 외부 사이트 이동 불필요

**출처**

- [[About status checks - GitHub Docs](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/collaborating-on-repositories-with-code-quality-features/about-status-checks)](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/collaborating-on-repositories-with-code-quality-features/about-status-checks)

---

#### 2. CircleCI

**워크플로우**
```
코드 작성 → PR 생성 → [GitHub] 상태 확인 → [CircleCI 이동] 로그 분석
```

**특징**
- GitHub App 기반 연동으로 초기 설정 간단
- PR 상태 요약은 GitHub에서 확인 가능
- ⚠️ 상세 로그는 CircleCI 대시보드 이동 필요

**출처**

- [[CircleCI Docs – GitHub App integration guide](https://www.google.com/search?q=https://circleci.com/docs/github-apps/)](https://www.google.com/search?q=https://circleci.com/docs/github-apps/)

---

### 3. Jenkins

**워크플로우**
```
코드 작성 → PR 생성 → [Jenkins UI 이동] 빌드 확인 및 로그 분석
```

**특징**
- Webhook + GitHub Plugin 설정 필수
- ⚠️ 빌드 상세 정보는 Jenkins 서버에서만 확인 가능
- 도구 간 단절로 인한 컨텍스트 스위칭 발생

**출처**

- [[Jenkins GitHub Plugin Documentation](https://plugins.jenkins.io/github/)](https://plugins.jenkins.io/github/)

---

### GitLab CI/CD

**워크플로우**
```
[GitHub] 코드 작성 → [GitLab] 미러링 → [GitLab] CI 실행 → [양쪽] 상태 관리
```

**특징**

- GitHub → GitLab 미러링 설정 필요
- ⚠️ 소스 관리(GitHub)와 CI 관리(GitLab) 분리
- Personal Access Token 관리 부담

**출처**

- [[GitLab Docs – CI/CD for external repositories](https://docs.gitlab.com/ee/ci/ci_cd_for_external_repos/)](https://docs.gitlab.com/ee/ci/ci_cd_for_external_repos/)

---

### 종합 판단

#### 워크플로우 연속성 우선순위에 따른 판단

현재 팀의 개발 환경은 GitHub 중심으로 구성되어 있으며, 다음과 같은 이유로 **GitHub Actions**를 선택한다:

1. **컨텍스트 스위칭 제로**
   - PR 화면 → 외부 도구 → 다시 PR로 돌아오는 과정 불필요
   - 코드 리뷰와 CI 결과 확인이 동일한 맥락에서 진행

2. **학습 곡선 최소화**
   - 이미 익숙한 GitHub UI에서 모든 작업 완결
   - 새로운 도구의 대시보드 학습 불필요

3. **협업 효율 극대화**
   - 리뷰어가 별도 권한이나 도구 접근 없이 CI 결과 확인 가능
   - PR 논의와 CI 피드백이 단일 스레드로 관리

**비교**: CircleCI는 준수한 연동성을 제공하나 로그 분석 시 외부 이동이 필요하며, Jenkins와 GitLab CI/CD는 워크플로우 단절이 명확하여 우선순위 기준에 부합하지 않음.

## 3.4 운영 효율성

### 비교 요약

| 도구 | 인프라 관리 | 지속적 운영 작업 | 비용 구조 | 종합 평가 |
|------|-----------|----------------|----------|----------|
| **GitHub Actions** | ❌ 불필요 (Managed) | ❌ 거의 없음 | 사용량 기반 (무료 2,000분/월) | ⭐⭐⭐⭐⭐ |
| **CircleCI** | ❌ 불필요 (SaaS) | ⚠️ 크레딧 모니터링 | 사용량 기반 (무료 6,000 크레딧/월) | ⭐⭐⭐⭐ |
| **GitLab CI/CD** | △ Runner 관리 필요 | ⚠️ 미러링 + PAT 갱신 | 사용자당 과금 ($29~/월) | ⭐⭐ |
| **Jenkins** | ✅ 직접 구축 필수 | ✅ 서버/플러그인/모니터링 | EC2 상시 운영 (EC2비용+/월) | ⭐ |

---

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

**아티팩트(Artifacts) 및 스토리지 규정**
구분 | 주요 내용 | 비고
-- | -- | --
보관 기간 (Retention) | 기본 90일 (1일~90일 사이 설정 가능) | 보관 기간이 지날 때까지 용량 차지함
초과 비용 | $0.25 / GB / 월 | 무료 할당량(500MB) 초과 시 발생
합산 방식 | 아티팩트 + 빌드 로그 + 캐시 용량 전체 합산 | 전체 합산이 500MB를 넘지 않아야 함
공유 범위 | 계정 내의 모든 비공개 저장소가 용량 공유 | 한 프로젝트에서 많이 쓰면 다른 쪽도 영향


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

- **출처:** [[CircleCI 공식 Orbs 레지스트리](https://circleci.com/developer/orbs)] 및 [[GitHub Integration 설정 가이드](https://www.google.com/search?q=https://circleci.com/docs/github-integration/)]

---
### 의사결정 근거

#### 운영 효율성 우선순위에 따른 판단

다음과 같은 이유로 **GitHub Actions**를 선택한다:

**1. 제로 운영 부담**
- 서버 없음 → 패치, 모니터링, 백업 불필요
- 권한 통합 → GitHub Org 권한으로 자동 관리
- 인프라 추상화 → YAML 작성만으로 즉시 실행

**2. 예측 가능한 비용**
- 무료 2,000분으로 초기 단계 충분
- 초과 시에도 $0.008/분으로 명확한 단가

**3. 학습 곡선 최소화**
- 별도 플랫폼 학습 불필요
- GitHub 문서 및 커뮤니티 예제 풍부

**비교**:
- **Jenkins**: 높은 자유도 제공하지만 서버 관리, 플러그인 충돌, 자원 모니터링 등 운영 공수 발생
- **GitLab CI/CD**: GitHub 유지 시 미러링 관리 부담 + 높은 월 비용
- **CircleCI**: SaaS로 편리하나 외부 대시보드 관리 및 크레딧 모니터링 필요

### 최종 CI 도구 선정

운영 효율성과 개발 워크플로우 연속성 두 관점을 종합할 때, 본 프로젝트의 현재 제약 조건과 목표에 가장 부합하는 CI 도구는 **GitHub Actions** 로 판단된다. 
- GitHub Actions는 별도의 CI 인프라 구축·운영 없이도 안정적인 파이프라인을 제공하여, 제한된 인력 환경에서 운영 부담을 최소화한다. 
- PR 기반 개발 흐름을 GitHub UI 내에서 완결시켜 개발·리뷰·빌드 과정의 단절을 발생시키지 않는다. 

다만 향후 서비스 규모 확장이나 파이프라인의 복잡도가 증가할 경우, 보다 높은 커스터마이징 자유도를 제공하는 Jenkins로의 전환 또는 병행 운용 가능성도 열어두고 있다. 
> [Review Trigger (재검토 조건)](#11-review-trigger-재검토-조건)

### 3.5 Feature 브랜치 CI 전략

**결정 사항**: feature 브랜치에서는 빌드 및 정적 분석만 수행하고 테스트는 제외

**CI 파이프라인 트리거 조건**:
- **main 브랜치** push 시: 전체 빌드 + 테스트 + 정적 분석 + 산출물 저장
- **Pull Request** 생성/업데이트 시: 동일한 검증 프로세스 (병합 전 품질 게이트)
- **feature/* 브랜치** push 시: 빌드 + 정적 분석만 수행 (테스트 제외)

**배경 및 제약사항**:
- 현재 팀 규모: 백엔드 2명, 프론트 1명, AI 1명, Cloud 2명 (총 6명)
- 개발 환경: GitHub Flow 기반 feature → PR → main 병합 프로세스
- 브랜치 보호 규칙: main 브랜치 병합은 반드시 PR을 통해서만 가능, PR에서 전체 테스트 통과 필수

**핵심 근거** (자세한 내용은 [5. Rationale](#5-rationale-왜-이-선택이-합리적인가) 참조):
- 중복 실행 방지: feature에서 3회 push → PR 1회 = 총 4회 테스트 실행을 1회로 축소
- 빠른 피드백 루프: feature 브랜치에서 3~5분 내 결과 확인 (기존 8~10분 대비 40~50% 단축)
- 실질적 품질 게이트는 PR 단계에서 작동하므로 품질 보증은 동일하게 유지

**향후 확장 시점**:
- 팀 규모 증가 (10명 이상) 또는 병렬 개발 브랜치 증가 시 재검토
- GitHub Actions 유료 플랜 전환 또는 Self-hosted Runner 도입 시 feature 브랜치 테스트 활성화 고려

### 3.6 품질/보안 도구 도입 전략: Shadow Mode & Gradual Enforcement

**핵심 원칙**: DevOps 팀의 리소스를 활용해 기술 부채를 **'추적'**하되, 개발 팀의 **'속도'**를 저해하지 않는다.

우리는 전담 DevOps 인력을 활용하여 조기에 품질/보안 분석 도구를 도입한다. 단, 기능 개발 속도 저하를 방지하기 위해 단계적 적용 정책을 따른다.

**Phase 전환 로드맵 요약**:

| Phase | 기간 | 주요 활동 | 성공 기준 | 파이프라인 동작 |
|-------|------|-----------|-----------|----------------|
| Phase 1 (데이터 수집기) | 2주 | 데이터 수집, 룰셋 튜닝 | 오탐률 <20% | continue-on-error: true |
| Phase 2 (권고기) | 4주 | PR 코멘트 제공, 개발자 교육 | 수정률 >70% | 리포트만 제공, 머지 허용 |
| Phase 3 (강제기) | TBD | Critical 이슈 강제 차단 | 팀 합의 + 오탐률 <5% | Critical 시 빌드 실패 |

**도구별 적용 우선순위**:
1. **먼저 적용** (빠른 ROI): Linting (ESLint, Prettier, Checkstyle) - 즉시 강제 가능
2. **Shadow Mode 필요**: SonarQube (복잡도, 중복 코드), Security Scanner (SAST)
3. **나중에 도입**: Dependency Vulnerability (SCA) - 많은 오탐 가능

**자세한 Phase별 전략** (목표, 적용 방식, 종료 조건, 모니터링 메트릭)은 [4. CI Pipeline Design](#4-ci-pipeline-design-파이프라인-설계)의 Quality Gate 섹션 참조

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
  subgraph LightPipeline [Light Pipeline - Fast Feature Branch]
    direction TB
    LightStart[Stage 1<br/>Code Checkout]:::stageNode
    D2[Stage 2<br/>Dep Install]:::stageNode
    D3[Stage 3<br/>Quality Gate]:::stageNode
    D4[Stage 4<br/>Build]:::stageNode
    D5[Stage 5<br/>Noti - Discord]:::stageNode

    LightStart --> D2 --> D3 --> D4 --> D5
  end

  %% --------------------------
  %% Full Pipeline (Current: Big Bang)
  %% --------------------------
  subgraph FullPipeline [Full Pipeline - PR & Main Branch]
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

**Stage 3: Quality Gate (정적 분석 기반 빠른 품질 체크)**

#### 목적
- "빌드/테스트 전에 빨리 실패시키기"로 CI 실행 시간 낭비 최소화
- GitHub 생태계와 자연스럽게 통합되는 경량 정적 분석 도구 활용
- 로컬 개발 환경(pre-commit hook)과 일관된 품질 기준 적용

#### GitHub 중심 워크플로우에 최적화된 도구 선정 기준

**선정 우선순위**:
1. **GitHub Actions 네이티브 통합**: GitHub Marketplace에서 공식 지원되는 Actions
2. **설정 간소화**: 별도 서버나 복잡한 설정 없이 YAML 파일만으로 구성 가능
3. **빠른 실행 속도**: 평균 1~3분 내 완료되어 빠른 피드백 제공
4. **zero-configuration 지향**: 프로젝트 표준 설정 파일(.eslintrc, checkstyle.xml 등)만으로 작동

**제외 대상 및 이유**:
- **SonarQube/SonarCloud**:
  - 현재 시점 제외 이유: 별도 서버 구축 또는 외부 SaaS 연동 필요, 초기 설정 복잡도 높음
  - 현재 프로젝트 규모(MVP 단계)에서 과도한 복잡도
  - 향후 확장 시점: 코드베이스 20만 줄 이상, 기술 부채 관리 필요 시점

- **CodeClimate, Codacy 등 외부 SaaS**:
  - GitHub 외부로의 컨텍스트 스위칭 발생
  - 외부 플랫폼 의존성 증가 및 추가 계정 관리 필요
  - 본 프로젝트의 핵심 원칙("GitHub 워크플로우 연속성") 위배

**도입 도구**:

- **Backend (Spring Boot)**
	- **Checkstyle**: Java 코딩 컨벤션 검증 (Google Java Style Guide 기반)
	  - 명령어: `./gradlew checkstyleMain checkstyleTest --no-daemon`
	  - 통합 방식: Gradle 플러그인 기본 지원
	  - 실행 시간: 평균 30초~1분

- **Frontend (Next.js/React)**
	- **ESLint**: JavaScript/TypeScript 코드 품질 및 잠재적 오류 탐지
	  - 명령어: `npm run lint`
	  - 설정 파일: `.eslintrc.json` (Next.js 기본 설정 확장)
	  - 실행 시간: 평균 1~2분

	- **Prettier 검사 (Format Check)**: 코드 포맷팅 일관성 검증
	  - 명령어: `npm run format:check`
	  - 설정 파일: `.prettierrc`
	  - 실행 시간: 평균 30초

	- **TypeScript 타입체크**: 빌드 전 명시적 타입 안정성 검증
	  - 명령어: `npm run typecheck` (또는 `tsc --noEmit`)
	  - 실행 시간: 평균 1~2분

- **AI Server (FastAPI/Python)**
	- **Ruff**: 고속 Python Linter (Flake8, pycodestyle 대체)
	  - 명령어: `poetry run ruff check .`
	  - 설정 파일: `pyproject.toml`
	  - 실행 시간: 평균 10~30초

	- **Black**: Python 코드 포맷터 검사 (PEP 8 준수)
	  - 명령어: `poetry run black --check .`
	  - 실행 시간: 평균 20초

	- **MyPy**: Python 정적 타입 체크
	  - 명령어: `poetry run mypy .`
	  - 현재 시점: `continue-on-error: true` (경고만, 실패 무시)
	  - 향후 확장 시점: 타입 힌트 커버리지 70% 이상 달성 시 필수 검증으로 전환

#### 실패 조건 및 정책
- **파이프라인 중단 조건**: Quality Gate 중 하나라도 실패 시 빌드/테스트 단계 진입 차단
- **로컬 개발 정책 (권장)**:
  - pre-commit hook에서 포맷/기본 린트 자동 수정 (Husky + lint-staged)
  - CI에서는 "검사만" 수행하여 수정되지 않은 코드 탐지

#### GitHub 통합 이점
- PR 페이지 내에서 린트 에러 직접 표시 (GitHub Annotations)
- 외부 도구 이동 없이 GitHub UI에서 모든 피드백 확인 가능
- Actions 탭에서 실패 로그 즉시 접근

#### 향후 확장 시점: 품질/보안 도구 도입 전략 - "Shadow Mode & Gradual Enforcement"

**핵심 원칙**: DevOps 팀의 리소스를 활용해 기술 부채를 **'추적'**하되, 개발 팀의 **'속도'**를 저해하지 않는다.

우리는 전담 DevOps 인력을 활용하여 조기에 품질/보안 분석 도구를 도입한다. 단, 기능 개발 속도 저하를 방지하기 위해 아래와 같은 단계적 적용 정책을 따른다.

##### Phase 1: 데이터 수집기 (Data Collection Mode)

**목표**: 도구 연결 및 데이터 수집, 오탐 제거

**적용 방식**:
- 모든 분석 도구(SonarQube, Security Scanner 등)를 연결하되, 실패 시에도 파이프라인을 중단하지 않는다 (`continue-on-error: true`)
- DevOps 팀은 수집된 데이터를 분석하여 오탐을 제거하고 룰셋을 최적화한다
- 개발자에게는 빌드 성공/실패에 영향을 주지 않으므로 개발 속도 유지

**종료 조건**:
- 2주간 데이터 수집 완료
- 오탐률 20% 이하로 룰셋 조정 완료
- 주요 이슈 패턴 Top 10 식별

**모니터링 메트릭**:
- 도구별 발견 이슈 수 (Critical/High/Medium/Low)
- 오탐률 (False Positive Rate)
- 빌드 시간 영향도

##### Phase 2: 권고기 (Advisory Mode)

**목표**: 개발자 교육 및 기준 수립

**적용 방식**:
- PR 코멘트 등을 통해 개발자에게 리포트를 제공하되, 병합을 막지는 않는다
- 팀 리드와 협의하여 '반드시 고쳐야 할 부채'의 기준을 수립한다
- 개발자는 리포트를 참고하여 자율적으로 개선하되, 강제성은 없음

**종료 조건**:
- 개발자 피드백 수용률 70% 이상
- Critical/High 이슈 평균 수정 시간 < 1 Sprint
- 팀 전체가 리포트 형식에 익숙해짐

**모니터링 메트릭**:
- 개발자 이슈 수정률
- PR 코멘트 대응 시간
- 기술 부채 감소 추이

##### Phase 3: 강제기 (Enforcement Mode) - 추후 결정

**목표**: 치명적 이슈에 한하여 파이프라인 차단

**적용 방식**:
- Critical 이슈에 한하여 파이프라인을 중단시킨다
- Medium/Low 이슈는 여전히 권고 사항으로 유지
- 자동 수정 가능한 이슈는 제안 제공

**전환 조건** (다음 중 모두 충족 시):
- Critical 이슈 오탐률 < 5%
- 개발팀 동의 (설문 또는 회의)
- 최근 1개월간 Critical 이슈 평균 발생 < 주당 2건
- 자동 수정 가능한 이슈 비율 > 60%

**모니터링 메트릭**:
- Critical 이슈 발생 빈도
- 파이프라인 실패율 예상치
- 개발자 만족도 (설문)

##### DevOps 팀 모니터링 대시보드

DevOps 팀은 다음 대시보드를 주간 단위로 검토:
- 도구별 이슈 발견 추이
- 오탐 케이스 누적 리스트
- 개발자 피드백 (만족도, 불편 사항)
- Phase 전환 준비도 평가

##### 도구별 적용 우선순위

**1. 먼저 적용 (빠른 ROI)**:
- Linting (ESLint, Prettier, Checkstyle) - 즉시 강제 가능
- Unit Test Coverage - Phase 2부터 임계값 설정

**2. Shadow Mode 필요**:
- SonarQube (복잡도, 중복 코드, 코드 스멜)
- Security Scanner (SAST: CodeQL, Semgrep)

**3. 나중에 도입**:
- Dependency Vulnerability (SCA: Snyk, Trivy) - 많은 오탐 가능
- Performance Testing

##### 보안 취약점 검사 (SAST/SCA) 도입 기준

**현재 시점 (빅뱅 MVP 단계) 제외 이유**:

1. **프로젝트 성숙도 우선순위**
   - 현재 단계: 기능 개발 및 사용자 피드백 수집에 집중
   - 보안 스캔 도구 도입 시 False Positive 처리 등 추가 운영 부담 발생
   - 팀 규모 및 리소스 대비 투자 효율성 낮음

2. **오픈소스 의존성 관리 복잡도**
   - SAST (Static Application Security Testing): 코드 내 보안 취약점 탐지
     - 도구 예시: Snyk Code, GitHub CodeQL, Semgrep
     - 초기 설정 및 룰셋 커스터마이징 필요
   - SCA (Software Composition Analysis): 오픈소스 라이브러리 취약점 탐지
     - 도구 예시: Snyk, Dependabot, OWASP Dependency-Check
     - CVE 알림 폭주 및 우선순위 판단 부담

3. **GitHub 기본 보안 기능으로 최소 커버**
   - Dependabot Alerts: 알려진 취약점 있는 의존성 자동 탐지 (GitHub 기본 제공)
   - Secret Scanning: 하드코딩된 API 키/토큰 탐지 (GitHub 기본 제공)
   - 현재 단계에서는 이 정도 수준으로 충분한 보호 제공

**향후 도입 시점** (다음 조건 중 **2개 이상** 충족 시):

1. **서비스 규모 확대**
   - 월간 활성 사용자(MAU) 10,000명 이상
   - 민감한 개인정보 처리 규모 확대 (결제 정보, 본인인증 등)

2. **규제 준수 요구사항 발생**
   - GDPR, ISO 27001, PCI-DSS 등 보안 인증 필요
   - 고객사/파트너사의 보안 감사 요청

3. **보안 사고 또는 리스크 증가**
   - 실제 보안 취약점 발견 이력
   - 외부 보안 진단 결과 개선 필요 판정

4. **조직 성숙도 향상**
   - 전담 보안 담당자 또는 DevSecOps 팀 구성
   - 보안 정책 및 취약점 대응 프로세스 확립

**도입 시 고려 도구** (Shadow Mode 적용):
- **SAST**: GitHub CodeQL (GitHub 네이티브, 무료), Semgrep (오픈소스)
- **SCA**: Snyk (GitHub App 연동 우수), Trivy (컨테이너 이미지 스캔 포함)
- **통합 플랫폼**: GitHub Advanced Security (Enterprise 플랜, SAST+SCA+Secret 통합)

##### Phase 전환 로드맵 요약

| Phase | 기간 | 주요 활동 | 성공 기준 | 파이프라인 동작 |
|-------|------|-----------|-----------|----------------|
| Phase 1 (데이터 수집기) | 2주 | 데이터 수집, 룰셋 튜닝 | 오탐률 <20% | continue-on-error: true |
| Phase 2 (권고기) | 4주 | PR 코멘트 제공, 개발자 교육 | 수정률 >70% | 리포트만 제공, 머지 허용 |
| Phase 3 (강제기) | TBD | Critical 이슈 강제 차단 | 팀 합의 + 오탐률 <5% | Critical 시 빌드 실패 |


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
- **통합 테스트 (Integration Test)**: 현재 시점(빅뱅 MVP 단계)에서는 제외, 향후 확장 시점에서 추가 예정
- **테스트 커버리지 목표**:
  - MVP 단계: 40% 이상 (점진적 증가)
  - 장기 목표: 60% 이상
- **실패 조건**: 하나라도 테스트 실패 시 파이프라인 중단
- **테스트 결과 리포트**: GitHub Actions Summary에 표시


**Stage 6: Artifact Storage (산출물 저장)**
- 저장 대상
	- Backend JAR: build/libs/*.jar
	- Frontend 빌드 결과: .next/
	- AI Server: 소스 코드 스냅샷 (ai-server/)
- 저장 위치
	- GitHub Actions Artifacts
- 보관 기간
	- main 브랜치: 30일 (배포 공백 기간 대비)
	  - 근거: 7일 보관 시 주말/휴가 등으로 1주일 이상 배포가 없을 경우 롤백 불가 리스크
	  - 30일 보관으로 충분한 복구 시간 확보
  - PR/feature 브랜치: 업로드 안 함 (스토리지 효율화 및 불필요한 산출물 제거)
- Artifact 명명 규칙
  - 커밋 SHA 포함: `{service}-{type}-{sha}`
  - 예: `backend-jar-abc1234`, `frontend-build-def5678`
-	용도
	- 현재 시점: 배포 실패 시 원인 분석/재현, 장기간 배포 공백 대비 롤백 지원
	- 향후 확장 시점: CD 파이프라인에서 동일 산출물로 배포 (빌드 재실행 방지)
  - 목적: 배포 실패 시 '최근 성공 산출물'로 복구 가능하도록 제공

**Stage 7: Notification (알림)**
- 빌드 성공/실패 알림
- 알림 채널: 디스코드(팀 개발 채널)
- 알림 내용
	- 상태: Success/Failure
	- 대상: 브랜치/PR 번호
	- 커밋 정보: 작성자, 커밋 메시지, 커밋 해시
	- 실패 단계: 어느 Stage에서 실패했는지
	- 로그/런 링크: GitHub Actions Run 링크
	- 소요 시간: 총 실행 시간 및 주요 구간

---

### **5. Rationale (왜 이 선택이 합리적인가)**

#### ① GitHub Actions 선택의 핵심 근거: 워크플로우 연속성

**문제 인식**:
- Jenkins, CircleCI 등 외부 CI 도구는 빌드 실패 시 별도 UI로 이동 필요
- 개발자가 "GitHub (코드 리뷰) → Jenkins (빌드 확인) → GitHub (수정)" 패턴 반복
- 컨텍스트 스위칭으로 인한 집중력 저하 및 생산성 감소

**GitHub Actions의 장점**:
- PR 페이지 내부에서 빌드 상태, 로그, 재실행까지 모두 완결
- 별도 로그인, 권한 관리, 외부 도구 학습 불필요
- 팀원 6명 전체가 이미 익숙한 GitHub UI만으로 CI 운영 가능

**의사결정 원칙**: "도구를 프로세스에 맞추지 말고, 프로세스를 도구에 맞춰라"
- 현재 팀은 GitHub 중심으로 개발 프로세스 확립
- 별도 CI 도구 도입은 새로운 학습 곡선 및 운영 부담 추가
- GitHub Actions는 "도구 추가"가 아닌 "기존 도구 확장"

#### ② 현재 시점 빅뱅 배포와의 조화

**Big Bang 배포의 특성**:
- 주 1~2회 수동 배포, 배포 전 수동 검증 의존
- 배포 실패 시 롤백 및 재배포 과정에서 많은 시간 소요
- 여러 기능이 한 번에 배포되어 장애 원인 추적 어려움

**CI 파이프라인이 제공하는 개선**:
- 배포 전 자동 검증으로 "배포 가능한 상태" 보장
- 빅뱅 배포의 리스크(한 번에 많은 변경)를 CI로 완화
- main 브랜치는 항상 배포 가능한 상태 유지 (Continuous Readiness)

**향후 CD 전환 경로**:
- CI 안정화 → 배포 빈도 자연스럽게 증가 → CD 필요성 대두
- 현재 단계에서는 CD 도입 없이 CI만으로 충분한 품질 보장

#### ③ 정적 분석 도구 선정: 단순함이 곧 유지보수성

**복잡한 도구 배제 이유**:
- SonarQube: 별도 서버 운영, 데이터베이스 관리, 복잡한 규칙 설정
- CodeClimate: 외부 SaaS 연동, 추가 비용, GitHub 외부 대시보드

**경량 도구 선택 이유**:
- Checkstyle, ESLint, Prettier: 프로젝트 파일 하나로 설정 완료
- 로컬 개발 환경과 CI에서 동일한 도구 사용 (일관성)
- GitHub Annotations로 PR 내부에서 린트 오류 직접 표시

**실용주의 관점**:
- 현재 팀 규모(6명)에서는 "80% 효과를 20% 노력으로" 달성이 목표
- 과도한 도구 도입은 오히려 유지보수 부담 증가
- 단순한 도구 → 팀원 전체가 이해하고 수정 가능

#### ④ Feature 브랜치 CI 전략: 효율성과 품질의 균형

**결정 내용** ([3.5 참조](#35-feature-브랜치-ci-전략)):
- Feature 브랜치: 빌드 + 정적 분석만 (테스트 제외)
- PR 브랜치: 전체 검증 (빌드 + 정적 분석 + 테스트)

**왜 이 선택이 합리적인가**:

**1. 리소스 효율성 vs 품질 보증의 균형**
- feature에서 3회 push → PR 1회 = 총 4회 테스트 실행을 1회로 축소
- 하지만 실질적 품질 게이트(PR)는 그대로 유지
- **결론**: 중복 제거로 40~50% 빌드 시간 절약, 품질 저하는 없음

**2. 개발자 경험(DX) 최적화**
- feature 브랜치: 3~5분 내 빠른 피드백 (구문/스타일 오류만)
- 개발자는 "문법 오류는 없는지"만 빠르게 확인하고 계속 개발
- 로컬에서 필요시 언제든 테스트 실행 가능

**3. 안전장치**
- 브랜치 보호 규칙: main 병합은 반드시 PR을 통해서만 가능
- PR 단계에서 전체 테스트 통과 필수
- 따라서 품질 저하 위험 없음

#### ⑤ Shadow Mode 전략: 속도와 품질의 균형

**결정 내용** ([3.6 참조](#36-품질보안-도구-도입-전략-shadow-mode--gradual-enforcement)):
- Phase 1 (데이터 수집) → Phase 2 (권고) → Phase 3 (강제) 단계적 전환
- DevOps 팀이 백그라운드에서 품질 도구 관리, 개발팀은 속도 유지

**왜 이 선택이 합리적인가**:

**1. 문제: 품질 도구의 딜레마**
- 처음부터 강제 → 오탐으로 인한 개발 속도 저하 ❌
- 도구 도입 미룸 → 기술 부채가 보이지 않음 ❌
- **Shadow Mode → 부채를 추적하면서도 속도 유지** ✅

**2. 의사결정 원칙**: "기술 부채를 **보이게** 만들되, 개발 속도를 **막지는 않는다**"

**3. 각 Phase의 합리성**:
- **Phase 1**: 개발팀에 영향 없이 DevOps가 오탐 제거 (오탐률 20% → 5% 목표)
- **Phase 2**: 개발자가 점진적으로 품질 기준에 익숙해지는 시간 확보
- **Phase 3**: 오탐이 충분히 낮아진 후에만 강제 전환 (팀 합의 필수)

**4. DevOps 팀 활용의 효율성**:
- 전담 DevOps 2명이 도구 관리 및 오탐 제거 전담
- 개발팀은 기능 개발에 집중, DevOps가 품질 인프라 구축
- 리소스 분업을 통한 효율적 역할 분담

**5. 현실적 접근**:
- 대부분의 팀이 "도구 강제 → 개발자 반발 → 도구 비활성화" 악순환
- Shadow Mode는 "데이터 수집 → 최적화 → 합의 → 강제" 선순환 구조

#### ⑥ 보안 스캔 미도입: 현실적 우선순위 설정

**현재 시점 제외 근거**:
- MVP 단계: 기능 개발 및 사용자 피드백 수집이 최우선
- SAST/SCA 도입 시 False Positive 대응 등 추가 운영 부담
- GitHub Dependabot, Secret Scanning으로 최소 보안 커버

**향후 도입 명확한 기준**:
- MAU 10,000명 이상 또는 민감 정보 처리 확대
- 규제 준수 요구사항 발생 (GDPR, ISO 27001 등)
- 실제 보안 사고 발생 또는 외부 진단 결과 개선 필요

**투명성 확보**:
- "보안이 중요하지 않다"가 아님
- "현재 단계에서는 다른 것이 더 중요하다"는 명확한 우선순위
- 재검토 조건을 명시하여 미래 확장 경로 확보
- Shadow Mode로 도입 시 개발 속도 저해 없이 점진적 적용 가능

---

### **6. Trade-offs (우리가 인지한 한계)**

- **초기 설정 비용**: CI 파이프라인 구축에 3~5일 소요 예상
  - 현재 시점: 빅뱅 방식 기본 파이프라인 (빌드 + 테스트 + 정적 분석) 완료까지 약 3일
  - 전체 파이프라인 안정화까지 4주 계획
- **빌드 시간 추가**: 자동화된 검증으로 피드백 시간 증가
  - 예상: 8~10분/회 (캐싱 적용 시)
  - 수동 검증 대비 시간 추가되나, 병렬 작업 가능으로 실질적 생산성 향상
- **리소스 사용량 고려**:
  - 현재 예상 사용량: 월 80 ~ 160분 (주 1 ~ 2회 배포 × 8 ~ 10분)
  - 배포 빈도 증가 시 Self-hosted Runner 도입 검토 가능
  - Public 레포지토리로 현재 시점에서는 제약 없음

> ⚠️ 본 결정은
>
>
> **장기적 개발 효율성을 위한 선제적 투자**
>

---

### **8. Success Metrics (성공 지표)**

CI 도입 효과를 측정하기 위한 지표:

| 지표 | 현재 시점 (CI 도입 전) | 목표 (CI 도입 후 3개월) | 측정 방법 |
| --- | --- | --- | --- |
| 배포 실패율 | 미측정 (추정 20~30%) | < 5% | GitHub 배포 로그 분석 + 롤백 이력 추적 |
| 버그 발견 시점 | 배포 후 (사용자 리포트) | PR 단계 (80% 이상) | 테스트 실패 시점 추적 + 이슈 생성 시점 분석 |
| 수동 빌드 검증 시간 | 15~20분/배포 (개발자 직접 수행) | 0분 (완전 자동화) | 개발자 작업 시간 측정 (배포 전 체크리스트 제거) |
| 코드 리뷰 소요 시간 | 평균 2시간 (빌드/테스트 확인 포함) | 평균 1시간 (코드 품질만 집중) | PR 생성 ~ 병합 시간 (GitHub Insights) |
| 빌드 성공률 (main 브랜치) | - | > 95% | GitHub Actions 통계 (성공/실패 건수) |
| PR 병합 전 테스트 커버리지 | 수동 측정 (불규칙) | 자동 측정 (100% PR) | Codecov/GitHub Actions 리포트 |
| 환경 불일치 오류 발견 | 배포 시점 | CI 단계 (사전 탐지) | "로컬에서는 됨" 이슈 발생 빈도 |

#### 측정 주기 및 리뷰
- **주간 리뷰**: CI 빌드 시간, 실패율, 리소스 사용량
- **월간 리뷰**: 배포 실패율, 버그 발견 시점, 개발자 생산성 피드백
- **분기별 리뷰**: 전체 지표 종합 분석 및 파이프라인 개선 방향 결정

---

### **9. Validation Plan (검증 계획)**

#### 현재 시점: 빅뱅 방식 단계별 도입 계획

**Week 1: 파일럿 테스트 (Backend 우선)**
- Backend 레포지토리에 CI 파이프라인 우선 적용
- 이유: Spring Boot는 빌드 시간이 가장 길고, 테스트 안정성 검증 필요
- 검증 항목:
  - Gradle 캐싱 효과 측정 (빌드 시간 단축률)
  - Checkstyle 오류 발견율
  - 테스트 실패 시나리오 대응 (재시도, 로그 분석)
- 성공 기준: 3회 연속 main 브랜치 빌드 성공

**Week 2: Frontend 및 AI Server 확장**
- Frontend (Next.js), AI Server (FastAPI) CI 파이프라인 적용
- 병렬 빌드 성능 검증 (GitHub Actions 동시 실행)
- 팀 피드백 1차 수집:
  - 빌드 실패 알림의 적절성 (디스코드)
  - PR 리뷰 프로세스 개선 체감도
  - 불편사항 및 개선 요청 수렴

**Week 3: Feature 브랜치 CI 적용 및 최적화**
- Feature 브랜치 경량 파이프라인 활성화
- 빌드 시간 최적화:
  - 캐싱 전략 재조정
  - 병렬화 가능한 단계 식별
- 리소스 사용량 모니터링

**Week 4: 전체 통합 및 안정화**
- 전체 레포지토리 CI 파이프라인 안정화
- 팀 피드백 2차 수집 및 개선 사항 반영
- 문서화 완료:
  - CI 실패 대응 가이드
  - 로컬 pre-commit 설정 가이드
  - 트러블슈팅 FAQ

#### 성공 기준 (4주 후 평가)
- [ ] main 브랜치 빌드 성공률 > 90%
- [ ] PR 단계 테스트 자동 실행율 100%
- [ ] 팀원 만족도 조사: "CI가 개발 생산성에 도움이 된다" 80% 이상 동의
- [ ] 배포 전 수동 검증 시간 50% 이상 감소
- [ ] 평균 빌드 시간 10분 이내 유지

#### 실패 시나리오 및 대응
| 문제 상황 | 대응 방안 |
|----------|----------|
| 빌드 시간 15분 초과 | 캐싱 전략 재검토, 병렬화 확대, Self-hosted Runner 검토 |
| 테스트 실패율 50% 이상 | 테스트 코드 안정성 개선, Flaky Test 격리 |
| 리소스 사용량 과다 | feature 브랜치 CI 조정, 캐싱 강화, 트리거 조건 재조정 |
| 팀 저항 (불편 호소) | 팀 회고를 통한 Pain Point 파악, 파이프라인 간소화 검토 |

#### 향후 확장 시점: 추가 검증 계획
- CD(지속적 배포) 도입 전: 2주간 사전 테스트 환경 구축 및 검증
- 보안 스캔 도입 시: 1개월 모니터링 모드 운영 (알림만, 빌드 차단 X)

---

### **10. Impact (기대 효과)**

#### 개발자 경험 개선 (Developer Experience)
- **수동 작업 자동화**: 배포 전 수동 빌드/테스트 검증 시간 15~20분 → 0분
- **빠른 피드백**: 코드 푸시 후 8~10분 내 자동 검증 결과 확인
- **컨텍스트 유지**: GitHub UI 내에서 모든 개발 흐름 완결 (외부 도구 이동 불필요)
- **멘탈 모델 단순화**: "PR만 통과하면 배포 가능"이라는 명확한 기준

#### 코드 품질 향상 (Code Quality)
- **일관된 품질 기준**: Checkstyle, ESLint, Prettier 등으로 코딩 스타일 통일
- **조기 버그 탐지**: 배포 후 → PR 단계로 버그 발견 시점 전진 (80% 이상 목표)
- **환경 불일치 제거**: "내 로컬에서는 되는데" 문제를 CI 단계에서 사전 탐지
- **테스트 커버리지 가시화**: PR마다 자동으로 커버리지 측정 및 리포트

#### 배포 안정성 증대 (Deployment Stability)
- **배포 실패율 감소**: 추정 20~30% → 5% 미만 목표
- **롤백 빈도 감소**: 사전 검증으로 프로덕션 장애 발생 가능성 최소화
- **신뢰할 수 있는 산출물**: main 브랜치는 항상 배포 가능한 상태 유지 (Trunk-Based Development 원칙)

#### 팀 협업 강화 (Team Collaboration)
- **코드 리뷰 효율화**: 빌드/테스트 확인 시간 제거로 코드 품질 논의에 집중
  - 평균 리뷰 시간: 2시간 → 1시간 목표
- **명확한 병합 기준**: CI 통과 = 품질 검증 완료, 주관적 판단 최소화
- **비동기 협업 가능**: 리뷰어가 수동으로 빌드 확인할 필요 없음
- **투명한 품질 지표**: 팀 전체가 빌드 성공률, 테스트 커버리지 등을 공유

#### 장기적 아키텍처 개선 (Long-term Benefits)
- **CD 도입 기반 마련**: CI 파이프라인이 안정화되면 자연스럽게 CD로 전환 가능
- **테스트 문화 정착**: 자동화된 테스트가 기본이 되는 개발 문화 형성
- **기술 부채 가시화**: 정적 분석 도구로 코드 복잡도, 중복 코드 등 지속적 모니터링
- **확장 가능한 구조**: 향후 보안 스캔, 성능 테스트 등 추가 단계 삽입 용이

---

### **11. Review Trigger (재검토 조건)**

아래 중 하나라도 충족 시 본 ADR 재검토:

**정량적 기준**:
- CI 빌드 시간이 15분을 초과하여 개발 흐름 방해
- 리소스 사용량 급증으로 인한 인프라 부담
- 테스트 실패율이 50% 이상 지속 (테스트 신뢰성 문제)
- 주 배포 빈도가 5회 이상으로 증가하여 파이프라인 재설계 필요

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

---

#### 핵심 설정: Backend CI (Main/PR 브랜치용)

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

# 중복 실행 방지 (PR 수정 시 이전 빌드 취소로 리소스 효율화)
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

      # Stage 3.5: Advanced Quality Analysis (Shadow Mode - Phase 1)
      # 현재는 데이터 수집만 수행, 파이프라인 중단하지 않음
      - name: SonarQube Analysis (Shadow Mode)
        run: ./gradlew sonarqube --no-daemon
        continue-on-error: true  # Phase 1: 실패해도 파이프라인 계속 진행
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
          SONAR_HOST_URL: ${{ secrets.SONAR_HOST_URL }}
        if: github.event_name == 'pull_request'  # PR에서만 실행

      - name: Security Scan (Shadow Mode)
        uses: github/codeql-action/analyze@v3
        continue-on-error: true  # Phase 1: 실패해도 파이프라인 계속 진행
        with:
          category: "/language:java"
        if: github.event_name == 'pull_request'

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

      # Stage 6: Upload Artifacts (main 브랜치만, 30일 보관)
      - name: Upload JAR artifact
        if: success() && github.ref == 'refs/heads/main'
        uses: actions/upload-artifact@v4
        with:
          name: backend-jar-${{ github.sha }}
          path: backend/build/libs/*.jar
          retention-days: 30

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

``` yaml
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

# 중복 실행 방지 (PR 수정 시 이전 빌드 취소로 리소스 효율화)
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

      # Stage 3.5: Advanced Quality Analysis (Shadow Mode - Phase 1)
      - name: SonarQube Analysis (Shadow Mode)
        uses: sonarsource/sonarcloud-github-action@v2
        continue-on-error: true  # Phase 1: 실패해도 파이프라인 계속 진행
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
        with:
          projectBaseDir: frontend
        if: github.event_name == 'pull_request'

      - name: Security Scan (Shadow Mode)
        uses: github/codeql-action/analyze@v3
        continue-on-error: true  # Phase 1: 실패해도 파이پ라인 계속 진행
        with:
          category: "/language:javascript"
        if: github.event_name == 'pull_request'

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

      # Stage 6: Upload Artifacts (main 브랜치만, 30일 보관)
      - name: Upload build artifacts
        if: success() && github.ref == 'refs/heads/main'
        uses: actions/upload-artifact@v4
        with:
          name: frontend-build-${{ github.sha }}
          path: frontend/.next/
          retention-days: 30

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

---

#### 핵심 설정: Feature 브랜치 CI (경량 검증)

**Backend Feature CI**:
```yaml
name: Backend Feature CI (Fast)

on:
  push:
    branches:
      - 'feature/**'
      - 'develop'
    paths:
      - 'backend/**'
      - '.github/workflows/backend-feature-ci.yml'

# 중복 실행 방지
concurrency:
  group: backend-feature-ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  quick-check:
    runs-on: ubuntu-latest

    defaults:
      run:
        working-directory: backend

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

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

      # Quality Gate only
      - name: Run Checkstyle
        run: ./gradlew checkstyleMain checkstyleTest --no-daemon

      # Build only (no test)
      - name: Build with Gradle
        run: ./gradlew build --no-daemon -x test

      # Notification
      - name: Notify Discord on failure
        if: failure()
        uses: sarisia/actions-status-discord@v1
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK }}
          status: failure
          title: "Backend Feature CI Failed"
          description: "Branch: ${{ github.ref_name }} | Check: ${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}"
```

**Frontend Feature CI**:
```yaml
name: Frontend Feature CI (Fast)

on:
  push:
    branches:
      - 'feature/**'
      - 'develop'
    paths:
      - 'frontend/**'
      - '.github/workflows/frontend-feature-ci.yml'

concurrency:
  group: frontend-feature-ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  quick-check:
    runs-on: ubuntu-latest

    defaults:
      run:
        working-directory: frontend

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
          cache-dependency-path: frontend/package-lock.json

      - name: Install dependencies
        run: npm ci

      # Quality Gate only
      - name: Run ESLint
        run: npm run lint

      - name: Check Prettier formatting
        run: npm run format:check

      - name: TypeScript type check
        run: npm run typecheck

      # Build only (no test)
      - name: Build Next.js app
        run: npm run build
        env:
          NODE_ENV: production

      # Notification
      - name: Notify Discord on failure
        if: failure()
        uses: sarisia/actions-status-discord@v1
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK }}
          status: failure
          title: "Frontend Feature CI Failed"
          description: "Branch: ${{ github.ref_name }} | Check: ${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}"
```

**주요 특징**:
- **테스트 생략**: `npm test`, `./gradlew test` 단계 제외
- **빠른 실행**: 예상 시간 3~5분 (전체 파이프라인 대비 40~50% 단축)
- **리소스 효율화**: 빌드 시간 단축으로 빠른 피드백 제공
- **품질 보증 유지**: PR 단계에서 전체 검증 수행

---

#### 핵심 설정: AI Server CI (Main/PR 브랜치용)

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

      # Stage 6: Upload Artifacts (main 브랜치만, 30일 보관)
      - name: Upload source snapshot
        if: success() && github.ref == 'refs/heads/main'
        uses: actions/upload-artifact@v4
        with:
          name: ai-server-snapshot-${{ github.sha }}
          path: |
            ai-server/app/
            ai-server/pyproject.toml
            ai-server/poetry.lock
          retention-days: 30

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

#### Shadow Mode 구현 방법

**Phase 1 구현** (데이터 수집기):
```yaml
# 모든 고급 분석 도구는 continue-on-error: true로 실행
- name: SonarQube Analysis (Shadow Mode - Phase 1)
  run: ./gradlew sonarqube --no-daemon
  continue-on-error: true  # 실패해도 파이프라인 중단하지 않음
  env:
    SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}

- name: Security Scan (Shadow Mode - Phase 1)
  uses: github/codeql-action/analyze@v3
  continue-on-error: true  # 실패해도 파이프라인 중단하지 않음
```

**Phase 2 구현** (권고기):
```yaml
# PR 코멘트로 리포트 제공, 여전히 병합 허용
- name: SonarQube Analysis (Advisory Mode - Phase 2)
  run: ./gradlew sonarqube --no-daemon
  continue-on-error: true  # 여전히 파이프라인 중단하지 않음

- name: Comment PR with SonarQube Results
  uses: sonarsource/sonarqube-quality-gate-action@master
  continue-on-error: true  # 품질 게이트 실패해도 병합 허용
  with:
    scanMetadataReportFile: build/sonar/report-task.txt
```

**Phase 3 구현** (강제기 - Critical만):
```yaml
# Critical 이슈만 파이프라인 차단
- name: SonarQube Analysis (Enforcement Mode - Phase 3)
  run: ./gradlew sonarqube --no-daemon
  # continue-on-error 제거: 이제 실패 시 파이프라인 중단

- name: Check SonarQube Quality Gate
  uses: sonarsource/sonarqube-quality-gate-action@master
  with:
    scanMetadataReportFile: build/sonar/report-task.txt
  # Critical 이슈만 차단하도록 SonarQube에서 Quality Gate 설정
  # Medium/Low는 여전히 통과시킴
```

**DevOps 모니터링 자동화**:
```yaml
# Phase 1/2에서 데이터 수집 및 리포트 생성
- name: Generate Quality Report for DevOps
  if: always()  # 성공/실패 관계없이 항상 실행
  run: |
    echo "## Quality Analysis Summary" >> $GITHUB_STEP_SUMMARY
    echo "### SonarQube Metrics" >> $GITHUB_STEP_SUMMARY
    curl -u ${{ secrets.SONAR_TOKEN }}: \
      "${{ secrets.SONAR_HOST_URL }}/api/measures/component?component=$PROJECT_KEY&metricKeys=bugs,vulnerabilities,code_smells" \
      >> $GITHUB_STEP_SUMMARY

- name: Send Weekly Report to DevOps
  if: github.event_name == 'schedule'  # Cron으로 주간 리포트
  run: |
    # 주간 이슈 통계, 오탐률, Phase 전환 준비도 등을 Discord로 전송
    python scripts/generate_quality_report.py --mode=weekly
```

---

### **Related Documents**

- 👉 **[ADR-001: Big Bang 배포 전략](./ADR-001-Big-Bang.md)**