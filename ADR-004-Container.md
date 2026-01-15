# 📘 ADR (Architecture Decision Record)

> ### 문서 목적
> 현재 운영 모델의 한계를 정리하고
> 가능한 대안들을 비교·평가하여
> **컨테이너 마이그레이션이 합리적인 선택지로 남는지 여부를 검토**하기 위한
>
> **의사결정 기록(ADR)**

---

# **ADR-00X: 컨테이너 마이그레이션 검토**

### **Status**
- ⏳ **Under Review** (검토 중)

---

## **Executive Summary (요약)**
본 문서는 Doktori 서비스의 V2 고도화에 따른 시스템 복잡도 및 리소스 경합 문제를 해결하기 위해, 기존 Bare-metal 기반 단일 인스턴스 환경을 **도커(Docker) 기반 컨테이너 아키텍처** 로 전환하는 설계를 제안합니다. 실시간 채팅 토론 및 AI 요약 기능의 안정성을 위해 자원 격리와 배포 표준화를 달성하고, 향후 수평 확장(Scale-out)이 가능한 구조를 구축하는 것을 목표로 합니다.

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

### 1.1 서비스 단계 및 목표 규모 (V2 Target)

- **서비스 단계:** Post-MVP (체류 강화/기능 확장)
- **워크로드 전환:** 조회(Read) 중심 → **실시간 연결(WebSocket) + 빈번한 쓰기(DB) + AI 처리** 중심

- **사용자 목표(Assumption)**
  - **MAU:** 200,000
  - **DAU:** 30,000 (Stickiness 15%)
  - **Peak Concurrent Users:** 1,200 ~ 1,500  
    - 근거 1 (행동 패턴): 직장인/학생 주 사용층 특성상 19~23시에 트래픽의 40~50%가 집중예상
    - 근거 2 (시스템 특성): 30분 고정 세션으로 인해, 유입된 사용자가 빠져나가지 않고 누적(Stacking)되어 동시 접속 유지율이 높음

- **벤치마크 참고(출처)**
  - Fable: 2023년 기준 약 40만 사용자(J커브 직전의 MAU) 
    - [[Source: Publishers Weekly](https://www.publishersweekly.com/pw/by-topic/digital/Apps/article/93818-as-fable-grows-the-mobile-book-club-platform-adds-personalization-features.html)]

---

### 1.2 워크로드의 질적 변화 (Critical Change)

V2 업데이트로 인해 시스템 리소스 사용 패턴이 다음과 같이 변화하여, 기존의 '단순 웹 호스팅' 방식으로는 안정성을 보장하기 어려워짐.

1.  **Long-lived Connection (메모리 점유):**
    - 기존의 짧은 HTTP 요청과 달리, **30분간 지속되는 WebSocket 세션**이 주력 워크로드가 됨.
    - 동시 접속자 증가 시 JVM Heap 및 OS 네트워크 버퍼의 지속적인 점유 발생.
2.  **Resource Contention (CPU/IO 경합):**
    - **AI 추천, 요약과 퀴즈 생성:** CPU 연산 집약적(Compute Intensive) 작업.
    - **실시간 타이머 동기화:** 1초 단위의 지연 민감(Latency Sensitive) 작업.
    - 이 두 작업이 단일 서버 내에서 제어 장치 없이 실행될 경우, **리소스 약탈(Starvation)** 현상 발생 위험.
3.  **Complex Data Processing:**
    - '나의 모임'의 진도율 시각화, 무한 스크롤 등 빈번한 DB I/O 발생.

---

## **2. Current Operating Model (현재 운영 모델)**

### 2.1 실행 및 배포 구조 개요
- 애플리케이션 실행 방식:
  - 아티팩트 확보 및 격리 배치
    - Github Actions 워크플로우에서 빌드/테스트가 완료되면 SSH 프로토콜을 통해 대상 서버의 Green Zone으로 아티팩트를 다운로드
    - 서버 내 기존 데이터/설정 아티팩트와 신규 빌드 아티팩트를 결합하여 실행 가능한 완전한 패키지 상태를 만든다.
  - 격리된 프로세스 기동
    - 현재 서비스 중인 포트가 아닌 별도의 관리용 포트로 애플리케이션을 우선 기동
  - 조건부 검증
    - 헬스 체크 내부 엔드 포인트에 /health를 호출하여 애플리케이션의 생존 여부와 내부 상태를 확인
    - E2E 테스트를 통해 단순 서버의 생존 확인을 넘어 실제 사용자 시나리오를 격리된 포트에서 수행
  - 원자적 트래픽 전환
    - 모든 테스트가 통과되면 리벅시 프록시의 설정을 수정하여 트래픽의 방향을 신규 포트로 변경

- 배포 방식: 블루-그린 배포 전략을 사용하여 무중단 배포와 안정성을 확보
  - 기존 버전이 구동 중인 상태에서 신규 버전을 서버의 별도 영역 혹은 포트에 준비
  - 서버 내 기존 데이터/설정 아티팩트와 신규 빌드 아티팩트를 결합하여 신규 환경을 완성한 후, 해당 환경에서만 E2E테스트를 진행
  - 헬스 체크와 E2E 테스트가 성공하면 트래픽을 기존 버전에서 신규 버전으로 1~3분(마지막 요청 마무리) 후 전환
  - 실패 시에는 기존 버전을 유지하므로 서비스 영향도가 최소화됨
  
- 환경 구성 방식: 중앙 집중식 CI CD 환경으로 구성
  - FE,BE,AI 각 리포지토리의 main 브랜치로 PR이 발생하면 자동으로 CI/CD 파이프라인이 트리거됨
  - 빌드와 테스트가 완료된 결과물은 Github Artifacts 실행 가능한 상태로 보관되어 배포 이력 관리와 버전 관리가 용이한 환경을 제공
  - Github Actions에서 대상 서버로 scp로 파일을 전송하여 아티팩트 다운로드 부터 테스트 실행, 최종 프로세스 관리 까지 자동화된 스크립트로 제어

---

## **3. Problem Statement (현재 운영 모델의 한계)**

### 운영 측면에서의 한계
| 구분 | 관측된 문제 | 상세 현상 및 원인 | 주요 리스크 |
| :--- | :--- | :--- | :--- |
| **배포 리스크** | **배포 시 리소스 사용<br>제어 불가** | • **자원 공유 구조:** Blue/Green 프로세스가 동일 인스턴스의 CPU·메모리 자원을 공유함<br>• **자원 경합:** 신규 버전 기동(초기 로딩, 모델 로딩 등) 과정에서 기존 서비스와 자원 경쟁 발생 | • 기존 서비스의 **응답 지연**이나 일시적 중단 가능성<br>• 메모리 급증 시 **OOM(Out Of Memory)** 발생으로 신규/기존 프로세스 동반 장애 위험 |
| **의존성 파편화** | **서비스 간 환경 공유로<br>실행 안정성 저하** | • **환경 종속:** FE, BE, AI 서비스가 동일한 시스템 라이브러리와 런타임 환경을 공유<br>• **독립성 부재:** 서비스별 독립적인 환경 조정이나 검증이 불가능한 구조 | • 특정 서비스의 변경이 **전체 시스템의 안정성에 영향**을 미침<br>• 런타임 업데이트를 기피하게 되어 **보수적인 운영** 초래<br>• 변경에 따른 영향 범위를 사전에 예측하기 어려움 |
| **배포 산출물<br>관리 한계** | **산출물과 실행 환경 분리로<br>불확실성 및 복잡도 증가** | • **환경 비포함 산출물:** JAR 등 실행 파일과 런타임/설정이 분리되어 있음<br>• **실행 정보 부재:** 아티팩트 자체에 실행 상태 정보가 없어 배포 스크립트 복잡도 증가 | • 서버별 환경 차이(경로, 권한 등)에 따른 **실행 실패 리스크 상존**<br>• 배포 결과의 불확실성 증대<br>• 아티팩트 전송 및 보관 효율 저하로 파이프라인 안정성 제약 |

---

### 기능 추가에 따른 서비스 한계

| 구분 | 관측된 문제 | 상세 현상 및 원인 | 주요 리스크 |
| :--- | :--- | :--- | :--- |
| **배포 리스크** | 배포 시<br>리소스 사용<br>제어 불가 | **자원 공유 구조**<br>• Blue/Green 프로세스가 동일 인스턴스의<br>&nbsp;&nbsp;CPU·메모리 자원을 공유함<br><br>**자원 경합**<br>• 신규 버전 기동 과정에서<br>&nbsp;&nbsp;기존 서비스와 자원 경쟁 발생<br>&nbsp;&nbsp;(초기 로딩, 모델 로딩 등) | • 기존 서비스의 **응답 지연** 또는<br>&nbsp;&nbsp;일시적 중단 가능성<br><br>• 메모리 급증 시 **OOM 발생**으로<br>&nbsp;&nbsp;신규/기존 프로세스 동반 장애 위험 |
| **의존성<br>파편화** | 서비스 간<br>환경 공유로<br>실행 안정성<br>저하 | **환경 종속**<br>• FE, BE, AI 서비스가 동일한<br>&nbsp;&nbsp;시스템 라이브러리와 런타임 환경 공유<br><br>**독립성 부재**<br>• 서비스별 독립적인 환경 조정이나<br>&nbsp;&nbsp;검증이 불가능한 구조 | • 특정 서비스 변경이<br>&nbsp;&nbsp;**전체 시스템 안정성에 영향**<br><br>• 런타임 업데이트 기피로<br>&nbsp;&nbsp;**보수적 운영** 초래<br><br>• 변경 영향 범위를<br>&nbsp;&nbsp;사전 예측하기 어려움 |
| **배포 산출물<br>관리 한계** | 산출물과<br>실행 환경<br>분리로<br>불확실성 및<br>복잡도 증가 | **환경 비포함 산출물**<br>• JAR 등 실행 파일과<br>&nbsp;&nbsp;런타임/설정이 분리되어 있음<br><br>**실행 정보 부재**<br>• 아티팩트 자체에 실행 상태 정보 없음<br>• 배포 스크립트 복잡도 증가 | • 서버별 환경 차이에 따른<br>&nbsp;&nbsp;**실행 실패 리스크 상존**<br>&nbsp;&nbsp;(경로, 권한 등)<br><br>• 배포 결과의 불확실성 증대<br><br>• 아티팩트 전송 및 보관 효율 저하로<br>&nbsp;&nbsp;파이프라인 안정성 제약 |

---

## 4.제안 아키텍처

### 서비스의 목적
> **"우리 서비스의 목적은 독서 토론의 '시공간적 제약(Constraints)'을 없애고 '편의성(Convenience)'을 극대화하는 것입니다."**

---

## 설계 우선순위

이 목적을 달성하기 위해, 우리는 아래와 같이 자원을 배분합니다.

| Priority | 가치 (Value) | 핵심 논리 (Logic) |
| :--- | :--- | :--- |
| **1순위** | **안정성**<br>(Stability) | **"접속불가는 곧 서비스의 부재다."**<br>시공간의 제약을 없애러 들어온 사용자가 '접속 장애(기술적 제약)'를 겪는 순간, 서비스의 존재 가치는 0이 됩니다. |
| **2순위** | **신뢰성**<br>(Reliability) | **"기록이 사라지면 머물 이유도 사라진다."**<br>토론의 편의성은 '정확한 기록'에서 완성됩니다. 사용자의 노력(독후감, 투표)을 절대 유실하지 않습니다. |

---

<img width="2500" height="1600" alt="독토리" src="https://github.com/user-attachments/assets/5f5cd7a1-f9a9-487b-87b2-f1215ae61856" />


---
### 4.1 인프라 구성 요약
| 서비스 | 기술 스택 | 구성 방식 | 선택 및 유지 근거 | 비용 |
| :--- | :--- | :--- | :--- | :--- |
| Backend | Spring Boot | Container |  | |
| AI | FastAPI | Container |  | |
| Frontend | Next.js | Container | | |
| Database | MySQL 8.0 | RDS |  | |
| Cache | Redis | Elastic Cache |  | |
| NAT | - | NAT Gateway | | |
| LB | - | ALB | | | 

---
## 5. 인프라 구성 상세

### 5.1 3-Tier 서브넷 분리

본 서비스는 MVP 단계를 넘어 월간 활성 사용자 **20만 명 규모** 로 성장함에 따라, 단순한 기능 제공을 넘어 **사용자 정보 보호와 서비스 신뢰성 확보**가 중요한 단계에 진입하였다. 이에 따라 네트워크 구조를 외부 노출 정도에 따라 **Public / Private / DB Private** 3-Tier 구조로 설계하였다.

### **Public Subnet: 진입점 단일화**

**구성 요소**: ALB, NAT Gateway

외부 사용자 트래픽은 ALB를 통해서만 유입되도록 하여 서비스의 진입점을 단일화하였다. 이를 통해:

- **외부 접근 경로의 일원화**: 공격 표면을 최소화하고 보안 정책 적용 지점을 명확히 함
- **HTTPS 종료 및 트래픽 제어**: SSL/TLS 인증서 관리를 ALB에 집중하고, WAF와 같은 보안 서비스를 효과적으로 적용 가능
- **애플리케이션 서버의 직접 노출 방지**: Private Subnet의 서버들은 외부에서 직접 접근 불가능

Public Subnet에는 외부 노출이 필수적인 컴포넌트만 배치하였다.

---

### **Private Subnet: 애플리케이션 격리**

**구성 요소**: Frontend, Backend-API, Backend-CHAT, FastAPI-AI

모든 애플리케이션 서버는 Private Subnet에 배치하여 외부에서의 직접적인 접근을 차단하였다. 이로써:

- **외부 공격으로부터 보호**: 애플리케이션 계층을 인터넷에 직접 노출하지 않아 공격 벡터 제거
- **명확한 통신 경로 제어**: 외부 통신은 NAT Gateway를 통해서만 가능하도록 제한
- **내부 트래픽 격리**: 서버 간 통신은 Private Subnet 내부에서만 이루어져 보안 감사 및 모니터링 단순화

애플리케이션 서버의 외부 통신(AI API 호출, 패키지 업데이트 등)은 NAT Gateway를 통해서만 이루어지도록 구성하여, 아웃바운드 트래픽 경로 역시 명확히 제한하였다.

---

### DB Private Subnet: 데이터 계층 완전 격리

**구성 요소**: RDS MySQL, ElastiCache Redis

데이터베이스는 애플리케이션 계층과도 분리된 **DB 전용 Private Subnet**에 배치하였다. 이 서브넷의 특징은:

- **인터넷 접근 완전 차단**: NAT Gateway를 통한 아웃바운드 통신도 불가능
- **애플리케이션 서버로부터의 접근만 허용**: Security Group을 통해 Private Subnet의 특정 서버에서만 DB 접근 허용
- **네트워크 레벨 방어선 추가**: 만약 애플리케이션 계층이 침해되더라도 DB는 별도 서브넷에서 한 번 더 보호됨

이러한 3-Tier 분리는 각 계층의 침해가 다음 계층으로 자동 확산되지 않도록 구조적 장벽을 만들었다.

---

### 5.2 NAT Gateway 선택
본 서비스는 독후감 검증 및 토론 요약을 위해 외부 AI API(Gemini 등)를 빈번하게 호출하는 구조를 가진다. Private Subnet의 BE·AI 서버가 외부와 통신하기 위해서는 NAT 구성이 필수적이며, 이는 AI 기능의 안정성과 직결된다.
---
#### NAT Instance vs NAT Gateway 비교

항목 | NAT Instance (t3.small) | NAT Gateway
-- | -- | --
월별 비용 | 약 16.23 USD | 약 33.39 USD
처리 용량 | 인스턴스 사양에 고정 | 수 Gbps에서 자동 확장
가용성 | 단일 장애 지점 (SPOF) | 가용 영역 내 고가용성
운영 부담 | 장애 감지, Failover, 패치 필요 | AWS 관리형

단순 비용만 보면 NAT Gateway는 NAT Instance 대비 약 2배 높은 비용이 발생한다.

---
### **NAT Gateway를 선택한 이유**

**1. AI API 호출 집중 시나리오 대응**
토론 종료 또는 독후감 제출 시점에는 다수의 사용자가 동시에 AI 요약·검증 요청을 발생시키는 **트래픽 집중 구간**이 반복적으로 발생한다. (예: 다수 토론방 동시 종료, 천 명이상 규모의 독후감 동시 제출).
이때 NAT 처리 용량이나 연결 수가 병목될 경우, **AI 기능 전체가 중단되어 서비스 핵심 가치가 직접적으로 훼손된다**.
NAT Gateway는 수 Gbps 단위의 대역폭과 자동 확장 구조를 기본 제공하며, 천 명이상 규모의 동시 API 호출은 처리 용량 대비 매우 작은 부하에 해당한다.
따라서 트래픽이 순간적으로 집중되더라도 **성능 부족으로 인한 지연이나 통신 단절 가능성은 사실상 없다**.

**2. 단일 장애 지점 제거**

NAT Instance는 단일 EC2 인스턴스에 의존하는 구조로, 장애 발생 시 외부 통신이 즉시 차단되는 **명확한 SPOF**를 가진다.
이 경우 AI API 호출이 불가능해지며, 채팅 요약·독후감 검증 등 핵심 기능이 동시에 중단되고 수동 복구가 필요하다.
반면 NAT Gateway는 가용 영역 내 고가용성을 기본 제공하므로, 일부 노드 장애가 발생하더라도 **외부 통신 단절로 이어질 가능성을 구조적으로 최소화**한다.

**비용 대비 판단**

월 17 USD의 추가 비용(약 2배)은 분명 무시할 수 없는 차이다. 그러나:
- 본 서비스에서 AI 기능은 핵심 차별점이자 필수 기능
- NAT 장애 시 AI 기능 전체가 중단되는 리스크
- 수동 복구에 소요되는 시간 동안의 서비스 품질 저하

이러한 요소들을 고려할 때, 네트워크 비용 절감보다 **AI 기능의 안정적 제공과 운영 리스크 최소화가 더 중요한 가치**이므로, NAT Gateway의 비용은 안정성을 위한 합리적인 투자로 판단하였다.

---

## Cost Efficiency Analysis (비용 효율성 분석)
??? 여기 아닌듯
| 구분 | Option A: 단일 인스턴스 Scale-up + Docker | Option B: 분산(Scale-out) |
| :--- | :--- | :--- |
| 구성 | Lightsail 4vCPU 16GB 1대 + Docker Compose | EC2 다중 + (LB) + (DB/Cache 관리형 분리) |
| 월 비용 | 80$/month | 약 650$/month |
| 장점 | 관리 포인트 단일화, 배포 단순 | 개별 확장/가용성(HA) 유리 |
| 단점 | SPOF, 수직 확장 한계 | 초기 과투자/운영 부담 증가 |


> 비용 비교 표 만들기
> Lightsail 4vCPU 16GB : 80$/month
---

## 확장 시점과 트리거 

### Phase 1: Single Node + Logical Isolation (Current)
- 전략: 단일 인스턴스 + Docker Resource Limit + 배포 가드레일
- 목표: v2 안정적 출시, 팀이 감당 가능한 운영 복잡도 유지

### Trigger 1: Disk I/O Bottleneck (DB 분리 신호)
- 상황: AI/로그/이미지 처리 등 IO 경쟁으로 DB 지연이 커짐
- 지표(예시)
  - `iowait > 20%` 지속
  - MySQL p95/p99 지연 급증
  - 배포 순간(이미지 pull/압축해제)마다 DB latency 스파이크 반복
- Action: DB 물리 분리(별도 DB VM 또는 RDS 등)
  - 목적은 “성능 신화”가 아니라 **동반 장애 도메인 분리 + 예측 가능성 확보**

### Trigger 2: Memory/Deployment Saturation (Scale-out 또는 배포 전략 변경)
- 상황: 8GB에서도 배포 순간 OOM/스왑/불안정이 반복
- 지표(예시)
  - OOM-kill 이벤트
  - 배포 실패/롤백 빈도 증가
  - `Memory Usage > 85%` 상시 유지 + 배포 순간 스파이크 과도
- Action: App scale-out(다중화) 또는 카나리/점진 전환 강화

### Trigger 3: Connection/Latency Saturation (채팅 분리)
- 상황: 동시 접속/브로드캐스트 증가로 타이머 지연이 체감되기 시작
- 지표(예시)
  - 타이머 갱신 지연(p95) > 1s 지속
  - WebSocket ping/pong 지연 증가, 재연결 비율 상승
- Action: 채팅 서버 분리(독립 배포/독립 스케일) + 로드밸런서/세션 전략 도입

### Trigger 4: Vector Growth (Faiss 한계)
- 상황: 양자화된 인덱스도 커져 메모리/빌드/로드 시간이 부담
- 지표(예시)
  - Faiss 인덱스 메모리 500MB 초과
  - 인덱스 로드 시간이 배포/복구 RTO를 악화
- Action: Disk 기반/외부 Vector 저장소(예: pgvector 등) 도입 또는 분리 노드로 이동

---

## 결론 (Decision Summary)

- v2 초기 단계의 최적 해법은 **“단일 인스턴스 + 컨테이너 리밋 기반 논리 격리 + 배포 가드레일”**이다.
- 완벽한 격리가 아니라 **동반 장애를 줄이고 배포 안정성을 확보하는 현실적 타협**

---
# 아래 부터는 **컨테이너** 선택이 우리 문제에 맞는지
# 맞다면 컨테이너를 선택하기 위해 고려해본 것들에 대한 내용
---


## **4. Alternative Solutions (문제별 대안 식별)**

본 섹션에서는 현재 운영 모델의 한계를 해결하기 위한 **여러 실행·배포 대안**을 식별하고,
각 대안이 컨테이너 마이그레이션의 필요성을 정당화하는지 여부를 평가한다.

> ⚠️ 컨테이너는 본 섹션에서 **여러 대안 중 하나**로만 다룬다.  
> 🧪 표시된 항목은 테스트 또는 실험을 통해 직접 검증 가능하다.

---


## 4.1 실행 단위 및 격리 모델 비교 🧪
---

### 4.1.1 비교 대상(Options)

- **Option A — 프로세스 단위 실행(systemd 등)**
  - 애플리케이션을 호스트 OS 위에서 직접 프로세스로 실행하고 systemd로 생명주기(재시작/부팅 자동 실행)를 관리한다.

- **Option B — 컨테이너(Container: Docker/Compose)**
  - 애플리케이션과 런타임/의존성을 이미지로 패키징하고, 컨테이너 런타임이 네임스페이스/CGroups 기반 격리를 제공한다.

- **Option C — 가상 머신(VM)**
  - 하이퍼바이저 위에서 독립 OS(커널 포함)를 실행하여 가장 강한 격리를 확보한다.

- **Option D — 리눅스 격리 직접 구현(namespace/cgroup 직접 적용) [실험용]**
  - 컨테이너 런타임 없이 커널 기능으로 프로세스/네트워크/자원 제한을 직접 구성하여 격리 효과를 검증한다.  

---

### 4.1.2 의존성 파편화 해결을 위한 실행 모델 비교

비교 항목 | Option A (systemd) | Option B (컨테이너) | Option C (VM) | Option D (격리 직접 구현)
-- | -- | -- | -- | --
런타임 격리 | 없음 (환경 공유) | 높음 (이미지 단위) | 최상 (OS 자체 분리) | 보통 (chroot/mount 분리)
버전 충돌 해결 | 불가 (전역 설치 의존) | 완벽 해결 | 완벽 해결 | 가능하나 구현 복잡
환경 재현성 | 낮음 (서버 상태 의존) | 매우 높음 (이미지 박제) | 높음 (스냅샷 의존) | 낮음 (스크립트 의존)
설정 복잡도 | 낮음 | 보통 | 높음 | 매우 높음


### 상세 분석 및 해결 능력

#### **Option A — 프로세스 단위 실행 (systemd)**

- **해결 능력:** 사실상 해결 불가. 모든 서비스가 호스트 OS의 `/usr/lib`, `/usr/bin`을 공유함.
- **한계:** AI 서비스용 Python 버전을 올리면 BE의 라이브러리가 깨지는 **'의존성 지옥(Dependency Hell)'**에 상시 노출됨. 서버가 오래될수록 수동 설정이 누적되어 '스노우플레이크 서버'가 됨.

#### **Option B — 컨테이너 (Container: Docker)**

- **해결 능력:** **가장 효과적인 대안.** 각 컨테이너가 자신만의 파일시스템(RootFS)을 가짐. FE(Node.js), BE(Java), AI(Python)가 각자 최적화된 OS 환경과 라이브러리를 독립적으로 보유함.
- **한계:** 호스트의 커널 버전이나 특정 드라이버(GPU 등)에 의존하는 라이브러리의 경우, 컨테이너만으로는 해결이 어려울 수 있음.

#### **Option C — 가상 머신 (VM)**

- **해결 능력:** 격리 측면에서 가장 완벽함. 커널부터 OS 전체를 독립적으로 사용하므로 서비스 간 간섭이 0%에 수렴함.
- **한계:** **단일 인스턴스 환경(8GB)에서는 부적합.** 각 서비스마다 게스트 OS를 띄우는 비용(Overhead)이 커서, Blue/Green 배포 시 두 세트(총 6개 이상의 OS)를 감당하기엔 자원 낭비가 심함.

#### **Option D — 리눅스 격리 직접 구현 (chroot/namespace)**

- **해결 능력:** `chroot`나 `mount namespace`를 직접 코딩하여 특정 폴더만 격리된 환경처럼 보이게 만들 수 있음.
- **한계:** 도커 이미지처럼 **'환경을 패키징'**하는 표준 형식이 없음. 매번 격리 환경을 구축하는 스크립트를 짜야 하며, 관리자마다 방식이 달라져 새로운 형태의 파편화를 야기함.

---

### 4.1.3 배포 산출물 관리 한계 해결을 위한 실행 모델 비교

비교 항목 | Option A (systemd) | Option B (컨테이너) | Option C (VM) | Option D (격리 직접 구현)
-- | -- | -- | -- | --
산출물 형태 | 빌드 파일 (JAR, JS 등) | 컨테이너 이미지 | VM 이미지 (OVA 등) | 빌드 파일 + 설정 스크립트
환경 포함 여부 | 미포함 (서버 환경 의존) | 포함 (Runtime 포함) | 포함 (OS 전체 포함) | 부분 포함 (수동 구성)
롤백 신뢰도 | 낮음 (환경 동기화 필요) | 매우 높음 (이미지 교체) | 높음 (스냅샷 복구) | 낮음 (원복 스크립트 의존)
전달/관리 효율 | 높음 (용량 작음) | 보통 (이미지 저장소 필요) | 낮음 (용량 비대) | 높음 (용량 작음)


### **상세 분석 및 해결 능력**

#### **Option A — 프로세스 단위 실행 (systemd)**

- **리소스 해결 능력:** 산출물 용량이 작아 전송 속도가 빠름.
- **한계:** **'산출물-환경 분리'** 문제의 핵심. JAR 파일만 전달하므로 서버의 Java 버전이나 OS 설정이 틀어지면 배포가 실패함. "어떤 버전이 실행 중인가"를 확인하려면 서버 내부를 직접 뒤져야 함.

#### **Option B — 컨테이너 (Container: Docker)**

- **리소스 해결 능력:** **'불변 인프라(Immutable Infrastructure)'** 실현. 애플리케이션과 런타임을 하나의 이미지로 패킹하여 "빌드된 환경 그대로 운영"을 보장함. 이미지 태그(v1.0.1 등)를 통해 실행 상태를 직관적으로 파악하고, 즉각적인 롤백이 가능함.
- **한계:** JAR 대비 산출물 용량이 커지며, 이를 보관할 이미지 레지스트리(Registry) 관리 비용이 발생함.

#### **Option C — 가상 머신 (VM)**

- **리소스 해결 능력:** OS 전체를 이미지화하므로 가장 완벽한 상태 저장이 가능함.
- **한계:** **배포 속도의 치명적 저하.** 이미지 용량이 수 GB에 달해 전송이 느리고, 부팅 시간이 오래 걸려 3.3에서 지적한 '전송 과정의 지연' 문제가 극대화됨.

#### **Option D — 리눅스 격리 직접 구현 (chroot/tarball)**

- **리소스 해결 능력:** 필요한 라이브러리를 압축(tar)하여 배포하는 방식으로 환경 포함 시도가 가능함.
- **한계:** **표준화된 관리 체계 부재.** 도커의 '레이어 저장 방식' 같은 효율적인 배포 매커니즘이 없어, 매번 전체 파일을 새로 배포해야 하며 버전 관리가 수동으로 이루어져 실수 가능성이 큼.

---

### 4.1.4 종합 비교


구분 | Option A (systemd) | Option B (컨테이너) | Option C (VM) | Option D (직접 구현)
-- | -- | -- | -- | --
의존성 격리 (3.2) | 없음 (전역 공유) | 매우 높음 (이미지화) | 매우 높음 (OS 분리) | 보통 (구현 의존)
배포/롤백 신뢰 (3.3) | 낮음 (환경 불일치) | 최상 (불변 이미지) | 높음 (스냅샷 기반) | 낮음 (수동 관리)
인프라 자원 효율성 | 최상 (오버헤드 0) | 높음 (커널 공유) | 최하 (OS 오버헤드 비대) | 최상 (오버헤드 0)
운영 표준화 | 보통 | 매우 높음 | 보통 | 매우 낮음
종합 평가 | 미흡 | 최적 (Recommended) | 부적합 | 실험용


<!-- notionvc: c8d16cbf-3db4-4ee5-b319-44511cc5fcde -->

### **4.1.5 결론: 왜 우리에게 '컨테이너'가 정답인가?**

본 분석을 통해 식별된 네 가지 대안 중, 우리 서비스의 특수성(**8GB RAM 자원 내 다중 기술 스택 혼재 및 Blue/Green 배포**)을 고려할 때 **Option B(컨테이너)**가 가장 전략적인 선택임을 확신할 수 있다.

1. **기술 파편화 및 간섭의 근본적 해결:** FE, BE, AI가 각자 필요한 라이브러리와 런타임을 독립된 이미지 안에 가둠으로써, **"특정 서비스 업데이트가 전체 시스템의 실행 안정성을 해치는 리스크"를 원천 차단**한다.
2. **배포 프로세스의 결정성(Determinism) 확보:** 3.3에서 지적한 '환경과 산출물의 분리' 문제를 이미지 기반 배포로 통합하여, **"어떤 서버에서도, 어떤 시점에서도 동일한 실행 결과"**를 보장하는 불변(Immutable) 운영 환경을 제공한다.
3. **효율적인 인프라 운영:** 8GB로 업그레이드된 환경에서도 VM(가상 머신)은 배포 시 자원 낭비가 극심하여 가용성을 저해한다. 반면 컨테이너는 프로세스 단위의 완벽한 격리를 제공하여, **무중단 배포 시 안정적인 자원 분배와 운영 표준화를 동시에 확보**할 수 있는 유일한 대안이다.

**따라서, 환경 불일치로 인한 배포 불확실성을 제거하고 8GB 인스턴스 자원을 가장 효율적으로 활용하기 위해 컨테이너 시스템을 도입한다.**

<!-- notionvc: 926a50ae-add0-44dc-95e9-cacfda628186 -->
---

### 4.2 컨테이너 이미지 빌드 도구 비교 🧪

> **Executive Summary (결론 요약)**
> 서비스별 워크로드 특성(Backend, Frontend, AI)에 맞춰 가장 적합한 빌드 도구를 **교차 선정(Best-of-Breed)** 하였습니다.

| 도메인 | 최종 선정 | 핵심 선정 사유 |
| :--- | :--- | :--- |
| **Backend** | **Jib** | **CI 속도:** 거대한 Java 라이브러리 레이어를 재사용하여 빌드 시간을 70% 단축 |
| **Frontend** | **Docker** | **최적화:** Next.js `Standalone` 모드를 정밀 제어하여 이미지 크기 80% 감축 |
| **AI/ML** | **Docker** | **유연성:** 복잡한 추론 로직과 커스텀 API 규격을 구현하기 위한 완전한 제어권 확보 |

---

#### 4.2.1 비교 기준 (Evaluation Criteria)

1.  **개발 생산성 (Productivity):** 별도 학습 없이 기존 언어 생태계(Gradle, NPM) 내에서 빌드가 가능한가?
2.  **CI/CD 보안 (Security):** Root 권한 없는 환경(Daemonless/Rootless)에서 빌드가 가능한가?
3.  **이미지 최적화 (Optimization):**
    * **Layer Caching:** 소스 변경 시 재빌드 시간을 최소화하는가?
    * **Size:** 불필요한 파일(빌드 도구 등)을 제거하여 이미지를 경량화할 수 있는가?

#### 4.2.2 도구별 상세 특성 및 아키텍처

<details>
<summary><b>🛠️ [상세 펼치기] 1. 범용 빌드 도구 (Docker, Podman, Buildah, Kaniko)</b></summary>
<br>

* **Docker (BuildKit)**
    * **아키텍처:** Client-Server (Dockerd 데몬 필요).
    * **특징:** 가장 널리 사용되는 표준. 최근 버전은 BuildKit을 통해 병렬 빌드와 향상된 캐싱 지원.
    * **한계:** Root 권한 데몬이 필요하여 CI 환경에서 보안 취약점(단일 장애 지점)이 될 수 있음.
    * **추천:** 일반적인 로컬 개발, 레거시 파이프라인.

* **Podman**
    * **아키텍처:** Daemonless (데몬 없음).
    * **특징:** Docker CLI와 호환되는 명령어 제공 (`alias docker=podman`).
    * **장점:** Rootless 실행이 가능하여 보안성이 높으며, 내부적으로 Buildah 사용.
    * **추천:** 보안이 중요한 서버, 로컬 개발 대체.

* **Buildah**
    * **아키텍처:** Daemonless.
    * **특징:** OCI 호환 이미지를 빌드하기 위한 특수 도구. 런타임 없이 이미지 생성 가능.
    * **장점:** 스크립트 기반으로 레이어를 정밀 제어할 수 있어 CI 파이프라인 통합에 유리.
    * **추천:** 복잡한 CI 파이프라인, 이미지 초경량화 필요 시.

* **Kaniko**
    * **아키텍처:** Daemonless (K8s Pod 내부 실행 최적화).
    * **특징:** Docker 데몬에 의존하지 않고 User-space에서 Dockerfile 지시어 실행.
    * **장점:** 권한이 제한된 컨테이너 환경(Unprivileged Container)에서 안전하게 실행.
    * **추천:** Kubernetes 기반 CI/CD (Tekton, Jenkins on K8s).

</details>

<details>
<summary><b>☕ [상세 펼치기] 2. 언어 특화 도구 (Jib, ko, Buildpacks)</b></summary>
<br>

* **Jib (Java)**
    * **특징:** Maven/Gradle 플러그인 형태. Dockerfile/Daemon 없이 빌드.
    * **장점:** 애플리케이션을 `Dependency`, `Resource`, `Class`로 분리하여 레이어 구성. 코드 변경 시 종속성 레이어를 재사용하므로 **캐시 효율 극대화**.
    * **추천:** Spring Boot 애플리케이션.

* **ko (Go)**
    * **특징:** Go 바이너리 빌드 시스템 통합. Dockerfile 없이 동작.
    * **장점:** 초경량 이미지 생성 및 SBOM 자동 생성 지원.
    * **추천:** Go 마이크로서비스.

* **Cloud Native Buildpacks (CNB)**
    * **특징:** 소스 코드를 감지하여 자동 빌드 (`pack` CLI).
    * **장점:** **Rebasing** 기능을 통해 앱 재빌드 없이 OS 보안 패치만 즉시 교체 가능. 대규모 운영 환경 유지보수에 탁월.
    * **추천:** 다양한 언어 지원이 필요한 PaaS형 환경.

</details>

<details>
<summary><b>🤖 [상세 펼치기] 3. AI/ML 특화 도구 (BentoML)</b></summary>
<br>

* **BentoML**
    * **특징:** "Jib for AI". Python 코드 기반으로 Docker 이미지를 자동 생성하는 Unified Model Serving Framework.
    * **장점:**
        * **Dependency Hell 해결:** CUDA 버전, System 패키지, Python 의존성 자동 해결.
        * **Serving-ready:** API 서버(FastAPI), 모니터링, 로깅 설정이 포함된 이미지 생성.
    * **참고 자료:**
        * [BentoML Containerization Guide](https://docs.bentoml.com/en/latest/guides/containerization.html)
        * [Replicate Cog Repository](https://github.com/replicate/cog)

</details>
<br>

#### 4.2.3 종합 비교 요약 (Comparison Matrix)

| 도구 | 아키텍처 | 보안 (Rootless) | Dockerfile 필요 | 주요 장점 | 추천 사용 사례 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Docker** | Daemon | 낮음 | **필요** | 표준, 정밀 제어(Multi-stage) | **Frontend (Next.js)**, 커스텀 환경 |
| **Jib** | **Daemonless** | **높음** | **불필요** | Java 최적화, 빠른 빌드 | **Backend (Spring Boot)** |
| **BentoML** | **Daemonless** | **높음** | **불필요** | AI 모델 서빙 최적화 | **AI/ML 모델 서빙** |
| **Buildpacks**| Daemonless | 높음 | 불필요 | 언어 감지, OS 패치 용이 | 다중 언어 환경 |
| **Podman** | Daemonless | 높음 | 필요 | Docker CLI 호환 | 로컬 보안 강화 |
| **Kaniko** | Daemonless | 높음 | 필요 | K8s 내 빌드 최적화 | K8s 기반 CI |

#### 4.2.4 서비스 도메인별 적합성 평가 및 선정 (Scoring)

각 워크로드의 특성(Backend, Frontend, AI)에 가장 적합한 도구를 **교차 선정(Best-of-Breed)** 한다.

*(점수 기준: 1점-낮음 ~ 5점-매우 높음)*

**A. Backend (Spring Boot)**
* **특성:** 컴파일 언어, 많은 라이브러리 의존성, CI 빌드 속도 중요.

| 도구 | 생산성 | 보안 | 최적화(캐시) | 총점 | 선정 여부 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Docker | 3 | 2 | 3 | 8 | |
| **Jib** | **5** | **5** | **5** | **15** | ** 채택** |

> **🧪 [실험 결과] 빌드 속도 비교 (예시)**
> * **실험 환경:** GitHub Actions (Ubuntu-latest), Spring Boot 3.x Project
> * **Docker Multi-stage:** 평균 2분 30초 (Layer Caching 미적중 시 4분)
> * **Jib:** **평균 45초** (의존성 레이어 재사용)
> * **결과:** Jib 도입 시 CI 빌드 시간 약 **70% 단축** 예상.

**B. Frontend (Next.js)**
* **특성:** `node_modules` 용량 과다. 실행 시 필요한 파일만 남기는 경량화 필수.

| 도구 | 생산성 | 보안 | 최적화(크기) | 총점 | 선정 여부 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Docker** | 3 | 2 | **5** | **10** | ** 채택** |
| Buildpacks | 5 | 4 | 2 | 11 | |

> **🧪 [실험 결과] 이미지 크기 비교 (예시)**
> * **실험 대상:** Next.js (SSR) Application
> * **Buildpacks (Paketo):** 약 600MB (기본 런타임 포함)
> * **Docker (Multi-stage + Standalone):** **약 120MB**
> * **결과:** Docker 정밀 제어를 통해 이미지 크기 **80% 감소**, Cold Start 및 배포 속도 개선.

**C. AI/ML Serving (Python) → Docker 선정**
* **Priority Check:** `3. 제어 유연성`이 가장 중요함 (커스텀 파이프라인).

| 도구 | 경량화 | 캐시 효율 | **유연성 (P1)** | 총평 |
| :--- | :---: | :---: | :---: | :--- |
| BentoML | 4 | 5 | 2 (제약 있음) | 기각 |
| **Docker** | 4 | 3 | **5 (자유)** | ** 채택** |

> **Selection Rationale:**
> BentoML은 서빙 편의성은 좋으나, V2의 복잡한 토론 로직 처리를 위한 **비표준 API 설계**와 **전처리 미들웨어** 적용에 제약이 있다. 다소 번거롭더라도 **완전한 제어권**을 갖는 Dockerfile을 사용하여 환경을 구축한다.

---

# 4.3 컨테이너 이미지 레지스트리 비교

## 평가 기준

### 비용 및 운영 부담 (최우선)

- **무료 범위 적합성:** 우리 프로젝트 규모(이미지 3종, AI 포함)에서 **무료 티어 내 운영**이 가능한가?
- **고정 비용 발생 여부:** 사용량과 상관없이 매달 지불해야 하는 **구독료나 서버 유지비**가 없는가?

### CI/CD 및 인프라 통합 용이성 (차선)

- **인증 및 보안:** 런타임(서버) 환경에서 별도의 고정 키(ID/PW) 저장 없이 **플랫폼 환경 기반의 자동 인증**을 지원하는가?
- **런타임 환경 인증:** 실행 서버에서 인증 정보를 수동 관리하지 않고 **환경 기반의 자동 인증**이 가능한가?
- **데이터 전송 효율성:** 레지스트리와 서버 간의 **네트워크 경로 최적화**를 통해 비용과 전송 속도를 보장하는가?

### 보안 및 스캔

- **내장 스캔 기능:** 외부 툴(Trivy, Snyk 등) 연동 없이 **레지스트리 자체 스캔**을 지원하는가?
- **가시성:** 취약점 발견 시 위험도 등급과 조치 가이드를 즉시 제공하는가?
- **Private 기본 제공:** 코드 및 비밀번호 유출 방지를 위해 **프라이빗 저장소**를 기본으로 제공하는가?

---

## 제외 대상 및 사유

- **Google Artifact Registry / Azure Container Registry:** 타 클라우드 서비스이므로 AWS로 이미지를 가져올 때 **데이터 전송 비용(Egress)**이 발생하고 관리 포인트만 늘어납니다.
- **GitLab Container Registry:** 소스코드가 GitHub에 있으므로 연동 실익이 없습니다.

---

## 용량 예측

| 파트 | 기술 스택 (예시) | 일반적인 크기 (비최적화) | 최적화 시 크기 | 비고 |
|------|-----------------|----------------------|--------------|------|
| FE | React, Next.js | 1GB ~ 2GB | 80MB ~ 300MB | 빌드 결과물(Static)만 남기면 매우 작아짐 |
| BE | Node.js, Spring, FastAPI | 600MB ~ 1.2GB | 150MB ~ 400MB | 런타임 환경(JRE, Slim node)에 따라 결정됨 |
| AI | PyTorch, TensorFlow | 3GB ~ 8GB | 1GB ~ 3GB | 라이브러리와 가중치 모델(Model)이 주범 |

---

## 레지스트리 비교

| 평가 기준 | Amazon ECR (Private) | ghcr.io (GitHub) | Docker Hub | Harbor (Self-hosted) |
|----------|---------------------|------------------|------------|---------------------|
| 비용 및 운영 부담 | 5GB 무료. AWS 내부 배포 시 트래픽 비용 면제 | 500MB 무료. 이후 용량당 과금 | 프라이빗 1개 무료. 이후 월 구독료 발생 | 서버 설치/운영 비용 발생 |
| CI/CD 및 인프라 통합 | OIDC/IAM Role 기반 자동 인증 | GitHub Actions 네이티브 연동 | 수동 토큰 관리 필요 | 복잡한 인증/네트워크 설정 |
| 보안 및 스캔 | Private 기본 제공, 내장 스캔 | Dependabot 기반 부분 스캔 | Docker Scout(유료 위주) | Trivy 기본 내장 |

---

## 상세 비교

### 1. Amazon ECR (Elastic Container Registry)

**공식 문서:**
- https://docs.aws.amazon.com/ko_kr/AmazonECR/latest/userguide/what-is-ecr.html
- https://aws.amazon.com/ko/ecr/pricing/

| 구분 | 혜택 내용 | 비고 |
|------|----------|------|
| 저장 용량 | 매월 5GB 무료 | 가입 후 12개월 |
| Push | 무제한 무료 | 항상 무료 |
| Pull | 동일 리전 내 $0 | AWS 통합 한도 적용 |

**특징:**
- AWS 완전 관리형 Docker 레지스트리
- IAM Role 기반 인증으로 보안성 우수
- 동일 리전 배포 시 Egress 비용 없음
- Scan on push 기반 자동 보안 스캔
- AWS 콘솔 통합 가시성 제공

---

### 2. ghcr.io (GitHub Container Registry)

**공식 문서:**
- https://docs.github.com/ko/packages/working-with-a-github-packages-registry/working-with-the-container-registry

| 플랜 | Storage | Push | Pull(외부) |
|------|---------|------|-----------|
| Free | 500MB | 무료 | 월 1GB |
| Pro/Team | 2GB | 무료 | 월 10GB |
| 초과 | $0.25/GB | - | $0.50/GB |

**특징:**
- GitHub Actions와 연동 편리
- Dependabot 기반 보안 스캔
- AWS 외부 Pull 시 비용 및 속도 불리

---

### 3. Docker Hub

**공식 문서:**
- https://docs.docker.com/docker-hub/

| 플랜 | 비용 | Private Repo |
|------|------|-------------|
| Free | $0 | 1개 |
| Pro | $5/월 | 무제한 |
| Team | $9/월 | 무제한 |

**특징:**
- 범용성은 높으나 무료 제약 큼
- Rate Limit 및 유료 전환 사실상 필수

---

### 4. Harbor

**공식 문서:**
- https://goharbor.io/docs/

**특징:**
- 오픈소스 프라이빗 레지스트리
- Trivy 내장, 강력한 정책 제어
- 별도 서버 운영 필요 → 비용/운영 부담 큼

---

## 최종 이미지 레포지토리 선정: Amazon ECR

Amazon ECR은 FE·BE·AI 이미지 구성을 무료 티어 내에서 운영 가능하며, 동일 리전 배포 시 이미지 Pull 비용이 발생하지 않는다. OIDC 기반 인증으로 고정 자격 증명 없이 CI/CD 및 런타임 인증이 가능해 보안성과 운영 효율성을 동시에 만족한다.

ghcr.io는 무료 한도가 제한적이고 외부 Pull 비용이 발생하며, Docker Hub는 무료 플랜 제약으로 유료 전환이 사실상 필요하다. Harbor는 별도 인프라 운영 부담으로 본 프로젝트 단계에 부적합하다.

### 따라서 Amazon ECR을 최종 컨테이너 이미지 레지스트리로 선정한다.

---

# 5. 서비스 오케스트레이션 및 네트워크 설계 (Run)

이미지를 실제 서버 환경에서 유기적으로 연결하기 위한 설계도입니다.
---

## **5. 서비스 오케스트레이션 및 네트워크 설계 (Run)**

이미지를 실제 서버 환경에서 유기적으로 연결하기 위한 설계도입니다.



## 1. Frontend (Next.js) — 빌드 속도 및 처리량 최적화

4 vCPU를 활용하여 빌드 속도를 높이고, 메모리 여유를 통해 안정적인 SSR(Server Side Rendering)을 보장합니다.

### Dockerfile
```dockerfile
# 스테이지 1: 빌드 (4 vCPU 활용으로 빌드 속도 향상)
FROM node:18-alpine AS builder
WORKDIR /app

# 캐시 효율을 위해 의존성 파일 먼저 복사
COPY package*.json ./
RUN npm ci --prefer-offline --no-audit

COPY . .
# Next.js standalone 빌드
RUN npm run build

# 스테이지 2: 실행
FROM node:18-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production

# standalone 모드 결과물만 복사
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static
COPY --from=builder /app/public ./public

EXPOSE 3000
# 8GB 환경이므로 Node의 메모리 제한을 필요시 상향 조절 가능 (기본값도 충분)
CMD ["node", "server.js"]
```

---

## 2. Backend (Spring Boot) — 넉넉한 힙(Heap) 메모리 할당

8GB RAM 환경이므로 JVM이 더 많은 객체를 캐싱하고 GC 부하를 줄일 수 있도록 메모리 설정을 대폭 상향했습니다.

### Dockerfile
```dockerfile
# 스테이지 1: 빌드
FROM gradle:8-jdk21-alpine AS builder
WORKDIR /app
COPY . .
# 4 vCPU를 활용한 병렬 빌드 수행
RUN ./gradlew build -x test --parallel

# 스테이지 2: 실행
FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
COPY --from=builder /app/build/libs/*.jar app.jar

# [8GB 환경 최적화] 
# -Xmx2g: 최대 힙 메모리를 2GB로 할당 (기존 768m에서 대폭 상향)
# -XX:+UseG1GC: 대용량 메모리에 효율적인 G1 Garbage Collector 사용
ENTRYPOINT ["java", "-Xmx2g", "-Xms1g", "-XX:+UseG1GC", "-jar", "app.jar"]
```

---

## 3. AI Server (FastAPI) — 멀티 프로세스 가용성 확보

4 vCPU를 활용하여 동시 요청 처리 성능을 높이고, 무거운 AI 모델 로딩 시에도 시스템 전체가 버벅이지 않도록 구성했습니다.

### Dockerfile
```dockerfile
# 스테이지 1: 빌드
FROM python:3.11-slim AS builder
WORKDIR /app
COPY requirements.txt .
# --no-cache-dir로 이미지 슬림화 유지
RUN pip install --user --no-cache-dir -r requirements.txt

# 스테이지 2: 실행
FROM python:3.11-slim
WORKDIR /app
COPY --from=builder /root/.local /root/.local
COPY . .

ENV PATH=/root/.local/bin:$PATH
ENV PYTHONUNBUFFERED=1

EXPOSE 5000

# [8GB/4 vCPU 최적화]
# --workers 4: 4 vCPU를 활용하여 4개의 작업 프로세스를 띄움 (동시 처리량 향상)
# --timeout 120: AI 추론 시간이 길어질 경우를 대비한 타임아웃 연장
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "5000", "--workers", "4", "--timeout-keep-alive", "120"]
```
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