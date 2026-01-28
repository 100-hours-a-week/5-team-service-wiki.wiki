# 📖 독토리 Cloud Wiki
### [서비스 바로가기](여기에_서비스_URL_삽입)

본 위키는 독토리 서비스의 클라우드 인프라, 배포, 운영, 보안 전반에 대한
‘결정 기준(Decision Baseline)’과 ‘운영 실행 기준(Operational Standard)’을 기록한다.

단순한 기술 설명이 아닌,
서비스 성장 단계별로 왜 이런 선택을 했는지를 중심으로 축적된다.

# 01.28 수 PL미팅 * 👉 문서: 
[[Cloud] MVP 인프라 비용 현황 문서화](https://github.com/100-hours-a-week/5-team-service-wiki/wiki/%5Bcloud%5D-MVP-%EB%B9%84%EC%9A%A9%ED%98%84%ED%99%A9-%EB%AC%B8%EC%84%9C%ED%99%94)

[[Cloud] 인프라 운영 관리 체계 고도화 및 IaC 도입 방안](https://github.com/100-hours-a-week/5-team-service-wiki/wiki/%5Bcloud%5D-%EC%9D%B8%ED%94%84%EB%9D%BC-%EC%9A%B4%EC%98%81-%EA%B4%80%EB%A6%AC-%EC%B2%B4%EA%B3%84-%EA%B3%A0%EB%8F%84%ED%99%94-%EB%B0%8F-IaC-%EB%8F%84%EC%9E%85-%EB%B0%A9%EC%95%88)

[[Cloud] SLI/SLO](https://github.com/100-hours-a-week/5-team-service-wiki/wiki/SLI-SLO-%EC%A0%95%EC%9D%98%EC%84%9C:-%EB%8F%85%ED%86%A0%EB%A6%AC-(MVP))

---

## 1. Overview

### 1.1 서비스 인프라 목표
* 빠른 실험과 안정적인 운영의 균형
* MVP 단계에서는 Time to Market을 최우선으로 한다
* 서비스 성장에 따라 운영 복잡도를 점진적으로 증가시킨다
* 모든 인프라/배포 전략은 현재 단계의 서비스 규모와 팀 역량에 적합해야 한다

---
## 2. Deployment Evolution & Decision History

아래 각 Phase는 운영 문제를 해결하기 위한 의사결정의 결과

---

### Phase 1 — 초기 운영: Big Bang 수작업 배포
* 목표: MVP를 가장 빠르고 확실하게 운영 환경에 올린다
* 전제: 낮은 트래픽, 제한된 인력, 높은 개발 속도 요구
* 선택 이유: CI/CD 구축은 현 시점에서 오버엔지니어링
* 👉 문서: [Big Bang 방식 수작업 배포 설계(ADR-001)](https://github.com/100-hours-a-week/5-team-service-wiki/wiki/ADR-001-Big-Bang)

---

### Phase 2 — 협업 안정화: CI 파이프라인 도입
* 목표: 
* 도입 조건: 
* 핵심 가치: 
* 👉 문서: [CI(지속적 통합) 파이프라인 구축 설계 (ADR-002)](https://github.com/100-hours-a-week/5-team-service-wiki/wiki/ADR-002-CI-Pipeline)

---

### Phase 3 — 운영 속도 향상: CD 자동 배포 도입
* 목표: 
* 도입 조건: 
* 핵심 가치: 
* 👉 문서: [CD(지속적 배포) 파이프라인 구축 설계 (ADR-003)](https://github.com/100-hours-a-week/5-team-service-wiki/wiki/ADR-003-CD-Pipeline)

---

### Phase 4 — 컨테이너 마이그레이션 도입
* 목표: 
* 도입 조건: 
* 핵심 가치: 
* 👉 문서: [컨테이너 마이그레이션 검토/설계 (ADR-004)](https://github.com/100-hours-a-week/5-team-service-wiki/wiki/ADR-004-Container)

---
## 3. How to Use This Wiki (권장 사용 방식)
* 새로운 인프라/배포 논의가 필요할 때
→ 기존 ADR 확인 후, 변경이 필요하면 새 ADR 작성
* 운영 작업을 수행할 때
→ 해당 Phase의 Runbook을 기준으로 실행
* 설계에 대한 질문이 나올 때
→ “왜 이렇게 했는지”는 Overview + ADR를 기준으로 설명

---

## 4. 문서 작성 원칙 (Contribution Guideline)
* 모든 기술 선택은 반드시:
  * Context
  * Problem
  * Decision
  * Trade-off

   를 포함해야 한다
* “더 좋아 보인다”는 이유만으로 기술을 도입하지 않는다
* 문서에 없는 운영은 존재하지 않는 운영으로 간주한다

---

## 마무리 
이 위키의 정체성에 대해

> 이 위키는
> **“우리가 무엇을 쓰고 있는가”** 가 아니라
> **“왜 지금 이 선택이 최선인가”** 를 기록하는 문서다.

