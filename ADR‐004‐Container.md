# 📘 ADR (Architecture Decision Record)

> ### 문서 목적
> 이 문서는 컨테이너 마이그레이션을 **즉시 수행하기 위한 결정**이 아니라,
> 현재 운영 모델의 한계를 정리하고
> 가능한 대안들을 비교·평가하여
> **컨테이너 마이그레이션이 합리적인 선택지로 남는지 여부를 검토**하기 위한
>
> **의사결정 기록(ADR)** 이다.

---

# **ADR-00X: 컨테이너 마이그레이션 검토**

### **Status**
- ⏳ **Under Review** (검토 중)
- ❗ 본 ADR은 *도입 여부를 확정하지 않는다*

---

## **Executive Summary (요약)**

- 본 안건은 컨테이너 마이그레이션을 **도입하기로 결정하기 위한 문서가 아니다**
- 현재 운영 모델에서 관측되는 문제들을 정리하고,
  해당 문제에 대한 **여러 대안(컨테이너 포함)** 을 비교·평가한다
- 본 검토를 통해 다음 중 하나의 결론에 도달하는 것을 목표로 한다:
  - 현 운영 모델 유지
  - 부분적 개선
  - 단계적 컨테이너 도입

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

### 1.1 서비스 및 운영 맥락
- 서비스 단계:
- 운영 방식 요약:
- 최근 변화 요인:

### 1.2 본 안건의 범위 정의
- 포함되는 내용
- 포함되지 않는 내용

---

## **2. Current Operating Model (현재 운영 모델)**

### 2.1 실행 및 배포 구조 개요
- 애플리케이션 실행 방식:
- 배포 방식:
- 환경 구성 방식:

### 2.2 운영 특성 요약
- 배포 빈도:
- 롤백 방식:
- 장애 대응 방식:
- 운영 자동화 수준:

---

## **3. Problem Statement (현재 운영 모델의 한계)**

> ⚠️ 사실 기반 서술만 포함  
> 🧪 **Testable:** 로그, 배포 이력, 장애 리포트로 검증 가능

### 3.1 배포 및 롤백 리스크 🧪
- 관측된 문제:
- 발생 빈도 및 영향:

### 3.2 환경 편차 및 재현성 문제 🧪
- 환경 차이 발생 지점:
- 재현 실패 사례:

### 3.3 장애 전파 범위 🧪
- 장애 발생 시 영향 범위:
- 격리 수준:

### 3.4 운영 자동화 부족 🧪
- 수동 작업 영역:
- 운영자 의존성:

---

## **4. Alternative Solutions (문제별 대안 식별)**

본 섹션에서는 현재 운영 모델의 한계를 해결하기 위한 **여러 실행·배포 대안**을 식별하고,
각 대안이 컨테이너 마이그레이션의 필요성을 정당화하는지 여부를 평가한다.

> ⚠️ 컨테이너는 본 섹션에서 **여러 대안 중 하나**로만 다룬다.  
> 🧪 표시된 항목은 테스트 또는 실험을 통해 직접 검증 가능하다.

---

### **4.1 실행 단위 및 격리 모델 비교** 🧪
> **핵심 비교 대상 (1순위)**

- 컨테이너 기반 실행
- 프로세스 관리 도구 기반 실행 (systemd, supervisor 등)
- VM 단위 격리

**비교 목적**
- 배포/롤백 안정성
- 장애 전파 범위
- 격리 수준
- 운영 복잡도

**ADR 연결 위치**
- Problem Statement (3.1, 3.3)
- Options Comparison (6)

---

### **4.2 컨테이너 이미지 빌드 도구 비교** 🧪
> 컨테이너 선택 시에만 의미 있음

- Docker
- Buildah
- Kaniko
- Podman
- Jib
- ko
- Cloud Native Buildpacks (pack CLI)
- Buildpacks (Heroku / Paketo)

**비교 목적**
- CI/CD 연계성
- 보안 (rootless, daemonless)
- 빌드 캐시 효율
- 로컬/CI 환경 일관성

**ADR 연결 위치**
- Problem Statement (3.1, 3.2)
- Evaluation Criteria (5)

---

### **4.3 컨테이너 이미지 레지스트리 비교** 🧪
> “컨테이너를 사용한다면 어디에 이미지를 저장할 것인가”

- Amazon ECR
- Docker Hub
- ghcr.io
- Google Artifact Registry
- Azure Container Registry
- Harbor
- Quay
- GitLab Container Registry

**비교 목적**
- 접근 제어 및 권한 관리
- 보안 스캔 기능
- CI/CD 통합 용이성
- 비용 및 운영 부담

**ADR 연결 위치**
- Evaluation Criteria (5)
- Options Comparison (6)

---

### **4.4 컨테이너 런타임 비교** ⚠️
> **과도한 비교 주의 (선택적 조사)**

- Docker Engine
- containerd
- CRI-O
- runc
- crun
- gVisor
- Kata Containers

**비교 목적**
- 격리 및 보안 수준
- 성능 오버헤드
- 운영 난이도

> 본 항목은 **기본 런타임으로 충분한지 여부를 판단하는 수준**까지만 다루며,
> 세부 런타임 선택은 본 ADR의 결론 범위에 포함하지 않는다.

**ADR 연결 위치**
- Security Consideration
- Decision Status (7)

---

### **4.5 컨테이너 보안 및 이미지 스캐닝 도구 비교** 🧪
> 컨테이너 도입 시 **보안 리스크 증가 여부** 판단의 핵심 근거

- Trivy
- Grype
- Snyk
- AWS ECR Image Scanning
- Clair

**비교 목적**
- 취약점 탐지 범위
- CI/CD 자동화 가능성
- 운영 오버헤드
- 기존 보안 프로세스와의 연계성

**ADR 연결 위치**
- Problem Statement (3.4)
- Evaluation Criteria (5)
- Options Comparison (6)

---

### **4.6 운영 책임 및 복잡도 관점 비교**
> **도구 비교가 아닌 ‘운영 부담’ 평가**

- 운영 주체 및 책임 범위
- 장애 대응 난이도
- 업데이트/패치 주기
- 팀 역량 적합성

**ADR 연결 위치**
- Evaluation Criteria (5)
- Decision Status (7)

---

## **[참고] 비교 항목 우선순위**

### 반드시 검토
- 4.1 실행 단위 및 격리 모델
- 4.5 보안 및 이미지 스캐닝
- 4.6 운영 책임 및 복잡도

### 선택적 검토
- 4.2 이미지 빌드 도구
- 4.3 이미지 레지스트리

### 과도해질 수 있음
- 4.4 런타임 세부 비교

---

## **5. Evaluation Criteria & Priority (평가 기준 및 우선순위)**

> 🧪 **Testable:** 지표 비교, 운영 비용 산정, 실험 결과로 검증 가능

### 5.1 평가 기준
- 안정성
- 비용
- 복잡도
- 팀 수용 가능성
- 장기 유지보수성

### 5.2 문제별 우선순위
- 현재 가장 치명적인 문제:
- 단기 해결 필요 항목:
- 중기 고려 항목:

---

## **6. Options Comparison (선택지 정리)**

### Option A. 컨테이너 없이 개선 🧪
- 해결되는 문제:
- 남는 리스크:
- 적용 범위:

### Option B. 부분적 컨테이너 도입 🧪
- 해결되는 문제:
- 남는 리스크:
- 적용 범위:

### Option C. 단계적 컨테이너 마이그레이션 🧪
- 해결되는 문제:
- 남는 리스크:
- 적용 범위:

---

## **7. Decision Status (결정 상태)**

- 결정 결과:
  - Accepted / Deferred / Rejected
- 결정 사유:
- 적용 범위:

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