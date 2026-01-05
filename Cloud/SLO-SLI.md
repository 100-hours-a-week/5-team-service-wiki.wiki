# SLO / SLI

## Overview
스타트업 MVP 단계에서의 서비스 수준 목표와 측정 지표입니다.

> **현재 상황**: 팀 프로젝트, Big Bang 배포 전략 사용
> **목표**: 현실적인 목표 설정 → 점진적 개선

## 현재 단계의 접근 방식

### ❌ 하지 말아야 할 것
- 99.99% uptime 같은 비현실적 목표 설정
- Error Budget 같은 복잡한 개념 도입
- 측정할 수 없는 지표 정의

### ✅ 해야 할 것
- **측정 가능한** 간단한 지표 설정
- **점진적으로 개선** 가능한 목표
- **비용 대비 효과**가 높은 모니터링

---

## SLI (Service Level Indicators)

### 1. Availability (가용성)
**측정 방법**:
```
가용률 = (성공한 헬스체크 / 전체 헬스체크) × 100%
```

**데이터 소스**:
- CloudWatch Synthetics (또는 간단한 외부 모니터링)
- 또는: UptimeRobot 같은 무료 서비스

**측정 주기**: 5분마다

### 2. Latency (응답 시간)
**측정 지표**:
- **p50** (중앙값): 일반적인 사용자 경험
- **p95**: 대부분의 사용자 경험
- ~~p99는 현재 단계에서 불필요~~

**데이터 소스**:
- CloudWatch Logs Insights
- 애플리케이션 로그

### 3. Error Rate (에러율)
**측정 방법**:
```
에러율 = (5xx 응답 수 / 전체 요청 수) × 100%
```

**데이터 소스**:
- CloudWatch Logs Metric Filter
- 또는: 애플리케이션 메트릭

---

## SLO (Service Level Objectives)

### Phase 1: MVP 단계 (현재)

#### Availability SLO
```
목표: 95% uptime (월간)
허용 다운타임: ~36시간/월
```

**근거**:
- Big Bang 배포로 다운타임 발생 가능
- 현실적이고 달성 가능한 목표
- 초기 사용자 대상으로 충분

**측정 방법**:
- 월말에 UptimeRobot 또는 CloudWatch 데이터 확인
- 달성 여부 기록

#### Latency SLO
```
목표:
- p50 < 300ms (이상적: 200ms)
- p95 < 800ms (이상적: 500ms)
```

**근거**:
- 초기 단계에서 과도하게 빠를 필요 없음
- 사용자가 불편을 느끼지 않는 수준
- 최적화는 트래픽 증가 후 진행

#### Error Rate SLO
```
목표: < 1% (5xx 에러)
```

**근거**:
- 0.1%는 너무 엄격 (초기 버그 가능성 높음)
- 1%는 사용자가 수용 가능한 수준
- 점진적으로 개선

---

## Phase별 목표 진화

### Phase 1 (현재 - DAU ~100)
```
✅ Availability: 95%
✅ Latency (p95): < 800ms
✅ Error Rate: < 1%
```
→ **측정하고 기록하는 것이 목표**

### Phase 2 (DAU 1,000+)
```
Availability: 98%
Latency (p95): < 500ms
Error Rate: < 0.5%
```
→ 자동화된 배포, 모니터링 강화

### Phase 3 (DAU 10,000+)
```
Availability: 99.5%+
Latency (p95): < 300ms
Error Rate: < 0.1%
Error Budget 도입 검토
```
→ SRE 수준의 운영

---

## 실용적인 측정 방법

### 주간 리뷰 (매주 금요일)
```
[ ] CloudWatch 대시보드 확인
[ ] 주요 지표 기록:
    - 서비스 다운 시간: ___ 분
    - 평균 응답 시간: ___ ms
    - 발생한 5xx 에러: ___ 건
[ ] 목표 대비 달성률 계산
[ ] 개선이 필요한 부분 식별
```

### 월간 리뷰 (매월 첫째 주)
```
[ ] 월간 SLO 달성 여부 확인
[ ] 트렌드 분석 (개선/악화 추세)
[ ] 다음 달 목표 조정 (필요시)
```

---

## ~~Error Budget~~ → Simple Goal Tracking

MVP 단계에서는 Error Budget 대신 **단순 목표 추적**:

```markdown
## 2026년 1월 SLO 리포트

✅ Availability: 96.5% (목표: 95%) - 달성
❌ Latency (p95): 850ms (목표: 800ms) - 미달성
✅ Error Rate: 0.8% (목표: 1%) - 달성

### 개선 액션
- [ ] 느린 쿼리 3개 최적화 (latency 개선)
- [ ] DB Connection Pool 설정 조정
```

---

## 측정 시작하기

### Step 1: 기본 모니터링 설정
```
[ ] CloudWatch 기본 메트릭 활성화
[ ] Health Check 엔드포인트 생성 (/health)
[ ] UptimeRobot 무료 모니터링 설정
```

### Step 2: 로그 기반 메트릭
```
[ ] 응답 시간 로그 남기기
[ ] CloudWatch Metric Filter 설정 (5xx 카운트)
```

### Step 3: 주간 측정 루틴
```
[ ] 캘린더에 주간 리뷰 일정 등록
[ ] 측정 결과 기록할 문서 생성
```

---

## 비용 고려사항

- **CloudWatch**: 무료 티어 범위 내
- **UptimeRobot**: 무료 (50개 모니터)
- **추가 비용 없음**: 현재 인프라로 충분

---

## 언제 SLO를 강화할까?

다음 조건 중 **2개 이상** 충족 시:
- DAU 1,000 이상
- 외부 사용자 피드백 증가
- 서비스 안정성이 비즈니스에 직접 영향
- 팀에 SRE/DevOps 전담 인력 추가

---

## 관련 문서
- [Observability](Observability.md) - 측정 방법
- [Alerting Policy](Alerting-Policy.md) - 알림 정책
- [Incident & Postmortem](Incident-Postmortem.md) - 장애 대응
