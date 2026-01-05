# Observability

## Overview
모놀리식 아키텍처 기반 스타트업 환경에서의 관찰성(Observability) 전략입니다.

> **현재 단계**: MVP → 초기 성장 단계
> **아키텍처**: 모놀리식 (Backend API + Frontend)
> **확장 전략**: 트래픽 증가에 따라 점진적으로 고도화

## 관찰성의 핵심 요소

### 1. Metrics (메트릭)
시스템의 숫자적 측정값 - **현재 단계에서 가장 중요**

### 2. Logs (로그)
애플리케이션 이벤트 기록 - **디버깅과 문제 추적용**

### 3. ~~Traces (분산 트레이싱)~~
→ **현재 단계에서는 제외** (모놀리식 환경이므로 불필요)
→ 마이크로서비스 전환 시 도입 검토

---

## 1. Metrics (메트릭)

### Phase 1: MVP 단계 (현재)
**목표**: 최소한의 비용으로 핵심 지표 모니터링

#### 필수 Infrastructure Metrics
- **EC2 인스턴스**:
  - CPU 사용률 (> 70% 지속 시 스케일업 검토)
  - 메모리 사용률 (> 80% 시 알림)
  - 디스크 사용량 (> 85% 시 알림)
- **RDS (Database)**:
  - CPU 사용률
  - Connection 수
  - 스토리지 사용량

#### 필수 Application Metrics
**"USE 메서드"** 기반 모니터링:
- **U**tilization (사용률): CPU, Memory
- **S**aturation (포화도): 요청 큐 길이
- **E**rrors (에러): 5xx 에러 비율

**핵심 지표**:
- **Request Rate**: 분당 요청 수 (RPM)
- **Error Rate**: 5xx 에러 비율 (< 0.1% 목표)
- **Response Time**:
  - p50 (중앙값): < 200ms
  - p95: < 500ms
  - p99: < 1000ms

#### Business Metrics (선택)
트래픽 패턴 파악용:
- **일일 활성 사용자 (DAU)**
- **회원가입 수**
- **주요 기능 사용 횟수** (서비스 특성에 맞게)

#### 모니터링 도구

**Phase 1 (현재)**: AWS CloudWatch만 사용
- 비용: 무료 티어 범위 내
- 설정: 기본 메트릭 + Custom Metric (API 응답 시간)
- 대시보드: CloudWatch Dashboard (무료)

**Phase 2 (MAU 1,000+ 도달 시)**: Prometheus + Grafana 고려
- 더 세밀한 메트릭 수집
- 커스텀 대시보드 자유도 증가

### 핵심 대시보드 (CloudWatch)

#### 1. System Health Dashboard
```
┌─────────────────────────────────────┐
│ System Health (Last 24h)            │
├─────────────────────────────────────┤
│ • Uptime: 99.8%                     │
│ • Avg Response Time: 180ms          │
│ • Error Rate: 0.05%                 │
│ • Active Requests: 12/min           │
└─────────────────────────────────────┘
```

표시 항목:
- EC2 CPU/Memory
- RDS Connection 수
- API Error Rate
- Response Time (p50, p95)

#### 2. Traffic Pattern Dashboard
```
시간대별 트래픽 그래프
→ 피크 시간대 파악
→ 스케일링 시점 결정 근거
```

### Metric Collection 방법

#### CloudWatch Custom Metrics
애플리케이션에서 직접 전송:

```java
// Spring Boot 예시 (Micrometer)
@Timed(value = "api.response.time", percentiles = {0.5, 0.95, 0.99})
public ResponseEntity<?> getUsers() {
    // ...
}
```

또는 간단하게:
```bash
# 애플리케이션 로그 → CloudWatch Logs → Metric Filter
# "ERROR" 키워드 카운트 → Error Rate 계산
```

---

## 2. Logs (로그)

### Phase 1: MVP 단계 실용적 로깅 전략

#### 로그 레벨 정책
```
ERROR   - 즉시 대응 필요한 에러 (알림 발생)
WARN    - 잠재적 문제 (모니터링 필요)
INFO    - 중요 비즈니스 이벤트만 (회원가입, 주문 등)
DEBUG   - 로컬/개발 환경만 사용
```

**프로덕션 환경**: INFO 이상만 출력 (비용 절감)

#### 로그 형식

**간단한 구조화 로깅**:
```json
{
  "timestamp": "2026-01-05T10:30:00Z",
  "level": "ERROR",
  "message": "Database connection failed",
  "userId": "user_123",
  "endpoint": "/api/users",
  "error": "ConnectionTimeoutException"
}
```

필수 필드만 포함:
- `timestamp`: 발생 시간
- `level`: 로그 레벨
- `message`: 간결한 메시지
- `userId`: (선택) 사용자 ID
- `endpoint`: API 경로
- `error`: 에러 타입 (ERROR 레벨인 경우)

#### 로그 수집 및 보관

**Phase 1**: CloudWatch Logs
```
Application (EC2)
  → CloudWatch Logs Agent
    → CloudWatch Logs
      → Log Insights (검색)
```

**보관 정책** (비용 최적화):
- **ERROR**: 30일 (장애 분석용)
- **WARN/INFO**: 14일
- **DEBUG**: 수집하지 않음 (프로덕션)

#### 로그 검색 (CloudWatch Logs Insights)

**자주 사용하는 쿼리**:

```sql
-- 최근 1시간 에러 로그
fields @timestamp, message, userId, error
| filter level = "ERROR"
| sort @timestamp desc
| limit 100

-- 특정 API 에러율
fields @timestamp
| filter endpoint = "/api/users" and level = "ERROR"
| stats count() as errorCount by bin(5m)

-- 느린 요청 찾기 (> 1초)
fields @timestamp, endpoint, duration
| filter duration > 1000
| sort duration desc
```

#### 로깅 모범 사례

**DO**:
```java
// 유의미한 정보 포함
log.error("Failed to process order. orderId={}, userId={}, reason={}",
    orderId, userId, e.getMessage());

// 비즈니스 이벤트 로그
log.info("User registered. userId={}, email={}", userId, email);
```

**DON'T**:
```java
// 너무 많은 로그 (비용 증가)
log.info("Entering method"); // ❌

// 민감 정보 로깅
log.info("User password: {}", password); // ❌ 보안 이슈
```

#### 알림 설정 (CloudWatch Metric Filter)

ERROR 로그 급증 시 알림:
```
Metric Filter: [level = ERROR]
→ Alarm: count > 10 in 5 minutes
→ SNS → Slack
```

---

## 3. ~~Distributed Tracing~~ → Request Tracking

### 현재 단계: 단순 요청 추적

모놀리식 환경에서는 **분산 트레이싱 불필요**, 대신:

#### Request ID 기반 추적
모든 요청에 고유 ID 부여:

```java
// Spring Boot 예시
@Component
public class RequestIdFilter implements Filter {
    @Override
    public void doFilter(ServletRequest request, ...) {
        String requestId = UUID.randomUUID().toString();
        MDC.put("requestId", requestId);
        // ...
        MDC.clear();
    }
}
```

로그에 자동 포함:
```json
{
  "requestId": "abc-123-def",
  "level": "ERROR",
  "message": "Database query failed"
}
```

**장점**:
- 동일 요청의 모든 로그를 requestId로 그룹핑 가능
- 비용 제로
- 디버깅 충분

#### Phase 2 고려사항 (마이크로서비스 전환 시)
- AWS X-Ray
- OpenTelemetry
→ 현재는 도입하지 않음

---

## Scaling Strategy (트래픽 증가 시나리오)

### Scenario 1: DAU 100 → 1,000
**현상**: CPU 사용률 50% → 75%

**대응**:
1. CloudWatch 알림으로 조기 감지
2. 수직 스케일링 (EC2 인스턴스 타입 업그레이드)
3. DB Connection Pool 사이즈 조정

**새로 추가할 모니터링**:
- API 엔드포인트별 응답 시간
- DB Slow Query 로그

### Scenario 2: DAU 1,000 → 10,000
**현상**: 피크 시간 응답 지연, 간헐적 타임아웃

**대응**:
1. 수평 스케일링 (Auto Scaling Group)
2. RDS Read Replica 추가
3. Redis 캐시 도입

**고도화할 모니터링**:
- Prometheus + Grafana 도입 검토
- 캐시 Hit Rate 모니터링
- DB Replication Lag 모니터링

### Scenario 3: DAU 10,000+
**현상**: 복잡도 증가, 기능별 배포 필요

**대응**:
- 마이크로서비스 전환 검토
- 분산 트레이싱 (X-Ray) 도입
- ELK Stack 로그 분석

---

## Current Monitoring Checklist

**지금 당장 설정해야 할 것들**:

### CloudWatch 설정
- [ ] EC2 기본 메트릭 활성화
- [ ] RDS 모니터링 활성화
- [ ] CloudWatch Logs Agent 설치
- [ ] Log Group 생성 및 보관 정책 설정 (14일)

### Alarm 설정
- [ ] CPU > 80% (15분 지속)
- [ ] Memory > 85% (10분 지속)
- [ ] 5xx Error > 10 (5분간)
- [ ] RDS Storage < 15% (즉시)

### Dashboard
- [ ] System Health 대시보드 생성
- [ ] Daily Metrics 리뷰 루틴 설정 (주 1회)

### Application
- [ ] 구조화 로그 형식 적용
- [ ] Request ID 필터 구현
- [ ] ERROR 레벨 로그 리뷰 프로세스

---

## Cost Estimation (월 예상 비용)

### Phase 1 (DAU ~100)
- CloudWatch Metrics: ~$3
- CloudWatch Logs (5GB/월): ~$2.5
- CloudWatch Alarms (10개): ~$1
- **총 예상: ~$7/월**

### Phase 2 (DAU 1,000+)
- 추가 메트릭 수집: ~$10
- 로그 증가 (50GB): ~$25
- Prometheus (자체 호스팅): $0
- **총 예상: ~$40/월**

---

## 알림 통합

관찰성 데이터 → 알림 연동:
- **Metrics**: CloudWatch Alarm → SNS → Slack
- **Logs**: Metric Filter → CloudWatch Alarm → Slack
- **ERROR 급증**: Lambda → 팀 채널 알림

자세한 내용: [Alerting Policy](Alerting-Policy.md)

---

## Best Practices (실용적 가이드)

### 1. "측정할 수 없으면 개선할 수 없다"
- 모든 주요 API 엔드포인트에 응답 시간 메트릭 추가
- 비즈니스 핵심 기능(회원가입, 주문 등)은 반드시 로그 남기기

### 2. 알림 피로 방지 (Alert Fatigue)
- 알림은 **액션이 필요한 것**만
- "알림 받았지만 무시" 패턴 발견 시 즉시 임계값 조정
- 목표: 알림의 90%는 실제 대응으로 이어져야 함

### 3. 비용 최적화
- **로그**: 프로덕션에서 DEBUG 절대 금지
- **메트릭**: 필수 지표만 수집 (처음엔 적게, 필요할 때 추가)
- **보관**: 14일 이상은 S3로 아카이빙 (90% 저렴)

### 4. 보안
- 로그에 민감정보 절대 포함 금지:
  - ❌ 비밀번호, API 키, 토큰
  - ❌ 카드번호, 주민번호
  - ✅ userId, orderId 등 식별자는 OK

### 5. 일관성
- 메트릭 네이밍: `category.metric_name` (예: `api.response_time`)
- 로그 필드: camelCase 통일
- 타임스탬프: ISO 8601 형식

---

## 점진적 개선 로드맵

### ✅ Phase 1 (현재 - MVP)
- CloudWatch 기본 모니터링
- 구조화 로그
- Request ID 추적
- 핵심 알림 (CPU, Error Rate)

### 🔄 Phase 2 (DAU 1,000+)
- Prometheus + Grafana
- 캐시 모니터링
- Slow Query 분석
- APM 도입 검토

### 🔮 Phase 3 (DAU 10,000+)
- 분산 트레이싱 (X-Ray)
- ELK Stack
- 마이크로서비스 모니터링
- SRE 팀 구성

---

## 관련 문서
- [SLO / SLI](SLO-SLI.md) - 서비스 목표 지표
- [Alerting Policy](Alerting-Policy.md) - 알림 정책
- [Incident & Postmortem](Incident-Postmortem.md) - 장애 대응
