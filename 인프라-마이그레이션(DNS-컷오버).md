# 인프라 마이그레이션 — DNS 컷오버

---

## 1. 서비스 현황

### 아키텍처

독서 모임 매칭 플랫폼 **독토리(Doktori)** 의 백엔드.

- **런타임**: Spring Boot 3.5 / Java 21
- **모듈 구조**: `api` (메인 API), `chat` (채팅), `common` (공유 엔티티)
- **DB**: EC2 인스턴스 내 로컬 MySQL 8.0 (단일 인스턴스)
- **인프라**: 단일 Lightsail에 앱 + DB 동거 (MVP 구성)

### 데이터 규모 및 테스트 전제

- **DB 총 용량**: 약 **1.5GB**
- **부하 데이터 구성**: `meetings` 테이블 중심으로 **약 200만 건 더미 데이터** 삽입
- **의도**: 마이그레이션/컷오버 절차를 "소규모 DB"가 아닌, 일정 규모의 데이터셋에서 재현 가능하게 검증

### DB 스키마 (Flyway V1~V7, 17 테이블)

| 도메인 | 테이블 | 비고 |
|--------|--------|------|
| 사용자 | `users`, `user_accounts`, `user_preferences`, `user_stats`, `user_reading_genres`, `user_reading_purposes` | 카카오 OAuth, 온보딩 |
| 모임 | `meetings`, `meeting_members`, `meeting_rounds` | FK 체인: meeting → member → round |
| 도서 | `books`, `book_reports` | AI 독후감 검사 연동 |
| 알림 | `notification_types`, `notifications`, `user_push_tokens` | FCM 푸시 |
| 추천 | `user_meeting_recommendations` | AI 주간 추천 |
| 인증 | `refresh_tokens` | JWT refresh token |
| 코드 | `reading_volumes`, `reading_genres`, `reading_purposes` | 시드 데이터 포함 |

### DB 의존 컴포넌트

| 컴포넌트 | 주기 | 쓰기 여부 | 마이그레이션 시 영향 |
|----------|------|-----------|---------------------|
| API 서버 (HikariCP pool=40) | 상시 | Read/Write | 커넥션 전환 필요 |
| `MeetingScheduler` | 매일 00:00 | Write | 컷오버 시점 회피 가능 |
| `NotificationSchedulerService` | 매시/30분 | Write | 컷오버 시점 회피 가능 |
| AI 서버 (Python/SQLAlchemy) | 주 1회 배치 | Write | 컷오버 후 재시작 |

### 커넥션 설정

```yaml
hikari:
  maximum-pool-size: 40
  minimum-idle: 10
  connection-timeout: 3000    # 3초
  idle-timeout: 600000        # 10분
  max-lifetime: 1800000       # 30분
  pool-name: DoktoriHikariPool
```

- Prod 환경 시크릿: AWS Parameter Store (`/doktori/prod/`)
- DDL 전략: `validate` (Flyway가 스키마 관리)
- Native query 없음 — 전부 JPQL (`@Query`)

### 단일 인스턴스의 한계 (마이그레이션 동기)

| 문제 | 설명 |
|------|------|
| 단일 장애점 (SPOF) | Lightsail 1대에 앱+DB 동거 → 장애 시 서비스 전체 중단 |
| 스케일 아웃 불가 | DB가 로컬이라 앱 인스턴스를 늘릴 수 없음 |
| 백업/복구 | 수동 mysqldump만 가능, 자동 백업·PiTR 없음 |
| v2 기능 추가 예정 | 트래픽 증가(MAU 30만 가정) 대비 DB 분리 필수 |

---

## 2. 결과 요약

| 항목 | Before | After |
|------|--------|-------|
| 인프라 | 단일 Lightsail (다른 AWS 계정) | 역할별 EC2 분리 + RDS (새 AWS 계정) |
| DB | EC2 로컬 MySQL | RDS MySQL 8.0 (Multi-AZ) |
| 네트워크 | 단일 인스턴스, 퍼블릭 | VPC + Public/Private 서브넷 분리 |
| DNS | Lightsail IP 직접 연결 | Route53 A 레코드 → nginx EIP |
| 다운타임 | — | **제로 다운타임** (nginx 리버스 프록시 전환) |
| 컷오버 방식 | — | 구 서버 nginx → 신 서버 프록시 + DNS A 레코드 변경 |

<img width="1147" height="571" alt="스크린샷 2026-03-04 오후 1 48 50" src="https://github.com/user-attachments/assets/b0e22b94-ac56-4f3e-8b51-874b112d2645" />
<img width="1127" height="688" alt="스크린샷 2026-03-04 오후 1 48 39" src="https://github.com/user-attachments/assets/68b89137-1cce-4b52-8dee-45cc4dafb91a" />
<img width="1150" height="694" alt="스크린샷 2026-03-04 오후 1 48 01" src="https://github.com/user-attachments/assets/da41bacd-bce0-4329-92e8-7fdc7ca290c2" />



---

## 3. 아키텍처 설계

### 이전 아키텍처 (Before)

```
클라이언트 → doktori.kr (Lightsail IP: 3.37.180.158)
              └── nginx
                   ├── /       → Next.js (127.0.0.1:3000)
                   ├── /api/   → Spring Boot API (127.0.0.1:8081)
                   ├── /chat/  → Spring Boot Chat (127.0.0.1:8082)
                   └── /ai/    → FastAPI (127.0.0.1:8000)
              └── MySQL 8.0 (localhost:3306)
```

- 모든 서비스가 하나의 Lightsail 인스턴스에서 동작
- DB도 같은 인스턴스의 로컬 MySQL

### 신규 아키텍처 (After)

```
클라이언트 → doktori.kr (EIP: 3.34.245.126)
              └── nginx EC2 (t4g.micro, public subnet)
                   ├── /       → Front EC2 (t4g.small, private subnet)
                   ├── /api/   → API EC2 (t4g.small, private subnet)
                   ├── /chat/  → Chat EC2 (t4g.micro, private subnet)
                   └── /ai/    → AI EC2 (t4g.small, private subnet)
              └── RDS MySQL 8.0 (db.t4g.small, private subnet, Multi-AZ)
```

| 인스턴스 | 서비스 | 타입 | 서브넷 |
|----------|--------|------|--------|
| nginx | 리버스 프록시 + TLS | t4g.micro | public (EIP: 3.34.245.126) |
| front | Next.js | t4g.small | private |
| api | Spring Boot API | t4g.small | private |
| chat | Spring Boot Chat | t4g.micro | private |
| ai | FastAPI | t4g.small | private |
| RDS | MySQL 8.0 | db.t4g.small | private (Multi-AZ) |

### 네트워크 설계

- **Public 서브넷**: nginx만 배치, EIP 할당
- **Private 서브넷**: 앱 인스턴스 + RDS 배치, 외부 직접 접근 불가
- **관리 접근**: SSM Session Manager (SSH 키 불필요)
- **아웃바운드**: NAT Gateway 경유

---

## 4. 기술적 문제 해결

### 4-1. 다른 AWS 계정 간 마이그레이션

기존 인프라는 별도 AWS 계정의 Lightsail에서 운영 중이었으므로, 단순 리소스 이동이 불가했다.

| 과제 | 해결 |
|------|------|
| Route53 Hosted Zone | 새 계정에서 Hosted Zone 재생성, 네임서버(NS) 레코드를 도메인 등록기관에서 변경 |
| ACM 인증서 | 새 계정에서 재발급 (DNS 검증) |
| DB 데이터 | mysqldump → S3 전송 → RDS 복원, 이후 binlog replication으로 실시간 동기화 |

### 4-2. DNS TTL 전파 처리

DNS A 레코드 변경 시, 클라이언트/ISP의 DNS 캐시로 인해 즉시 전환이 불가능하다.

- **사전 조치**: TTL을 60초로 단축하여 캐시 만료 시간 최소화
- **전파 중 처리**: 구 서버 nginx를 신 서버의 리버스 프록시로 전환하여, 어떤 IP로 접근하든 신 서버에서 응답
- **검증**: 다수 DNS resolver(8.8.8.8, 1.1.1.1, ISP)에서 교차 확인

### 4-3. SSL 인증서 전환

새 인프라에서는 Let's Encrypt certbot으로 인증서를 재발급했다.

- HTTP-01 challenge 방식 사용 → DNS 전파 완료 후에만 발급 가능
- 구 서버 프록시 전환 시 `proxy_ssl_server_name on` + `Host: doktori.kr` 헤더로 TLS SNI 처리

### 4-4. HikariCP 커넥션 전환

DB가 로컬 MySQL에서 RDS로 변경되면서 커넥션 풀 전환이 필요했다.

- `connection-timeout: 3000ms`로 빠른 실패 보장
- `max-lifetime: 30분`으로 커넥션 자동 갱신
- Flyway `validate` 모드로 스키마 정합성 확인
- Parameter Store에서 RDS 엔드포인트 주입

---

## 5. 발생한 문제와 해결

### 5-1. 듀얼 서버 동시 동작 문제

DB 마이그레이션 이후 인프라 전체를 신규 계정으로 이전하면서 DNS 컷오버가 필요했다.
초기 계획은 **구 서버를 살려두고 DNS만 전환**하는 것이었으나, 전환 과정에서 구·신 서버가 동시에 동작하는 구간이 발생한다.

```
DNS 캐시 전파 기간 (TTL 60초이지만 클라이언트/ISP 캐시 고려)
├── 일부 클라이언트 → 구 서버 (3.37.180.158) → 구 앱 컨테이너
└── 일부 클라이언트 → 신 서버 (3.34.245.126) → 신 앱 컨테이너
```

이 구간에서 **스케줄러 중복 실행**과 **인메모리 상태 분리** 문제가 발생할 수 있다.

### 5-2. 스케줄러 중복 실행 위험

코드베이스 분석 결과, 구·신 서버에서 동시에 실행되면 문제가 되는 스케줄러들이 존재했다.

| 스케줄러 | 위치 | 주기 | 위험도 | 중복 실행 시 영향 |
|---------|------|------|--------|-----------------|
| `ZoomLinkSchedulerService` | `api/.../zoom/service/` | **매 1분** | **HIGH** | Zoom 링크 이중 생성 + 알림 이중 발송 |
| `NotificationSchedulerService` (24h 알림) | `api/.../notification/service/` | 매 1시간 | **HIGH** | 독후감 마감 알림 이중 발송 |
| `NotificationSchedulerService` (30m 알림) | `api/.../notification/service/` | 매 30분 | **HIGH** | 독후감 마감 알림 이중 발송 |
| `BookReportSchedulerService` | `api/.../bookReport/service/` | 매 5분 | **HIGH** | PENDING 독후감 이중 REJECT + 알림 이중 발송 |
| `MeetingScheduler` (모집 마감) | `api/.../scheduler/` | 매일 00:00 | Low | 벌크 UPDATE — 멱등이라 영향 적음 |
| `MeetingScheduler` (라운드 완료) | `api/.../scheduler/` | 매 1시간 | Low | 벌크 UPDATE — 멱등이라 영향 적음 |


### 5-3. 인메모리 상태 분리 문제

전통적인 캐시(@Cacheable, Caffeine 등)는 사용하지 않았으나, **프로세스 내부에 상태를 보관하는 구조**가 존재했다.

| 구조 | 위치 | 타입 | 문제 |
|------|------|------|------|
| SSE emitter Map | `SseEmitterService` | `ConcurrentHashMap<Long, SseEmitter>` | 알림 SSE 연결이 서버별로 분리 — 구 서버에 연결된 클라이언트는 신 서버의 알림을 못 받음 |
| WebSocket Session Registry | `WebSocketSessionRegistry` | `ConcurrentHashMap<String, SessionInfo>` | 채팅 세션이 서버별로 분리 — 같은 채팅방 유저가 다른 서버에 연결되면 메시지 전달 불가 |
| Notification BlockingQueue | `NotificationQueueConfig` | `LinkedBlockingQueue` (10,000) | 알림 전달 큐가 프로세스 내부에만 존재 |
| STOMP Simple Broker | `WebSocketConfig` | 인메모리 | 메시지 브로커가 서버별로 분리 |

### 5-4. 해결: 구 서버 Nginx → 신 서버 프록시 전환

듀얼 서버 문제를 원천 차단하기 위해, **구 서버의 Nginx를 신 서버의 리버스 프록시로 전환**했다.

```
Before (듀얼 서버 문제 발생):
  클라이언트 → [DNS 캐시: 구 IP] → 구 Nginx → 구 앱 (스케줄러 중복!)
  클라이언트 → [DNS 캐시: 신 IP] → 신 Nginx → 신 앱

After (프록시 전환):
  클라이언트 → [DNS 캐시: 구 IP] → 구 Nginx → 신 Nginx → 신 앱 (단일 인스턴스)
  클라이언트 → [DNS 캐시: 신 IP] → 신 Nginx → 신 앱
```

**구 Nginx 설정 변경 (핵심)**:

기존의 개별 upstream(`nextjs`, `spring`, `fastapi` → 각각 `127.0.0.1`)을 제거하고, 모든 트래픽을 신 서버(`3.34.245.126:443`)로 전달하는 단일 프록시로 교체했다.

```nginx
# 변경 전 (구 앱으로 라우팅)
upstream spring {
    server 127.0.0.1:8081;
    keepalive 16;
}
location /api/ {
    proxy_pass http://spring;
}

# 변경 후 (신 서버로 프록시)
location / {
    proxy_pass https://3.34.245.126;
    proxy_ssl_server_name on;
    proxy_set_header Host doktori.kr;
    # ... 헤더 전달
}
```

<!-- 📸 구 서버 Nginx 설정 변경 전/후 diff 캡처 -->

### 5-5. 컷오버 실행 순서

```
1. 구 서버 앱 컨테이너 중지       → 스케줄러/큐 즉시 차단
2. 구 Nginx → 신 서버 프록시 적용  → nginx -t && nginx reload
3. 프록시 동작 검증               → curl -I https://doktori.kr (구 IP 경유 확인)
4. DNS A 레코드 변경              → doktori.kr → 3.34.245.126
5. DNS 전파 대기                  → TTL 60초, ~5분 소요
6. 구 서버 트래픽 0 확인 후 종료
```

<!-- 📸 아래 항목들을 캡처하여 첨부 -->

### 5-6. 검증 근거 (첨부 자료)

| # | 캡처 항목 | 설명 | 확인 방법 |
|---|----------|------|----------|
| 1 | 스케줄러 코드 | 중복 실행 위험이 있는 스케줄러의 `@Scheduled` 어노테이션 | `ZoomLinkSchedulerService.java`, `NotificationSchedulerService.java` 코드 캡처 |
| 2 | 구 서버 Nginx 변경 전 설정 | 기존 upstream이 localhost를 가리키는 상태 | `cat /etc/nginx/nginx.conf` (upstream 블록) |
| 3 | 구 서버 Nginx 변경 후 설정 | 모든 트래픽이 신 서버(3.34.245.126)로 프록시되는 상태 | `cat /etc/nginx/sites-enabled/default` |
| 4 | 프록시 동작 확인 | 구 IP로 접근해도 신 서버에서 응답하는 것 확인 | `curl -v https://3.37.180.158 -H "Host: doktori.kr" -k` → 응답 확인 |
| 5 | 신 서버 access.log | 구 Nginx IP(3.37.180.158)에서 요청이 전달되는 로그 | 신 서버에서 `docker exec nginx tail /var/log/nginx/access.log` |
| 6 | DNS 전파 확인 | A 레코드가 신 IP로 변경된 것 | `dig doktori.kr +short` → `3.34.245.126` |
| 7 | 구 서버 트래픽 확인 | 전파 완료 후 구 서버로의 요청이 0인 것 | 구 서버 `tail /var/log/nginx/access.log` |

---

## 6. 트러블슈팅 상세 기록(링크 연결 아직 안함)

- [HikariCP 커넥션 eviction](../../../trouble%20Shootings/26.02.24/cutover-hikari-connection-eviction.md)
- [HikariCP stash 폐기 결정](../../../trouble%20Shootings/26.02.25/hikari-stash-cleanup-decision.md)
- [RDS 마이그레이션 컷오버 준비](../../../trouble%20Shootings/26.02.27/rds-migration-cutover-prep.md)