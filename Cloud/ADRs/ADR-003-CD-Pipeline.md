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

### 4.1 논리적 포트 분리 정책

단일 노드 내에서 컨테이너 격리 없이 Blue/Green 환경을 논리적으로 구분하기 위해 상호 배타적 포트(Mutually Exclusive Ports) 운영 방식을 채택한다. 배포 시점에만 일시적으로 두 환경을 공존시켜 검증을 수행하며, 검증 완료 후에는 트래픽을 원자적으로 전환하고 유휴 자원을 즉시 회수한다.

#### 포트 할당 규칙

| 환경 | 포트 | 상태 | 용도 |
|------|------|------|------|
| Blue (운영) | 8080 | 활성 | 현재 프로덕션 트래픽 처리 |
| Green (대기) | 8081 | 대기/검증 | 신규 버전 검증 및 사전 테스트 |
| Nginx Proxy | 80/443 | 항시 활성 | 외부 트래픽 수신 및 라우팅 |

수칙: 특정 포트를 Blue/Green으로 고정하지 않고, 현재 Nginx가 바라보지 않는 유휴 포트를 '신규 배포 대상(Target)'으로 동적 할당한다.

#### 포트 전환 시나리오
```
[평시 상태] 단일 프로세스 운영

Client → Nginx(80) → Active Port(8080)

Standby Port(8081): 프로세스 미실행 (자원 점유 최소화)


[배포 시작] 신규 버전 기동 및 검증

신규 아티팩트를 유휴 포트(8081)에 배포 및 실행

Client → Nginx(80) → Active Port(8080) (기존 서비스 유지)

Internal Test → Target Port(8081) (E2E 및 Health Check 수행)


[전환 완료] 트래픽 스위칭 및 자원 회수

검증 성공 시 Nginx 설정을 8081로 변경 및 reload

Client → Nginx(80) → New Active Port(8081)

기존 Port(8080) 프로세스 즉시 종료 (자원 회수 완료)
```



### 4.2 Nginx 리버스 프록시 설정 및 무중단 스위칭 기법

이 섹션에서는 Nginx를 활용하여 외부 트래픽을 가동 중인 포트로 연결하고, 배포 시 트래픽의 방향을 코드 한 줄의 수정 없이 원자적으로 전환하는 기술적 구성을 정의합니다.

#### 1. 동적 포트 스위칭을 위한 가변 설정(Include) 방식

`nginx.conf` 전체를 매번 수정하는 리스크를 방지하기 위해, 서비스 포트 정보만 별도의 파일로 분리하여 관리합니다.

**설정 파일 구조**

- 메인 설정: `/etc/nginx/sites-available/default` (정적 프록시 로직 포함)
- 변수 설정: `/etc/nginx/conf.d/service-env.inc` (포트 번호만 저장)

**Nginx 구성 예시**
```nginx
# /etc/nginx/sites-available/default
location / {
    # 외부 변수 파일을 읽어와 포트 지정
    include /etc/nginx/conf.d/service-env.inc; 

    proxy_pass http://localhost:$service_port;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
}
```

---

#### 2. 원자적(Atomic) 전환 프로세스

배포 스크립트가 검증 완료된 신규 포트로 트래픽을 넘기는 과정은 '파일 쓰기'와 '리로딩' 두 단계로 압축됩니다.

1. **설정 파일 덮어쓰기**: `echo "set \$service_port 8081;" > /etc/nginx/conf.d/service-env.inc` 명령어를 통해 찰나의 순간에 설정값을 변경합니다. (기존 8080 → 8081)
2. **문법 검증**: `nginx -t` 명령어로 설정 파일의 무결성을 확인하여 오타로 인한 서비스 중단을 사전에 차단합니다.
3. **무중단 반영**: `systemctl reload nginx` 명령을 실행합니다.

---

#### 3. 무중단 리로드(Reload)의 기술적 원리

`restart`와 달리 `reload`는 프로세스를 죽이지 않고 설정을 갱신하여 다운타임 제로를 실현합니다.

- **Master Process**: 새로운 설정 파일을 읽어 들입니다.
- **Old Worker**: 현재 처리 중인 요청이 끝날 때까지만 유지된 후 자동 종료됩니다.
- **New Worker**: 즉시 생성되어 변경된 포트(8081)로 들어오는 새로운 요청을 처리하기 시작합니다.
- **결과**: 사용자는 연결 끊김이나 에러 없이 배포된 신규 버전을 즉시 경험하게 됩니다.

---

### 4.3 실행 경로 분리 (Execution Path Isolation)

단일 인스턴스 내 프로세스 간 간섭을 방지하기 위해 각 배포 버전 및 포트별로 독립된 실행 환경을 구성합니다.

#### 파일 쓰기 및 설정 충돌 방지

- 동일 노드 내 구버전과 신버전이 공존하는 배포 시점의 로그 파일(`app.log`) 및 PID 파일 덮어쓰기를 차단합니다.
- 각 인스턴스가 고유한 환경 설정 파일(`.env`, `yml`)을 참조하게 하여 설정 정보의 오염을 방지합니다.

#### 디렉토리 기반 물리적 격리

- 배포 시점마다 타임스탬프 또는 버전명을 기반으로 전용 디렉토리를 생성하여 관리합니다. (예: `/app/releases/v1`, `/app/releases/v2`)
- 배포 성공 시 심볼릭 링크(Symbolic Link)를 교체하여 최신 실행 경로를 관리하고, 장애 발생 시 이전 경로로 즉시 전환하여 안정성을 확보합니다.

#### 효율적인 자원 회수(Cleanup)

- 실행 경로가 완전히 분리되어 있으므로, 배포 완료 후 운영 중인 서비스에 영향 없이 구버전의 실행 파일과 로그만을 특정하여 안전하게 제거할 수 있습니다.

### 4.4 Deep Health Check 및 핵심 경로 검증 (E2E)

단순한 상태 확인을 넘어, 실제 사용자 입장에서 주요 비즈니스 기능이 작동하는지 최종 검증합니다.

#### 핵심 비즈니스 시나리오 검증 (Lightweight E2E)

- **스모크 테스트 수행**: 전체 테스트 스위트가 아닌,'로그인-조회-저장'과 같은 가장 핵심적인 비즈니스 경로에 대해서만 자동화된 스크립트를 실행합니다.
- **외부 연동 무결성**: 실제 API 엔드포인트를 호출하여 프론트엔드-백엔드-데이터베이스 간의 전체 통신 흐름에 이상이 없는지 확인합니다.

#### 검증 자동화 및 차단

- **Pre-Promotion Test**: Nginx의 트래픽을 신규 포트로 전환하기 직전, 내부 네트워크망에서 새 버전의 포트(예: 8081)를 대상으로 테스트를 수행합니다.
- **결과 기반 롤백**: E2E 테스트 단계에서 단 하나의 시나리오라도 실패할 경우, 배포 프로세스를 즉시 중단하고 신규 프로세스를 제거(Cleanup)합니다.

---

### 4.5 가용 자원 최적화 및 프로세스 관리

단일 노드의 한정된 자원(RAM/CPU) 내에서 두 개의 인스턴스가 안정적으로 교체될 수 있도록 리소스 점검 및 정리 로직을 수행합니다.

#### 배포 전 리소스 상태 점검

- **OOM(Out of Memory) 방지**: 신규 프로세스 기동 전 가용 메모리 수치를 확인합니다. 자원이 부족할 경우 배포를 중단하거나, Swap 메모리 활용 상태를 점검하여 기존 운영 서비스의 중단 위험을 원천 차단합니다.
- **사전 가용성 확보**: 배포 시작 시점에 불필요한 캐시나 임시 파일을 정리하여 신규 인스턴스가 점유할 최소 자원을 확보합니다.

#### 구버전 프로세스 즉시 종료 (Cleanup)

- **자원 회수**: 신규 버전의 Deep Health Check 및 Nginx 트래픽 전환이 성공한 즉시, 구버전 프로세스를 종료하여 점유 중이던 리소스를 회수합니다.
- **Graceful Shutdown**: `kill -9`(강제 종료) 대신 `SIGTERM` 신호를 사용하여, 구버전이 처리 중이던 잔여 요청을 안전하게 마친 뒤 종료되도록 유도합니다.

#### 배포 이력 및 아티팩트 관리

- **디스크 공간 최적화**: 실행 경로 분리에 따라 생성된 이전 버전의 빌드 파일 및 로그 중, 보존 기간이 지난 데이터를 자동으로 삭제하여 디스크 풀(Full) 장애를 예방합니다.

---
### 4.6 즉각적 포트 원복 (Immediate Port Fallback)

배포 전환 직후 심각한 오류가 감지될 경우, 추가적인 빌드나 배포 과정 없이 트래픽 경로를 즉시 이전 버전으로 환원하여 가용성을 확보합니다.

#### Nginx 기반 포트 스위칭

- **원리**: 신규 버전으로 전환 시에도 구버전 프로세스를 일정 시간 유지(Standby)함으로써, 장애 발생 시 Nginx의 `proxy_pass` 설정만 이전 포트(예: 8081 → 8080)로 수정하여 즉각 대응합니다.
- **원자적(Atomic) 적용**: `nginx -s reload` 명령을 통해 기존 연결은 유지하면서 신규 요청만 안전하게 이전 버전으로 라우팅합니다.

#### 초단위 복구 가시성

- **복구 속도**: 이미 가동 중인 프로세스로 트래픽 방향만 돌리는 방식이므로, 롤백 수행 시 실제 복구까지 소요되는 시간은 1~3초 내외로 극히 짧습니다.
- **자동 롤백 트리거**: 전환 후 실시간 모니터링 지표(HTTP 5xx 에러율, Latency 급증 등)가 설정된 임계치를 초과할 경우, 배포 스크립트가 자동으로 포트 원복을 수행하도록 구성합니다.

#### 리스크 최소화

- **빌드 생략**: 실패한 시점에 새로운 빌드를 수행하지 않으므로, 네트워크 장애나 빌드 에러 등 롤백 과정에서 발생할 수 있는 2차 변수를 원천 차단합니다.

---

### 4.7 DB 하위 호환성 및 데이터 정합성 (DB Compatibility)

단일 인스턴스 배포 과정에서는 구버전과 신버전 어플리케이션이 동일한 데이터베이스를 공유하므로, 롤백 시에도 이전 버전의 앱이 정상 동작할 수 있도록 **하위 호환성(Backward Compatibility)**을 반드시 유지합니다.

#### 데이터 정합성 보호 및 백업

- **사전 백업**: 스키마 변경이 포함된 배포 직전에는 주요 테이블의 스냅샷 또는 백업을 수행하여, 마이그레이션 자체의 실패에 대비합니다.
- **DML 주의**: 롤백 후 구버전 앱이 쌓은 데이터가 신규 버전의 로직과 충돌하지 않도록 데이터의 논리적 정합성을 설계 단계에서 검토합니다.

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

### 4.1 CI (Continuous Integration) 단계: 빌드 및 검증

운영 서버의 부하를 방지하기 위해, 모든 빌드 및 검증 작업은 **외부 CI 환경(GitHub Actions Runner)**에서 수행한다.

이를 통해 운영 서버는 실행 환경으로서의 역할에만 집중하도록 설계한다.

#### 4.1.1 코드 푸시 (Code Push)

`main` 브랜치에 코드가 Merge 되는 시점을 배포의 트리거로 정의한다.

이는 배포 대상이 되는 코드를 명확히 제한함으로써, **항상 배포 가능한 상태의 코드만 운영에 반영**되도록 관리하기 위함이다.

#### 4.1.2 CI 빌드 및 테스트 (Build & Test)

소스 코드를 컴파일하고 필요한 의존성을 설치한다.

이 과정에서 테스트 코드를 실행하여, **결함이 있는 코드가 운영 서버로 전달되는 것을 1차적으로 차단**한다.

#### 4.1.3 아티팩트 업로드 (Artifact Upload)

빌드가 완료된 실행 파일(JAR, Next.js 빌드 결과물 등)을 **GitHub Artifacts**에 업로드하여 보관한다.

이를 통해 배포 단위를 코드가 아닌 **불변의 실행 결과물(Artifact)**로 고정하며,

배포 실패 시에도 **재빌드 없이 즉시 롤백이 가능한 구조**를 확보한다.

**Artifact 보관 정책**:
- **보관 기간**: 7일 (GitHub Actions 기본 제공)
- **용량 제한**: 리포지토리당 총 10GB (GitHub Free plan 기준)
- **다운로드 횟수**: 무제한 (보관 기간 내)

---

### 4.2 CD (Continuous Deployment) 단계: 배포 실행

운영 서버에서는 빌드 작업을 수행하지 않으며,

최소한의 리소스 사용으로 파일 교체와 프로세스 전환만 수행한다.

#### 4.2.1 CD 실행 (CD Trigger)

**CI 워크플로우가 성공적으로 완료된 후에만** CD가 자동으로 시작된다.

이를 통해 빌드·테스트가 통과한 검증된 아티팩트만 배포되도록 보장한다.

SSH/SCP를 통해 운영 서버에 접속하여, 배포 수행이 가능한 상태인지 점검한다.

#### 4.2.2 아티팩트 다운로드 (Artifact Download)

**CI 단계에서 생성된 아티팩트**를 GitHub Artifacts에서 다운로드하여

서버의 임시 디렉토리 `/tmp/` 경로로 전송한다.

이를 통해 CD 단계에서는 별도의 빌드 없이 검증된 실행 파일을 즉시 배포할 수 있다.

#### 4.2.3 기존 프로세스 종료 (Stop Process)

신규 버전을 실행하기 위해 기존 애플리케이션 프로세스를 종료한다.

본 프로젝트는 단일 인스턴스 및 4GB RAM 환경이므로,

두 버전을 동시에 실행할 수 없다는 제약을 고려한 결정이다.

**프로세스 종료 방식**:
- **Frontend/AI**: PM2를 통한 제어 (`pm2 stop`)
- **Backend**: PID 파일 기반 Graceful Shutdown (SIGTERM → SIGKILL)

#### 4.2.4 아티팩트 교체 (Replace Artifact)

임시 디렉토리에 위치한 신규 아티팩트를 실제 실행 경로로 이동한다.

기존 실행 파일은 즉시 삭제하지 않고 백업 디렉토리로 이동시켜,

배포 실패 시 **즉각적인 복구가 가능하도록 구성**한다.

**심볼릭 링크 방식**: `ln -sfn` 명령어를 사용하여 원자적(atomic) 교체 보장

#### 4.2.5 신규 프로세스 실행 (Run Process)

`nohup` (Backend) 또는 `PM2` (Frontend/AI)를 통해 신규 애플리케이션을 백그라운드에서 기동한다.

운영 서버에서는 **CI에서 검증된 아티팩트를 실행만** 하므로, 빌드 과정이 없어 리소스 사용을 최소화할 수 있다.

---

### 4.3 검증 및 롤백 단계: 서비스 가용성 보장

배포 결과를 검증하고, 문제가 발생할 경우 즉시 이전 상태로 복구한다.

#### 4.3.1 헬스 체크 (Health Check)

각 컴포넌트의 헬스 엔드포인트를 호출하여 애플리케이션 상태를 확인한다.

단순히 프로세스가 실행 중인지 여부가 아니라,

**실제 서비스 요청에 정상 응답 가능한지**를 기준으로 배포 성공 여부를 판단한다.

**헬스체크 엔드포인트**:
- **Frontend**: PM2 프로세스 상태 확인 (`pm2 list`)
- **Backend**: `http://localhost:8080/actuator/health`
- **AI Server**: `http://localhost:8000/health`

**헬스체크 결과**:

- **성공**

    헬스 체크가 정상 응답할 경우 배포를 완료하고, 신규 프로세스를 유지한다.

- **실패**

    헬스 체크 실패 또는 타임아웃 발생 시,

    백업해둔 이전 아티팩트를 즉시 재실행한다.

    이 과정은 빌드 없이 파일 교체 및 실행만 수행되므로, **1분 이내 복구가 가능**하다.
    
#### 4.3.2 배포 모니터링 및 알림 체계

상황의 시급성에 따라 알림 레벨을 차등화하여 담당자의 대응 효율을 높입니다.

| 상황 | 알림 레벨 | 알림 채널 | 대응 정책 |
|------|-----------|-----------|-----------|
| 배포 성공 | INFO | Slack | 익일 업무 시간 확인 |
| 배포 실패 + 자동 롤백 성공 | WARNING | Slack + 이메일 | 익일 원인 분석 및 재배포 준비 |
| 롤백 실패 (서비스 중단) | CRITICAL | Slack + 긴급 호출 | 즉시 개입 및 수동 복구 |

**운영 원칙**: 자동 롤백을 기본으로 하여 담당자 부담을 최소화하되, 롤백 실패 등 치명적 상황에만 즉시 개입을 요청합니다.

---

#### 4.3.3 즉각적 포트 원복 (Immediate Fallback)

Blue/Green 방식의 이점을 활용하여 초단위 롤백을 수행합니다.

- **원리**: 신규 포트(Green) 전환 후 에러 발생 시, Nginx 설정을 이전 포트(Blue)로 즉시 환원하고 `reload`를 수행합니다.
- **속도**: 이미 구버전 프로세스가 가동 중인 상태에서 라우팅만 변경하므로, 1~3초 이내에 서비스 복구가 가능합니다. (기존 아티팩트 재실행 방식보다 압도적으로 빠름)

---

#### 4.3.4 배포 시간대 및 점검 정책

트래픽 특성을 고려하여 배포 위험을 물리적으로 분산합니다.

#### 시간대별 배포 정책

- **권장 시간 (00:00 ~ 06:00)**: 사용자 트래픽 최소 시간대. 자동 배포 및 자동 롤백 중심 운영.
- **업무 시간 (09:00 ~ 18:00)**: 긴급 핫픽스만 허용. 수동 배포 및 실시간 모니터링 필수.

#### 점검 페이지(UX 보호)

- 예상치 못한 장애나 대규모 마이그레이션 시, Nginx에서 502 에러 대신 '서비스 점검 안내 페이지'를 송출합니다.
- 10초 자동 새로고침 로직을 포함하여 서비스 정상화 시 사용자가 즉시 재접속할 수 있도록 설계합니다.

---

### 4.4 GitHub Secrets 관리 및 보안

CD 파이프라인 구현을 위해서는 민감 정보(SSH Key, 서버 IP 등)를 안전하게 관리해야 한다.

GitHub Secrets를 통해 이러한 정보를 암호화하여 저장하고, 워크플로우 실행 시에만 복호화하여 사용한다.

#### 4.4.1 필수 Secrets 목록

| Secret 이름 | 설명 | 형식 | 예시 |
|------------|------|------|------|
| `EC2_HOST` | 배포 대상 서버의 Public IP 또는 도메인 | 문자열 | `13.125.xxx.xxx` 또는 `api.example.com` |
| `EC2_USERNAME` | SSH 접속 사용자명 | 문자열 | `ubuntu` (EC2 Ubuntu 기본값) |
| `EC2_SSH_KEY` | SSH Private Key 전체 내용 | 멀티라인 문자열 | `-----BEGIN ... END-----` 포함 전체 |

#### 4.4.2 SSH Private Key 형식 주의사항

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

#### 4.4.3 GitHub Secrets 사용 시 제약사항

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

#### 4.4.4 Secrets 등록 방법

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

#### 4.4.5 환경 변수 관리 전략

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

#### 4.4.6 보안 권장사항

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

## 5. GitHub Actions 워크플로우 코드

> **참고**: 아래 워크플로우 코드를 사용하기 전에 반드시 **4.4 GitHub Secrets 관리 및 보안** 섹션을 참고하여
> 필요한 Secrets를 먼저 등록해야 합니다.

### 5.1 Frontend CD 워크플로우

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

### 5.2 Backend CD 워크플로우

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

### 5.3 AI Server CD 워크플로우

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

### 5.4 워크플로우 파일 배치 방법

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

## 6. 결론 및 향후 계획

### 6.1 의사결정 요약

본 ADR에서는 Doctori 프로젝트의 CD(지속적 배포) 파이프라인 구축 전략을 다음과 같이 결정하였다.

**핵심 결정사항**:
1. **CD 도구**: GitHub Actions (CI와 통합하여 단일 도구로 운영)
2. **배포 전략**: Recreate 방식 (단일 인스턴스 환경에 최적화)
3. **배포 범위**: 컴포넌트별 독립 파이프라인 (Frontend / Backend / AI Server)
4. **트리거**: `main` 브랜치 merge 시 자동 배포 (Continuous Deployment)
5. **복구 메커니즘**: 아티팩트 기반 자동 롤백

### 6.2 기대 효과

**1. 배포 자동화로 인한 운영 효율 향상**
- 수동 배포 시간 절감: 평균 20분 → 5분 이내
- 배포 실수 방지: 표준화된 절차로 일관성 확보
- 야간/주말 배포 가능: 사람이 직접 개입할 필요 없음

**2. 안정성 및 신뢰성 확보**
- 자동 헬스체크: 배포 실패 즉시 감지
- 자동 롤백: 1분 이내 이전 버전 복구
- 배포 이력 추적: GitHub Actions 로그로 모든 배포 기록

**3. 개발 생산성 향상**
- 빠른 피드백: 코드 변경 후 5분 내 운영 반영
- 배포 부담 감소: 언제든 안심하고 배포 가능
- 책임 분산: 개발자 누구나 main merge로 배포 가능

### 6.3 현재 제약사항 및 한계

**1. 서비스 중단 (Downtime)**
- Recreate 방식의 구조적 한계로 15~60초 서비스 중단 발생
- MVP 단계에서는 허용 가능하나, 트래픽 증가 시 개선 필요
- **대응**: 사용자 영향이 적은 시간대 배포 + Nginx 점검 페이지

**2. 단일 서버 환경**
- 배포 중 전체 서비스 불가
- 서버 장애 시 복구 지점 없음 (SPOF, Single Point of Failure)
- **향후**: 다중 인스턴스 구성 시 Rolling Update 또는 Blue/Green 전환

**3. 제한된 모니터링**
- 배포 성공/실패는 GitHub Actions 로그로만 확인 가능
- 애플리케이션 레벨 메트릭 미수집
- **향후**: Prometheus + Grafana 도입 검토

### 6.4 향후 개선 계획

#### Phase 1: 단기 개선 (1~2개월)
- [ ] **배포 알림 추가**: Slack/Discord 연동으로 배포 상태 실시간 알림
- [ ] **환경 변수 중앙화**: AWS Systems Manager Parameter Store 도입 검토
- [ ] **로그 통합**: CloudWatch Logs 또는 ELK Stack 구축

#### Phase 2: 중기 개선 (3~6개월)
- [ ] **스테이징 환경 구성**: Dev / Staging / Production 분리
- [ ] **무중단 배포 전환**: Rolling Update 또는 Blue/Green 전략 도입
- [ ] **자동화 테스트 확대**: E2E 테스트 추가 및 배포 전 실행

#### Phase 3: 장기 고도화 (6개월 이상)
- [ ] **컨테이너화**: Docker + Kubernetes 기반 배포로 전환
- [ ] **APM 도입**: 애플리케이션 성능 모니터링 (New Relic, DataDog 등)
- [ ] **카나리 배포**: 일부 트래픽만 신버전 노출하여 점진적 검증

### 6.5 성공 기준 (Success Metrics)

본 CD 파이프라인의 효과를 다음 지표로 측정한다:

| 지표 | 현재 (수동 배포) | 목표 (CD 도입 후) | 측정 방법 |
|-----|----------------|-----------------|----------|
| 배포 소요 시간 | 20분 | 5분 이하 | GitHub Actions 실행 시간 |
| 배포 실패율 | 30% (추정) | 10% 이하 | 실패한 배포 / 전체 배포 |
| 평균 복구 시간 (MTTR) | 30분 | 1분 이하 | 롤백 완료까지 시간 |
| 배포 빈도 | 주 1~2회 | 일 1~2회 | main 브랜치 merge 횟수 |
| 배포 관련 인시던트 | 월 2~3건 | 월 1건 이하 | 배포로 인한 장애 발생 |

### 6.6 검토 및 재평가 시점

본 ADR은 다음 상황 발생 시 재검토한다:

1. **서비스 중단으로 인한 사용자 불만 증가**
   - 배포 Downtime이 사용자 경험에 부정적 영향
   - 무중단 배포 전략으로 전환 검토

2. **배포 빈도 급증**
   - 일 5회 이상 배포 시 현재 전략의 한계 도달
   - 더 빠르고 안정적인 배포 방법 필요

3. **인프라 확장**
   - 다중 인스턴스 구성 시 Rolling Update 필수
   - 로드밸런서 도입 시 Blue/Green 전략 고려

4. **배포 실패율 10% 초과 지속**
   - 배포 프로세스 자체에 문제 존재
   - 근본 원인 분석 및 프로세스 개선 필요

---

## 참고 문서

- [ADR-001: Big Bang Deployment](https://github.com/100-hours-a-week/5-team-service-wiki/wiki/ADR-001-Big-Bang)
- [ADR-002: CI Pipeline](https://github.com/100-hours-a-week/5-team-service-wiki/wiki/ADR-002-CI-Pipeline)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [GitHub Actions: Using secrets](https://docs.github.com/en/actions/security-guides/using-secrets-in-github-actions)
- [Deployment Strategies](https://www.plutora.com/blog/deployment-strategies-6-explained-in-depth)

