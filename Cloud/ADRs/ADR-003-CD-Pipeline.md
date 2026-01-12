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

### 1.4 현재 배포 및 운영 방식의 한계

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

- `main` 브랜치 병합 이후 배포 실패 시 신속한 롤백 및 복구 체계가 부재함
- 배포 시점마다 동일한 수동 작업을 반복 수행해야 함
- 배포 실패 시 원인 추적 및 복구에 시간이 소요됨
- 배포 책임이 특정 인원에게 집중될 가능성 존재
- 수동 배포 과정에서 발생하는 다운타임으로 인한 서비스 중단 리스크 존재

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
- **서비스 단계:** MVP 확장 단계
- **CI 도구:** GitHub Actions 사용 중

즉, 배포 대상 서버 수가 1대이며 배포 흐름이 단순하고, 이미 GitHub Actions를 중심으로 한 CI 파이프라인이 구축된 상태이다.

이러한 전제를 바탕으로, CI 도구(GitHub Actions)와 연계 가능한 다양한 CD 도구를 비교·검토하였다.
이에 따라 GitHub Actions(CI)와 조합 가능한 CD 도구로는 AWS CodeDeploy, Jenkins, ArgoCD 등 다양한 선택지가 존재한다.

#### 주요 CD 서비스별 특징 비교

| CD 도구 | 핵심 특징 | 장점 | 단점 |
|--------|----------|------|------|
| AWS CodeDeploy | AWS 전용 배포 서비스<br>EC2/ASG 중심 배포 | - 배포 이력·상태 관리 우수<br>- 롤백 기능 내장<br>- AWS 생태계와 강한 통합 | - S3 버킷 필수<br>- IAM 설정 복잡<br>- EC2 에이전트 설치 필요 |
| Jenkins (CD 용도) | 범용 자동화 서버 | - 배포 로직 자유도 높음<br>- 내부망 배포에 유리 | - 서버 직접 운영 필요<br>- 보안·플러그인 관리 부담 |
| ArgoCD | GitOps 기반 CD | - 선언적 배포<br>- K8s 표준 | - Kubernetes 필수<br>- Docker 전제 |
| GitHub Actions (CI+CD) | GitHub 네이티브 자동화 | - CI와 배포 흐름 단일화<br>- 추가 인프라 불필요<br>- 설정 단순 | - 고급 롤백 직접 구현 필요 |

#### 최종 선정 및 근거

AWS CodeDeploy, Jenkins, ArgoCD 등은 각각 성숙한 배포 기능과 장점을 제공하는 CD 도구이다. 특히 다중 인스턴스 환경, 무중단 배포, 체계적인 배포 이력 관리가 필요한 경우 유의미한 선택지가 될 수 있다.

하지만 현재 프로젝트는 단일 인스턴스 기반의 MVP 단계 서비스로, 배포 대상 서버 수와 배포 흐름이 단순한 상태이다.

이 환경에서 CD 전용 도구를 별도로 도입할 경우, S3 버킷 구성, IAM 권한 설계, 서버 에이전트 설치 및 관리 등의 추가적인 운영·관리 비용이 발생한다.

따라서 도구 수를 최소화하여 운영 복잡도를 줄이고 CI부터 배포까지의 흐름을 하나의 맥락에서 추적 가능하게 하며 현재 인프라 제약에 가장 부합하는 선택이라고 판단했다.

> **💡 최종 결정**  
> 
> 다음과 같은 이유로 **GitHub Actions를 CD 도구로 선정**했다.
> 
> - **단일 도구로 CI/CD 통합 관리**: 별도 CD 도구 없이 전체 파이프라인을 GitHub Actions에서 관리
> - **운영 복잡도 최소화**: 추가 인프라 구성 및 권한 관리 불필요
> - **현재 인프라와의 정합성**: 단일 EC2 환경에 최적화된 단순한 배포 흐름 구현
---

### 3.2 컴포넌트별 독립 CD 파이프라인 구성 (FE / BE / AI)

#### 3.2.1 개요
본 프로젝트는 다음 세 가지 컴포넌트로 구성된다.

* Frontend (Next.js)
* Backend (Spring Boot)
* AI Server (FastAPI)

| 구분 | 구성 내용 | 설계 의도 |
|------|----------|----------|
| 대상 컴포넌트 | Frontend / Backend / AI Server | 서비스 역할별 독립 배포 |
| 파이프라인 구조 | 컴포넌트별 개별 CD 파이프라인 | 동시 빌드·배포로 인한 자원 경쟁 방지 |
| 서버 자원 조건 | 단일 서버, 4GB RAM | 제한된 자원 환경 고려 |
| 주요 고려 사항 | CPU / Memory / Network Peak 방지 | 순간 부하로 인한 장애 예방 |
| 장애 영향 범위 | 개별 컴포넌트 단위 | 장애 전파 최소화 |
| 기대 효과 | 안정적 배포 및 운영 | 자원 제약 환경에서도 예측 가능한 배포 |

#### 3.2.2 독립 파이프라인 설계 배경
운영 서버는 4GB 메모리라는 제한된 자원 환경에서 동작하므로, 세 컴포넌트를 하나의 통합 파이프라인으로 동시에 빌드·배포할 경우 CPU 및 Memory Peak(순간 최대 부하)가 발생할 가능성이 높다.

특히 AI, FE, BE를 동시에 SCP로 전송하게 되면 CPU 및 네트워크 측면에서 과부하가 발생하여 서버 다운으로 이어질 수 있다.

이에 따라 본 프로젝트는 각 컴포넌트를 서로 독립적인 CD 파이프라인으로 분리하여 운영한다.

#### 3.2.3 설계 목적
이러한 설계의 목적은 다음과 같다.

* 특정 서비스의 변경 사항이 다른 서비스의 배포에 영향을 주지 않도록 격리
* 빌드 및 배포 시 발생하는 순간 부하 분산
* 장애 발생 시 영향 범위를 특정 컴포넌트로 한정

#### 3.2.4 동시 배포 제어 방안
각 컴포넌트가 독립적인 파이프라인을 가지더라도, 여러 컴포넌트의 배포가 동시에 트리거될 경우 서버 자원 경쟁이 발생할 수 있다.

이를 방지하기 위해 GitHub Actions의 `concurrency` 옵션을 활용하여 배포 단계를 직렬화한다.
```yaml
concurrency:
  group: production_deploy
  cancel-in-progress: false  # 하나가 끝나면 다음 배포가 이어지도록 설정
```

이 설정을 통해 어떤 컴포넌트든 배포 단계는 서버에 한 번에 하나씩만 수행되도록 차례를 세울 수 있으며, 이는 CPU, 메모리, 네트워크 자원의 순간적인 과부하를 방지한다.

#### 3.2.5 기대 효과
이를 통해 제한된 서버 자원 환경에서도 보다 안정적인 배포와 운영을 가능하게 한다.

---
### 3.3 CD 트리거 조건 및 배포 방식

#### 3.3.1 CD 트리거 조건
CD는 `main` 브랜치에 대한 CI 워크플로우가 성공적으로 완료된 후에만 자동으로 트리거된다.

`main` 브랜치에는 Branch Protection Rule을 설정하여 직접 push를 차단하고, 반드시 Pull Request를 통해서만 코드가 병합되도록 강제한다. 이때 CI 빌드 성공이 필수 조건으로 요구된다.

이를 통해 빌드·테스트·정적 분석을 통과한 검증된 아티팩트만 배포되며, 배포 기준을 명확히 할 수 있다.

#### 3.3.2 배포 방식 비교 및 선정

**배포 방식 비교:**

| 배포 방식 | 특징 | 장점 | 단점 |
|---------|------|------|------|
| **Continuous Deployment** | CI 성공 즉시 자동 배포 | - 배포 속도 최대화<br>- 수동 개입 불필요<br>- 배포 프로세스 단순화 | - 프로덕션 배포 전 최종 검토 불가 |
| **Continuous Delivery** | 수동 승인 후 배포 | - 배포 전 최종 검토 가능<br>- 배포 시점 제어 가능 | - 승인 대기로 인한 배포 지연<br>- 추가 수동 프로세스 필요 |

**선정 근거:**

본 프로젝트는 **Continuous Deployment(지속적 배포)** 방식을 채택한다.

Continuous Delivery는 배포 전 수동 승인 버튼을 통해 최종 검토를 수행할 수 있다는 장점이 있으나, 이는 다음과 같은 이유로 본 프로젝트에 적합하지 않다고 판단했다.

1. **중복된 검증 프로세스**: 이미 PR 리뷰, CI 파이프라인(빌드·테스트·정적 분석)을 통해 충분한 검증이 이루어진 상태에서, 배포 시점에 다시 한번 수동으로 확인할 필요성이 낮음
2. **배포 책임의 명확화**: `main` 브랜치 Merge 권한을 가진 개발자가 PR 승인 시점에 이미 해당 코드의 품질과 배포 가능성을 검토했으므로, 승인 버튼을 누르는 행위는 형식적 절차에 불과함
3. **배포 속도 최적화**: 수동 승인 대기 시간을 제거하여 빌드 완료 즉시 배포가 가능하도록 함

따라서 별도의 승인 절차를 두지 않으며, `main` 브랜치로의 Merge 권한을 가진 개발자가 해당 코드의 품질과 배포 결과에 대한 최종 책임을 진다는 개발 문화를 지향한다.

---

### **3.4 CD 전략 선택 및 고려 사항**

#### **3.4.1 배포 전략 우선 순위**

**[최우선 순위] 운영 안정성 및 복구 안정성**

배포 프로세스가 예측 가능하고 일관되게 동작하여, 실제 운영 환경과 동일한 조건에서 코드 변경사항이 오류 없이 정상적으로 프로덕션 환경에 반영되어야 한다.

배포 중 오류가 발생하더라도 추가 빌드 없이 즉시 이전 실행본으로 롤백할 수 있는 구조를 제공하여, 장애 발생 시 서비스 중단 시간을 최소화하고 신속한 복구가 가능해야 하며, 배포 도중 불완전한 상태가 외부에 노출되지 않도록 원자적 교체가 보장되어야 한다.

**[차순위] 운영 영향 최소화 및 변경 대응 효율성**

빌드와 배포 단계를 분리하여, 운영 서버에서는 실행 파일 교체 및 프로세스 재기동 등 운영 서비스에 영향을 주지 않는 최소한의 작업만 수행하도록 설계한다.

단일 인스턴스 환경에서도 배포 과정이 서비스 처리 성능에 영향을 미치지 않도록, 배포 도구 및 절차는 CPU·메모리 사용을 최소화하는 경량 구조를 지향한다.

또한 배포 흐름은 불필요한 복잡성을 제거하여, MVP 단계에서 빈번하게 발생하는 수정과 재배포 요청에 빠르고 반복 가능하게 대응할 수 있는 운영 효율성을 확보한다.

**[후순위] 확장성 및 고도화 가능성**

현재는 단일 서버 환경이지만, **향후 인프라 확장 시에도 동일한 배포 개념을 유지할 수 있어야 한다.**

기술을 전면 교체하지 않고도 **배포 전략을 단계적으로 고도화할 수 있는 여지**를 확보하는 것이 바람직하다.

#### **3.4.2 배포 전략별 핵심 특성 비교**

### 배포 전략 비교

| 배포 전략 | 핵심 메커니즘 | 장점 (Pros) | 단점 (Cons) |
|---------|-------------|------------|------------|
| **Recreate<br>(재시작)** | 기존 프로세스를 완전히 종료한 후 신규 버전을 기동함 | - 추가 자원 점유 없음<br>- 설정 및 구현이 매우 단순함<br>- 구/신버전 간 데이터 충돌 없음 | - 배포 중 서비스 중단(Downtime) 발생<br>- 롤백 시 재시작 시간만큼 추가 중단 |
| **Blue/Green** | 구버전(Blue)과 동일한 신버전(Green) 환경을 구성해 트래픽을 일시에 전환함 | - 서비스 중단 없음 (Zero Downtime)<br>- 즉각적인 롤백(스위칭) 가능<br>- 환경 격리가 완벽함 | - 동일 사양의 자원 2배 필요<br>- 로드밸런서/DNS 제어 설정 필요 |
| **Rolling Update** | 인스턴스를 순차적으로 하나씩 신버전으로 교체함 | - 서비스 중단 없이 점진적 배포<br>- 인스턴스 2대 이상 시 가용성 유지<br>- 자원 추가가 Blue/Green보다 적음 | - 배포 중 구/신버전 혼재 (호환성 이슈)<br>- 전체 배포 완료까지 시간 소요 |
| **Canary<br>(카나리)** | 소수 트래픽에만 신버전 노출 후 검증되면 전체 전환함 | - 실제 사용자 기반 안정성 검증 가능<br>- 오류 발생 시 피해 최소화<br>- 상세 모니터링 데이터 확보 용이 | - 트래픽 제어 로직 매우 복잡<br>- 배포 및 검증 시간이 가장 김 |

### [최우선] 운영 안정성 및 복구 안정성

운영 및 복구 안정성 측면에서 Recreate 방식은 구조적 단순함에도 불구하고 배포 시 필수적인 다운타임이 발생하여 서비스 가용성을 저해하는 명확한 한계가 있다. Rolling Update와 Canary는 트래픽 분산과 점진적 검증이 가능하다는 이점이 있으나, 현재의 단일 인스턴스 환경에서는 다중 노드 구축이 불가능하거나 복잡한 제어 비용으로 인해 안정성을 확보하기에 비효율적이다. 반면 Blue-Green은 신규 버전을 별도 포트에 미리 띄워 자가 진단을 수행할 수 있어 배포 전 운영 안정성을 확보하기 용이하며, 장애 시 Nginx 포트 스위칭만으로 즉각적인 원복이 가능한 강력한 복구 신속성을 제공한다. 다만 단일 서버 내 자원 경합 리스크가 존재하므로, 메모리 스왑(Swap)과 DB 하위 호환성이 전제될 때 비로소 최상의 복구 성능을 발휘할 수 있다.

----

### [차순위] 배포 속도 및 가용 자원 보호

배포 속도 및 가용 자원 보호 관점에서 Recreate는 프로세스 교체 주기가 짧아 속도면에서 유리하나, 배포 중 서비스 자원이 완전히 비활성화되는 공백기를 수반한다는 명확한 특징이 있습니다. Rolling Update와 Canary는 단계적 전환을 통해 운영 중인 자원을 보호하며 안정성을 유지하는 데 최적화되어 있으나, 단일 인스턴스라는 물리적 제약 아래서는 이를 제어하기 위한 설정 복잡도가 오히려 배포 효율을 저해할 가능성이 큽니다. 반면 Blue-Green은 신규 환경을 미리 구성한 후 일시에 전환함으로써 배포 속도를 확보하고 가용성을 유지하는 절충안이 될 수 있습니다. 다만, 단일 서버 내에서 두 버전이 일시적으로 자원을 중첩 점유하는 특성상 메모리 피크에 대한 기술적 관리 대책이 수반되어야 가용 자원을 온전히 보호할 수 있습니다.

### [후순위] 확장성 및 고도화 가능성

확장성 및 고도화 가능성 관점에서 Recreate 방식은 시스템 규모가 커질수록 수동적 제어의 한계가 명확해져, 무중단 환경이나 대규모 트래픽을 처리하기 위한 수평적 확장(Horizontal Scaling)으로의 발전 가능성이 상대적으로 낮습니다. Rolling Update는 현대적인 클라우드 네이티브 환경에서 표준으로 활용되는 만큼, 인스턴스 증설에 따라 가장 유연하게 시스템을 확장할 수 있는 기술적 토대를 제공합니다. Canary는 정교한 트래픽 제어 및 모니터링 시스템과 결합하여 데이터 기반의 배포 자동화로 진화할 수 있는 잠재력이 가장 높으며, 서비스 성장에 따른 고급 운영 기술 도입에 유리합니다. Blue-Green은 현재의 단일 노드 구성을 넘어 향후 로드 밸런서를 도입한 멀티 인스턴스 환경으로 전환할 때 인프라 구조의 큰 변경 없이도 확장성을 확보할 수 있는 가교 역할을 수행합니다

### 최종 CD 전략 채택: **Blue/Green**
운영 및 복구 안정성 관점에서 Recreate는 서비스 중단이 불가피하며, Rolling Update와 Canary는 단일 노드 내 다중 제어 환경 구축에 따른 오버헤드가 커 실익이 낮습니다. 반면 Blue-Green은 가동 직후 실제 운영 환경과 동일한 조건에서 E2E 테스트를 수행해 에러를 사전에 포착할 수 있는 '논리적 스테이징' 환경을 제공하여 배포 안정성을 획기적으로 높입니다. 또한 장애 발생 시 즉각적인 포트 스위칭만으로 롤백이 가능해 복구 시간(MTTR)을 최소화할 수 있으며, 배포 시의 자원 중첩은 Swap 설정과 구버전의 신속한 정리를 통해 충분히 통제 가능합니다. 장기적인 확장성 측면에서도 로드 밸런서 기반의 멀티 인스턴스 환경으로 전환하기 위한 기술적 가교 역할을 수행한다는 이점이 있습니다. 결론적으로 자원 제약 하에서 무중단 가동과 사전 검증, 신속한 복구라는 목표를 가장 균형 있게 충족하는 전략적 대안이 됩니다.

---

## 4. Blue/Green 배포 운영 수칙 및 가이드라인

### 4.1 풀스택 통합 Blue/Green 포트 운영 정책

단일 노드 내에서 FE, BE, AI 전체 서비스를 하나의 논리적 단위로 묶어 관리하며, 세트 단위의 상호 배타적 포트(Port Sets) 운영 방식을 채택한다. 배포 시점에 신규 버전 세트를 일시적으로 병행 기동하여 검증한 후, Nginx를 통해 트래픽을 일괄 전환(Atomic Switch)하고 구버전 자원을 즉시 회수한다.

#### 1. 서비스 세트별 포트 할당 규칙

| 서비스 구분 | Set A (Blue 계열) | Set B (Green 계열) | 비고 |
|-------------|-------------------|-------------------|------|
| Backend (Spring) | 8080 | 8081 | API 서버 |
| Frontend (Next.js) | 3000 | 3001 | 웹 렌더링 서버 |
| AI Service (FastAPI) | 5000 | 5001 | 모델 추론 서버 |
| 운영 상태 | 현재 활성(Active) 시 | 현재 대기(Idle) 시 | Nginx 변수 파일로 제어 |

**운영 수칙**: 특정 포트가 아닌 '세트(Set)'를 기준으로 배포 대상을 결정한다. Nginx가 Set A를 바라보고 있다면 차기 배포 타겟은 무조건 Set B가 된다.

---

#### 2. 포트 전환 시나리오

#### ① [평시 상태] 단일 세트 운영

- **상태**: Set A(8080, 3000, 5000) 프로세스만 실행 중.
- **트래픽**: Client → Nginx(80/443) → Set A 포트들로 연결.
- **자원**: 약 1.3GB 점유 (Set B는 미실행 상태로 자원 점유 0).

#### ② [배포 시작] 신규 세트 순차 기동 및 검증

- **동작**: 유휴 세트인 Set B(8081, 3001, 5001)에 신규 아티팩트를 배포.
- **자원 관리**: 메모리 피크 방지를 위해 BE → AI → FE 순서로 순차 기동 수행.
- **검증**: 외부 트래픽 유입 전, 내부 포트(Set B)를 대상으로 전체 스택의 연동 상태 및 Health Check 수행.

#### ③ [전환 완료] 원자적 스위칭 및 자원 회수

- **스위칭**: 검증 성공 시 Nginx의 포트 변수 설정 파일(`service-env.inc`)을 일괄 수정(A→B) 후 `reload`.
- **결과**: Client → Nginx(80/443) → Set B 포트로 즉시 연결 전환 (Downtime 0).
- **회수**: 전환 확인 즉시 기존 Set A의 모든 프로세스를 종료하여 점유 메모리 즉시 반환.

---

#### 3. 4GB RAM 환경에서의 안정성 확보 수칙

| 상태 | 메모리 점유량 | 남은 용량 (4GB 기준) | 판단 |
|------|---------------|---------------------|------|
| 평시 (v1 운영 중) | 1.3 GB | 2.7 GB | 매우 안정적 |
| 배포 중 (v1 + v2 공존) | 2.5 GB ~ 3.0 GB | 1.0 GB ~ 1.5 GB | 가능하나 주의 필요 |

- **메모리 임계치 제어**: 두 세트 공존 시 순간 점유율이 3GB를 상회할 수 있으므로, 각 서비스의 최대 메모리(JVM Heap 등)를 명시적으로 제한한다.
- **Swap 활성화**: 메모리 피크 시 시스템 다운 방지를 위해 최소 2GB 이상의 Swap Space를 상시 확보한다.
- **즉시 종료 정책**: Nginx 전환 성공 이벤트 발생 즉시 구버전 프로세스를 종료(SIGTERM)하여 '공존 시간'을 최소화한다.

---
## 4.2 Nginx 리버스 프록시 설정 및 무중단 스위칭 기법

### 1. 멀티 서비스 포트 스위칭을 위한 가변 설정(Include)

단일 변수가 아닌, FE/BE/AI 전체 세트의 포트 정보를 하나의 파일에서 관리하여 **원자적 스위칭(Atomic Switch)**을 구현합니다.

#### 변수 설정 파일 (`/etc/nginx/conf.d/service-env.inc`) 구조

배포 스크립트가 세트(Set) 전환 시 이 파일의 내용을 통째로 갈아끼웁니다.
```nginx
# Set A 가동 시 예시
set $fe_port 3000;
set $be_port 8080;
set $ai_port 5000;
```

#### Nginx 메인 구성 예시 (`/etc/nginx/sites-available/default`)

각 서비스의 `location` 블록은 사전에 정의된 변수를 참조합니다.
```nginx
server {
    listen 80;
    include /etc/nginx/conf.d/service-env.inc; # 모든 location에서 변수 공유

    # Frontend (Next.js)
    location / {
        proxy_pass http://localhost:$fe_port;
        include proxy_params;
    }

    # Backend (Spring Boot)
    location /api/ {
        proxy_pass http://localhost:$be_port;
        include proxy_params;
    }

    # AI Service (FastAPI)
    location /ai/ {
        proxy_pass http://localhost:$ai_port;
        include proxy_params;
    }
}
```

---

### 2. 원자적(Atomic) 통합 전환 프로세스

기존에는 포트 하나만 바꿨지만, 이제는 세트 단위로 파일 내용을 한 번에 덮어씁니다.

1. **설정 파일 일괄 업데이트**:
   - Set B로 전환 시: `printf "set \$fe_port 3001;\nset \$be_port 8081;\nset \$ai_port 5001;" > /etc/nginx/conf.d/service-env.inc`

2. **문법 검증**: `nginx -t` 실행.

3. **무중단 반영**: `systemctl reload nginx` 실행.
   - 이 순간, 모든 서비스(FE/BE/AI)로 향하는 트래픽이 동시에 신규 버전 세트로 전환됩니다.

---

### 3. 무중단 리로드(Reload)의 기술적 원리

(이 부분은 기존 내용이 매우 정확하므로 그대로 유지하되, '전체 서비스' 관점으로 문구만 다듬습니다.)

- **Master Process**: 신규 설정 파일(변경된 3개의 포트)을 로드합니다.
- **Worker Processes**: `reload` 시점에 기존 요청을 처리하던 워커는 구버전 포트(Set A)로 연결을 마무리하고 종료되며, 신규 워커는 즉시 신규 포트(Set B)로 트래픽을 전달합니다.
- **결과**: 사용자는 FE, BE, AI 간의 버전 불일치(Mismatch) 현상 없이 완벽히 동기화된 신규 서비스 세트를 경험하게 됩니다.

---

## 4.3 실행 경로 및 환경 격리 (Execution Path Isolation)

단일 인스턴스 내에서 두 개의 서비스 세트(Set A, Set B)가 서로의 자원(파일, 로그, 설정)을 침범하지 않도록 물리적/논리적 격리를 수행합니다.

### 세트별 고정 디렉토리 구조

- 배포 경로를 `/app/set-a`와 `/app/set-b`로 고정하여 관리합니다.
- 무한히 늘어나는 버전별 디렉토리 관리가 필요 없으며, 현재 배포되지 않는 유휴 세트 디렉토리를 배포 시점에 '비우고 새로 쓰기(Clean Install)' 함으로써 디스크 공간을 예측 가능하게 관리합니다.

### 환경 설정 및 로그 격리

- **PID/로그 분리**: 각 세트 내부에 `logs/`, `pids/` 폴더를 별도로 두어, 구버전과 신버전의 프로세스 ID 및 로그 파일이 덮어씌워지는 것을 원천 차단합니다.
- **포트 주입**: 각 세트의 실행 스크립트(또는 `.env`)는 해당 세트에 할당된 전용 포트(예: Set B는 8081, 3001, 5001)를 고정적으로 참조합니다.

### 심볼릭 링크를 통한 '운영(Current)' 관리

- `/app/current` 심볼릭 링크가 현재 활성화된 세트(A 또는 B)를 가리키게 하여, 운영 관리자나 백업 스크립트가 항상 '현재 서비스 중인 파일'에 쉽게 접근할 수 있도록 합니다.

---

## 4.4 통합 세트 검증 (Full-Stack Health Check & E2E)

단일 컴포넌트의 생존 확인을 넘어, 신규 세트 내의 FE-BE-AI가 유기적으로 통신하는지를 최종 전환 전 검증합니다.

### 신규 세트 내부 연동 검증 (Internal Set Test)

- **Target**: 외부 트래픽이 유입되기 전인 유휴 세트(예: Set B).
- **검증 내용**: 신규 Frontend(3001)가 신규 Backend(8081)의 API를 정상적으로 호출하고, Backend가 신규 AI Server(5001)로부터 결과를 받아오는지 확인합니다. (이때 운영 중인 Set A에는 아무런 영향을 주지 않습니다.)

### 컴포넌트별 헬스체크 리스트

- **Backend**: DB 커넥션 및 API 엔드포인트 응답성 확인.
- **AI Server**: 모델 로드 완료 및 추론 API 정상 작동 여부.
- **Frontend**: SSR(Server Side Rendering) 페이지 렌더링 성공 여부.

### 전환 차단 및 즉시 회수 (Fail-fast)

- 위 검증 과정 중 **단 하나라도 실패(Fail)**할 경우, Nginx 전환을 중단합니다.
- 실패한 신규 세트의 프로세스를 즉시 종료(Cleanup)하여, 배포 시도 중 점유했던 메모리를 즉시 반환하고 기존 세트(Active Set)의 안정성을 보호합니다.

---

## 4.5 풀스택 자원 제어 및 프로세스 관리 정책

단일 노드의 한정된 자원(4GB RAM) 내에서 전체 서비스 세트(FE/BE/AI)가 안전하게 교체될 수 있도록 엄격한 리소스 점검 및 프로세스 제어 로직을 수행합니다.

### 1. 배포 전 가용 리소스 임계치 점검

- **여유 메모리 확인 (Pre-flight Check)**: 신규 세트 기동 전, 시스템의 가용 메모리가 최소 1.5GB ~ 2.0GB 이상인지 확인합니다. 만약 가용 메모리가 부족할 경우 배포를 즉시 중단하여 운영 중인 세트의 OOM(Out of Memory)을 방지합니다.
- **Swap Space 확보**: 메모리 피크 발생 시 커널이 프로세스를 강제 종료(OOM Killer)하지 않도록 최소 2GB 이상의 Swap 영역이 활성화되어 있는지 점검합니다.

---

### 2. 세트 내 서비스 순차 기동 (Resource Smoothing)

전체 세트를 한꺼번에 실행할 경우 발생하는 CPU 및 RAM 부하를 분산하기 위해 세트 내 서비스를 순차적으로 실행합니다.

- **기동 순서**: Backend(JVM 최적화) → AI Service(모델 로드) → Frontend(웹 가동)
- **지연 실행**: 각 서비스 사이에는 최소 10~20초의 대기 시간을 두어, 이전 서비스의 메모리 할당(Heap 할당 및 라이브러리 로드)이 안정화된 후 다음 서비스를 기동합니다.

---

### 3. 구버전 세트 즉시 및 일괄 종료 (Post-Switch Cleanup)

신규 세트로의 Nginx 전환이 성공하면, 구버전 세트에 속한 모든 프로세스를 지체 없이 종료하여 자원을 회수합니다.

- **일괄 종료**: 구버전 세트에 할당된 모든 포트(예: 8080, 3000, 5000)의 프로세스를 식별하여 즉시 종료합니다.
- **Graceful Termination**: `SIGTERM`을 통해 현재 처리 중인 요청을 안전하게 마칠 수 있도록 배려하되, 전환 성공 직후에 실행하여 '두 세트가 공존하는 시간'을 최소화합니다.

---

### 4. 고정 실행 경로(Set A/B) 자동 정리

- **Target Directory 클리닝**: 신규 배포 시, 배포 대상이 된 유휴 세트 디렉토리(예: `/app/set-b`)의 이전 빌드물과 로그를 모두 삭제하여 디스크 공간을 확보한 뒤 배포를 시작합니다.
- **영구 로그 보존**: 배포 디렉토리와 분리된 공용 로그 디렉토리(`/var/log/app/`)를 운영하여, 세트가 삭제되더라도 과거 배포 이력 및 장애 로그를 추적할 수 있도록 관리합니다.

---
## 4.6 통합 세트 즉각 원복 (Immediate Full-Stack Fallback)

배포 전환 직후 신규 세트(FE/BE/AI)에서 심각한 오류가 감지될 경우, 전체 서비스 스택을 즉시 이전 안정화 세트로 환원하여 가용성을 최우선으로 확보합니다.

### 전체 세트 일괄 스위칭 (Set-level Rollback)

- **원리**: 단일 포트 수정이 아닌, Nginx의 `service-env.inc` 파일을 이전 세트의 포트 정보(예: Set B → Set A)로 일괄 복구하여 트래픽 경로를 한 번에 되돌립니다.
- **원자적 복구**: `nginx -s reload`를 통해 모든 서비스(FE, BE, AI)의 라우팅을 1~3초 내외의 짧은 시간 안에 안정적인 이전 버전으로 동시에 복구합니다.

### 자동 롤백 트리거 및 골든 타임

- **감시 지표**: Nginx 전환 직후 실시간 모니터링을 통해 5xx 에러율 급증, 주요 API 타임아웃, FE 렌더링 실패 등을 감지합니다.
- **실행 시점**: 자원 회수(Cleanup) 로직이 실행되기 전, 즉 **'구버전 프로세스가 아직 살아있는 찰나의 순간'**에 이상이 감지되면 자동으로 포트를 원복합니다. (회수 로직에 수 초간의 지연 시간을 두어 롤백 안정성을 확보합니다.)

### 무빌드(No-build) 복구 원칙

- 이미 검증되어 실행 중이던 이전 세트 프로세스를 재활용하므로 재빌드, 아티팩트 전송, 재기동에 따른 2차 장애 리스크를 원천 차단합니다.

---

## 4.7 DB 하위 호환성 및 데이터 보호 (DB Compatibility)

애플리케이션은 세트로 교체되지만 데이터베이스는 단일 인스턴스로 유지되므로, 롤백 발생 시에도 이전 버전의 세트가 정상 동작할 수 있도록 **하위 호환성(Backward Compatibility)**을 반드시 유지합니다.

### '추가' 중심의 스키마 변경 (Add-only Policy)

- **원칙**: 기존 컬럼의 삭제나 이름 변경을 지양하고, 신규 기능에 필요한 필드는 '추가'하는 방식으로 반영합니다.
- **효과**: 롤백을 통해 구버전 앱 세트가 다시 DB에 연결되더라도, 자신이 사용하던 컬럼들이 그대로 유지되어 있어 즉각적인 서비스 재개가 가능합니다.

### 데이터 정합성 및 안전장치

- **사전 백업**: 스키마 변경이 포함된 배포 직전에는 주요 테이블의 스냅샷을 생성하여, 마이그레이션 실패 시의 데이터 복구 환경을 마련합니다.
- **Nullable 설정**: 신규 추가 컬럼은 반드시 `NULL` 허용 또는 `Default` 값을 설정합니다. 이는 롤백 후 구버전 앱이 데이터를 입력할 때 신규 필드 누락으로 인한 DB 에러를 방지하기 위함입니다.
- **로직 일관성 검토**: 신규 버전 세트가 생성한 데이터 형식이 구버전 세트의 비즈니스 로직과 충돌하지 않는지 설계 단계에서 검토하여, 애플리케이션 원복 후의 데이터 정합성을 보장합니다.
---
## 5. CD 파이프라인

graph LR
    subgraph Phase1["🔨 CI: Build & Test"]
        direction LR
        A1[Code Push] --> A2[Setup] --> A3[Dependencies] --> A4[Tests] --> A5[Build] --> A6[Upload Artifact]
    end
    
    subgraph Phase2["🎯 Target ID"]
        direction LR
        B1[SSH Connect] --> B2[Read Nginx Config] --> B3{Active Set?}
        B3 -->|A| B4[Target: B]
        B3 -->|B| B5[Target: A]
    end
    
    subgraph Phase3["📦 Deploy"]
        direction LR
        C1[Download] --> C2[Clean Dir] --> C3[Transfer Files]
    end
    
    subgraph Phase4["🚀 Startup"]
        direction LR
        D1[BE:8081] --> D2[Wait 10s] --> D3[AI:5001] --> D4[Wait 10s] --> D5[FE:3001]
    end
    
    subgraph Phase5["✅ Validate"]
        direction LR
        E1[Health Check] --> E2{All Online?}
        E2 -->|Yes| E3[Integration Test]
        E2 -->|No| E4[❌ Kill New Set]
        E3 --> E5{E2E Pass?}
        E5 -->|Yes| E6[✅ Ready]
        E5 -->|No| E4
    end
    
    subgraph Phase6["⚡ Switch"]
        direction LR
        F1[Update Config] --> F2[nginx -t] --> F3[nginx reload] --> F4[Traffic Switched]
    end
    
    subgraph Phase7["🧹 Cleanup"]
        direction LR
        G1[Wait 5s] --> G2{Errors?}
        G2 -->|Yes| G3[🔄 Rollback]
        G2 -->|No| G4[✅ Success] --> G5[Kill Old Set]
        G3 --> G7[nginx reload]
    end
    
    Phase1 --> Phase2
    Phase2 --> Phase3
    Phase3 --> Phase4
    Phase4 --> Phase5
    Phase5 --> Phase6
    Phase6 --> Phase7
    
    style A6 fill:#e3f2fd,stroke:#1976d2,stroke-width:2px
    style B4 fill:#fff9c4,stroke:#f57f17,stroke-width:2px
    style B5 fill:#fff9c4,stroke:#f57f17,stroke-width:2px
    style E4 fill:#ffcdd2,stroke:#d32f2f,stroke-width:2px
    style E6 fill:#c8e6c9,stroke:#388e3c,stroke-width:2px
    style F4 fill:#b3e5fc,stroke:#0277bd,stroke-width:2px
    style G3 fill:#ffcdd2,stroke:#d32f2f,stroke-width:2px
    style G4 fill:#c8e6c9,stroke:#388e3c,stroke-width:2px

---

## 5.1 CI (Continuous Integration) 단계: 빌드 및 검증

운영 서버의 리소스(RAM/CPU) 보호를 위해 빌드 부하를 외부로 격리하며, 배포 단위를 불변의 아티팩트 세트로 고정합니다.

- **5.1.1 코드 푸시 및 트리거**: `main` 브랜치 Merge 시 배포 프로세스 자동 시작.
- **5.1.2 CI 빌드 및 테스트**: 외부 러너에서 FE/BE/AI 개별 또는 통합 빌드 수행 및 유닛 테스트 통과 필수.
- **5.1.3 통합 아티팩트 관리**: 빌드된 결과물을 GitHub Artifacts에 업로드. 이때 각 아티팩트는 어떤 서비스 세트(FE, BE, AI)인지 명확히 식별 가능한 메타데이터를 포함함.

---

## 5.2 CD (Continuous Deployment) 단계: 무중단 세트 전환

운영 서버에서는 빌드 작업을 생략하고, 오직 아티팩트 배치와 프로세스 스위칭만 수행하여 자원 효율을 극대화합니다.

### 5.2.1 배포 타겟 세트 식별 (Target Identification)

- 운영 서버 접속 후 Nginx 설정(`service-env.inc`)을 확인하여 현재 활성화된 세트(Set A 또는 Set B)를 감지합니다.
- 현재 Set A가 운영 중이라면, 배포 타겟을 유휴 상태인 Set B로 자동 결정합니다.

### 5.2.2 타겟 경로 정제 및 아티팩트 배치 (Clean & Deploy)

- **경로 정제**: 타겟 세트 디렉토리(예: `/app/set-b/`)의 기존 파일을 모두 삭제하여 디스크 공간을 확보합니다.
- **전송**: GitHub Artifacts에서 다운로드한 신규 실행 파일들을 해당 세트 경로로 전송합니다.

### 5.2.3 신규 세트 순차 기동 (Sequential Startup - 수정 필수)

- **주의**: 기존 운영 중인 프로세스를 절대 먼저 종료하지 않습니다.
- **순차 실행**: 4GB RAM의 피크 부하를 방지하기 위해 Backend → AI Server → Frontend 순서로 기동합니다.
- **포트 할당**: 해당 세트에 지정된 전용 포트(Set B 기준: 8081, 5001, 3001)로 프로세스를 실행합니다.

### 5.2.4 통합 세트 검증 (Integration Health Check)

- 신규 세트 내부의 모든 컴포넌트가 정상 기동되었는지 헬스체크를 수행합니다.
- 단순 프로세스 체크가 아닌, 신규 세트끼리(FE-BE-AI) 서로 정상적인 응답을 주고받는지 최종 확인합니다.

### 5.2.5 원자적 트래픽 전환 (Atomic Switching)

- 검증 성공 시, Nginx 변수 파일(`service-env.inc`)의 모든 포트 번호를 신규 세트의 번호로 일괄 수정합니다.
- `nginx -s reload`를 실행하여 1~3초 내에 모든 트래픽을 신규 세트로 즉시 전환합니다.

### 5.2.6 구버전 세트 종료 및 자원 회수 (Cleanup - 위치 이동)

- 트래픽 전환이 성공적으로 완료된 것을 확인한 직후, 구버전 세트(Set A)의 모든 프로세스를 종료합니다.
- 이를 통해 배포 순간에만 일시적으로 상승했던 메모리 점유율을 즉시 평시 수준(1.3GB 내외)으로 환원합니다.

---

### 5.3 검증 및 롤백 단계: 서비스 가용성 보장

### 5.3.1 통합 세트 헬스 체크 (Full-Stack Health Check)

단순 프로세스 생존 여부가 아니라, 신규 세트 내 컴포넌트 간 연동성을 기준으로 성공 여부를 판단합니다.

- **검증 대상**: 외부 트래픽이 차단된 상태의 유휴 세트(예: Set B - 8081, 3001, 5001).
- **컴포넌트별 엔드포인트**:
  - Backend: `http://localhost:8081/actuator/health` (DB 및 외부 API 연동 상태 확인)
  - AI Server: `http://localhost:5001/health` (모델 로드 완료 및 추론 가능 여부)
  - Frontend: `http://localhost:3001/` (SSR 렌더링 및 정적 자원 응답 확인)
- **내부 연동 검증(Deep Check)**: 신규 FE(3001)가 신규 BE(8081)를 통해 데이터를 정상적으로 호출하는지 내부 네트워크망 내에서 최종 확인합니다.

---

### 5.3.2 핵심 경로 검증 (Lightweight E2E / Smoke Test)

Nginx 전환 직전, 가장 빈번하게 발생하는 사용자 시나리오를 자동화 스크립트로 검증합니다.

- **스모크 테스트 범위**: '로그인 → 데이터 조회 → AI 분석 요청 → 결과 저장' 등 핵심 비즈니스 경로.
- **외부 연동 무결성**: 실제 운영 DB 및 외부 서비스와 통신 시 예외 발생 여부를 확인합니다.
- **차단 로직**: 헬스 체크 또는 E2E 테스트 중 단 하나라도 실패하거나 타임아웃 발생 시, Nginx 전환을 즉시 중단하고 배포 실패(Fail)를 선언합니다.

---

### 5.3.3 즉각적 롤백 시나리오 및 실행 (Immediate Fallback)

Blue/Green 방식의 최대 장점인 **'초단위 원복'**을 활용합니다.

#### 시나리오 A: 전환 전 검증 실패 (Pre-switch Fail)

- **상황**: 신규 세트(Set B) 기동 후 헬스 체크 또는 E2E 테스트 실패.
- **대응**: Nginx 전환을 수행하지 않음. 즉시 신규 세트(Set B) 프로세스를 종료하여 메모리 자원을 회수하고 기존 세트(Set A) 운영을 유지함.

#### 시나리오 B: 전환 후 이상 감지 (Post-switch Anomaly)

- **상황**: Nginx 전환 직후 실시간 모니터링에서 5xx 에러나 Latency 급증 감지.
- **대응**: 구버전 세트(Set A)를 종료하기 전 '골든 타임' 내에 Nginx 설정을 이전 포트(Set A)로 즉시 원복(Fallback)함.
- **복구 속도**: 이미 가동 중인 프로세스로 라우팅만 변경하므로 1~3초 내외로 복구 완료.

---

### 5.3.4 리스크 제어 및 복구 가시성

- **무빌드 복구**: 롤백 시 재빌드나 아티팩트 재전송 과정이 없으므로, 네트워크나 인프라 장애 시에도 100% 성공하는 복구 경로를 확보합니다.
- **자동화 알림**: 롤백 발생 시 Slack/이메일을 통해 '배포 실패 및 자동 원복 완료' 알림을 발송하여 담당자가 즉시 원인 분석(Log Trace)에 착수할 수 있도록 합니다.

---
    
### 5.4 배포 모니터링 및 알림 체계

상황의 시급성에 따라 알림 레벨을 차등화하여 담당자의 대응 효율을 높입니다.

| 상황 | 알림 레벨 | 알림 채널 | 대응 정책 |
|------|-----------|-----------|-----------|
| 배포 성공 | INFO | Discord | 익일 업무 시간 확인 |
| 배포 실패 + 자동 롤백 성공 | WARNING | Discord + 이메일 | 익일 원인 분석 및 재배포 준비 |
| 롤백 실패 (서비스 중단) | CRITICAL | Discord + 긴급 호출 | 즉시 개입 및 수동 복구 |

**운영 원칙**: 자동 롤백을 기본으로 하여 담당자 부담을 최소화하되, 롤백 실패 등 치명적 상황에만 즉시 개입을 요청합니다.

---

#### 5.4.1 즉각적 포트 원복 (Immediate Fallback)

Blue/Green 방식의 이점을 활용하여 초단위 롤백을 수행합니다.

- **원리**: 신규 포트(Green) 전환 후 에러 발생 시, Nginx 설정을 이전 포트(Blue)로 즉시 환원하고 `reload`를 수행합니다.
- **속도**: 이미 구버전 프로세스가 가동 중인 상태에서 라우팅만 변경하므로, 1~3초 이내에 서비스 복구가 가능합니다. (기존 아티팩트 재실행 방식보다 압도적으로 빠름)

---

#### 5.4.2 배포 시간대 및 점검 정책

트래픽 특성을 고려하여 배포 위험을 물리적으로 분산합니다.

#### 시간대별 배포 정책

- **권장 시간 (00:00 ~ 06:00)**: 사용자 트래픽 최소 시간대. 자동 배포 및 자동 롤백 중심 운영.
- **업무 시간 (09:00 ~ 18:00)**: 긴급 핫픽스만 허용. 수동 배포 및 실시간 모니터링 필수.

#### 점검 페이지(UX 보호)

- 예상치 못한 장애나 대규모 마이그레이션 시, Nginx에서 502 에러 대신 '서비스 점검 안내 페이지'를 송출합니다.
- 10초 자동 새로고침 로직을 포함하여 서비스 정상화 시 사용자가 즉시 재접속할 수 있도록 설계합니다.

---

### 5.5 GitHub Secrets 관리 및 보안

CD 파이프라인 구현을 위해서는 민감 정보(SSH Key, 서버 IP 등)를 안전하게 관리해야 한다.

GitHub Secrets를 통해 이러한 정보를 암호화하여 저장하고, 워크플로우 실행 시에만 복호화하여 사용한다.

#### 5.5.1 필수 Secrets 목록

| Secret 이름 | 설명 | 형식 | 예시 |
|------------|------|------|------|
| `EC2_HOST` | 배포 대상 서버의 Public IP 또는 도메인 | 문자열 | `13.125.xxx.xxx` 또는 `api.example.com` |
| `EC2_USERNAME` | SSH 접속 사용자명 | 문자열 | `ubuntu` (EC2 Ubuntu 기본값) |
| `EC2_SSH_KEY` | SSH Private Key 전체 내용 | 멀티라인 문자열 | `-----BEGIN ... END-----` 포함 전체 |

#### 5.5.2 SSH Private Key 형식 주의사항

**올바른 형식** (반드시 전체 내용 포함):
```
-----BEGIN OPENSSH PRIVATE KEY-----
b3BlbnNzaC1rZXktdjEAAAAABG5vbmUAAAAEbm9uZQAAAAAAAAABAAABlwAAAAdzc2gtcn
... (여러 줄) ...
-----END OPENSSH PRIVATE KEY-----
```

**흔한 실수**:
- ❌ 헤더/푸터 누락 (`BEGIN`/`END` 줄 제외)
- ❌ 줄바꿈 제거 (한 줄로 만들기)
- ❌ Public Key 입력 (`.pub` 파일 내용)
- ❌ 공백이나 탭 문자 추가

**검증 방법**:
```bash
# Private Key 파일 전체 내용 확인
cat ~/.ssh/id_rsa

# 내용 그대로 복사하여 GitHub Secret에 등록
# (macOS) pbcopy 사용
cat ~/.ssh/id_rsa | pbcopy
```

#### 5.5.3 GitHub Secrets 사용 시 제약사항

**보안 제약**:
- Secret 값은 등록 후 **절대 다시 조회 불가** (마스킹 처리됨)
- 워크플로우 로그에서 Secret 값은 자동으로 `***`로 치환
- Fork된 리포지토리의 PR에서는 Secret 접근 불가 (보안 정책)

**용량 제약**:
- Secret 하나당 최대 **64KB** 크기
- 리포지토리당 최대 **100개** Secret
- Organization 레벨 Secret은 별도 카운트

**사용 가능 범위**:
- `${{ secrets.SECRET_NAME }}` 형태로만 참조
- 환경 변수로 전달 가능: `env:` 또는 `with:` 섹션에서 사용
- Secret 간 참조 불가 (한 Secret이 다른 Secret 참조 불가)

#### 5.5.4 Secrets 등록 방법

**1. GitHub 웹 인터페이스**:
```
Repository → Settings → Secrets and variables → Actions → New repository secret
```

**2. GitHub CLI 사용**:
```bash
# GitHub CLI로 Secret 등록
gh secret set EC2_HOST --body "13.125.xxx.xxx"
gh secret set EC2_USERNAME --body "ubuntu"

# 파일에서 읽어 등록
gh secret set EC2_SSH_KEY < ~/.ssh/id_rsa
```

**3. 등록 확인**:
```bash
# 등록된 Secret 목록 확인 (값은 표시되지 않음)
gh secret list
```

#### 5.5.5 환경 변수 관리 전략

**서버에 저장되는 환경 변수** (민감 정보):

배포 대상 서버에 직접 파일로 저장하며, 배포 스크립트가 이를 참조한다.

| 컴포넌트 | 경로 | 설명 |
|---------|------|------|
| Frontend | `/home/ubuntu/doctori/frontend/.env.production` | Next.js 환경 변수 |
| Backend | `/home/ubuntu/doctori/backend/config/application-prod.yml` | Spring Boot 설정 |
| AI Server | `/home/ubuntu/doctori/ai/config/.env.production` | FastAPI 환경 변수 |

**주의**: 환경 변수 파일은 GitHub에 **절대 커밋하지 않으며**, `.gitignore`에 등록한다.

**워크플로우에서 사용하는 Secrets** (인프라 접근):

GitHub Secrets에 저장하며, 배포 프로세스 실행 시에만 사용한다.

```yaml
# 워크플로우에서 Secret 사용 예시
- name: Copy artifact to server
  uses: appleboy/scp-action@v0.1.7
  with:
    host: ${{ secrets.EC2_HOST }}        # GitHub Secret
    username: ${{ secrets.EC2_USERNAME }} # GitHub Secret
    key: ${{ secrets.EC2_SSH_KEY }}      # GitHub Secret
```

#### 5.5.6 보안 권장사항

**SSH Key 관리**:
- 배포 전용 SSH Key를 별도로 생성하여 사용
- Key 유출 시 즉시 폐기하고 새로운 Key로 교체
- EC2의 `authorized_keys`에서 해당 Key만 삭제하면 접근 차단

**권한 최소화**:
- 배포 사용자(`ubuntu`)는 필요한 디렉토리에만 쓰기 권한 부여
- `sudo` 권한 불필요 (애플리케이션 배포는 일반 사용자 권한으로 충분)

**주기적 검토**:
- 사용하지 않는 Secret 정리
- SSH Key 주기적 갱신 (3~6개월)
- 배포 로그에서 민감 정보 노출 여부 확인

---

## 6. GitHub Actions 워크플로우 코드

> **참고**: 아래 워크플로우 코드를 사용하기 전에 반드시 **4.4 GitHub Secrets 관리 및 보안** 섹션을 참고하여
> 필요한 Secrets를 먼저 등록해야 합니다.

### 6.1 Frontend CD 워크플로우

```yaml
name: CD - Frontend (Next.js)

on:
  workflow_run:
    workflows: ["Frontend CI"]
    types:
      - completed
    branches:
      - main
  workflow_dispatch:

env:
  DEPLOY_PATH: /home/ubuntu/doctori/frontend
  ARTIFACT_NAME: frontend-build-${{ github.sha }}
  SERVICE_NAME: doctori-frontend

jobs:
  deploy:
    runs-on: ubuntu-latest
    if: ${{ github.event.workflow_run.conclusion == 'success' }}

    steps:
      - name: Download CI artifact
        uses: dawidd6/action-download-artifact@v2
        with:
          workflow: frontend-ci.yml
          run_id: ${{ github.event.workflow_run.id }}
          name: frontend-build-${{ github.event.workflow_run.head_sha }}

      - name: Rename artifact for deployment
        run: |
          mv frontend-build-*.tar.gz frontend-build.tar.gz

      - name: Copy artifact to server
        uses: appleboy/scp-action@v0.1.7
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ${{ secrets.EC2_USERNAME }}
          key: ${{ secrets.EC2_SSH_KEY }}
          source: frontend-build.tar.gz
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
            tar -xzf /tmp/frontend-build.tar.gz -C ${RELEASE_DIR}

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
            rm -f /tmp/frontend-build.tar.gz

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

### 6.2 Backend CD 워크플로우

```yaml
name: CD - Backend (Spring Boot)

on:
  workflow_run:
    workflows: ["Backend CI"]
    types:
      - completed
    branches:
      - main
  workflow_dispatch:

env:
  DEPLOY_PATH: /home/ubuntu/doctori/backend
  SERVICE_NAME: doctori-backend
  JAR_NAME: doctori-backend.jar

jobs:
  deploy:
    runs-on: ubuntu-latest
    if: ${{ github.event.workflow_run.conclusion == 'success' }}

    steps:
      - name: Download CI artifact
        uses: dawidd6/action-download-artifact@v2
        with:
          workflow: backend-ci.yml
          run_id: ${{ github.event.workflow_run.id }}
          name: backend-jar-${{ github.event.workflow_run.head_sha }}

      - name: Rename artifact for deployment
        run: |
          mkdir -p artifact
          mv *.jar artifact/${{ env.JAR_NAME }}

      - name: Copy artifact to server
        uses: appleboy/scp-action@v0.1.7
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ${{ secrets.EC2_USERNAME }}
          key: ${{ secrets.EC2_SSH_KEY }}
          source: artifact/${{ env.JAR_NAME }}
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

            # 새 릴리즈 디렉토리 생성 및 JAR 파일 복사
            mkdir -p ${RELEASE_DIR}
            cp /tmp/artifact/${{ env.JAR_NAME }} ${RELEASE_DIR}/${{ env.JAR_NAME }}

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
                rm -f /tmp/artifact/${{ env.JAR_NAME }}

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

### 6.3 AI Server CD 워크플로우

```yaml
name: CD - AI Server (FastAPI)

on:
  workflow_run:
    workflows: ["AI Server CI"]
    types:
      - completed
    branches:
      - main
  workflow_dispatch:

env:
  DEPLOY_PATH: /home/ubuntu/doctori/ai-server
  SERVICE_NAME: doctori-ai

jobs:
  deploy:
    runs-on: ubuntu-latest
    if: ${{ github.event.workflow_run.conclusion == 'success' }}

    steps:
      - name: Download CI artifact
        uses: dawidd6/action-download-artifact@v2
        with:
          workflow: ai-server-ci.yml
          run_id: ${{ github.event.workflow_run.id }}
          name: ai-server-snapshot-${{ github.event.workflow_run.head_sha }}

      - name: Create deployment package
        run: |
          tar -czf ai-server-snapshot.tar.gz app/ pyproject.toml poetry.lock

      - name: Copy artifact to server
        uses: appleboy/scp-action@v0.1.7
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ${{ secrets.EC2_USERNAME }}
          key: ${{ secrets.EC2_SSH_KEY }}
          source: ai-server-snapshot.tar.gz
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
            tar -xzf /tmp/ai-server-snapshot.tar.gz -C ${RELEASE_DIR}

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
                rm -f /tmp/ai-server-snapshot.tar.gz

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

### 6.4 워크플로우 파일 배치 방법

생성된 3개의 워크플로우 YAML 파일을 프로젝트의 `.github/workflows/` 디렉토리에 배치한다.

**디렉토리 구조**:
```
your-repository/
├── .github/
│   └── workflows/
│       ├── cd-pipeline-frontend.yml
│       ├── cd-pipeline-backend.yml
│       └── cd-pipeline-ai-server.yml
├── frontend/
├── backend/
└── ai-server/
```

**배치 명령어**:
```bash
# 프로젝트 루트에서 실행
mkdir -p .github/workflows

# 워크플로우 파일 생성 (위의 코드 복사)
# 예: vim .github/workflows/cd-pipeline-frontend.yml

# Git에 추가 및 커밋
git add .github/workflows/
git commit -m "feat: add CD pipelines for Frontend, Backend, AI"
git push origin main
```

---

## 7. 결론 및 향후 계획 (수정안)

### 7.1 의사결정 요약

본 ADR에서는 Doctori 프로젝트의 서비스 연속성 보장과 운영 안정성을 위해 다음과 같은 배포 전략을 확정하였다.

#### 핵심 결정사항:

1. **배포 전략**: 풀스택 블루-그린(Full-stack Blue/Green) (단일 노드 내 세트 단위 교체)
2. **가용성 목표**: Zero-Downtime (Nginx 포트 스위칭을 통한 무중단 배포)
3. **리소스 관리**: 세트 기반 격리 및 순차 기동 (4GB RAM 보호를 위한 전략적 기동)
4. **복구 메커니즘**: 초단위 포트 원복(Fallback) (이미 가동 중인 구버전으로 즉시 회항)
5. **검증 정책**: 통합 헬스체크 및 스모크 테스트 (FE-BE-AI 연동성 사전 검증)

---

### 7.2 기대 효과

#### 1. 무중단 서비스 제공 (Zero Downtime)

- Nginx Reload 방식을 통해 배포 중에도 사용자 연결이 끊기지 않는 환경 구축.
- 배포 실패 시에도 운영 중인 서비스에 영향을 주지 않고 즉시 중단 가능.

#### 2. 압도적인 복구 속도 (MTTR 최소화)

- 기존 1분 이상 소요되던 롤백 시간을 3초 이내로 단축 (라우팅만 변경).
- 빌드/전송 단계가 생략된 복구 프로세스로 2차 장애 리스크 원천 차단.

#### 3. 리소스 최적화 및 안정성

- 4GB RAM 환경에서 세트별 순차 기동과 즉시 자원 회수(Cleanup)를 통해 인프라 비용 효율 극대화.
- 서비스 간 버전 불일치(Mismatch)를 방지하는 세트 단위 배포로 데이터 정합성 확보.

---

### 7.3 현재 제약사항 및 한계

#### 1. 일시적 리소스 피크 (Memory Peak)

- 배포 스위칭 순간, 두 세트가 공존하며 메모리 점유율이 일시적으로 상승(약 2.5~3.5GB).
- **대응**: Swap 메모리(2GB+) 활성화 및 스크립트 기반 사전 메모리 체크 루틴 적용.

#### 2. 단일 서버의 물리적 한계

- 인스턴스 자체의 하드웨어 장애 시에는 복구가 불가능한 SPOF(Single Point of Failure) 구조.
- **향후**: MVP 이후 트래픽 증가 시 다중 가용 영역(Multi-AZ) 및 로드밸런서 도입 필요.

---

### 7.4 향후 개선 계획 (인프라 고도화 로드맵)

#### Phase 1: 운영 안정화 (단기)

- [ ] **배포 자동 알림**: Slack 연동을 통해 배포 단계별(기동-검증-전환-종료) 상태 실시간 공유.
- [ ] **로그 로테이션**: 세트 교체 시에도 유실되지 않는 통합 로그 관리 디렉토리 구조 최적화.

#### Phase 2: 구조적 격리 (중기)

- [ ] **컨테이너화(Docker)**: 프로세스 단위 격리를 넘어 도커 컨테이너 기반의 완벽한 리소스 제한 및 관리.
- [ ] **스케일 업(Scale-up)**: 안정적인 병렬 배포를 위해 인스턴스 사양(RAM 8GB+) 증설 검토.

#### Phase 3: 클라우드 네이티브 전환 (장기)

- [ ] **고가용성 아키텍처**: AWS ALB + ECS/EKS 기반의 멀티 노드 무중단 배포 체계로 전환.
- [ ] **카나리(Canary) 배포**: 일부 트래픽만 신규 세트로 먼저 흘려보내는 점진적 배포 도입.

---

### 7.5 성공 기준 (Success Metrics)

| 지표 | 기존 (중단 배포 방식) | 목표 (Blue/Green 도입 후) | 측정 방법 |
|------|----------------------|---------------------------|-----------|
| 서비스 다운타임 | 15~60초 | 0초 (Zero) | 가용성 모니터링 툴 |
| 평균 복구 시간(MTTR) | 1분 이상 (재배포) | 3초 이내 (원복) | 롤백 스크립트 실행 로그 |
| 배포 성공률 | 70~80% | 95% 이상 | 성공한 배포 / 전체 시도 |
| 배포 빈도 | 사용자 트래픽 적은 새벽만 | 업무 시간 포함 상시 | CD 실행 횟수 |

---

### 7.6 검토 및 재평가 시점

1. **메모리 포화 상태 도달**: 배포 중 가용 메모리가 지속적으로 200MB 이하로 떨어질 경우 인프라 증설 검토.
2. **동시 접속자 급증**: 단일 노드 CPU 사용률이 평시 70%를 상회할 경우 다중 인스턴스 환경으로 전환.
3. **데이터 마이그레이션 복잡도 증가**: 단순 '추가' 방식의 DB 설계로 해결 불가능한 스키마 변경이 잦아질 경우 별도의 DB 이관 전략 수립.
---

## 참고 문서

- [ADR-001: Big Bang Deployment](https://github.com/100-hours-a-week/5-team-service-wiki/wiki/ADR-001-Big-Bang)
- [ADR-002: CI Pipeline](https://github.com/100-hours-a-week/5-team-service-wiki/wiki/ADR-002-CI-Pipeline)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [GitHub Actions: Using secrets](https://docs.github.com/en/actions/security-guides/using-secrets-in-github-actions)
- [Deployment Strategies](https://www.plutora.com/blog/deployment-strategies-6-explained-in-depth)

