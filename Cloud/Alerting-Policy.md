# Alerting Policy

## Overview
스타트업 MVP 단계의 실용적인 알림 정책입니다.

> **핵심 원칙**: 알림은 **액션이 필요한 것**만
> **목표**: Alert Fatigue 방지, 팀 생산성 유지

---

## 현재 상황 인식

### 우리 팀의 현실
- **팀 규모**: 소규모 (전담 on-call 없음)
- **운영 시간**: 업무 시간 중심 (야간 대응 체계 없음)
- **사용자 규모**: 초기 단계 (DAU ~100)
- **알림 채널**: Discord/KakaoTalk

### ❌ 도입하지 않을 것
- 24/7 On-call rotation
- SMS/전화 알림 (비용 발생)
- 복잡한 에스컬레이션 체계
- 5분 이내 응답 같은 엄격한 SLA

### ✅ 집중할 것
- **핵심 장애만** 알림
- **업무 시간** 내 대응 중심
- **무료 도구** 활용
- **점진적 개선**

---

## Alert Severity Levels

### 🚨 P0 - Critical (즉시 대응)
**정의**: 서비스 완전 중단

**예시**:
- 서비스 전체 다운 (Health Check 실패)
- 데이터베이스 접근 불가
- 배포 후 서버 기동 실패

**알림 채널**: Discord @everyone + KakaoTalk

**대응**:
- 즉시 확인 (가능한 빨리)
- 우선 롤백 고려
- 복구 후 원인 분석

### ⚠️ P1 - High (1시간 내 대응)
**정의**: 주요 기능 장애, 성능 심각한 저하

**예시**:
- API 에러율 급증 (> 5%)
- 응답 시간 매우 느림 (p95 > 2초)
- CPU/Memory 90% 초과 (지속)

**알림 채널**: Discord + KakaoTalk

**대응**:
- 1시간 이내 확인
- 로그 분석, 원인 파악
- 필요시 핫픽스 또는 스케일업

### ℹ️ P2 - Medium (업무 시간 내 대응)
**정의**: 경미한 성능 저하, 잠재적 문제

**예시**:
- CPU 80% 이상 (15분 지속)
- 디스크 85% 이상
- 느린 쿼리 감지 (> 5초)

**알림 채널**: Discord only

**대응**:
- 다음 업무일 확인
- 모니터링 지속
- 개선 작업 백로그에 추가

### 📝 P3 - Low (알림 only, 기록용)
**정의**: 정보성 알림, 추세 파악용

**예시**:
- 배포 완료 알림
- 일일 사용자 통계
- SSL 인증서 만료 30일 전

**알림 채널**: Discord (조용히)

**대응**:
- 기록만 (액션 불필요)

---

## Alert Rules (실용적 설정)

### 1. Availability (가용성)

#### Service Down
```yaml
Severity: P0
Condition: Health Check 3회 연속 실패 (3분)
Action: Discord @everyone + KakaoTalk
```

**구현**:
- UptimeRobot 무료 또는 CloudWatch Alarm
- Webhook → Discord

#### High Error Rate
```yaml
Severity: P1
Condition: 5xx 에러 > 10건 (5분간)
Action: Discord 알림
```

**구현**:
- CloudWatch Metric Filter (5xx count)
- SNS → Lambda → Discord

### 2. Performance (성능)

#### Very Slow Response
```yaml
Severity: P1
Condition: p95 latency > 2000ms (10분 지속)
Action: Discord 알림
```

**근거**: 2초는 사용자가 명확히 불편을 느끼는 수준

#### Slow Response (Warning)
```yaml
Severity: P2
Condition: p95 latency > 1000ms (15분 지속)
Action: Discord 알림 (조용히)
```

### 3. Resource (리소스)

#### Critical Resource Usage
```yaml
Severity: P1
Condition:
  - CPU > 90% (15분 지속) OR
  - Memory > 95% (10분 지속)
Action: Discord 알림
```

**근거**: 90% 이상은 서비스 영향 가능

#### High Resource Usage
```yaml
Severity: P2
Condition:
  - CPU > 80% (20분 지속) OR
  - Memory > 85% (15분 지속)
Action: Discord 알림
```

**근거**: 조기 경고, 스케일업 준비

#### Disk Space Low
```yaml
Severity: P1
Condition: Disk > 90%
Action: Discord 알림
```

**근거**: 디스크 가득 차면 서비스 중단

### 4. Database

#### DB Connection Pool Near Limit
```yaml
Severity: P1
Condition: Available connections < 5
Action: Discord 알림
```

#### Slow Query Detected
```yaml
Severity: P2
Condition: Query time > 10s
Action: Log + Discord (1일 1회 요약)
```

**근거**: 개별 느린 쿼리보다 일일 요약이 효율적

---

## 알림 채널 설정

### Discord Webhook 설정
```javascript
// CloudWatch → SNS → Lambda → Discord
{
  "content": "🚨 [P0] Service Down Detected!",
  "embeds": [{
    "title": "Health Check Failed",
    "description": "3 consecutive failures detected",
    "color": 15158332,
    "fields": [
      {"name": "Time", "value": "2026-01-05 10:30:00"},
      {"name": "Region", "value": "ap-northeast-2"}
    ]
  }]
}
```

### KakaoTalk (선택)
P0/P1만 KakaoTalk 알림 (과도한 알림 방지)

---

## ~~On-Call Rotation~~ → Shared Responsibility

### MVP 단계 대응 체계
```
업무 시간 (09:00-18:00):
  → 모든 팀원이 Discord 모니터링
  → P0 발생 시 가능한 사람이 즉시 대응

업무 외 시간 (야간/주말):
  → P0만 알림 받음
  → 최선을 다해 대응 (강제 아님)
  → 다음 업무일 복구도 OK
```

**근거**:
- 초기 사용자 적음 → 야간 장애 영향 작음
- 팀원 번아웃 방지 > 100% uptime
- 성장 후 on-call 체계 도입

---

## Alert Response Workflow

### P0 발생 시
```
1. Discord 알림 확인 (즉시)
2. 서비스 상태 확인
   - Health Check URL 직접 호출
   - CloudWatch 대시보드 확인
3. 빠른 대응
   - 롤백 가능? → 즉시 롤백
   - 재시작으로 해결? → 재시작
4. Discord에 상황 공유
   "확인했습니다. 롤백 진행 중"
5. 복구 후 간단히 기록
```

### P1 발생 시
```
1. Discord 알림 확인 (1시간 내)
2. 로그 확인, 원인 파악
3. 영향 범위 판단
   - 모든 사용자? → P0로 상향
   - 일부만? → 모니터링 지속
4. 해결 또는 임시 조치
5. 이슈 트래커에 기록
```

### P2 발생 시
```
1. 다음 업무일 확인
2. 백로그에 추가
3. 주간 회고 시 논의
```

---

## Alert Tuning (중요!)

### 월 1회 리뷰 (매월 첫째 주 금요일)

**체크리스트**:
```
[ ] 지난 달 알림 건수 확인
[ ] False Positive 있었나? (알림 받았지만 무시)
[ ] 임계값 조정 필요한가?
[ ] 새로운 알림 추가 필요한가?
[ ] 알림 피로도 체크 (팀원 피드백)
```

**목표**:
- 알림의 **80% 이상**은 실제 액션으로 이어져야 함
- False Positive > 20% → 임계값 조정 필수

### 예시: 알림 개선 사례
```
문제: CPU 80% 알림이 하루 10회 발생, 모두 무시됨
분석: 정상 트래픽 패턴, 서비스에 영향 없음
조치: 임계값을 85%로 상향 조정
결과: 알림 감소, 의미있는 알림만 수신
```

---

## 알림 구현 우선순위

### 🎯 지금 즉시 설정 (Phase 1)
```
[ ] Service Down (P0)
[ ] High Error Rate (P1)
[ ] Critical Resource Usage (P1)
[ ] Disk Space Low (P1)
```

### 🔄 트래픽 증가 후 추가 (Phase 2)
```
[ ] Latency Alerts (P1/P2)
[ ] DB Connection Pool (P1)
[ ] Slow Query Summary (P2)
```

### 🔮 성숙 단계에서 추가 (Phase 3)
```
[ ] Custom Business Metrics
[ ] Anomaly Detection (ML 기반)
[ ] Composite Alerts (여러 조건 조합)
```

---

## 비용

- **CloudWatch Alarms**: $0.10/alarm/month (10개 = $1)
- **SNS**: 무료 티어 충분
- **Lambda**: 무료 티어 충분
- **Discord Webhook**: 무료
- **Total**: ~$1/month

---

## 관련 문서
- [SLO / SLI](SLO-SLI.md) - 측정 목표
- [Observability](Observability.md) - 모니터링 전략
- [Incident & Postmortem](Incident-Postmortem.md) - 장애 대응
