# MySQL → MongoDB 무중단 마이그레이션 전략 (채팅 도메인)

> **대상 서비스**: Doktori 독서 토론 플랫폼
> **대상 도메인**: 채팅 (ChattingRoom, Message, ChattingRoomMember, RoomRound, Quiz)
> **현재 스택**: Spring Boot 3.5 / MySQL RDS / Flyway / WebSocket(STOMP) / AWS EC2
> **목표**: 채팅 도메인을 MySQL에서 MongoDB로 무중단 마이그레이션 — 인프라(DevOps) 주도

---

## 목차

0. [왜 이 마이그레이션을 해야 하는가](#0-왜-이-마이그레이션을-해야-하는가)
1. [마이그레이션 전략 선정 — CDC(DMS) + Strangler Fig](#1-마이그레이션-전략-선정--cdcdms--strangler-fig)
2. [단계별 실행 계획 — 인프라 중심 상세 분석](#2-단계별-실행-계획--인프라-중심-상세-분석)
3. [각 단계별 문제 분석 및 해결책](#3-각-단계별-문제-분석-및-해결책)
4. [컷오버 전략 — 채팅 세션 특성 활용](#4-컷오버-전략--채팅-세션-특성-활용)
5. [롤백 전략](#5-롤백-전략)
6. [모니터링 체계](#6-모니터링-체계)
7. [레퍼런스](#7-레퍼런스)

---

## 0. 왜 이 마이그레이션을 해야 하는가

### 0.1 Doktori 채팅의 트래픽 패턴

Doktori의 채팅은 일반적인 메신저가 아니다. **게임형 burst 트래픽** 패턴을 가진다:

- 토론 시작 → 6명이 30분간 집중적으로 읽기/쓰기 폭발 → 세션 종료 → 조용
- 이 패턴이 동시에 수백 개 방에서 발생
- 피크와 유휴의 차이가 극단적

이는 Discord의 트래픽 패턴(write-heavy, burst)과 유사하고, Slack(read-heavy, 균일)과는 다르다.

### 0.2 채팅서버 수평 확장 시 RDB가 병목이 되는 구조

```
채팅서버1 ──┐
채팅서버2 ──┼──→ MySQL RDS 1대 (write는 master 1대)
채팅서버3 ──┘
```

- 채팅서버는 수평 확장이 쉽지만, MySQL은 **write가 단일 master로 집중**
- 채팅은 read보다 write 비율이 높아 read replica로 분산 불가
- burst 시 connection pool 고갈 → 같은 RDS의 유저/책/퀴즈 도메인까지 영향 (blast radius)

### 0.3 DB를 분리하면 RDB를 유지할 이유가 없다

채팅 DB를 별도 인스턴스로 분리하면:
- FK 제약 사용 불가 (유저 테이블과 다른 인스턴스)
- JOIN 불가 (이미 nickname/profileImageUrl을 스냅샷으로 저장 중)
- 트랜잭션 불필요 (메시지 INSERT에 ACID 보장 필요 없음)

**RDB의 강점(FK, JOIN, 트랜잭션)을 하나도 안 쓰면서 RDB의 운영 부담(샤딩 직접 구현, ALTER TABLE DDL lock, 대량 DELETE fragmentation)을 감수할 이유가 없다.**

### 0.4 MySQL 샤딩 vs MongoDB 샤딩

MySQL을 직접 샤딩하면:
- 애플리케이션에서 샤딩 로직 직접 구현
- 샤드 추가 시 데이터 리밸런싱 수동
- Flyway 마이그레이션을 샤드마다 각각 실행
- 샤드별 replica 구성, 페일오버 관리, 모니터링 전부 별도

MongoDB는 이것이 전부 내장되어 있다: `sh.shardCollection()` 한 줄로 샤딩, 자동 리밸런싱, replica set 기본 구성.

### 0.5 실제 사례 비교

| 서비스 | 트래픽 패턴 | DB 선택 | 이유 |
|--------|-----------|---------|------|
| **Slack** | read-heavy, 균일 | MySQL + Vitess | 채널 메시지 읽기 중심, B-tree 순차 읽기에 유리 |
| **Discord** | write-heavy, burst | MongoDB → Cassandra → ScyllaDB | 1억 건 넘자 인덱스가 RAM에 안 들어감, 수평 확장 필요 |
| **MSG91** | write-heavy | MySQL → MongoDB | 하루 50만 건 한계 → MongoDB 전환 후 5천만 건 처리 |
| **Doktori** | **write-heavy, burst (게임형)** | MySQL → **MongoDB** | Discord와 유사한 패턴, 수평 확장 필요 |

**결론**: MySQL이 못해서가 아니라, **채팅서버 수평 확장 구조에서 RDB의 강점을 쓰지 않는 도메인에 RDB의 약점(샤딩 난이도, 단일 master write)을 감수할 이유가 없다.**

---

## 1. 마이그레이션 전략 선정 — CDC(DMS) + Strangler Fig

### 1.1 왜 Dual Write가 아닌 CDC인가

| 기준 | Dual Write (앱 코드) | CDC — AWS DMS (인프라) |
|------|---------------------|----------------------|
| **앱 코드 수정** | 모든 write 경로에 MongoDB 로직 삽입 | 없음 — 앱은 MySQL에만 쓰기 |
| **실패 처리** | 앱에서 재시도 큐, dead letter 관리 | DMS가 자체 재시도 |
| **정합성 검증** | 앱에서 Shadow Read 구현 | DMS Data Validation 내장 |
| **롤백** | Feature flag 코드 제거 | DMS Task 중지 |
| **담당** | 백엔드 개발자 | **DevOps** |

DMS 기반 CDC는 앱 코드를 건드리지 않고 **인프라 레벨에서 데이터 동기화를 처리**한다.

### 1.2 왜 Strangler Fig를 조합하는가

채팅방은 30분짜리 독립 세션이다. 이 특성을 활용하면:
- 컷오버 시점 이후 생성되는 방만 MongoDB로 라우팅
- 기존 방은 MySQL에서 30분 내 자연 종료
- 이중 라우팅 기간이 최대 30분으로 극히 짧음
- 롤백 시 다시 MySQL로 라우팅하면 끝

### 1.3 전체 마이그레이션 흐름

```
Phase 0          Phase 1              Phase 2           Phase 3          Phase 4
──────────      ──────────          ──────────        ──────────       ──────────
인프라 준비      DMS Full Load       CDC 실시간         컷오버            정리
MongoDB 구축    + CDC 시작          동기화 + 검증      (Strangler Fig)   MySQL 채팅 제거

MySQL   ═══════════════════════════════════════════════──────────
(Write)  ═══════════════════════════════════════════════────
(Read)   ═══════════════════════════════════════════────

MongoDB                  ────═══════════════════════════════════
(Write)                                              ═══════════════
(Read)                                               ═══════════════

DMS              ════════════════════════════════════──
(Sync)           Full Load ──→ CDC (continuous) ──→ Stop

─ = 시작/감소중   ═ = 전체/활성
```

---

## 2. 단계별 실행 계획 — 인프라 중심 상세 분석

### Phase 0: 인프라 준비

#### 0-1. MongoDB 인프라 구축

**배포 형태**: EC2 Self-Managed (Replica Set)

```
EC2 (t4g.medium)
  MongoDB 7.x Community
  Replica Set: PSA (Primary-Secondary-Arbiter) 또는 standalone
  Storage: gp3 EBS 20GB
  Security Group: 27017 → Chat 서비스 SG만 허용
  같은 VPC, Private Subnet
```

#### 0-2. MySQL RDS binlog 설정 확인

DMS CDC는 MySQL binlog를 읽어서 동작한다. 필수 설정:

- `binlog_format = ROW` (RDS 파라미터 그룹)
- `binlog_retention_hours = 24` (최소 24시간 보존)
- DMS 사용자에 `REPLICATION CLIENT`, `REPLICATION SLAVE`, `SELECT` 권한 부여

#### 0-3. AWS DMS 리소스 프로비저닝

- **Replication Instance**: `dms.t3.medium` (Full Load + CDC)
- **Source Endpoint**: MySQL RDS (기존 DB)
- **Target Endpoint**: MongoDB (EC2 또는 DocumentDB)
- **Security Group**: DMS ↔ MySQL, DMS ↔ MongoDB 양방향 허용

#### 0-4. DMS 사전 평가 (Pre-Migration Assessment)

DMS Task 생성 전 Pre-Migration Assessment를 실행하여:
- 데이터 타입 호환성 확인 (MySQL → MongoDB)
- binlog 설정 검증
- 사용자 권한 검증
- LOB 컬럼 식별 (TEXT, BLOB 등)

---

### Phase 1: DMS Full Load

#### 1-1. 테이블 매핑 규칙 설정

DMS Table Mapping으로 MySQL 6개 테이블을 MongoDB 컬렉션에 매핑:

| MySQL 테이블 | MongoDB 컬렉션 | 변환 전략 |
|-------------|---------------|----------|
| `chatting_rooms` | `chat_rooms` | 1:1 매핑, 컬럼명 camelCase 변환 |
| `room_rounds` | `room_rounds` | roomId 참조 유지 |
| `chatting_room_members` | `chatting_room_members` | roomId 참조 유지 |
| `messages` | `messages` | roomId, roundId 참조 유지 |
| `quizzes` | `quizzes` | roomId 참조 유지 |
| `quiz_choices` | `quiz_choices` | quizId 참조 유지 |

DMS는 MySQL의 `AUTO_INCREMENT` ID를 MongoDB 문서의 필드로 그대로 복제한다. `_id`는 ObjectId로 자동 생성되고, 기존 MySQL ID는 별도 필드(`mysqlId` 또는 원래 컬럼명)로 보존한다.

#### 1-2. Full Load 실행

- **병렬 로드**: 테이블별 parallel load 활성화 (큰 테이블은 range 기반 분할)
- **인덱스 전략**: Full Load 중에는 MongoDB 세컨더리 인덱스 비활성화 → Full Load 완료 후 인덱스 생성 → CDC 시작
- **LOB 모드**: `messages.text_message`(VARCHAR 300)와 `messages.file_path`(VARCHAR 512)는 Limited LOB 모드로 충분 (32KB 미만)

#### 1-3. Full Load 완료 후 검증

- 소스/타겟 테이블별 row count 비교
- 샘플 레코드 내용 비교 (무작위 100건)
- DMS Data Validation 활성화하여 자동 불일치 감지

---

### Phase 2: CDC 실시간 동기화

#### 2-1. CDC 동작 원리

```
[앱] → MySQL INSERT/UPDATE/DELETE
            ↓ binlog (ROW format)
       [DMS Replication Instance]
            ↓ 변환 (테이블 매핑 규칙 적용)
       [MongoDB] INSERT/UPDATE/DELETE
```

DMS는 MySQL binlog의 ROW 이벤트를 실시간으로 읽어 MongoDB에 반영한다. 앱은 이 과정을 전혀 인지하지 못한다.

#### 2-2. CDC 상세 단계

**Step 1: CDC 시작 및 안정화 (1~2시간)**
- Full Load 완료 직후 DMS가 자동으로 CDC 모드 전환
- 캐시된 binlog 이벤트부터 처리 시작
- 초기에는 backlog 처리로 lag이 높을 수 있음 → 점진적으로 감소

**Step 2: 정상 운영 상태 확인 (12~24시간)**
- `CDCLatencySource` < 5초: binlog 읽기 지연이 안정적
- `CDCLatencyTarget` < 10초: 타겟 적용까지의 총 지연이 안정적
- `CDCChangesMemorySource` / `CDCChangesMemoryTarget` 안정: 메모리 사용 정상
- DMS Task 상태: `Running` (에러 없음)

**Step 3: Data Validation 활성화**
- DMS 내장 Data Validation으로 소스/타겟 간 데이터 비교
- `ValidationState`가 모든 테이블에서 `Validated` 상태 확인
- 불일치 발견 시 DMS Data Resync으로 자동 수정

**Step 4: 피크 시간 통과 검증 (최소 1일)**
- 토론 세션이 가장 많은 시간대를 포함하여 24시간 이상 CDC 안정성 확인
- burst 트래픽 시 lag spike 발생 패턴 파악
- lag spike 후 복구 시간이 허용 범위 내인지 확인

#### 2-3. CDC 과정의 핵심 지표 (CloudWatch)

| 지표 | 설명 | 정상 범위 | 경고 | 위험 |
|------|------|----------|------|------|
| `CDCLatencySource` | binlog 읽기 지연 | < 5s | > 30s | > 60s |
| `CDCLatencyTarget` | 타겟 적용 총 지연 | < 10s | > 60s | > 300s |
| `CDCIncomingChanges` | 처리 대기 변경 수 | < 1000 | > 5000 | > 10000 |
| `CDCChangesMemorySource` | 메모리 내 소스 변경 수 | 안정적 | 지속 증가 | OOM 위험 |
| `CPUUtilization` (DMS) | 복제 인스턴스 CPU | < 70% | > 80% | > 90% |
| `FreeableMemory` (DMS) | 사용 가능 메모리 | > 1GB | < 512MB | < 256MB |

---

## 3. 각 단계별 문제 분석 및 해결책

### 3.1 데이터 유실 (Data Loss)

#### 문제 1: Full Load 중 발생하는 변경 유실

Full Load가 진행되는 동안에도 앱은 MySQL에 계속 쓴다. Full Load가 테이블 A를 복사하는 중에 테이블 A에 새 row가 INSERT되면?

**해결**: DMS의 "Full Load + CDC" 모드를 사용하면 Full Load 시작 시점의 binlog position을 기록하고, Full Load 완료 후 해당 position부터 CDC를 시작한다. Full Load 중 발생한 변경도 binlog에 남아 있으므로 CDC가 이를 반영한다. 단, `binlog_retention_hours`가 충분히 길어야 한다 (24시간 권장).

#### 문제 2: binlog 만료로 인한 유실

Full Load가 예상보다 오래 걸려 binlog 보존 기간을 초과하면, CDC 시작 시 필요한 binlog가 이미 삭제된 상태가 된다.

**해결**:
- `binlog_retention_hours`를 72시간 이상으로 설정
- Full Load 예상 소요 시간을 사전 테스트로 측정
- RDS 스토리지 여유 확인 (binlog가 디스크 공간 차지)
- 자동화 스크립트로 binlog 보존 상태 모니터링

#### 문제 3: DMS 재시작 시 유실

DMS Replication Instance가 장애로 재시작되면 처리 중이던 트랜잭션이 유실될 수 있다.

**해결**:
- DMS는 내부적으로 체크포인트를 유지하여 장애 복구 시 마지막 체크포인트부터 재개
- Multi-AZ Replication Instance 사용으로 장애 시 자동 failover
- 재시작 후 Data Validation을 실행하여 불일치 확인 및 Resync

### 3.2 데이터 정합성 (Data Consistency)

#### 문제 4: 스키마 변환 시 데이터 타입 불일치

MySQL의 `TINYINT UNSIGNED` (capacity, round_number)가 MongoDB에서 어떤 타입으로 변환되는지, `TIMESTAMP`와 `DATETIME`의 시간대 처리가 다를 수 있다.

**해결**:
- DMS Table Mapping에서 데이터 타입 변환 규칙을 명시적으로 지정
- 특히 시간대: MySQL `serverTimezone=Asia/Seoul` → MongoDB는 UTC 저장이 기본
- 사전에 소규모 테스트 마이그레이션으로 타입 변환 결과 확인
- 자동화 검증 스크립트로 샘플 데이터 필드별 비교

#### 문제 5: 한글(UTF-8) 인코딩 깨짐

MySQL의 `utf8mb4` 데이터가 DMS를 거치면서 인코딩이 깨질 수 있다. DMS는 내부적으로 UTF-8을 사용하지만, character set 설정이 일치하지 않으면 한글이 깨진다.

**해결**:
- DMS Source Endpoint의 `CharacterSetMapping` 확인
- DMS Task Setting에서 `CharacterSetSettings`를 명시적으로 `utf8mb4` 지정
- Full Load 후 한글 포함 레코드를 샘플 검증
- MongoDB shell에서 직접 한글 데이터 조회하여 확인

#### 문제 6: ID 체계 불일치

MySQL의 `BIGINT UNSIGNED AUTO_INCREMENT`와 MongoDB의 `ObjectId`는 완전히 다른 체계다. 기존 앱 코드가 `Long` 타입 ID에 의존하고 있다.

**해결**:
- DMS는 MySQL의 PK 값을 MongoDB 문서의 필드로 그대로 복제 (예: `id: 12345`)
- MongoDB의 `_id`는 ObjectId로 자동 생성
- 앱 전환 시 기존 MySQL ID 필드를 기반으로 인덱스를 생성하여 조회 성능 보장
- 신규 생성 데이터부터는 ObjectId 체계로 전환

#### 문제 7: 트랜잭션 경계에서의 불일치

MySQL에서 하나의 트랜잭션으로 처리되는 "방 생성 + 멤버 추가 + 퀴즈 생성"이 DMS CDC에서는 개별 INSERT로 전달된다. 중간 상태가 MongoDB에 노출될 수 있다.

**해결**:
- CDC 단계에서는 읽기를 하지 않으므로 (MySQL이 source of truth) 중간 상태 노출 무관
- 컷오버 이후에는 앱이 직접 MongoDB에 트랜잭션으로 쓰므로 문제 없음
- 검증 단계에서는 트랜잭션 단위가 아닌 최종 상태(eventual consistency)로 비교

### 3.3 지연 (Latency)

#### 문제 8: CDC 복제 지연 (Replication Lag)

burst 트래픽 시 대량의 binlog 이벤트가 발생하면 DMS가 따라가지 못해 lag이 급증한다.

**해결**:
- DMS Replication Instance 스펙 업그레이드 (`dms.r5.large` 등)
- `ParallelApplyThreads`, `ParallelApplyBufferSize` 튜닝으로 병렬 적용
- lag spike 패턴을 모니터링하여 피크 시간 외에 컷오버 진행
- CloudWatch 알람: `CDCLatencyTarget > 60s` → 경고, `> 300s` → 위험

#### 문제 9: Full Load 중 소스 DB 부하

DMS가 MySQL에서 대량 데이터를 SELECT하면서 소스 DB에 부하를 줄 수 있다.

**해결**:
- Full Load를 트래픽이 적은 시간(새벽)에 실행
- DMS Task의 `MaxFullLoadSubTasks` (병렬 테이블 수)를 조절하여 부하 분산
- Read Replica가 있다면 Read Replica를 DMS 소스로 지정
- Full Load 중 RDS의 CPU, IOPS 모니터링

### 3.4 네트워크 및 인프라 문제

#### 문제 10: DMS ↔ MongoDB 네트워크 단절

DMS Replication Instance와 MongoDB EC2 간 네트워크 문제로 쓰기가 실패하면?

**해결**:
- 같은 VPC, 같은 AZ에 배치하여 지연 최소화
- Security Group에서 DMS → MongoDB (27017) 인바운드 규칙 확인
- DMS는 일시적 네트워크 오류에 대해 자동 재시도
- 지속적 오류 시 DMS Task가 자동 중단 → CloudWatch 알람으로 감지

#### 문제 11: DMS Replication Instance OOM (메모리 부족)

높은 TPS로 변경 이벤트가 쏟아지면 DMS가 메모리에 캐시하다가 OOM이 발생할 수 있다.

**해결**:
- `FreeableMemory` 지표 모니터링 (512MB 이하 경고)
- Replication Instance 스펙 업그레이드
- `MemoryLimitTotal`, `MemoryKeepTime` 태스크 설정으로 메모리 사용 제한
- 스왑 발생 시 즉시 인스턴스 스케일업

### 3.5 데이터 변환 문제

#### 문제 12: 정규화 → 비정규화 변환의 한계

DMS는 기본적으로 테이블 단위 1:1 복제다. MySQL의 6개 정규화 테이블을 MongoDB의 임베디드 문서로 자동 변환하지 못한다.

**해결 — 2단계 접근**:
1. **Phase 1~2 (DMS)**: 6개 테이블을 그대로 6개 컬렉션으로 복제 (1:1 매핑)
2. **Phase 3 (앱 전환 후)**: 앱 코드에서 MongoDB에 직접 쓸 때 비정규화된 문서 모델 적용

이렇게 하면 DMS 단계에서는 복잡한 변환 없이 데이터만 안전하게 동기화하고, 문서 모델 최적화는 앱 전환 이후에 점진적으로 진행할 수 있다.

#### 문제 13: ENUM 타입 변환

MySQL의 ENUM(`RoomStatus`, `MemberStatus`, `MessageType`, `Position`, `MemberRole`)이 DMS를 통해 MongoDB에 어떻게 저장되는지.

**해결**:
- DMS는 MySQL ENUM을 문자열(String)로 변환하여 MongoDB에 저장
- 앱에서 MongoDB 조회 시 String → Java Enum 매핑 필요
- 사전 테스트로 ENUM 값 변환 결과 확인

### 3.6 보안 문제

#### 문제 14: DMS 엔드포인트 자격 증명 관리

DMS Source/Target 엔드포인트에 DB 접속 정보가 평문으로 저장될 수 있다.

**해결**:
- AWS Secrets Manager에 DB 자격 증명 저장
- DMS 엔드포인트에서 Secrets Manager ARN 참조
- DMS Replication Instance에 적절한 IAM Role 부여
- MongoDB 인증 활성화 (SCRAM-SHA-256)

---

## 4. 컷오버 전략 — 채팅 세션 특성 활용

### 4.1 왜 lag 0에서도 다운타임이 생기는가

```
시간 →→→→→→→→→→→→→→→→→→→→

앱: MySQL에 계속 쓰는 중...
DMS: lag 0 달성!
운영자: "지금이다!" → 앱 DB 엔드포인트 전환
         ↓
         이 전환 순간 (수 초~수 분)
         - 전환 중 들어온 write → 유실 가능
         - 앱 재시작 필요 시 → 다운타임
```

### 4.2 Doktori 채팅의 Strangler Fig 컷오버

채팅방이 30분 독립 세션이라는 특성을 활용한다:

```
시간 →→→→→→→→→→→→→→→→→→→→→→→→→→→→→→→→

컷오버 시점
    │
    ├── 기존 방 (MySQL): 자연 종료까지 최대 30분
    │     방A: ████████░ (25분 남음 → MySQL에서 종료)
    │     방B: ██░ (5분 남음 → MySQL에서 종료)
    │
    ├── 신규 방 (MongoDB): 컷오버 시점부터
    │     방C: ░░░░████████ (MongoDB에서 시작)
    │     방D: ░░░░░░████ (MongoDB에서 시작)
    │
    └── DMS: 기존 방 종료 확인 후 Task 중지
```

**컷오버 절차**:

1. **사전 조건 확인**: CDC lag < 5초, Data Validation 통과, 모든 지표 정상
2. **컷오버 실행**: 앱 배포 — 신규 방 생성 시 MongoDB 사용하도록 전환
3. **공존 기간** (최대 30분): 기존 방은 MySQL, 신규 방은 MongoDB
4. **기존 방 종료 확인**: 모든 CHATTING 상태 방이 ENDED로 전환됨 확인
5. **DMS Task 중지**: 더 이상 MySQL → MongoDB 동기화 불필요
6. **정리**: MySQL 채팅 테이블 아카이빙 또는 DROP

**다운타임 = 0**, **데이터 유실 = 0**

### 4.3 컷오버 체크리스트

| # | 항목 | 확인 방법 | 통과 기준 |
|---|------|----------|----------|
| 1 | CDC lag | CloudWatch `CDCLatencyTarget` | < 5초 |
| 2 | Data Validation | DMS Validation State | 모든 테이블 `Validated` |
| 3 | 샘플 데이터 정합성 | 검증 스크립트 | 불일치 0건 |
| 4 | MongoDB 인덱스 | MongoDB shell | 모든 인덱스 생성 완료 |
| 5 | MongoDB 커넥션 테스트 | 앱 health check | 정상 연결 |
| 6 | 롤백 절차 확인 | 사전 리허설 | 5분 내 롤백 가능 |
| 7 | 모니터링 대시보드 | Grafana/CloudWatch | 모든 지표 표시 중 |
| 8 | 팀 커뮤니케이션 | Slack 공지 | 백엔드 팀 확인 완료 |

---

## 5. 롤백 전략

### 5.1 Phase별 롤백

| Phase | 롤백 방법 | 소요 시간 | 데이터 영향 |
|-------|----------|----------|-----------|
| Phase 0 (준비) | MongoDB 인스턴스 삭제, DMS 리소스 삭제 | 수 분 | 없음 |
| Phase 1 (Full Load) | DMS Task 삭제, MongoDB 컬렉션 DROP | 수 분 | 없음 |
| Phase 2 (CDC) | DMS Task 중지 | 즉시 | 없음 (MySQL이 source of truth) |
| Phase 3 (컷오버) | 앱을 이전 버전으로 롤백 배포 | 수 분 | 컷오버 후 MongoDB에만 쓰인 데이터 보존 필요 |

### 5.2 컷오버 후 롤백 시나리오

컷오버 후 문제 발생 시:
1. 신규 방 생성을 MySQL로 다시 전환 (앱 롤백 배포)
2. MongoDB에만 존재하는 신규 방 데이터를 MySQL로 역이전 (별도 스크립트)
3. DMS Task 재시작하여 동기화 재개

### 5.3 롤백 판단 기준

| 시점 | 조건 | 행동 |
|------|------|------|
| 컷오버 후 15분 이내 | 에러율 > 5% 또는 응답 지연 > 2배 | 즉시 롤백 |
| 컷오버 후 2시간 이내 | 에러율 > 2% 또는 데이터 불일치 감지 | 롤백 검토 |
| 컷오버 후 24시간 이후 | 정상 운영 | 롤백 불필요, MySQL 정리 진행 |

---

## 6. 모니터링 체계

### 6.1 DMS 모니터링 (CloudWatch)

- `CDCLatencySource` / `CDCLatencyTarget`: 복제 지연
- `CDCIncomingChanges`: 처리 대기 변경 수
- `CPUUtilization`, `FreeableMemory`: 복제 인스턴스 리소스
- `FullLoadThroughputRowsSource` / `Target`: Full Load 처리량

### 6.2 MongoDB 모니터링

- 커넥션 수, 쿼리 응답 시간, IOPS
- 컬렉션별 document count (MySQL과 비교)
- 인덱스 사용률, slow query

### 6.3 앱 레벨 모니터링

- 채팅 메시지 전송 성공률 / 실패율
- WebSocket 연결 수
- API 응답 시간 (P50, P95, P99)

### 6.4 자동화 스크립트

모든 모니터링 및 검증 스크립트는 `/Cloud/v2_migration/` 디렉토리에 위치:

| 스크립트 | 용도 |
|---------|------|
| `scripts/00_pre_check.sh` | MySQL binlog 설정, 권한, 네트워크 사전 검증 |
| `scripts/01_dms_setup.sh` | DMS 리소스 (Replication Instance, Endpoint, Task) 자동 생성 |
| `scripts/02_validate_fullload.py` | Full Load 후 row count + 샘플 데이터 비교 |
| `scripts/03_monitor_cdc.py` | CDC lag, DMS 상태 실시간 모니터링 |
| `scripts/04_cutover_readiness.py` | 컷오버 전 체크리스트 자동 검증 |
| `scripts/05_rollback.sh` | 롤백 자동화 (앱 배포 롤백 + DMS 재시작) |
| `monitoring/dashboard.py` | DMS + MongoDB + 앱 지표 통합 시각화 |
| `monitoring/alert_rules.json` | CloudWatch 알람 규칙 정의 |

---

## 7. 레퍼런스

### AWS DMS 공식 문서
1. [AWS DMS Best Practices](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_BestPractices.html) — Full Load, CDC, 인스턴스 사이징 종합 가이드
2. [AWS DMS CDC Task 설정](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Task.CDC.html) — CDC 모드 구성 및 binlog 요구사항
3. [AWS DMS Data Validation](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Validating.html) — 소스/타겟 데이터 정합성 검증 기능
4. [AWS DMS Data Resync](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Validating.DataResync.html) — 불일치 자동 수정 기능
5. [AWS DMS Replication Instance Sizing](https://aws.amazon.com/blogs/database/replication-instance-sizing-for-optimal-database-migrations-with-aws-dms/) — 인스턴스 스펙 산정 가이드
6. [AWS DMS MySQL Source 설정](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Source.MySQL.html) — MySQL binlog, 권한, 제약사항
7. [AWS DMS DocumentDB Target](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Target.DocumentDB.html) — MongoDB/DocumentDB 타겟 설정, JSON 변환
8. [AWS DMS CDC Latency Troubleshooting](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Troubleshooting_Latency.html) — 복제 지연 원인 분석 및 해결
9. [AWS DMS Pre-Migration Assessment](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Tasks.AssessmentReport.html) — 사전 평가 체크리스트

### 실제 마이그레이션 사례 및 가이드
10. [MongoDB Relational Migrator](https://www.mongodb.com/docs/relational-migrator/) — MongoDB 공식 관계형 DB 마이그레이션 도구 (CDC 지원)
11. [MySQL to MongoDB Migration Guide (MongoDB)](https://www.mongodb.com/resources/solutions/use-cases/mysql-to-mongodb) — MySQL → MongoDB 공식 마이그레이션 가이드
12. [RDS Migration Horror Story with Happy Ending (Smily)](https://www.smily.com/engineering/rds-database-migration-series---a-horror-story-of-using-aws-dms-with-a-happy-ending) — DMS 실전 경험, LOB/인코딩 문제 해결기
13. [8 Things to Know When Using AWS DMS](https://medium.com/ekino-france/8-things-to-know-when-using-aws-dms-for-db-relocation-5904a117fb99) — DMS 실전 팁 8가지
14. [AWS DMS Challenges & Solutions Guide (Integrate.io)](https://www.integrate.io/blog/aws-dms-challenges-solutions-guide/) — DMS 공통 문제와 해결책

### 아키텍처 패턴
15. [Strangler Fig Pattern (AWS)](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/strangler-fig.html) — AWS 공식 Strangler Fig 패턴 가이드
16. [Zero-Downtime Database Migration Guide (DEV.to)](https://dev.to/ari-ghosh/zero-downtime-database-migration-the-definitive-guide-5672) — 무중단 마이그레이션 종합 엔지니어링 가이드
17. [25TB Zero-Downtime Migration Blueprint](https://medium.com/@jholt1055/how-i-migrated-a-25tb-production-database-with-zero-downtime-a-battle-tested-blueprint-a9883d65eeb3) — 대규모 무중단 마이그레이션 실전 사례

### 채팅 아키텍처 사례
18. [Discord: How Discord Stores Billions of Messages](https://discord.com/blog/how-discord-stores-billions-of-messages) — MongoDB → Cassandra 전환 사례
19. [SQL vs NoSQL: How Slack and Discord Store Messages](https://garychang.org/2023/10/19/SQL-vs-NoSQL-How-Slack-and-Discord-store-trillions-of-messages.html) — Slack(MySQL) vs Discord(NoSQL) 아키텍처 비교
20. [Walkover (MSG91) MySQL to MongoDB Migration](https://www.mongodb.com/press/walkover-web-solutions-migrates-mongodb-improves-messaging-capabilities-100x) — 메시징 서비스 MySQL→MongoDB 100배 성능 향상 사례
