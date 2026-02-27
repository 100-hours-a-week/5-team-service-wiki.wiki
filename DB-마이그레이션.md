# EC2 로컬 MySQL → RDS 무중단 마이그레이션

## 1. 서비스 현황

### 아키텍처

독서 모임 매칭 플랫폼 **독토리(Doktori)** 의 백엔드.

- **런타임**: Spring Boot 3.5 / Java 21
- **모듈 구조**: `api` (메인 API), `chat` (채팅), `common` (공유 엔티티)
- **DB**: EC2 인스턴스 내 로컬 MySQL 8.0 (단일 인스턴스)
- **인프라**: 단일 EC2에 앱 + DB 동거 (MVP 구성)

### 데이터 규모 및 테스트 전제

- **DB 총 용량**: 약 **1.5GB**
- **부하 데이터 구성**: `meetings` 테이블 중심으로 **약 200만 건 더미 데이터** 삽입
- **의도**: 마이그레이션/컷오버 절차를 “소규모 DB”가 아닌, 일정 규모의 데이터셋에서 재현 가능하게 검증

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
| 단일 장애점 (SPOF) | EC2 1대에 앱+DB 동거 → EC2 장애 시 서비스 전체 중단 |
| 스케일 아웃 불가 | DB가 로컬이라 앱 인스턴스를 늘릴 수 없음 |
| 백업/복구 | 수동 mysqldump만 가능, 자동 백업·PiTR 없음 |
| v2 기능 추가 예정 | 트래픽 증가(MAU 30만 가정) 대비 DB 분리 필수 |

---

## 2. 결과 요약

### 핵심 지표

| 항목 | 단순 전환 (앱 중지 후 마이그레이션) | 무중단 방식 (nginx proxy + KILL) |
|------|-------------------------------------|-------------------------------|
| 서비스 다운타임 | mysqldump + import 전체 (약 3분) | **5초** (쓰기 불가 구간만 존재) |
| 쓰기 불가 구간 | 전체 마이그레이션 시간과 동일 | **5초** (아래 실측 참조) |
| 데이터 손실 | dump 시점 이후 유실 | **47건** |
| 앱 코드 변경 | DB URL 변경 + 재배포 | **없음** |
| 롤백 | dump 시점으로만 복원 | nginx reload로 즉시 원복 |

### 컷오버 실측 결과

<!-- 06-cutover-rehearsal.sh 실행 결과 스크린샷 -->
컷오버 결과
<img width="783" height="834" alt="DB 컷오버 Time_2" src="https://github.com/user-attachments/assets/5ae9ad45-1ab3-412b-bd67-d7769556004a" />
<img width="783" height="834" alt="DB 컷오버 Time_1" src="https://github.com/user-attachments/assets/34cce4d7-b9b9-4bf2-b9cd-69db780087b8" />


### 부하 테스트 중 쓰기 실패율

<!-- k6 부하 테스트 중 컷오버 수행 시 쓰기 실패 결과 스크린샷 -->
부하 테스트 결과
<img width="1117" height="687" alt="디비마이그레이션 부하결과2" src="https://github.com/user-attachments/assets/b8d60a92-8f92-495f-a34b-07a362a6b3b6" />
<img width="1164" height="814" alt="디비마이그레이션 부하결과" src="https://github.com/user-attachments/assets/e3a69f1f-0f71-4772-9337-4eaf299f8615" />

---

## 3. 아키텍처 설계

### 왜 nginx stream proxy를 뒀는가

```
Before:  EC2 [앱 + MySQL]

After:   EC2 [앱] → nginx stream proxy (:3307) → RDS
```

- 앱의 `DB_URL`을 `localhost:3307`로 고정 → nginx가 실제 DB로 라우팅
- 컷오버 시 nginx upstream만 변경하면 앱 재배포 없이 DB 전환
- 롤백도 nginx upstream을 되돌리면 즉시 원복

### 컷오버 절차 (06-cutover-rehearsal.sh v2)

```
1. nginx reload        → 새 커넥션 경로를 RDS로 사전 배치 (기존 TCP 유지)
2. super_read_only     → 구 Master 쓰기 차단 (⚠️ 쓰기 불가 구간 시작)
3. binlog 동기화 확인   → Master-Slave position 일치 대기
4. RDS 승격            → rds_stop_replication → 독립 Master
5. KILL CONNECTION     → 구 Master 앱 커넥션 강제 해제 → HikariCP 재연결 → RDS
6. 쓰기 확인           → (⚠️ 쓰기 불가 구간 종료)
```

---

## 4. 기술적 문제 해결

### 4-1. HikariCP 커넥션이 구 Master를 놓지 않는 문제

**증상**: nginx reload 후에도 HikariCP가 기존 커넥션을 유지하여 구 MySQL로 계속 라우팅

**원인**: nginx `reload`는 새 worker만 생성하고 기존 worker의 TCP 커넥션은 유지한다. HikariCP의 기본 validation(`SELECT 1`)은 read_only MySQL에서도 성공하므로 커넥션이 "정상"으로 판단됨.

**검토한 방법:**

| 방법 | 끊김 시간 | 앱 변경 | 비고 |
|------|-----------|---------|------|
| nginx restart | 1~2초 | 없음 | DB 외 트래픽도 영향 |
| connection-test-query | 0 (자동) | application.yml | JDBC4 isValid() 대체 → 일상 운영 성능 퇴보 |
| **nginx reload + KILL CONNECTION** | **수십ms** | **없음** | **채택** |

**최종 선택**: KILL CONNECTION

- 구 Master에서 `KILL CONNECTION`으로 앱 세션을 선택적 해제
- MySQL이 TCP를 닫으면 → nginx가 감지 → HikariCP가 dead connection 폐기 → 새 커넥션은 reload된 nginx 통해 RDS로
- `connection-test-query`를 설정하면 JDBC4 `Connection.isValid()` (TCP ping)이 매 borrow마다 SQL 실행으로 대체되어 일상 운영에서 불필요한 오버헤드 발생 → 컷오버 한 번을 위해 일상 성능을 희생할 이유 없음

### 4-2. RDS 접속 문제

- `PubliclyAccessible=true`만으로는 부족 — 서브넷에 IGW 라우트가 있어야 퍼블릭 접근 가능
- 앱에서 `Access denied` (`total=0, active=0, idle=0`) → 커넥션 부족이 아니라 **유저 미생성**
- 원본 DB와 동일한 유저명(`doktori_prod`)으로 RDS에 생성 → Parameter Store 변경 불필요

### 4-3. GTID vs binlog position

일회성 마이그레이션에서 GTID는 불채택. 운영 중인 Master의 `gtid_mode` 4단계 전환이 필요하고, 기존 스크립트 전부 수정해야 하는 리스크 대비 이득 없음.

---

## 5. 트러블슈팅 상세 기록(링크 연결 아직 안함)

- [HikariCP 커넥션 eviction](../../../trouble%20Shootings/26.02.24/cutover-hikari-connection-eviction.md)
- [HikariCP stash 폐기 결정](../../../trouble%20Shootings/26.02.25/hikari-stash-cleanup-decision.md)
- [RDS 마이그레이션 컷오버 준비](../../../trouble%20Shootings/26.02.27/rds-migration-cutover-prep.md)