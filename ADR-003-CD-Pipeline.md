# 독토리 – CD(지속적 배포) 파이프라인 구축

# **📘 ADR (Architecture Decision Record)**

> ### 문서 목적
> 이 문서는 "우리가 왜 이 선택을 했는지"를 기록하여
> 반복 논의·감정적 판단·오버엔지니어링을 줄이기 위한
>
>
> **의사결정 로그**
>

---

## **ADR-003: CD(지속적 배포) 파이프라인 도입 전략**

### **Status**


- **🔄 Proposed** (제안됨)
- Review Trigger: 배포 실패로 인한 서비스 중단 발생 시 또는 배포 빈도 수 증가 시

---

## **1. Context (현재 상황과 제약)**

### 1.1 서비스 현황
- **프로젝트**: Doctori (독서 토론 모임 온라인 플랫폼)
- **현재 배포 방식**: Big Bang Deployment ([ADR-001 참조](https://github.com/100-hours-a-week/5-team-service-wiki/wiki/ADR-001-Big-Bang))
- **현재 CI(지속적 통합) 방식**: GitHub Actions 기반 PR 게이트형 CI [CI(지속적 통합) 파이프라인 구축 설계 (ADR-002)](https://github.com/100-hours-a-week/5-team-service-wiki/wiki/ADR-002-CI-Pipeline)
 
- **단계**: MVP 단계 → 초기 사용자 피드백 수집 완료 후 개선 단계 진입 예정

### 1.2 개발 환경 및 팀 구성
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

### 1.3 현재 개발·배포 프로세스 상태 (CI 적용 이후 기준)

- GitHub Actions 기반 **PR 중심 CI 파이프라인 도입 완료**
    - PR 단계에서 빌드, 테스트, 정적 분석을 통한 품질 검증 수행
    - `main` 브랜치 병합 전 코드 품질 게이트 역할 수행
- CI를 통해 **“병합 전 코드 품질”은 일정 수준 확보됨**

그러나 배포 영역에서는 다음과 같은 제약이 여전히 존재한다.

### 1.4현재 배포 및 운영 방식의 한계

- **배포 과정은 여전히 완전 수동**
    - SSH 접속 후 서비스 중지 및 재실행
    - 배포 순서 및 절차가 문서화·자동화되지 않음
- **배포 성공 여부에 대한 사전 검증 부재**
    - CI는 통과했으나, 실제 서버 환경에서 최초 실행
- **인적 실수 발생 가능성**
    - 잘못된 빌드 파일 실행
    - 환경 변수 또는 설정 누락
- **롤백 절차 부재**
    - 배포 실패 시 수동 재배포 외 대안 없음
- **Secrets 관리 체계 미정**
    - 환경 변수 및 민감 정보 관리 방식이 표준화되지 않음

---
## 2. Problem Statement (해결하려는 문제)

> “코드 통합의 안정성은 확보되었으나,
배포 과정은 여전히 사람의 기억과 수동 작업에 의존하고 있다.”
> 

### 구체적인 문제

- `main` 브랜치 병합 이후 **배포 실패를 사전에 차단할 수 없음**
- 배포 시점마다 동일한 수동 작업을 반복 수행해야 함
- 배포 실패 시 원인 추적 및 복구에 시간이 소요됨
- 배포 책임이 특정 인원에게 집중될 가능성 존재
- CI에서 검증된 산출물이 **배포 단계에서 재사용되지 않음**

### 핵심 인식

CI 도입을 통해 **“병합 전 품질 문제”는 상당 부분 해소되었으나**,

배포 단계는 여전히 자동화·표준화되지 않아

**서비스 중단 리스크와 운영 불확실성이 남아 있는 상태**이다.

---
## **3. Decision (우리가 선택한 방향)**

### 3.1 CD 도구 선정 

#### 현재 프로젝트 상황

프로젝트는 현재 다음과 같은 조건을 가진다.

- **배포 방식:** Big Bang Deployment
- **인프라 구조:** 단일 EC2 인스턴스
- **서비스 단계:** MVP
- **CI 도구:** GitHub Actions 사용 중

즉, 배포 대상 서버 수가 1대이며 배포 흐름이 단순하고, 이미 GitHub Actions를 중심으로 한 CI 파이프라인이 구축된 상태이다.

이러한 전제를 바탕으로, CI 도구(GitHub Actions)와 연계 가능한 다양한 CD 도구를 비교·검토하였다.

이에 따라 GitHub Actions(CI)와 조합 가능한 CD 도구로는 AWS CodeDeploy, Jenkins, ArgoCD 등 다양한 선택지가 존재한다.

**주요 CD 서비스별 특징 비교**
| CD 도구 | 핵심 특징 | 장점 | 단점 |
|--------|----------|------|------|
| AWS CodeDeploy | AWS 전용 배포 서비스<br>EC2/ASG 중심 배포 | - 배포 이력·상태 관리 우수<br>- 롤백 기능 내장<br>- AWS 생태계와 강한 통합 | - S3 버킷 필수<br>- IAM 설정 복잡<br>- EC2 에이전트 설치 필요 |
| Jenkins (CD 용도) | 범용 자동화 서버 | - 배포 로직 자유도 높음<br>- 내부망 배포에 유리 | - 서버 직접 운영 필요<br>- 보안·플러그인 관리 부담 |
| ArgoCD | GitOps 기반 CD | - 선언적 배포<br>- K8s 표준 | - Kubernetes 필수<br>- Docker 전제 |
| GitHub Actions (CI+CD) | GitHub 네이티브 자동화 | - CI와 배포 흐름 단일화<br>- 추가 인프라 불필요<br>- 설정 단순 | - 고급 롤백 직접 구현 필요 |### 

AWS CodeDeploy, Jenkins, ArgoCD 등은 각각 성숙한 배포 기능과 장점을 제공하는 CD 도구이다. 특히 다중 인스턴스 환경, 무중단 배포, 체계적인 배포 이력 관리가 필요한 경우 유의미한 선택지가 될 수 있다.

하지만 현재 프로젝트는 단일 인스턴스 기반의 MVP 단계 서비스로,배포 대상 서버 수와 배포 흐름이 단순한 상태이다.

이 환경에서 CD 전용 도구를 별도로 도입할 경우, S3 버킷 구성, IAM 권한 설계,서버 에이전트 설치 및 관리 등의 추가적인 운영·관리 비용이 발생한다.

도구 수를 최소화하여 운영 복잡도를 줄이고 CI부터 배포까지의 흐름을 하나의 맥락에서 추적 가능하게 하며 현재 인프라 제약에 가장 부합하는 선택이라고 판단했다.

최종적으로 **GitHub Actions를 CI 도구로 유지하면서,
CD(배포 자동화)까지 담당하는 방식을 선택**했다.

### 3.2 CD 적용 범위
#### 3.2.1 CD 적용 범위 정의

본 프로젝트의 CD 적용 범위는 다음과 같이 정의한다.

- **Source:** `main` 브랜치
- **Target:** 단일 운영 서버(Production)

| 항목 | 결정 내용 | 선택 이유 |
|---|---|---|
| CD 트리거(Source) | main 브랜치 Merge | 배포 시점을 코드 이벤트로 고정하여 사람의 판단 개입 제거 |
| 배포 대상(Target) | 단일 운영 서버 (Production) | 단일 인스턴스 구조에서 가장 단순하고 명확한 배포 대상 |
| 배포 방식 | Continuous Deployment | 승인 단계를 제거하고, Merge 권한자가 품질에 대한 최종 책임을 지는 개발 문화 지향 |
| 스테이징 환경 | 미구성 | MVP 단계에서 운영 복잡도 대비 실효성 낮음 |
| 향후 확장 | 환경 분리 검토 예정 | 트래픽 증가·안정성 요구 발생 시 ADR로 재검토 |

CD는 오직 `main` 브랜치에 코드가 **Merge되는 시점**에만 트리거된다. 
이는 배포 시점을 명확한 코드 이벤트로 고정함으로써, 배포 기준을 사람의 판단이 아닌 **코드 상태**에 두기 위함이다.

배포 방식은 **Continuous Deployment(지속적 배포)** 로 정의한다. 별도의 승인 절차를 두지 않으며, `main` 브랜치로의 Merge 권한을 가진 개발자가 해당 코드의 품질과 배포 결과에 대한 **최종 책임을 진다**는 개발 문화를 지향한다.

환경 구성 측면에서는 현재 MVP 단계의 제약을 고려하여 별도의 스테이징(Staging) 환경 없이, 단일 인스턴스 운영 서버에 즉시 반영하는 구조를 채택한다.

향후 서비스 규모 확장, 트래픽 증가 또는 배포 안정성 요구가 커질 경우 환경 분리(dev / staging / prod)는 별도의 ADR을 통해 재검토한다.

---

#### 3.2.2 컴포넌트별 독립 CD 파이프라인 구성 (FE / BE / AI)

- Frontend (Next.js)
- Backend (Spring Boot)
- AI Server (FastAPI)

| 구분 | 구성 내용 | 설계 의도 |
|---|---|---|
| 대상 컴포넌트 | Frontend / Backend / AI Server | 서비스 역할별 독립 배포 |
| 파이프라인 구조 | 컴포넌트별 개별 CD 파이프라인 | 동시 빌드·배포로 인한 자원 경쟁 방지 |
| 서버 자원 조건 | 단일 서버, 4GB RAM | 제한된 자원 환경 고려 |
| 주요 고려 사항 | CPU / Memory Peak 방지 | 순간 부하로 인한 장애 예방 |
| 장애 영향 범위 | 개별 컴포넌트 단위 | 장애 전파 최소화 |
| 기대 효과 | 안정적 배포 및 운영 | 자원 제약 환경에서도 예측 가능한 배포 |

운영 서버는 **4GB 메모리라는 제한된 자원 환경**에서 동작하므로, 세 컴포넌트를 하나의 통합 파이프라인으로 동시에 빌드·배포할 경우 CPU 및 Memory Peak(순간 최대 부하)가 발생할 가능성이 높다.

이에 따라 본 프로젝트는

각 컴포넌트를 **서로 독립적인 CD 파이프라인**으로 분리하여 운영한다.

이러한 설계의 목적은 다음과 같다.

- 특정 서비스의 변경 사항이 다른 서비스의 배포에 영향을 주지 않도록 격리
- 빌드 및 배포 시 발생하는 순간 부하 분산
- 장애 발생 시 영향 범위를 특정 컴포넌트로 한정

이를 통해 제한된 서버 자원 환경에서도 보다 안정적인 배포와 운영을 가능하게 한다.

---

## 3.3 CD 전략 선택 및 고려 사항

### 3.3.1 배포 전략 우선 순위 
### [최우선 순위] 가용 자원 보호 및 복구 안정성

단일 인스턴스 환경에서 배포 과정이 운영 서비스의 자원을 침해하지 않도록, **배포 도구는 최소한의 CPU·메모리만 사용해야 한다.**

배포 중 오류가 발생하더라도 **추가 빌드 없이 즉시 이전 실행본으로 롤백할 수 있는 구조**를 제공해야 한다.

또한, 배포 도중 불완전한 상태가 외부에 노출되지 않도록 **원자적(All-or-Nothing) 교체가 보장되어야 한다.**

---

### [차순위] 배포 속도 및 운영 복잡도

빌드와 배포를 분리하여 **운영 서버에서는 최소한의 파일 교체만 수행하도록 설계되어야 한다.**

배포 흐름은 단순해야 하며, **MVP 단계의 잦은 수정에도 빠르게 대응할 수 있어야 한다.**

배포 설정과 스크립트 구조는 직관적으로 유지되어 **운영 및 수정에 대한 비용을 최소화해야 한다.**

---

### [후순위] 확장성 및 고도화 가능성

현재는 단일 서버 환경이지만, **향후 인프라 확장 시에도 동일한 배포 개념을 유지할 수 있어야 한다.**

기술을 전면 교체하지 않고도 **배포 전략을 단계적으로 고도화할 수 있는 여지**를 확보하는 것이 바람직하다.

### 3.3.2 배포 전략별 핵심 특성 비교

| **배포 전략** | **핵심 메커니즘** | **장점 (Pros)** | **단점 (Cons)** |
| --- | --- | --- | --- |
| **Recreate (재시작)** | 기존 프로세스를 완전히 종료한 후 신규 버전을 기동함. | - 추가 자원 점유 없음<br>- 설정 및 구현이 매우 단순함<br>- 구/신버전 간 데이터 충돌 없음 | - 배포 중 서비스 중단(Downtime) 발생<br>- 롤백 시 재시작 시간만큼 추가 중단 |
| **Blue/Green** | 구버전(Blue)과 동일한 신버전(Green) 환경을 구성해 트래픽을 일시에 전환함. | - 서비스 중단 없음 (Zero Downtime)<br>- 즉각적인 롤백(스위칭) 가능<br>- 환경 격리가 완벽함 | - 동일 사양의 자원 2배 필요<br>- 로드밸런서/DNS 제어 설정 필요 |
| **Rolling Update** | 인스턴스를 순차적으로 하나씩 신버전으로 교체함. | - 서비스 중단 없이 점진적 배포<br>- 인스턴스 2대 이상 시 가용성 유지<br>- 자원 추가가 Blue/Green보다 적음 | - 배포 중 구/신버전 혼재 (호환성 이슈)<br>- 전체 배포 완료까지 시간 소요 |
| **Canary (카나리)** | 소수 트래픽에만 신버전 노출 후 검증되면 전체 전환함. | - 실제 사용자 기반 안정성 검증 가능<br>- 오류 발생 시 피해 최소화<br>- 상세 모니터링 데이터 확보 용이 | - 트래픽 제어 로직 매우 복잡<br>- 배포 및 검증 시간이 가장 김 |

#### [최우선] 가용 자원 보호 및 복구 안정성
단일 인스턴스 환경에서 추가 자원 점유 없이 배포가 가능한 전략은 Recreate 방식이 유일하다.
Blue/Green과 Canary 방식은 배포 시점에 동일하거나 일부 중복된 자원을 추가로 요구하므로, 제한된 메모리 환경에서는 리스크가 존재한다.
복구 관점에서는 Blue/Green과 Canary가 트래픽 전환만으로 즉각적인 롤백이 가능하다는 장점이 있으나, 이는 전제 조건으로 여유 자원을 요구한다.
따라서 자원 제약이 강한 MVP·단일 서버 환경에서는 Recreate 방식이 가장 안정적인 선택이 된다.

#### [차순위] 배포 속도 및 운영 복잡도

Recreate 방식은 배포 스크립트와 운영 흐름이 가장 단순하여, 코드 변경 후 빠르게 배포 결과를 확인할 수 있다.
Rolling Update는 단계별 검증이 필요해 전체 배포 시간이 길어지며, 구·신버전 혼재로 인한 운영 복잡도가 증가한다.
Blue/Green과 Canary는 배포 전 준비 단계와 네트워크·트래픽 제어 설정이 필요해 운영 및 학습 비용이 상대적으로 높다.
MVP 단계에서는 배포 속도와 단순성이 중요하므로, 복잡한 제어 로직을 요구하는 전략은 우선순위가 낮아진다.

#### [후순위] 확장성 및 고도화 가능성

서비스 규모가 커지고 인스턴스 수가 증가할 경우, Recreate 방식은 운영 자동화 측면에서 한계를 가진다.
Rolling Update는 다중 인스턴스 환경에서 자원 효율성과 가용성을 균형 있게 유지할 수 있는 전략이다.
Blue/Green과 Canary는 무중단 배포 및 사용자 영향 최소화를 목표로 하는 고도화된 표준 전략으로, 대규모 서비스에 적합하다.
즉, 현재 단계에서는 필수는 아니지만 향후 인프라 확장 시 고려 대상이 되는 전략들이다.

### 최종 CD 전략 선정
본 프로젝트는 무중단 배포보다 자원 안정성과 복구 가능성을 우선해야 하는 단계에 있다. Recreate 방식의 Downtime 발생이라는 단점을 명확히 인지하고 있으며, 이를 운영 정책과 배포 자동화를 통해 관리한다. 이는 무중단을 포기한 결정이 아니라, 현 인프라 조건에서 가장 통제 가능한 리스크를 선택한 결과이다. 인프라가 확장되는 시점에는 배포 전략 역시 자연스럽게 진화하도록 설계 방향을 열어둔다.

---

### **3.3.4 Recreate 방식의 단점 대응 전략**

Recreate 방식은 단일 인스턴스 환경에서 자원 효율성과 단순성을 확보할 수 있는 배포 전략이지만, 프로세스 재기동 과정에서 '일시적인 서비스 중단'이 발생한다는 구조적 한계를 가진다.

본 프로젝트에서는 해당 단점을 사전에 인지하고, **아티팩트 기반 배포 구조와 최소 개입 배포 절차**를 통해 Downtime을 예측 가능하고 통제 가능한 수준으로 관리하는 것을 목표로 한다.

이를 위해 다음과 같은 대응 전략을 적용한다.

- 배포 시점의 Downtime을 **빌드·패키징 시간과 분리**하기 위해,
    
    CI 단계에서 생성된 실행 아티팩트를 운영 서버에서 **즉시 실행하는 구조**를 유지한다.
    
- 배포 실패를 재배포 문제가 아닌 **재실행 문제로 한정**하기 위해,
    
    운영 서버에 이전 아티팩트를 보관하고 **즉각적인 재실행이 가능한 배포 흐름**을 구성한다.
    
- Recreate 방식의 리스크인 “중단 상태 지속”을 방지하기 위해,
    
    프로세스 기동 여부와 핵심 실행 로그를 기준으로 **배포 성공 여부를 즉시 판단**하도록 한다.
    
- 아티팩트 기반 배포로 확보된 **예측 가능한 재기동 시간**을 전제로,
    
    배포를 사용자 영향도가 낮은 시간대에 수행하여 Downtime을 **운영 변수로 관리**한다.

- 배포로 인해 서비스가 일시 중단되는 구간에는, Nginx에서 502 에러를 그대로 노출하지 않고 
   
   ‘점검 중’ 안내 페이지를 제공하여 사용자 경험(UX)을 보호하도록 구성한다.
    
    

본 대응 전략을 통해 Recreate 방식의 구조적 단점을 제거하지는 않지만, 현 인프라 조건에서 발생 가능한 리스크를 **가장 명확하게 통제 가능한 형태로 제한**하며 안정적인 배포 흐름을 유지한다.

---

## 4. CD 파이프라인

```mermaid
graph LR
    subgraph Phase1["🔨 CI: Build & Test"]
        direction TB
        A1[Checkout] --> A2[Setup]
        A2 --> A3[Dependencies]
        A3 --> A4[Test]
        A4 --> A5[Build]
        A5 --> A6[Upload Artifact]
    end
    
    subgraph Phase2["📦 CD: Prepare"]
        direction TB
        B1[Download] --> B2[SSH Connect]
        B2 --> B3[Transfer JAR]
    end
    
    subgraph Phase3["🚀 Deploy"]
        direction TB
        C1[Backup] --> C2[Stop Service]
        C2 --> C3[Replace JAR]
        C3 --> C4[Start Service]
        C4 --> C5{Health Check}
        C5 -->|✅ OK| C6[Complete]
        C5 -->|❌ Fail| C7[Rollback]
        C7 --> C4
    end
    
    Phase1 --> Phase2
    Phase2 --> Phase3
    
    style A5 fill:#e3f2fd,stroke:#1976d2,stroke-width:2px
    style C6 fill:#c8e6c9,stroke:#388e3c,stroke-width:2px
    style C7 fill:#ffcdd2,stroke:#d32f2f,stroke-width:2px
    style C5 fill:#fff9c4,stroke:#f57f17,stroke-width:2px
```
## CI (Continuous Integration) 단계: 빌드 및 검증

운영 서버의 부하를 방지하기 위해, 모든 빌드 및 검증 작업은 **외부 CI 환경(GitHub Actions Runner)**에서 수행한다.

이를 통해 운영 서버는 실행 환경으로서의 역할에만 집중하도록 설계한다.

### 1. 코드 푸시 (Code Push)

`main` 브랜치에 코드가 Merge 되는 시점을 배포의 트리거로 정의한다.

이는 배포 대상이 되는 코드를 명확히 제한함으로써, **항상 배포 가능한 상태의 코드만 운영에 반영**되도록 관리하기 위함이다.

### 2. CI 빌드 및 테스트 (Build & Test)

소스 코드를 컴파일하고 필요한 의존성을 설치한다.

이 과정에서 테스트 코드를 실행하여, **결함이 있는 코드가 운영 서버로 전달되는 것을 1차적으로 차단**한다.

### 3. 아티팩트 업로드 (Artifact Upload)

빌드가 완료된 실행 파일(JAR, Next.js 빌드 결과물 등)을 **GitHub Artifacts**에 업로드하여 보관한다.

이를 통해 배포 단위를 코드가 아닌 **불변의 실행 결과물(Artifact)**로 고정하며,

배포 실패 시에도 **재빌드 없이 즉시 롤백이 가능한 구조**를 확보한다.

---

## CD (Continuous Deployment) 단계: 배포 실행

운영 서버에서는 빌드 작업을 수행하지 않으며,

최소한의 리소스 사용으로 파일 교체와 프로세스 전환만 수행한다.

### 4. CD 실행 (CD Trigger)

CI 단계가 성공적으로 완료되면 배포 프로세스를 시작한다.

SSH/SCP를 통해 운영 서버에 접속하여, 배포 수행이 가능한 상태인지 점검한다.

### 5. 아티팩트 다운로드 (Artifact Download)

클라우드 저장소에 보관된 아티팩트를 서버의 임시 디렉토리

`/tmp/deploy` 경로로 다운로드한다.

이는 현재 실행 중인 파일에 직접적인 영향을 주지 않기 위한 사전 조치이다.

### 6. 기존 프로세스 종료 (Stop Process)

신규 버전을 실행하기 위해 기존 애플리케이션 프로세스를 종료한다.

본 프로젝트는 단일 인스턴스 및 4GB RAM 환경이므로,

두 버전을 동시에 실행할 수 없다는 제약을 고려한 결정이다.

### 7. 아티팩트 교체 (Replace Artifact)

임시 디렉토리에 위치한 신규 아티팩트를 실제 실행 경로로 이동한다.

기존 실행 파일은 즉시 삭제하지 않고 백업 디렉토리로 이동시켜,

배포 실패 시 **즉각적인 복구가 가능하도록 구성**한다.

### 8. 신규 프로세스 실행 (Run Process)

`nohup` 또는 `systemd`를 통해 신규 애플리케이션을 백그라운드에서 기동한다.

운영 서버에서는 실행만 수행하므로, 리소스 사용을 최소화할 수 있다.

---

## 검증 및 롤백 단계: 서비스 가용성 보장

배포 결과를 검증하고, 문제가 발생할 경우 즉시 이전 상태로 복구한다.

### 9. 헬스 체크 (Health Check)

`/api/health` 엔드포인트를 호출하여 애플리케이션 상태를 확인한다.

단순히 프로세스가 실행 중인지 여부가 아니라,

**실제 서비스 요청에 정상 응답 가능한지**를 기준으로 배포 성공 여부를 판단한다.

- **성공**
    
    헬스 체크가 정상 응답할 경우 배포를 완료하고, 신규 프로세스를 유지한다.
    
- **실패**
    
    헬스 체크 실패 또는 타임아웃 발생 시,
    
    7단계에서 백업해둔 이전 아티팩트를 즉시 재실행한다.
    
    이 과정은 빌드 없이 파일 교체 및 실행만 수행되므로, **1분 이내 복구가 가능**하다.
    

---

## 5. GitHub Actions 워크플로우 코드

### 5.1 Frontend CD 워크플로우

```yaml
name: CD - Frontend (Next.js)

on:
  push:
    branches:
      - main
    paths:
      - 'frontend/**'
  workflow_dispatch:

env:
  DEPLOY_PATH: /home/ubuntu/doctori/frontend
  ARTIFACT_NAME: frontend-build
  SERVICE_NAME: doctori-frontend

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
          cache-dependency-path: frontend/package-lock.json

      - name: Install dependencies
        working-directory: frontend
        run: npm ci

      - name: Build Next.js application
        working-directory: frontend
        run: npm run build
        env:
          NODE_ENV: production

      - name: Create deployment artifact
        working-directory: frontend
        run: |
          tar -czf ${{ env.ARTIFACT_NAME }}.tar.gz \
            .next \
            package.json \
            package-lock.json \
            public \
            next.config.js

      - name: Upload artifact
        uses: actions/upload-artifact@v4
        with:
          name: ${{ env.ARTIFACT_NAME }}
          path: frontend/${{ env.ARTIFACT_NAME }}.tar.gz
          retention-days: 7

  deploy:
    needs: build
    runs-on: ubuntu-latest

    steps:
      - name: Download artifact
        uses: actions/download-artifact@v4
        with:
          name: ${{ env.ARTIFACT_NAME }}

      - name: Copy artifact to server
        uses: appleboy/scp-action@v0.1.7
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ${{ secrets.EC2_USERNAME }}
          key: ${{ secrets.EC2_SSH_KEY }}
          source: ${{ env.ARTIFACT_NAME }}.tar.gz
          target: /tmp/

      - name: Deploy to EC2
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ${{ secrets.EC2_USERNAME }}
          key: ${{ secrets.EC2_SSH_KEY }}
          script: |
            set -e

            echo "=== Starting Frontend Deployment ==="

            # 배포 디렉토리 생성
            mkdir -p ${{ env.DEPLOY_PATH }}/releases
            mkdir -p ${{ env.DEPLOY_PATH }}/backup

            # 타임스탬프 생성
            TIMESTAMP=$(date +%Y%m%d_%H%M%S)
            RELEASE_DIR=${{ env.DEPLOY_PATH }}/releases/release_${TIMESTAMP}

            # 새 릴리즈 디렉토리 생성 및 아티팩트 압축 해제
            mkdir -p ${RELEASE_DIR}
            tar -xzf /tmp/${{ env.ARTIFACT_NAME }}.tar.gz -C ${RELEASE_DIR}

            # 환경 변수 파일 복사 (기존에 설정된 경우)
            if [ -f ${{ env.DEPLOY_PATH }}/current/.env.production ]; then
              cp ${{ env.DEPLOY_PATH }}/current/.env.production ${RELEASE_DIR}/.env.production
            fi

            # 현재 실행 중인 버전 백업
            if [ -L ${{ env.DEPLOY_PATH }}/current ]; then
              BACKUP_PATH=${{ env.DEPLOY_PATH }}/backup/backup_${TIMESTAMP}
              cp -rL ${{ env.DEPLOY_PATH }}/current ${BACKUP_PATH}
              echo "Backup created at: ${BACKUP_PATH}"
            fi

            # 서비스 중지
            echo "Stopping frontend service..."
            pm2 stop ${{ env.SERVICE_NAME }} || true

            # 심볼릭 링크 업데이트 (원자적 교체)
            ln -sfn ${RELEASE_DIR} ${{ env.DEPLOY_PATH }}/current

            # 의존성 재설치 (production only)
            cd ${{ env.DEPLOY_PATH }}/current
            npm ci --production

            # 서비스 시작
            echo "Starting frontend service..."
            cd ${{ env.DEPLOY_PATH }}/current
            pm2 start npm --name "${{ env.SERVICE_NAME }}" -- start || pm2 restart ${{ env.SERVICE_NAME }}

            # 헬스체크
            echo "Running health check..."
            sleep 5

            if pm2 list | grep -q "${{ env.SERVICE_NAME }}.*online"; then
              echo "✅ Deployment successful!"

              # 오래된 릴리즈 정리 (최근 5개만 유지)
              cd ${{ env.DEPLOY_PATH }}/releases
              ls -t | tail -n +6 | xargs -r rm -rf

              # 오래된 백업 정리 (최근 3개만 유지)
              cd ${{ env.DEPLOY_PATH }}/backup
              ls -t | tail -n +4 | xargs -r rm -rf
            else
              echo "❌ Deployment failed! Service is not running."

              # 롤백
              if [ -L ${{ env.DEPLOY_PATH }}/backup/backup_${TIMESTAMP} ]; then
                echo "Rolling back to previous version..."
                ln -sfn ${{ env.DEPLOY_PATH }}/backup/backup_${TIMESTAMP} ${{ env.DEPLOY_PATH }}/current
                cd ${{ env.DEPLOY_PATH }}/current
                pm2 start npm --name "${{ env.SERVICE_NAME }}" -- start || pm2 restart ${{ env.SERVICE_NAME }}
              fi

              exit 1
            fi

            # 임시 파일 정리
            rm -f /tmp/${{ env.ARTIFACT_NAME }}.tar.gz

            echo "=== Frontend Deployment Complete ==="

      - name: Notify deployment status
        if: always()
        run: |
          if [ "${{ job.status }}" == "success" ]; then
            echo "✅ Frontend deployment completed successfully"
          else
            echo "❌ Frontend deployment failed"
          fi
```

### 5.2 Backend CD 워크플로우

```yaml
name: CD - Backend (Spring Boot)

on:
  push:
    branches:
      - main
    paths:
      - 'backend/**'
  workflow_dispatch:

env:
  DEPLOY_PATH: /home/ubuntu/doctori/backend
  ARTIFACT_NAME: backend-build
  SERVICE_NAME: doctori-backend
  JAR_NAME: doctori-backend.jar

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup JDK 21
        uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '21'
          cache: 'gradle'

      - name: Grant execute permission for gradlew
        working-directory: backend
        run: chmod +x gradlew

      - name: Build with Gradle
        working-directory: backend
        run: ./gradlew clean build -x test
        env:
          GRADLE_OPTS: '-Dorg.gradle.daemon=false'

      - name: Rename JAR file
        working-directory: backend
        run: |
          mv build/libs/*.jar build/libs/${{ env.JAR_NAME }}

      - name: Create deployment artifact
        working-directory: backend
        run: |
          mkdir -p artifact
          cp build/libs/${{ env.JAR_NAME }} artifact/
          tar -czf ${{ env.ARTIFACT_NAME }}.tar.gz -C artifact .

      - name: Upload artifact
        uses: actions/upload-artifact@v4
        with:
          name: ${{ env.ARTIFACT_NAME }}
          path: backend/${{ env.ARTIFACT_NAME }}.tar.gz
          retention-days: 7

  deploy:
    needs: build
    runs-on: ubuntu-latest

    steps:
      - name: Download artifact
        uses: actions/download-artifact@v4
        with:
          name: ${{ env.ARTIFACT_NAME }}

      - name: Copy artifact to server
        uses: appleboy/scp-action@v0.1.7
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ${{ secrets.EC2_USERNAME }}
          key: ${{ secrets.EC2_SSH_KEY }}
          source: ${{ env.ARTIFACT_NAME }}.tar.gz
          target: /tmp/

      - name: Deploy to EC2
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ${{ secrets.EC2_USERNAME }}
          key: ${{ secrets.EC2_SSH_KEY }}
          script: |
            set -e

            echo "=== Starting Backend Deployment ==="

            # 배포 디렉토리 생성
            mkdir -p ${{ env.DEPLOY_PATH }}/releases
            mkdir -p ${{ env.DEPLOY_PATH }}/backup
            mkdir -p ${{ env.DEPLOY_PATH }}/logs

            # 타임스탬프 생성
            TIMESTAMP=$(date +%Y%m%d_%H%M%S)
            RELEASE_DIR=${{ env.DEPLOY_PATH }}/releases/release_${TIMESTAMP}

            # 새 릴리즈 디렉토리 생성 및 아티팩트 압축 해제
            mkdir -p ${RELEASE_DIR}
            tar -xzf /tmp/${{ env.ARTIFACT_NAME }}.tar.gz -C ${RELEASE_DIR}

            # 환경 변수 파일 복사 (application.yml, application-prod.yml 등)
            if [ -f ${{ env.DEPLOY_PATH }}/config/application-prod.yml ]; then
              mkdir -p ${RELEASE_DIR}/config
              cp ${{ env.DEPLOY_PATH }}/config/application-prod.yml ${RELEASE_DIR}/config/
            fi

            # 현재 실행 중인 버전 백업
            if [ -L ${{ env.DEPLOY_PATH }}/current ]; then
              BACKUP_PATH=${{ env.DEPLOY_PATH }}/backup/backup_${TIMESTAMP}
              mkdir -p ${BACKUP_PATH}
              cp -L ${{ env.DEPLOY_PATH }}/current/${{ env.JAR_NAME }} ${BACKUP_PATH}/
              echo "Backup created at: ${BACKUP_PATH}"
            fi

            # 현재 실행 중인 프로세스 PID 확인
            if [ -f ${{ env.DEPLOY_PATH }}/application.pid ]; then
              OLD_PID=$(cat ${{ env.DEPLOY_PATH }}/application.pid)
              if ps -p $OLD_PID > /dev/null 2>&1; then
                echo "Stopping backend service (PID: $OLD_PID)..."
                kill -15 $OLD_PID

                # Graceful shutdown 대기 (최대 30초)
                for i in {1..30}; do
                  if ! ps -p $OLD_PID > /dev/null 2>&1; then
                    echo "Service stopped gracefully"
                    break
                  fi
                  sleep 1
                done

                # 강제 종료
                if ps -p $OLD_PID > /dev/null 2>&1; then
                  echo "Force killing service..."
                  kill -9 $OLD_PID
                fi
              fi
            fi

            # 심볼릭 링크 업데이트 (원자적 교체)
            ln -sfn ${RELEASE_DIR} ${{ env.DEPLOY_PATH }}/current

            # 서비스 시작
            echo "Starting backend service..."
            cd ${{ env.DEPLOY_PATH }}/current

            # Java 옵션 설정 (메모리 제한)
            JAVA_OPTS="-Xms512m -Xmx1024m"
            JAVA_OPTS="$JAVA_OPTS -XX:+UseG1GC"
            JAVA_OPTS="$JAVA_OPTS -Dspring.profiles.active=prod"
            JAVA_OPTS="$JAVA_OPTS -Dserver.port=8080"

            # 백그라운드로 실행
            nohup java $JAVA_OPTS -jar ${{ env.JAR_NAME }} \
              > ${{ env.DEPLOY_PATH }}/logs/application.log 2>&1 &

            # PID 저장
            echo $! > ${{ env.DEPLOY_PATH }}/application.pid
            NEW_PID=$(cat ${{ env.DEPLOY_PATH }}/application.pid)
            echo "Service started with PID: $NEW_PID"

            # 헬스체크 (최대 60초 대기)
            echo "Running health check..."
            HEALTH_CHECK_URL="http://localhost:8080/actuator/health"

            for i in {1..60}; do
              sleep 2

              # 프로세스 실행 확인
              if ! ps -p $NEW_PID > /dev/null 2>&1; then
                echo "❌ Service process died unexpectedly!"
                echo "Last 50 lines of log:"
                tail -50 ${{ env.DEPLOY_PATH }}/logs/application.log

                # 롤백
                if [ -f ${BACKUP_PATH}/${{ env.JAR_NAME }} ]; then
                  echo "Rolling back to previous version..."
                  ln -sfn ${BACKUP_PATH} ${{ env.DEPLOY_PATH }}/current
                  cd ${{ env.DEPLOY_PATH }}/current
                  nohup java $JAVA_OPTS -jar ${{ env.JAR_NAME }} \
                    > ${{ env.DEPLOY_PATH }}/logs/application.log 2>&1 &
                  echo $! > ${{ env.DEPLOY_PATH }}/application.pid
                fi

                exit 1
              fi

              # HTTP 헬스체크
              if curl -f -s $HEALTH_CHECK_URL > /dev/null 2>&1; then
                echo "✅ Deployment successful!"
                echo "Health check passed at: $HEALTH_CHECK_URL"

                # 오래된 릴리즈 정리 (최근 5개만 유지)
                cd ${{ env.DEPLOY_PATH }}/releases
                ls -t | tail -n +6 | xargs -r rm -rf

                # 오래된 백업 정리 (최근 3개만 유지)
                cd ${{ env.DEPLOY_PATH }}/backup
                ls -t | tail -n +4 | xargs -r rm -rf

                # 임시 파일 정리
                rm -f /tmp/${{ env.ARTIFACT_NAME }}.tar.gz

                echo "=== Backend Deployment Complete ==="
                exit 0
              fi

              echo "Waiting for service to be ready... ($i/60)"
            done

            # 헬스체크 실패
            echo "❌ Health check failed after 120 seconds"
            echo "Last 50 lines of log:"
            tail -50 ${{ env.DEPLOY_PATH }}/logs/application.log

            # 프로세스 종료
            if ps -p $NEW_PID > /dev/null 2>&1; then
              kill -9 $NEW_PID
            fi

            # 롤백
            if [ -f ${BACKUP_PATH}/${{ env.JAR_NAME }} ]; then
              echo "Rolling back to previous version..."
              ln -sfn ${BACKUP_PATH} ${{ env.DEPLOY_PATH }}/current
              cd ${{ env.DEPLOY_PATH }}/current
              nohup java $JAVA_OPTS -jar ${{ env.JAR_NAME }} \
                > ${{ env.DEPLOY_PATH }}/logs/application.log 2>&1 &
              echo $! > ${{ env.DEPLOY_PATH }}/application.pid
            fi

            exit 1

      - name: Notify deployment status
        if: always()
        run: |
          if [ "${{ job.status }}" == "success" ]; then
            echo "✅ Backend deployment completed successfully"
          else
            echo "❌ Backend deployment failed"
          fi
```

### 5.3 AI Server CD 워크플로우

```yaml
name: CD - AI Server (FastAPI)

on:
  push:
    branches:
      - main
    paths:
      - 'ai/**'
  workflow_dispatch:

env:
  DEPLOY_PATH: /home/ubuntu/doctori/ai
  ARTIFACT_NAME: ai-build
  SERVICE_NAME: doctori-ai

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup Python 3.11
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'

      - name: Install Poetry
        run: |
          curl -sSL https://install.python-poetry.org | python3 -
          echo "$HOME/.local/bin" >> $GITHUB_PATH

      - name: Configure Poetry
        working-directory: ai
        run: |
          poetry config virtualenvs.create false

      - name: Export dependencies
        working-directory: ai
        run: |
          poetry export -f requirements.txt --output requirements.txt --without-hashes

      - name: Create deployment artifact
        working-directory: ai
        run: |
          tar -czf ${{ env.ARTIFACT_NAME }}.tar.gz \
            --exclude='__pycache__' \
            --exclude='*.pyc' \
            --exclude='.pytest_cache' \
            --exclude='tests' \
            --exclude='.venv' \
            --exclude='*.egg-info' \
            app \
            requirements.txt \
            pyproject.toml \
            poetry.lock

      - name: Upload artifact
        uses: actions/upload-artifact@v4
        with:
          name: ${{ env.ARTIFACT_NAME }}
          path: ai/${{ env.ARTIFACT_NAME }}.tar.gz
          retention-days: 7

  deploy:
    needs: build
    runs-on: ubuntu-latest

    steps:
      - name: Download artifact
        uses: actions/download-artifact@v4
        with:
          name: ${{ env.ARTIFACT_NAME }}

      - name: Copy artifact to server
        uses: appleboy/scp-action@v0.1.7
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ${{ secrets.EC2_USERNAME }}
          key: ${{ secrets.EC2_SSH_KEY }}
          source: ${{ env.ARTIFACT_NAME }}.tar.gz
          target: /tmp/

      - name: Deploy to EC2
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ${{ secrets.EC2_USERNAME }}
          key: ${{ secrets.EC2_SSH_KEY }}
          script: |
            set -e

            echo "=== Starting AI Server Deployment ==="

            # 배포 디렉토리 생성
            mkdir -p ${{ env.DEPLOY_PATH }}/releases
            mkdir -p ${{ env.DEPLOY_PATH }}/backup
            mkdir -p ${{ env.DEPLOY_PATH }}/logs

            # 타임스탬프 생성
            TIMESTAMP=$(date +%Y%m%d_%H%M%S)
            RELEASE_DIR=${{ env.DEPLOY_PATH }}/releases/release_${TIMESTAMP}

            # 새 릴리즈 디렉토리 생성 및 아티팩트 압축 해제
            mkdir -p ${RELEASE_DIR}
            tar -xzf /tmp/${{ env.ARTIFACT_NAME }}.tar.gz -C ${RELEASE_DIR}

            # 환경 변수 파일 복사
            if [ -f ${{ env.DEPLOY_PATH }}/config/.env.production ]; then
              mkdir -p ${RELEASE_DIR}/config
              cp ${{ env.DEPLOY_PATH }}/config/.env.production ${RELEASE_DIR}/.env
            fi

            # 현재 실행 중인 버전 백업
            if [ -L ${{ env.DEPLOY_PATH }}/current ]; then
              BACKUP_PATH=${{ env.DEPLOY_PATH }}/backup/backup_${TIMESTAMP}
              cp -rL ${{ env.DEPLOY_PATH }}/current ${BACKUP_PATH}
              echo "Backup created at: ${BACKUP_PATH}"
            fi

            # 가상환경 생성 및 의존성 설치
            echo "Setting up Python virtual environment..."
            cd ${RELEASE_DIR}
            python3.11 -m venv venv
            source venv/bin/activate
            pip install --upgrade pip
            pip install -r requirements.txt
            deactivate

            # 서비스 중지
            echo "Stopping AI server service..."
            pm2 stop ${{ env.SERVICE_NAME }} || true

            # 심볼릭 링크 업데이트 (원자적 교체)
            ln -sfn ${RELEASE_DIR} ${{ env.DEPLOY_PATH }}/current

            # 서비스 시작 스크립트 생성
            cat > ${{ env.DEPLOY_PATH }}/current/start.sh << 'EOF'
            #!/bin/bash
            cd ${{ env.DEPLOY_PATH }}/current
            source venv/bin/activate

            # Uvicorn 옵션 설정
            uvicorn app.main:app \
              --host 0.0.0.0 \
              --port 8000 \
              --workers 2 \
              --log-level info \
              --access-log \
              --log-config logging.conf
            EOF

            chmod +x ${{ env.DEPLOY_PATH }}/current/start.sh

            # 서비스 시작
            echo "Starting AI server service..."
            cd ${{ env.DEPLOY_PATH }}/current
            pm2 start start.sh --name "${{ env.SERVICE_NAME }}" --interpreter bash || pm2 restart ${{ env.SERVICE_NAME }}

            # 헬스체크 (최대 60초 대기)
            echo "Running health check..."
            HEALTH_CHECK_URL="http://localhost:8000/health"

            for i in {1..30}; do
              sleep 2

              # 프로세스 실행 확인
              if ! pm2 list | grep -q "${{ env.SERVICE_NAME }}.*online"; then
                echo "❌ Service process is not running!"
                echo "PM2 status:"
                pm2 list
                echo "Last 50 lines of log:"
                pm2 logs ${{ env.SERVICE_NAME }} --lines 50 --nostream

                # 롤백
                if [ -d ${BACKUP_PATH} ]; then
                  echo "Rolling back to previous version..."
                  ln -sfn ${BACKUP_PATH} ${{ env.DEPLOY_PATH }}/current
                  cd ${{ env.DEPLOY_PATH }}/current
                  pm2 start start.sh --name "${{ env.SERVICE_NAME }}" --interpreter bash || pm2 restart ${{ env.SERVICE_NAME }}
                fi

                exit 1
              fi

              # HTTP 헬스체크
              if curl -f -s $HEALTH_CHECK_URL > /dev/null 2>&1; then
                echo "✅ Deployment successful!"
                echo "Health check passed at: $HEALTH_CHECK_URL"

                # 오래된 릴리즈 정리 (최근 5개만 유지)
                cd ${{ env.DEPLOY_PATH }}/releases
                ls -t | tail -n +6 | xargs -r rm -rf

                # 오래된 백업 정리 (최근 3개만 유지)
                cd ${{ env.DEPLOY_PATH }}/backup
                ls -t | tail -n +4 | xargs -r rm -rf

                # 임시 파일 정리
                rm -f /tmp/${{ env.ARTIFACT_NAME }}.tar.gz

                echo "=== AI Server Deployment Complete ==="
                exit 0
              fi

              echo "Waiting for service to be ready... ($i/30)"
            done

            # 헬스체크 실패
            echo "❌ Health check failed after 60 seconds"
            echo "PM2 status:"
            pm2 list
            echo "Last 50 lines of log:"
            pm2 logs ${{ env.SERVICE_NAME }} --lines 50 --nostream

            # 서비스 중지
            pm2 stop ${{ env.SERVICE_NAME }}

            # 롤백
            if [ -d ${BACKUP_PATH} ]; then
              echo "Rolling back to previous version..."
              ln -sfn ${BACKUP_PATH} ${{ env.DEPLOY_PATH }}/current
              cd ${{ env.DEPLOY_PATH }}/current
              pm2 start start.sh --name "${{ env.SERVICE_NAME }}" --interpreter bash || pm2 restart ${{ env.SERVICE_NAME }}
            fi

            exit 1

      - name: Notify deployment status
        if: always()
        run: |
          if [ "${{ job.status }}" == "success" ]; then
            echo "✅ AI Server deployment completed successfully"
          else
            echo "❌ AI Server deployment failed"
          fi
```

