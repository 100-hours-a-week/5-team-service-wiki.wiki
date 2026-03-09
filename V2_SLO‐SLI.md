# Service Reliability Objectives — 독토리 (Doktori) v2.0

## 1. 문서 목적

이 문서는 독토리 서비스의 핵심 기능에 대해 **측정 가능한 신뢰성 목표**를 정의한다.

- 팀 내부에서 "정상 상태"와 "장애 상태"의 합의된 기준을 마련한다.
- Error Budget을 통해 개발 속도와 안정성 사이의 의사결정 근거를 제공한다.
- 각 SLI는 실제 모니터링 스택(Prometheus + Grafana)으로 측정 가능한 형태로 정의한다.
- 측정 불가능한 항목은 "계측 공백"으로 명시하고, 구현 계획을 기록한다.

**변경 이력**

| 버전 | 일자 | 작성자 | 변경 내용 |
|------|------|--------|-----------|
| v1.0 | 2026-01-26 | vani.kim | 최초 작성 (MVP 기준 CUJ 4개, SLI 4개) |
| v2.0 | 2026-03-07 | vani.kim | 멀티모듈 구조 반영, Chat 모듈 SLI/SLO 추가, SLI를 비율 기반으로 재정의, 계측 공백 정리 |

---

## 2. 서비스 개요

### 2.1 아키텍처 현황

| 구성 요소 | 기술 | 비고 |
|-----------|------|------|
| Reverse Proxy | Nginx | 단일 진입점. API/Chat 라우팅 |
| API 서버 | Spring Boot 3.5.9 (doktori-api.jar) | Port 8080. 인증, 모임, 독후감, 알림 |
| Chat 서버 | Spring Boot 3.5.9 (doktori-chat.jar) | Port 8081. WebSocket/STOMP 채팅, 투표, 퀴즈 |
| DB | MySQL 8.0 | 단일 인스턴스. API/Chat 공유 |
| Message Queue | RabbitMQ | 알림 비동기 전달 (SSE/FCM) |
| AI 서버 | FastAPI | 독후감 검증, 토픽 추천 |
| 배포 | Blue/Green (API: 8080/8082, Chat: 8081/8083) | GitHub Actions + AWS SSM |
| 모니터링 | Prometheus + Grafana | Actuator metrics, percentile histogram 활성화 |

### 2.2 v1.0 대비 주요 변경

1. **Chat 모듈 분리**: 별도 JVM 프로세스로 독립 배포. WebSocket/STOMP 기반 실시간 채팅
2. **RabbitMQ 도입**: 알림을 비동기 큐 처리 (DLQ 포함)
3. **Blue/Green 배포**: API/Chat 각각 독립적 무중단 배포
4. **SSE + FCM 알림**: 실시간 알림 + 푸시 알림 이중 채널
5. **투표/퀴즈**: 채팅방 내 상호작용 기능 확장

---

## 3. 핵심 사용자 여정

### 3.1 여정 우선순위

| 우선순위 | 여정 | 핵심 시스템 경로 | 영향도 |
|----------|------|-----------------|--------|
| **P0** | 인증 (로그인/토큰 갱신) | API: `POST /auth/login/kakao`, `POST /auth/tokens` | 전체 서비스 진입 차단 |
| **P0** | 내 모임 진입 | API: `GET /users/me/meetings`, `GET /users/me/meetings/{id}` | 모임 시간에 접속 불가 → 즉시 이탈 |
| **P1** | 모임 탐색/가입 | API: `GET /meetings`, `POST /meetings/{id}/participations` | 신규 유입 차단, 전환 손실 |
| **P1** | 채팅/토론 참여 | Chat: WebSocket `/ws` → STOMP `/app/chat-rooms/{id}/messages` | 모임 활동의 핵심 상호작용 불가 |
| **P2** | 독후감 제출/AI 검증 | API: `POST /meeting-rounds/{id}/book-reports` → AI Server | Fail-open 가능 (모임장 수동 확인) |
| **P3** | 모임 개설 | API: `POST /meetings`, 카카오 도서검색, S3 업로드 | 콘텐츠 공급 지연. 기존 모임은 영향 없음 |
| **P3** | 알림 수신 | RabbitMQ → SSE/FCM | 비동기. 유실 시 앱에서 직접 확인 가능 |

### 3.2 SLI 감시 대상 선정

| 여정 | SLI 포함 | 근거 |
|------|----------|------|
| 인증 | 포함 (SLO-1에 통합) | 5xx 발생 시 전체 서비스 차단 |
| 내 모임 진입 | 포함 (SLO-1에 통합) | API 가용성으로 커버 |
| 모임 가입 | 포함 (SLO-4) | 트랜잭션 실패는 별도 추적 필요 |
| 채팅 참여 | 포함 (SLO-3) | 독립 프로세스. API 정상이어도 Chat만 장애 가능 |
| 독후감/AI | 제외 (보조 지표) | 외부 의존성, Fail-open 가능 |
| 모임 개설 | 제외 | 빈도 낮음, SLO-1에 간접 포함 |
| 알림 | 제외 (보조 지표) | 비동기, 대체 수단 존재 |

---

## 4. 신뢰성 원칙

1. **SLI는 비율로 정의한다**: `good events / total events`. 절대 건수(count)는 SLI가 아니라 보조 지표로만 사용한다.
2. **사용자 경험 기준 > 시스템 내부 건강 지표**: CPU, memory, thread pool은 SLI가 아니다. 이들은 원인 분석용(debugging metric)이다.
3. **측정할 수 없으면 SLO로 정의하지 않는다**: 계측이 없는 지표는 "계측 공백"으로 기록하고, 구현 후 SLO로 승격한다.
4. **핵심 SLO는 4개 이하로 유지한다**: 너무 많은 SLO는 관리 부담만 증가시키고 집중력을 분산시킨다.
5. **low traffic 환경을 전제한다**: MVP~초기 성장 단계에서 하루 수백~수천 요청 수준. burn rate alert보다 단순 threshold alert가 더 실용적인 지표가 있음을 인정한다.
6. **목표값에는 근거 수준을 명시한다**: "강한 근거(실측 데이터 기반)", "약한 근거(업계 관행 참조)", "임시값(baseline 미측정)"을 구분한다.

---

## 5. 핵심 SLI/SLO

### SLO-1: API 가용성 (API Availability)

| 항목 | 내용 |
|------|------|
| **왜 중요한가** | API 서버의 5xx는 인증, 모임 조회, 가입 등 모든 핵심 기능에 동시 영향 |
| **사용자 관점** | "서비스가 동작한다. 버튼을 누르면 에러 페이지가 아니라 결과가 나온다" |
| **SLI 정의** | `(API 모듈 HTTP 요청 중 status < 500인 응답 수) / (API 모듈 전체 HTTP 요청 수) × 100` |
| **성공** | HTTP status 1xx, 2xx, 3xx, 4xx |
| **실패** | HTTP status 5xx |
| **제외** | health check (`/api/actuator/**`), Swagger (`/api/v1/api-docs/**`) |
| **측정 위치** | Prometheus: `http_server_requests_seconds_count` (API 인스턴스) |
| **PromQL 예시** | `1 - (sum(rate(http_server_requests_seconds_count{instance=~".*:8080", status=~"5.."}[7d])) / sum(rate(http_server_requests_seconds_count{instance=~".*:8080"}[7d])))` |
| **측정 가능 여부** | 가능 (Micrometer percentile histogram 활성화 확인됨) |
| **SLO 목표** | **99.5%** (rolling 7일) |
| **근거 수준** | 약한 근거 — Blue/Green 배포로 배포 중 다운타임 최소화됨. v1.0의 99.0%에서 상향. 2주 baseline 측정 후 확정 |
| **Error Budget** | 7일 기준 0.5% = 전체 요청의 0.5%까지 5xx 허용 |
| **위반 시 조치** | 잔여 budget 20% 미만: 기능 배포 자제, 안정화 우선. 0% 도달: 배포 동결 (긴급 패치 제외) |

**주의사항**:
- 4xx(클라이언트 에러)는 서버 가용성 실패가 아님. 401 Unauthorized도 제외 (v1.0에서 포함했던 것을 변경)
- 정상적인 401(만료 토큰)과 비정상적인 401 급증은 별도 anomaly detection으로 분리 모니터링

### SLO-2: 핵심 API Latency (Critical API Latency)

| 항목 | 내용 |
|------|------|
| **왜 중요한가** | 페이지 응답이 느리면 사용자 이탈. 특히 모임 시간에 접속하는 시간 민감 사용자에게 치명적 |
| **사용자 관점** | "페이지가 1초 안에 뜬다" |
| **SLI 정의** | `(핵심 API 요청 중 응답 시간 ≤ 1,000ms인 수) / (핵심 API 전체 요청 수) × 100` |
| **핵심 API 범위** | `/api/auth/**`, `/api/meetings/**`, `/api/users/me/meetings/**` |
| **제외 API** | `/api/meeting-rounds/*/book-reports` (AI 의존), `/api/books` (카카오 API 의존) |
| **성공** | response_time ≤ 1,000ms |
| **실패** | response_time > 1,000ms |
| **측정 위치** | Prometheus: `http_server_requests_seconds_bucket` |
| **PromQL 예시** | `histogram_quantile(0.95, sum(rate(http_server_requests_seconds_bucket{uri=~"/api/auth/.*\|/api/meetings/.*\|/api/users/me/meetings/.*"}[7d])) by (le))` |
| **측정 가능 여부** | 가능 |
| **SLO 목표** | **P95 ≤ 1,000ms** (rolling 7일) |
| **근거 수준** | 임시값 — v1.0의 3,000ms는 AI 포함이라 부적절했음. 순수 REST API 기준 1,000ms로 설정. baseline 측정 후 500ms~1,000ms 범위에서 조정 |
| **위반 시 조치** | 5분 이상 P95 > 1,000ms 지속 시 alert. 쿼리 성능 또는 외부 호출 병목 조사 |

**주의사항**:
- AI 검증 API는 외부 서버 왕복이 포함되어 latency 변동이 크므로 이 SLO에서 명시적으로 제외
- v1.0에서 "전체 트래픽 P95"로 묶었던 것을 핵심 API로 범위를 좁힘
- P95 계산에 최소 20건 이상의 샘플이 필요. 7일간 20건 미만이면 "데이터 부족"으로 판정 보류

### SLO-3: Chat 서비스 가용성 (Chat Service Availability)

| 항목 | 내용 |
|------|------|
| **왜 중요한가** | Chat은 독립 프로세스(8081). API 정상이어도 Chat만 다운 가능. Chat 장애 시 모임 내 토론/투표/퀴즈가 전부 중단 |
| **사용자 관점** | "채팅방에 들어갈 수 있고, 메시지를 주고받을 수 있다" |
| **SLI 정의 (Phase 1 — 현재)** | `(Chat health check probe 성공 횟수) / (전체 probe 시도 횟수) × 100` |
| **SLI 정의 (Phase 2 — 향후)** | `(WebSocket STOMP CONNECT 성공 수) / (전체 CONNECT 시도 수) × 100` |
| **Phase 1 probe 방식** | Blackbox Exporter → Nginx `/chat-health` → Chat 서버 `/api/actuator/health`. Prometheus scrape_interval(15s) 간격 |
| **성공** | HTTP 200, 응답 시간 ≤ 5,000ms |
| **실패** | HTTP non-200 또는 timeout > 5,000ms |
| **측정 위치** | Prometheus Blackbox Exporter: `probe_success{instance=~".*chat-health.*"}` |
| **PromQL 예시** | `avg_over_time(probe_success{instance=~".*chat-health.*"}[7d])` |
| **측정 가능 여부** | 가능 — Nginx `/chat-health` → Chat actuator 프록시 구성 완료. Blackbox 타겟 등록 완료 |
| **SLO 목표** | **99.0%** (rolling 7일) |
| **근거 수준** | 임시값 — 신규 서비스이므로 보수적 시작. 1개월 운영 후 상향 검토 |
| **위반 시 조치** | 3회 연속 실패 시 즉시 Discord alert. Chat 컨테이너 상태 확인 및 재시작 |

**주의사항**:
- Blue/Green 배포 중(최대 5분) health check 일시 실패는 제외 처리
- Phase 1은 "서버가 살아있는가"만 확인. "메시지가 정상 전달되는가"는 Phase 2에서 WebSocket 계측 추가 후 측정
- probe 기반이므로 실제 사용자 트래픽이 없어도 측정 가능 (low traffic 환경에 적합)
- probe 경로: Blackbox Exporter → HTTPS → Nginx `/chat-health` → `http://backend_chat/api/actuator/health`. Nginx를 경유하므로 Nginx 장애도 함께 감지됨
- `noDataState: Alerting` — probe 데이터 자체가 안 오면 모니터링 파이프라인 장애이므로 알림 발생

### SLO-4: 모임 가입 트랜잭션 성공률 (Participation Success Rate)

| 항목 | 내용 |
|------|------|
| **왜 중요한가** | 모임 가입은 서비스 핵심 전환 포인트. 이 트랜잭션이 실패하면 사용자 유입 파이프라인이 끊김 |
| **사용자 관점** | "'참여하기' 버튼을 눌렀을 때 성공한다" |
| **SLI 정의** | `(POST /meetings/{id}/participations 요청 중 2xx 응답 수) / (전체 요청 수 - 비즈니스 거부 응답 수) × 100` |
| **비즈니스 거부** | 409 (정원 초과, 이미 가입), 403 (권한 없음) — 시스템 에러가 아닌 정상 거부 |
| **성공** | HTTP 2xx |
| **실패** | HTTP 5xx |
| **측정 위치** | Prometheus: `http_server_requests_seconds_count{uri="/api/meetings/{meetingId}/participations", method="POST"}` |
| **측정 가능 여부** | 가능 |
| **SLO 목표** | **99.0%** (rolling 30일) |
| **근거 수준** | 약한 근거 — 호출 빈도가 낮아 30일 윈도우 필요 |
| **위반 시 조치** | 5xx 3건 이상 연속 발생 시 alert. DB 트랜잭션 및 lock 경합 조사 |

**주의사항**:
- 30일간 총 요청 50건 미만이면 SLO 판정을 보류하고 "데이터 부족"으로 표시
- burn rate alert 적용 불가 (트래픽 부족). 단순 threshold alert 사용
- 비즈니스 거부(409)를 분모에서 제외하는 이유: 정원 초과는 시스템 장애가 아님

---

## 6. 채팅 기능 관련 SLI/SLO

### 6.1 현재 채팅 아키텍처 요약

```
Client → Nginx → Chat Server (8081)
                     ├─ WebSocket /ws (STOMP)
                     │   ├─ @MessageMapping /app/chat-rooms/{id}/messages
                     │   ├─ MessageService.sendMessage() → MySQL INSERT
                     │   └─ SimpMessagingTemplate.convertAndSend(/topic/chat-rooms/{id})
                     │       └─ Simple Broker (in-memory) → 구독자에게 fanout
                     ├─ REST /api/chat-rooms/** (방 목록/관리)
                     ├─ REST /api/messages/** (이력 조회)
                     ├─ REST /api/votes/** (투표)
                     └─ SSE /api/chat-rooms/{id}/waiting (대기실)
```

- **Broker**: Spring Simple Broker (인메모리). 단일 인스턴스이므로 메시지 순서 보장
- **영속화**: 메시지는 DB에 먼저 저장 후 브로드캐스트. 재연결 시 REST API로 이력 조회 가능
- **중복 방지**: `client_message_id` unique constraint (DB 레벨)
- **인증**: STOMP CONNECT 시 JWT 검증 (`StompChannelInterceptor`)
- **Heartbeat**: 10초 간격 (서버/클라이언트 양방향)

### 6.2 채팅 SLO: SLO-3에서 정의 (위 참조)

현재 Phase에서는 SLO-3 (Chat 서비스 가용성)으로 통합 관리.

### 6.3 채팅 보조 지표 (Dashboard KPI)

#### Chat-M1: 메시지 처리 Latency (서버 사이드)

- **정의**: `@MessageMapping` 진입부터 `convertAndSend` 반환까지의 소요 시간
- **측정**: MessageController에 Micrometer `@Timed("chat.message.processing")` 추가 필요
- **참고 목표**: P95 < 500ms (임시값)
- **현재 상태**: **계측 미구현** — instrumentation 추가 필요

#### Chat-M2: WebSocket 연결 성공률

- **정의**: STOMP CONNECT 시도 중 CONNECTED 응답을 받은 비율
- **측정**: `StompChannelInterceptor`에서 CONNECT command 수신 시 counter 증가, 성공/실패 분기 처리
- **현재 상태**: **계측 미구현**

#### Chat-M3: WebSocket 동시 접속 수

- **정의**: 현재 활성 WebSocket 세션 수
- **측정**: `WebSocketSessionRegistry`에서 gauge 메트릭 expose
- **용도**: 용량 계획. Tomcat max threads(100) 대비 사용률 파악
- **현재 상태**: **계측 미구현**

#### Chat-M4: 투표/퀴즈 API 성공률

- **정의**: Chat 모듈 REST API (투표, 퀴즈)의 5xx 비율
- **측정**: Prometheus `http_server_requests_seconds_count{instance=~".*:8081"}`
- **현재 상태**: 측정 가능 (Actuator 메트릭)

### 6.4 채팅 신뢰성에서 현재 SLI로 정의하지 않는 항목

| 항목 | 이유 | 승격 조건 |
|------|------|-----------|
| E2E 메시지 전달 latency (sender→recipient) | 클라이언트 측 계측 필요. 현재 프론트에 해당 인프라 없음 | 프론트엔드에 performance mark 추가 후 |
| 메시지 유실률 | 단일 인스턴스 + DB 영속화 구조에서 유실 가능성 낮음 | 멀티 인스턴스 또는 외부 Broker 전환 시 |
| 메시지 순서 보장 | Simple Broker 단일 인스턴스에서 순서 문제 없음 | 외부 Broker 전환 시 |
| STOMP heartbeat 유실률 | 10초 heartbeat. 유실 = 연결 끊김이므로 reconnect로 처리 | 연결 끊김이 빈번해지면 조사 |

---

## 7. 보조 지표 및 참고 지표

### 7.1 Supporting Metrics (대시보드 상시 표시)

| ID | 지표 | 정의 | 측정 위치 | 목적 |
|----|------|------|-----------|------|
| SUP-1 | 인증 API 에러율 | `POST /auth/**` 중 5xx 비율 | Prometheus | SLO-1의 drill-down. 인증 특화 이상 감지 |
| SUP-2 | AI 검증 Latency P95 | `POST /meeting-rounds/*/book-reports` P95 | Prometheus | 외부 AI 서버 응답 추이 모니터링 |
| SUP-3 | 알림 DLQ 적재량 | RabbitMQ `notification.delivery.dlq` queue size | RabbitMQ Management / Prometheus Exporter | 알림 전달 실패 추이 |
| SUP-4 | 알림 전달 성공률 | RabbitMQ consumer ACK / total consumed | Application metric (추가 필요) | SSE/FCM 전달 품질 |
| SUP-5 | 배포 성공률 | Blue/Green health check 통과 / 전체 배포 시도 | GitHub Actions log | CI/CD 안정성 |

### 7.2 Debugging Metrics (장애 시 원인 추적용)

| 지표 | 용도 |
|------|------|
| JVM GC pause time | Latency 스파이크 원인 추적 |
| HikariCP active connections | DB connection pool 고갈 여부 |
| Tomcat active threads | Thread pool 포화 여부 |
| RabbitMQ queue depth (delivery queue) | 알림 처리 지연 원인 |
| MySQL slow query count | DB 쿼리 성능 저하 원인 |

### 7.3 Capacity Metrics (용량 계획용)

| 지표 | 임계값 (참고) | 용도 |
|------|-------------|------|
| CPU usage | > 80% 지속 시 주의 | 스케일 업/아웃 판단 |
| Memory usage | > 85% 지속 시 주의 | OOM 사전 방지 |
| Disk usage | > 90% | 로그/DB 저장 공간 고갈 방지 |
| HikariCP pool 사용률 | > 80% (API: 48/60, Chat: 32/40) | connection pool 확장 판단 |
| WebSocket 동시 연결 수 | > 80 (Chat max threads: 100) | Chat 서버 스케일 아웃 판단 |

---

## 8. 계측 공백 및 향후 개선 계획

현재 측정이 불가능하거나 불완전한 항목을 정리한다.

| 우선순위 | 항목 | 현재 상태 | 필요 작업 | 난이도 |
|----------|------|-----------|-----------|--------|
| ~~높음~~ | ~~Chat health probe~~ | ✅ 완료 — Nginx `/chat-health` 프록시 + Blackbox 타겟 등록 + 전용 alert rule(`chat_probe_failure`) 추가 | — | — |
| **높음** | Chat 메시지 처리 latency | 계측 없음 | `MessageController`에 `@Timed` 추가 | 낮음 |
| **높음** | WebSocket 연결 성공/실패 counter | 계측 없음 | `StompChannelInterceptor`에 Micrometer counter 추가 | 낮음 |
| 중간 | WebSocket 동시 접속 gauge | 계측 없음 | `WebSocketSessionRegistry`에 gauge 등록 | 낮음 |
| 중간 | RabbitMQ DLQ 크기 | RabbitMQ Prometheus Exporter 미설치 | Exporter 설치 또는 management API 폴링 | 중간 |
| 중간 | 알림 전달 성공률 | consumer 내부에서 로그만 기록 | `NotificationDeliveryConsumer`에 success/failure counter 추가 | 낮음 |
| 낮음 | E2E 메시지 전달 latency | 클라이언트 계측 없음 | 프론트엔드 performance mark + 백엔드 timestamp 비교 | 높음 |
| 낮음 | MySQL slow query metrics | Prometheus MySQL Exporter 미확인 | MySQL Exporter 설치 또는 slow query log 파싱 | 중간 |

### 계측 추가 구현 예시

**Chat 메시지 처리 latency 계측 (난이도: 낮음)**:
```java
// MessageController.java
@Timed(value = "chat.message.send", description = "Time to process and broadcast a chat message")
@MessageMapping("/chat-rooms/{roomId}/messages")
public void sendMessage(...) { ... }
```

**WebSocket 연결 counter 계측 (난이도: 낮음)**:
```java
// StompChannelInterceptor.java
private final Counter connectSuccess = Counter.builder("chat.ws.connect")
    .tag("result", "success").register(meterRegistry);
private final Counter connectFailure = Counter.builder("chat.ws.connect")
    .tag("result", "failure").register(meterRegistry);
```

---

## 9. Alerting 연결 방향

### 9.1 Alert 정책

| 등급 | 조건 | Alert Rule UID | 채널 | 대응 |
|------|------|---------------|------|------|
| **Critical** | SLO-3: Chat probe 3회 연속 실패 (for: 3m) | `chat_probe_failure` | Discord #alert-critical | 즉시 대응. Chat 컨테이너 상태 확인, 재시작 또는 롤백 |
| **Critical** | 에러율 > 50% (API/Chat 공통) | `error_rate_critical` | Discord #alert-critical | 서비스 전면 장애. 즉시 롤백 검토 |
| **Critical** | 서비스 다운 (up == 0, 3분 지속) | `service_down` | Discord #alert-critical | 프로세스/컨테이너 확인, 재시작 |
| **Critical** | 외부 프로브 실패 (API/Nginx, 5분 지속) | `probe_failure` | Discord #alert-critical | Nginx/네트워크 문제 확인 |
| **Warning** | SLO-2: 핵심 API P95 > 1,000ms 5분 지속 | (추가 필요) | Discord #alert-warning | 쿼리 성능, 외부 호출 병목 조사 |
| **Warning** | SLO-1 Error Budget 잔여 20% 미만 | (추가 필요) | Discord #alert-warning | 기능 배포 자제, 안정화 우선 |
| **Info** | SLO-4: 가입 API 5xx 발생 | (추가 필요) | Discord #alert-info | 주간 리뷰에서 확인 |

### 9.2 burn rate alert vs threshold alert

| SLO | 권장 방식 | 이유 |
|-----|-----------|------|
| SLO-1 (API 가용성) | **Multi-window burn rate** (가능 시) | 트래픽이 상대적으로 많아 burn rate 계산이 의미 있음 |
| SLO-2 (Latency) | **Threshold** (P95 > 1,000ms, 5분 지속) | Latency burn rate는 설정이 복잡. 단순 threshold가 실용적 |
| SLO-3 (Chat 가용성) | **Consecutive failure** (3회 연속) | probe 기반이므로 연속 실패가 가장 직관적 |
| SLO-4 (가입 성공률) | **Threshold** (5xx 3건 이상) | 트래픽 부족으로 burn rate 불가 |

### 9.3 배포 연계 (Post-Deploy Smoke Test)

| 단계 | 검증 대상 | 통과 기준 | 실패 시 |
|------|-----------|-----------|---------|
| API 배포 직후 | `/api/actuator/health` | 30회 × 10초 간격 중 1회 이상 HTTP 200 | 자동 롤백 + Discord 알림 |
| Chat 배포 직후 | `/api/actuator/health` (8081) | 동일 | 자동 롤백 + Discord 알림 |
| Warm-up (선택) | 핵심 API P95 | < 1,000ms (VUser 5명, 30초) | 롤백 검토 (수동) |

---

## 10. 해석 시 주의사항

### 10.1 저트래픽 환경

- **일 요청 100건 미만**: 단일 5xx가 가용성을 1% 이상 떨어뜨림. 이 경우 SLO 위반이 "심각한 장애"가 아닌 "단발성 에러"일 수 있음
- **대응**: 최소 이벤트 수 기준을 설정 (SLO-1: 7일 200건, SLO-4: 30일 50건). 미달 시 "데이터 부족 — 판정 보류"
- **SLO-3 (Chat probe)**: probe 기반이므로 트래픽과 무관하게 일정한 정밀도 유지. 저트래픽 환경에 가장 적합한 SLO

### 10.2 배포 직후

- Blue/Green 전환 중 Nginx upstream 변경 시 수 초간 502/504 발생 가능
- 이 기간의 에러는 SLO 집계에 포함하되, "배포 중 발생"으로 태그하여 구분
- health check 30회 × 10초 = 최대 5분의 배포 윈도우가 존재함을 인지

### 10.3 장애 시

- SLO 위반이 감지되면 먼저 **최근 배포 이력**을 확인 (배포 직후 장애인지)
- API와 Chat은 독립 프로세스이므로 **어느 쪽 장애인지 구분**이 최우선
- RabbitMQ 관련 장애는 알림 지연만 발생시키고, 핵심 API/Chat에는 직접 영향 없음

### 10.4 외부 의존성 장애 시

- **카카오 OAuth 장애**: 신규 로그인 불가 (기존 토큰 갱신은 정상). SLO-1에 간접 영향
- **AI 서버 장애**: 독후감 검증 불가. SLO에 직접 영향 없음 (제외 대상)
- **카카오 도서검색 장애**: 모임 개설 불가. SLO에 직접 영향 없음
- 외부 의존성 장애는 별도 "외부 서비스 상태" 대시보드에서 추적 권장

---

## 11. 추후 재검토가 필요한 항목

| 항목 | 재검토 시점 | 내용 |
|------|------------|------|
| SLO-1 목표값 (99.5%) | 2주 운영 후 | baseline 데이터 확보 후 99.5%가 적정한지 재평가 |
| SLO-2 Latency 기준 (1,000ms) | 2주 운영 후 | 실측 P95 기준으로 500ms~1,000ms 범위에서 조정 |
| SLO-3 Phase 2 전환 | Chat 계측 추가 후 | health probe → WebSocket CONNECT 성공률로 SLI 업그레이드 |
| Chat 메시지 latency SLO 신설 | Chat-M1 계측 2주 후 | 서버 사이드 메시지 처리 시간의 baseline 확보 후 SLO 승격 여부 결정 |
| burn rate alert 도입 | 일 요청 1,000건 이상 시 | multi-window burn rate alert로 SLO-1 alerting 고도화 |
| 외부 Broker 전환 시 | Chat 멀티 인스턴스화 시 | 메시지 유실률/순서 보장을 신규 SLI로 추가 |
| E2E latency SLI | 프론트엔드 계측 도입 시 | client-to-client 메시지 전달 시간 SLI 정의 |
| 알림 전달 SLO | RabbitMQ Exporter 설치 후 | DLQ 비율 기반 알림 전달 품질 SLO 검토 |

---

## 부록: v1.0 → v2.0 개선 요약

| 영역 | v1.0 | v2.0 | 개선 이유 |
|------|------|------|-----------|
| **SLI 정의 방식** | Error Count (절대 건수) | 비율 (good/total × 100) | Count는 트래픽 규모에 따라 의미가 달라짐. 비율이어야 SLO 목표와 비교 가능 |
| **401 처리** | SLI-01에 에러로 포함 | 제외 (정상 비즈니스 응답) | 만료 토큰의 정상 401과 시스템 파손의 비정상 401을 구분할 수 없으므로, SLI에서 제거하고 anomaly detection으로 분리 |
| **Latency 범위** | 전체 트래픽 P95 통합 | 핵심 API만 분리 (AI 제외) | AI 검증 latency가 전체 P95를 오염시켜 원인 특정 불가 |
| **Latency 목표** | P95 < 3,000ms | P95 ≤ 1,000ms (핵심 API) | 3초는 순수 REST API 기준 과도하게 높았음 |
| **Chat 커버리지** | 없음 | SLO-3 + 4개 보조 지표 | Chat 모듈이 독립 프로세스로 분리되어 별도 신뢰성 관리 필요 |
| **측정 가능성 검증** | body.link NULL 측정 방법 미정의 | 모든 SLI에 PromQL 예시 포함, 측정 불가 항목은 "계측 공백"으로 명시 | 문서에만 있고 측정 못하는 "유령 SLI" 방지 |
| **low traffic 대응** | Count+Rate AND 조건 | 최소 이벤트 수 기준, probe 방식, threshold alert | AND 조건의 의도는 좋았으나, 비율 기반 SLI와 최소 이벤트 수 조합이 더 정확 |
| **알림 체계** | burn rate만 언급 | SLO별 적합한 alert 방식 구분 | low traffic에서 burn rate가 불가능한 SLO 존재를 인정 |
| **계측 공백 관리** | 없음 | 8개 항목 정리 + 구현 난이도/우선순위 | 무엇을 언제 계측해야 하는지 로드맵 제공 |
| **SLO 수** | 4개 (SLI 4개) | 핵심 4개 + 보조 5개 + 디버깅/용량 분리 | 핵심 SLO는 동일 수준으로 유지하되, 보조/디버깅 지표의 역할을 명확히 구분 |