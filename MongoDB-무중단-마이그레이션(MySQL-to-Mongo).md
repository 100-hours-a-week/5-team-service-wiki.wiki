# MySQL → MongoDB 무중단 마이그레이션 전략 (채팅 도메인)

> **대상 서비스**: Doktori 독서 토론 플랫폼
> **대상 도메인**: 채팅 (ChattingRoom, Message, ChattingRoomMember, RoomRound, Quiz)
> **현재 스택**: Spring Boot 3.5 / MySQL RDS / Flyway / WebSocket(STOMP) / AWS
> **목표**: 채팅 도메인을 MySQL에서 MongoDB로 무중단 마이그레이션

---

## 목차

1. [이 마이그레이션이 왜 어려운가 — 구조적 분석](#1-이-마이그레이션이-왜-어려운가--구조적-분석)
2. [마이그레이션 전략 비교](#2-마이그레이션-전략-비교)
3. [권장 접근안](#3-권장-접근안)
4. [단계별 실행 계획](#4-단계별-실행-계획)
5. [데이터 모델 설계 — MySQL vs MongoDB](#5-데이터-모델-설계--mysql-vs-mongodb)
6. [애플리케이션 구조 변경](#6-애플리케이션-구조-변경)
7. [리스크 목록](#7-리스크-목록)
8. [모니터링 지표](#8-모니터링-지표)
9. [Cutover Readiness 체크리스트](#9-cutover-readiness-체크리스트)
10. [Open Questions](#10-open-questions)

---

## 1. 이 마이그레이션이 왜 어려운가 — 구조적 분석

### 1.1 이전 경험(binlog 기반 M-S 전환)과의 차이

| 구분 | binlog 기반 M-S 전환 | MySQL → MongoDB 도메인 분리 |
|------|----------------------|---------------------------|
| **데이터 모델** | 동일 (양쪽 모두 MySQL) | 이종 — 관계형 → 문서형 |
| **스키마** | 1:1 복제 | 재설계 필요 (정규화 → 비정규화) |
| **동기화 메커니즘** | MySQL 내장 binlog replication | 직접 구현 필요 (dual-write / CDC / 앱 레벨) |
| **쿼리 호환** | SQL 그대로 사용 | JPQL/Native SQL → MongoTemplate/MongoRepository |
| **트랜잭션 범위** | 단일 MySQL 트랜잭션 | 분산 트랜잭션 (2PC 비현실적, eventual consistency) |
| **ID 체계** | AUTO_INCREMENT 그대로 | ObjectId vs Long 매핑 전략 필요 |
| **인덱스** | 그대로 복제 | MongoDB 인덱스 별도 설계 |
| **롤백** | Replication 중단 후 원복 | 양쪽 데이터 정합성 보장 후 역전환 필요 |
| **중단 허용** | 가능했음 | 불가능 |

**핵심 난이도 차이**: binlog 기반 전환은 "같은 언어 간 번역"이지만, MySQL→MongoDB 전환은 "다른 언어로 다시 쓰기"다. 데이터 모델 자체가 바뀌므로 단순 복제가 아니라 **변환(transformation)**이 필요하다.

### 1.2 구조적으로 어려운 5가지 이유

#### (1) 데이터 모델 패러다임 전환

MySQL의 6개 테이블(chatting_rooms, room_rounds, chatting_room_members, messages, quizzes, quiz_choices)은 3NF로 정규화되어 있고, FK로 연결되어 있다. MongoDB에서는 이 관계를 임베딩/참조로 재설계해야 한다.

현재 테이블 관계:
```
chatting_rooms (1) ──── (*) room_rounds
       │                        │
       │                        │
       ├──── (*) chatting_room_members
       │
       ├──── (1) quizzes ──── (*) quiz_choices
       │
       └──── (*) messages ──── room_rounds (FK)
```

#### (2) ID 체계 불일치

현재 시스템은 `BIGINT UNSIGNED AUTO_INCREMENT`를 사용한다. MongoDB의 기본 `ObjectId`는 12바이트 BSON 타입이다. 기존 MySQL ID를 MongoDB에서도 유지할지, ObjectId로 전환할지, 마이그레이션 기간 중 양쪽 ID를 어떻게 매핑할지 결정해야 한다.

#### (3) 트랜잭션 경계 재설계

현재 `ChatRoomService`는 JPA `@Transactional`로 방 생성/참여/시작/종료를 원자적으로 처리한다. 특히 비관적 잠금(`@Lock(PESSIMISTIC_WRITE)`)으로 동시성을 제어한다. MongoDB 4.0+에서 multi-document 트랜잭션을 지원하지만, 성능 비용이 크고 설계 철학이 다르다.

#### (4) 쿼리 패턴 변환

```java
// 현재 MySQL JPQL (커서 기반 페이지네이션)
@Query("SELECT m FROM Message m WHERE m.roomId = :roomId
        AND (:cursorId IS NULL OR m.id < :cursorId) ORDER BY m.id DESC")

// MongoDB로 변환 시
Query query = new Query(Criteria.where("roomId").is(roomId)
    .and("_id").lt(cursorId))
    .with(Sort.by(Sort.Direction.DESC, "_id"))
    .limit(size + 1);
```

Native SQL(만료된 방 조회의 `TIMESTAMPADD`)도 MongoDB aggregation pipeline으로 재작성해야 한다.

#### (5) 무중단이라는 제약

중단 허용 시에는 "서비스 중지 → 데이터 이전 → 앱 전환 → 서비스 재개"의 단순한 흐름이 가능하다. 무중단에서는 **이전 시스템과 신규 시스템이 동시에 살아 있는 상태**에서 점진적으로 전환해야 하므로, dual-write 일관성, read path 전환, rollback 가능성을 모두 보장해야 한다.

### 1.3 채팅 도메인이 MongoDB로 분리되어야 하는 이유

| 판단 기준 | MySQL 유지 | MongoDB 분리 | 현재 서비스 상황 |
|-----------|-----------|-------------|-----------------|
| **데이터 모델 적합성** | 정규화된 관계형 모델 | 메시지 append-heavy, 문서 단위 자연스러움 | 메시지는 insert-only, room별 독립 |
| **쓰기 패턴** | Row-level insert | Append-only, high throughput | 6명 x 30분 세션, 높은 쓰기 빈도 |
| **읽기 패턴** | JOIN 필요 (member nickname 등) | 비정규화로 단일 조회 | 현재 세션 메시지 조회가 대부분 |
| **확장성** | Vertical scaling | Horizontal sharding | 트래픽 증가 시 유리 |
| **스키마 유연성** | ALTER TABLE 필요 | 스키마리스, 필드 추가 자유 | 향후 리액션, 답장 등 기능 확장 가능 |
| **운영 독립성** | 채팅 장애 시 전체 DB 영향 | 채팅 DB 분리로 blast radius 축소 | 이미 chat 모듈은 별도 마이크로서비스 |
| **TTL/아카이빙** | DELETE 쿼리 직접 관리 | TTL 인덱스로 자동 만료 | 30분 세션 종료 후 아카이빙 필요 |

**결론**: 채팅 도메인은 이미 별도 마이크로서비스(`chat` 모듈, port 8081)로 분리되어 있고, 데이터 액세스 패턴(append-only 메시지, room 단위 독립 조회, 세션 기반 라이프사이클)이 문서형 DB에 자연스럽게 맞는다. 단순 성능이 아니라 **데이터 모델 적합성 + 운영 독립성 + 확장성**의 복합적 이유로 분리가 타당하다.

### 1.4 어떤 데이터가 MySQL에 남아야 하는가

| 데이터 | 위치 | 이유 |
|--------|------|------|
| `users` | MySQL (API 모듈) | 핵심 도메인, 전체 서비스의 참조 기준 |
| `books` | MySQL (API 모듈) | 카탈로그 데이터, 검색/추천에 사용 |
| `meetings`, `book_reports` | MySQL (API 모듈) | 관계형 모델 적합 |
| `notifications` | MySQL (API 모듈) | RabbitMQ + FCM 연동 |
| `chatting_rooms` (메타데이터) | **양쪽 참조** | room 목록은 MySQL 유지 가능, 또는 MongoDB로 완전 이전 |
| `messages` | **MongoDB로 이전** | append-heavy, room 단위 독립 |
| `chatting_room_members` | **MongoDB로 이전** | room과 lifecycle 공유 |
| `room_rounds` | **MongoDB로 이전** | room의 하위 구조 |
| `quizzes`, `quiz_choices` | **MongoDB로 이전** | room 생성 시 함께 생성, 독립적 |

**Cross-DB 참조가 필요한 데이터**:
- `chatting_rooms.book_id` → `books.id` (MySQL): 방 생성 시 도서 정보 참조. MongoDB에는 book 메타데이터 스냅샷 저장으로 해결.
- `chatting_room_members.user_id` → `users.id` (MySQL): 참여자 정보. 이미 nickname/profileImageUrl을 스냅샷으로 저장하고 있어 JOIN 불필요.
- `messages.sender_id` → `users.id` (MySQL): 발신자 정보. member 스냅샷으로 해결 가능.

---

## 2. 마이그레이션 전략 비교

### 2.1 전략별 상세 비교

| 전략 | 설명 | 전제조건 | 장점 | 위험/단점 | 적합한 상황 |
|------|------|---------|------|-----------|------------|
| **Big Bang** | 서비스 중단 후 일괄 이전 | 유지보수 윈도우 확보 | 단순, 한 번에 완료 | 중단 필수, 롤백 어려움 | 무중단 필요 없을 때 |
| **Dual Write** | 앱에서 MySQL/MongoDB 동시 쓰기 | 앱 코드 수정, 실패 처리 | 실시간 동기화, 롤백 용이 | 쓰기 지연 증가, 부분 실패 처리 복잡 | 트래픽 낮고 정합성 중요할 때 |
| **CDC (Change Data Capture)** | MySQL binlog → MongoDB 실시간 복제 | Debezium/Maxwell 인프라 | 앱 코드 변경 최소, 실시간 | 인프라 복잡도 높음, 스키마 변환 로직 필요 | 대규모 트래픽, 앱 수정 최소화할 때 |
| **Backfill + Read Switch** | 기존 데이터 일괄 복제 후 읽기 전환 | 정적 데이터 또는 추가분 처리 | 단순, 검증 쉬움 | 실시간 변경분 처리 필요 | 변경 빈도 낮은 데이터 |
| **Strangler Pattern** | 기능 단위로 점진적 전환 | Feature flag, 라우팅 로직 | 점진적, 리스크 분산 | 전환 기간 길어짐, 양쪽 유지 비용 | 대규모 시스템, 기능 분리 가능할 때 |
| **Shadow Read** | 실제 읽기는 MySQL, MongoDB에도 병렬 조회하여 결과 비교 | 읽기 로직 분기 | 데이터 정합성 사전 검증 | 읽기 부하 2배, 비교 로직 필요 | 전환 전 신뢰도 확보 |

### 2.2 현재 서비스 특성에 따른 전략 적합도

| 특성 | 영향을 받는 전략 |
|------|----------------|
| **채팅 모듈이 이미 별도 서비스** | Strangler 패턴이 자연스러움 (모듈 경계가 명확) |
| **30분 제한 세션** | ENDED 상태의 방은 불변 — backfill 대상으로 적합 |
| **최대 6명, 30분** | 동시 활성 데이터량이 적음 — dual-write 부하가 크지 않음 |
| **WebSocket 기반 실시간** | 메시지 전송 경로가 명확 — dual-write 삽입 지점 명확 |
| **Pessimistic Lock 사용** | MongoDB에서는 다른 동시성 제어 필요 — 단계적 전환이 안전 |
| **Flyway로 스키마 관리** | MongoDB 추가 시 별도 마이그레이션 도구 필요 |
| **포트폴리오 목적** | 체계적이고 문서화된 전략이 중요 |

---

## 3. 권장 접근안

### 3.1 추천 전략: Dual Write + Shadow Read + Gradual Cutover

```
                        전체 마이그레이션 흐름

  Phase 0        Phase 1           Phase 2          Phase 3        Phase 4
  ---------     ----------        ----------       ----------     ----------
  사전 준비      Backfill +        Shadow Read     Gradual         MySQL
  MongoDB 셋업  Dual Write 시작   + 검증           Read Cutover   쓰기 중단

  MySQL  =========================================-----------
  (Write) =========================================------
  (Read)  ===================================---------

  MongoDB                -------==================================
  (Write)           -----===========================================
  (Read)                           -------===========================

  - = 시작/감소중   = = 전체/활성
```

### 3.2 이 전략을 추천하는 이유

1. **Dual Write가 현실적인 이유**: 채팅 모듈이 이미 별도 서비스이고, 쓰기 경로가 `MessageService.sendMessage()`와 `ChatRoomService` 메서드들로 명확하다. 쓰기 지점이 한정되어 있어 dual-write 삽입이 간단하다.

2. **Shadow Read가 필요한 이유**: "무유실"을 목표로 하므로, MongoDB로 읽기를 전환하기 전에 MySQL과의 결과 일치를 검증해야 한다. Shadow read로 불일치를 감지하고 수정한 후 전환하면 데이터 무결성을 보장할 수 있다.

3. **Gradual Cutover가 포트폴리오에 좋은 이유**: 방 단위(room-level) 또는 방 상태 단위(status-level)로 전환하면, "새로 생성되는 방부터 MongoDB 사용"이라는 명확한 전환 기준을 보여줄 수 있다. 기존 ENDED 상태 방은 불변이므로 backfill만으로 충분하고, WAITING/CHATTING 상태 방만 dual-write 대상이다.

4. **롤백 가능성**: Dual-write 기간 동안 MySQL이 여전히 source of truth이므로, 문제 발생 시 feature flag를 끄면 즉시 MySQL로 롤백된다.

### 3.3 대안: CDC 기반 접근 (비추천 이유)

Debezium 같은 CDC 도구를 쓰면 앱 코드 변경이 적지만:
- MySQL binlog → Kafka → MongoDB Sink Connector 파이프라인 구축이 필요
- 스키마 변환(정규화 → 비정규화) 로직을 CDC 레벨에서 구현해야 함
- 현재 인프라에 Kafka가 없음 (RabbitMQ만 사용 중)
- 채팅 서비스의 쓰기 지점이 한정적이라 CDC의 "앱 코드 수정 최소화" 이점이 크지 않음
- 인프라 복잡도 대비 이득이 적음

---

## 4. 단계별 실행 계획

### Phase 0: 사전 준비

#### 0-1. MongoDB 인프라 구축

**배포 형태 비교 — 판단 기준 중심**:

| 기준 | EC2 Self-Managed | MongoDB Atlas | AWS DocumentDB |
|------|-------------------|---------------|----------------|
| **운영 복잡도** | 높음 (백업/모니터링/패치 직접) | 낮음 (완전 관리형) | 낮음 (완전 관리형) |
| **MongoDB 호환성** | 100% (공식 Community/Enterprise) | 100% (공식 SaaS) | 부분적 (MongoDB 5.0 호환 API) |
| **비용 (소규모)** | 낮음 (EC2 비용만) | Free Tier 가능, 증가 시 높음 | 중간 (인스턴스 비용) |
| **네트워크** | 같은 VPC, 지연 최소 | VPC Peering 필요, 약간의 지연 | 같은 VPC |
| **백업** | 직접 구성 (mongodump/cron) | 자동 | 자동 |
| **포트폴리오 가치** | "직접 구축/운영" 어필 가능 | "관리형 서비스 활용" 어필 가능 | AWS 네이티브 어필 |
| **Replica Set** | 직접 구성 | 자동 | 자동 |
| **트랜잭션 지원** | 4.0+ 완전 지원 | 완전 지원 | 4.0 호환 수준 |
| **집계 파이프라인** | 완전 지원 | 완전 지원 | 제한적 (일부 연산자 미지원) |

**포트폴리오 관점 추천**: EC2 Self-Managed (Replica Set 3노드 또는 단일 노드 + 저널링)
- "직접 MongoDB 클러스터를 구성하고 무중단 마이그레이션을 수행했다"는 스토리가 더 강력함
- 운영 경험(백업, 모니터링, 장애 대응)까지 포트폴리오에 포함 가능
- 비용이 가장 낮음

**최소 구성 (Dev/포트폴리오)**:
```
EC2 (t4g.small / t4g.medium)
  MongoDB 7.x Community
  Replica Set: standalone (또는 PSA 구성)
  Storage: gp3 EBS 20GB
  Security Group: 27017 -> Chat 서비스 SG만 허용
  같은 VPC, Private Subnet
```

#### 0-2. MongoDB 접속 설정

```yaml
# chat/src/main/resources/application.yml 추가
spring:
  data:
    mongodb:
      uri: ${MONGODB_URI:mongodb://localhost:27017/doktori_chat}
      auto-index-creation: false  # 인덱스는 마이그레이션 스크립트로 관리
```

```gradle
// chat/build.gradle 추가
implementation 'org.springframework.boot:spring-boot-starter-data-mongodb'
```

#### 0-3. Feature Flag 시스템 구축

```java
@Configuration
@ConfigurationProperties(prefix = "migration.chat-to-mongo")
public class ChatMigrationConfig {
    private boolean dualWriteEnabled = false;    // Phase 1
    private boolean shadowReadEnabled = false;   // Phase 2
    private boolean mongoReadEnabled = false;    // Phase 3
    private boolean mysqlWriteEnabled = true;    // Phase 4에서 false로
    private String readSource = "mysql";         // "mysql" | "mongo" | "shadow"

    // getters, setters
}
```

AWS Parameter Store로 런타임 전환 가능하게 구성:
```
/doktori/dev/MIGRATION_DUAL_WRITE_ENABLED=false
/doktori/dev/MIGRATION_SHADOW_READ_ENABLED=false
/doktori/dev/MIGRATION_MONGO_READ_ENABLED=false
/doktori/dev/MIGRATION_MYSQL_WRITE_ENABLED=true
```

#### 0-4. Flyway와 MongoDB 스키마 관리 분리

**문제**: Flyway는 RDBMS 전용이므로 MongoDB 컬렉션/인덱스 관리에 사용할 수 없다.

**해결 — Mongock (MongoDB용 마이그레이션 도구)**:

```gradle
// chat/build.gradle 추가
implementation 'io.mongock:mongock-springboot-v3:5.5.0'
implementation 'io.mongock:mongodb-springdata-v4-driver:5.5.0'
```

```java
// MongoDB 마이그레이션 클래스
@ChangeUnit(id = "001-create-chat-collections", order = "001", author = "doktori")
public class V001CreateChatCollections {

    @Execution
    public void execute(MongoTemplate mongoTemplate) {
        // 컬렉션 생성
        if (!mongoTemplate.collectionExists("chat_rooms")) {
            mongoTemplate.createCollection("chat_rooms");
        }
        if (!mongoTemplate.collectionExists("messages")) {
            mongoTemplate.createCollection("messages");
        }

        // 인덱스 생성
        mongoTemplate.indexOps("messages").ensureIndex(
            new Index().on("roomId", Sort.Direction.ASC)
                       .on("_id", Sort.Direction.DESC)
        );
        mongoTemplate.indexOps("messages").ensureIndex(
            new CompoundIndexDefinition(
                new Document()
                    .append("roomId", 1)
                    .append("senderId", 1)
                    .append("clientMessageId", 1)
            ).unique()
        );
        mongoTemplate.indexOps("chat_rooms").ensureIndex(
            new Index().on("status", Sort.Direction.ASC)
                       .on("_id", Sort.Direction.DESC)
        );
    }

    @RollbackExecution
    public void rollback(MongoTemplate mongoTemplate) {
        mongoTemplate.dropCollection("messages");
        mongoTemplate.dropCollection("chat_rooms");
    }
}
```

**운영 체계 변화 요약**:

| 항목 | 기존 (MySQL only) | 변경 후 (MySQL + MongoDB) |
|------|-------------------|--------------------------|
| 스키마 관리 도구 | Flyway | Flyway (MySQL) + Mongock (MongoDB) |
| 마이그레이션 실행 시점 | 앱 시작 시 자동 | 앱 시작 시 양쪽 자동 |
| 버전 관리 | V1, V2, ... SQL 파일 | SQL 파일 + Java ChangeUnit 클래스 |
| 롤백 | SQL rollback 스크립트 | `@RollbackExecution` 메서드 |
| 인덱스 관리 | Flyway SQL | Mongock ChangeUnit |

---

### Phase 1: Backfill + Dual Write 시작

#### 1-1. 기존 데이터 Backfill

**전략**: ENDED/CANCELLED 상태의 방은 불변(immutable)이므로 안전하게 일괄 이전 가능.

```java
@Component
public class ChatBackfillJob {

    private final ChattingRoomRepository mysqlRoomRepo;
    private final MessageRepository mysqlMessageRepo;
    private final MongoChatRoomRepository mongoChatRoomRepo;
    private final MongoMessageRepository mongoMessageRepo;

    /**
     * ENDED/CANCELLED 방을 배치로 MongoDB에 이전
     * - 최신 방부터 역순으로 처리 (최근 데이터 우선)
     * - 이미 존재하는 방은 스킵 (멱등성 보장)
     * - 배치 단위: 100개 방씩
     */
    public BackfillResult backfill(int batchSize) {
        long lastProcessedId = Long.MAX_VALUE;
        int totalRooms = 0, totalMessages = 0, skipped = 0;

        while (true) {
            List<ChattingRoom> rooms = mysqlRoomRepo
                .findByStatusInAndIdLessThan(
                    List.of(RoomStatus.ENDED, RoomStatus.CANCELLED),
                    lastProcessedId,
                    PageRequest.of(0, batchSize)
                );
            if (rooms.isEmpty()) break;

            for (ChattingRoom room : rooms) {
                if (mongoChatRoomRepo.existsByMysqlId(room.getId())) {
                    skipped++;
                    continue;
                }

                // Room + Members + Rounds + Quiz -> 단일 MongoDB 문서로 변환
                MongoChatRoom mongoRoom = ChatRoomConverter.toMongoDocument(room);
                mongoChatRoomRepo.save(mongoRoom);

                // Messages 일괄 변환
                List<Message> messages = mysqlMessageRepo
                    .findByRoomId(room.getId());
                List<MongoMessage> mongoMessages = messages.stream()
                    .map(msg -> MessageConverter.toMongoDocument(msg, room.getId()))
                    .toList();
                if (!mongoMessages.isEmpty()) {
                    mongoMessageRepo.saveAll(mongoMessages);
                }

                totalRooms++;
                totalMessages += mongoMessages.size();
                lastProcessedId = room.getId();
            }
        }
        return new BackfillResult(totalRooms, totalMessages, skipped);
    }
}
```

**Backfill 검증**:
```java
public BackfillVerification verify() {
    long mysqlCount = mysqlRoomRepo.countByStatusIn(
        List.of(RoomStatus.ENDED, RoomStatus.CANCELLED));
    long mongoCount = mongoChatRoomRepo.count();

    // 샘플 비교 (100개 무작위 추출)
    List<Long> sampleIds = mysqlRoomRepo.findRandomEndedRoomIds(100);
    int mismatches = 0;
    for (Long id : sampleIds) {
        ChattingRoom mysql = mysqlRoomRepo.findById(id).orElseThrow();
        MongoChatRoom mongo = mongoChatRoomRepo
            .findByMysqlId(id).orElseThrow();
        if (!ChatRoomConverter.isEquivalent(mysql, mongo)) {
            mismatches++;
            log.warn("Backfill mismatch: roomId={}", id);
        }
    }
    return new BackfillVerification(mysqlCount, mongoCount, mismatches);
}
```

#### 1-2. Dual Write 활성화

**핵심 원칙**: MySQL이 source of truth. MongoDB 쓰기 실패는 로깅 후 계속 진행 (비동기 재시도).

```java
@Service
public class DualWriteMessageService {

    private final MessageRepository mysqlRepo;
    private final MongoMessageRepository mongoRepo;
    private final ChatMigrationConfig config;
    private final MeterRegistry meterRegistry;

    @Transactional
    public MessageResponse sendMessage(Long roomId, Long senderId,
                                        String senderNickname,
                                        MessageSendRequest request) {
        // 1. MySQL 쓰기 (source of truth) — 기존 로직 그대로
        Message mysqlMessage = createAndSaveToMysql(roomId, senderId, request);

        // 2. MongoDB 쓰기 (dual write) — 비동기, 실패 허용
        if (config.isDualWriteEnabled()) {
            try {
                MongoMessage mongoMessage = MessageConverter.toMongoDocument(
                    mysqlMessage, roomId);
                mongoRepo.save(mongoMessage);
                meterRegistry.counter("migration.dual_write.success",
                    "entity", "message").increment();
            } catch (Exception e) {
                log.error("Dual write to MongoDB failed: roomId={}, msgId={}",
                    roomId, mysqlMessage.getId(), e);
                meterRegistry.counter("migration.dual_write.failure",
                    "entity", "message").increment();
                // 실패 큐에 추가 (재시도용)
                publishRetryEvent(mysqlMessage);
            }
        }

        return MessageResponse.from(mysqlMessage, senderNickname);
    }
}
```

**Dual Write 실패 처리 — 재시도 전략**:
```java
@Component
public class DualWriteRetryHandler {

    private final MongoMessageRepository mongoRepo;
    private final MessageRepository mysqlRepo;

    /**
     * 스케줄러가 1분마다 실패 큐를 확인하고 재시도
     * 최대 3회 재시도 후 dead letter로 이동
     */
    @Scheduled(fixedRate = 60_000)
    public void retryFailedWrites() {
        List<FailedDualWrite> failures = failedWriteRepo.findPending(100);
        for (FailedDualWrite failure : failures) {
            try {
                Message mysql = mysqlRepo.findById(failure.getMysqlId())
                    .orElseThrow();
                MongoMessage mongo = MessageConverter
                    .toMongoDocument(mysql, failure.getRoomId());
                mongoRepo.save(mongo);
                failure.markCompleted();
            } catch (Exception e) {
                failure.incrementRetryCount();
                if (failure.getRetryCount() >= 3) {
                    failure.markDeadLetter();
                    log.error("Dual write permanently failed: {}", failure);
                }
            }
            failedWriteRepo.save(failure);
        }
    }
}
```

**ChatRoom Dual Write**도 동일 패턴:
```java
@Service
public class DualWriteChatRoomService {

    @Transactional
    public ChatRoomCreateResponse createChatRoom(Long userId,
                                                  ChatRoomCreateRequest request) {
        // 1. MySQL (기존 로직)
        ChattingRoom room = createInMysql(userId, request);

        // 2. MongoDB (dual write)
        if (config.isDualWriteEnabled()) {
            try {
                MongoChatRoom mongoRoom = ChatRoomConverter
                    .toMongoDocument(room);
                mongoChatRoomRepo.save(mongoRoom);
            } catch (Exception e) {
                log.error("Dual write ChatRoom failed: roomId={}",
                    room.getId(), e);
                publishRetryEvent(room);
            }
        }
        return new ChatRoomCreateResponse(room.getId());
    }

    // joinChatRoom, startChatRoom, endChatRoom 등도 동일 패턴
}
```

---

### Phase 2: Shadow Read + 검증

#### 2-1. Shadow Read 구현

```java
@Service
public class ShadowReadMessageService {

    private final MessageRepository mysqlRepo;
    private final MongoMessageRepository mongoRepo;
    private final ChatMigrationConfig config;
    private final MeterRegistry meterRegistry;

    @Transactional(readOnly = true)
    public MessageListResponse getMessages(Long roomId, Long userId,
                                            Long cursorId, int size) {
        // 1. MySQL에서 읽기 (항상 — 실제 응답용)
        MessageListResponse mysqlResult = readFromMysql(
            roomId, userId, cursorId, size);

        // 2. Shadow: MongoDB에서도 읽고 비교 (비동기)
        if (config.isShadowReadEnabled()) {
            CompletableFuture.runAsync(() -> {
                try {
                    MessageListResponse mongoResult = readFromMongo(
                        roomId, cursorId, size);
                    compareShadowResults(roomId, mysqlResult, mongoResult);
                } catch (Exception e) {
                    log.warn("Shadow read failed: roomId={}", roomId, e);
                    meterRegistry.counter(
                        "migration.shadow_read.error").increment();
                }
            });
        }

        return mysqlResult; // 항상 MySQL 결과 반환
    }

    private void compareShadowResults(Long roomId,
                                       MessageListResponse mysql,
                                       MessageListResponse mongo) {
        boolean countMatch =
            mysql.messages().size() == mongo.messages().size();
        boolean contentMatch = true;

        if (countMatch) {
            for (int i = 0; i < mysql.messages().size(); i++) {
                MessageResponse m = mysql.messages().get(i);
                MessageResponse g = mongo.messages().get(i);
                if (!m.messageId().equals(g.messageId()) ||
                    !Objects.equals(m.textMessage(), g.textMessage())) {
                    contentMatch = false;
                    break;
                }
            }
        }

        if (!countMatch || !contentMatch) {
            log.warn(
                "Shadow read mismatch: roomId={}, mysqlCount={}, mongoCount={}",
                roomId, mysql.messages().size(), mongo.messages().size());
            meterRegistry.counter(
                "migration.shadow_read.mismatch").increment();
        } else {
            meterRegistry.counter(
                "migration.shadow_read.match").increment();
        }
    }
}
```

#### 2-2. 검증 기준

| 검증 항목 | 방법 | 허용 기준 |
|-----------|------|----------|
| **문서 수** | MySQL row count vs MongoDB document count | 완전 일치 |
| **커서 페이지네이션 결과** | 동일 cursorId/size로 양쪽 조회 비교 | 순서/내용 완전 일치 |
| **메시지 내용** | messageId, textMessage, senderId, createdAt 비교 | 완전 일치 |
| **방 메타데이터** | status, memberCount, roundNumber 비교 | 완전 일치 |
| **비즈니스 불변식** | member count <= capacity, round <= 3 | 위반 0건 |
| **Shadow Read 일치율** | match / (match + mismatch) | 100% 도달 시 전환 |

#### 2-3. Shadow Read 대시보드 지표

```
# Prometheus metrics
migration_shadow_read_match_total
migration_shadow_read_mismatch_total
migration_shadow_read_error_total
migration_shadow_read_latency_seconds{source="mysql"}
migration_shadow_read_latency_seconds{source="mongo"}
```

**전환 기준**: Shadow read 일치율이 100%이고, MongoDB 읽기 지연이 MySQL 대비 동등하거나 빠를 때 Phase 3으로 진행.

---

### Phase 3: 점진적 Read Cutover

#### 3-1. 전환 단위: 방 상태 기반

```java
@Service
public class ReadRoutingMessageService {

    private final MessageRepository mysqlRepo;
    private final MongoMessageRepository mongoRepo;
    private final ChatMigrationConfig config;

    @Transactional(readOnly = true)
    public MessageListResponse getMessages(Long roomId, Long userId,
                                            Long cursorId, int size) {
        if (config.isMongoReadEnabled()) {
            // MongoDB에서 직접 읽기
            return readFromMongo(roomId, cursorId, size);
        } else {
            return readFromMysql(roomId, userId, cursorId, size);
        }
    }
}
```

**점진적 전환 순서**:

```
Step 1: ENDED/CANCELLED 방의 읽기 -> MongoDB
        (불변 데이터, 위험 최소)

Step 2: 새로 생성되는 방의 읽기 -> MongoDB
        (dual-write로 동기화된 최신 데이터)

Step 3: 기존 WAITING/CHATTING 방의 읽기 -> MongoDB
        (활성 세션, 가장 마지막)
```

#### 3-2. 읽기 전환 vs 쓰기 전환 순서

**읽기를 먼저 전환하는 이유**:
1. 읽기는 부수효과가 없어 롤백이 즉시 가능
2. Shadow read로 이미 검증 완료
3. 읽기 전환 후 MongoDB의 실제 부하를 관찰할 수 있음
4. 쓰기 전환은 source of truth 변경이므로 더 신중해야 함

---

### Phase 4: Write Cutover + Source of Truth 전환

#### 4-1. Source of Truth 전환

```
Phase 1-3: MySQL = Source of Truth, MongoDB = Replica
Phase 4:   MongoDB = Source of Truth, MySQL = Replica (역방향 dual-write)
Phase 5:   MongoDB = Source of Truth, MySQL 쓰기 중단
```

#### 4-2. Write Cutover 구현

```java
@Service
public class WriteCutoverMessageService {

    @Transactional
    public MessageResponse sendMessage(Long roomId, Long senderId,
                                        String senderNickname,
                                        MessageSendRequest request) {
        if (config.isMongoReadEnabled() && !config.isMysqlWriteEnabled()) {
            // Phase 4 이후: MongoDB가 source of truth
            return writeToMongoFirst(roomId, senderId,
                senderNickname, request);
        } else {
            // Phase 1-3: MySQL이 source of truth
            return writeToMysqlFirst(roomId, senderId,
                senderNickname, request);
        }
    }

    private MessageResponse writeToMongoFirst(Long roomId, Long senderId,
                                               String senderNickname,
                                               MessageSendRequest request) {
        // 1. MongoDB 쓰기 (source of truth)
        MongoMessage mongoMessage = createAndSaveToMongo(
            roomId, senderId, request);

        // 2. MySQL 역방향 동기화 (롤백 대비, 선택적)
        if (config.isMysqlWriteEnabled()) {
            try {
                Message mysqlMessage = MessageConverter
                    .toMysqlEntity(mongoMessage);
                mysqlRepo.save(mysqlMessage);
            } catch (Exception e) {
                log.warn("Reverse sync to MySQL failed: {}",
                    mongoMessage.getId(), e);
            }
        }

        return MongoMessageResponse.from(mongoMessage, senderNickname);
    }
}
```

#### 4-3. 전환 절차

```
1. Parameter Store에서 플래그 변경:
   MIGRATION_MONGO_READ_ENABLED=true
   MIGRATION_MYSQL_WRITE_ENABLED=false  <- Source of Truth 전환 시점

2. 앱 재시작 없이 적용 (Spring Cloud Config refresh 또는 앱 재기동)

3. 모니터링: 5분간 에러율, 응답 시간, 메시지 유실 여부 확인

4. 문제 발생 시 즉시 롤백:
   MIGRATION_MONGO_READ_ENABLED=false
   MIGRATION_MYSQL_WRITE_ENABLED=true
```

---

### Phase 5: 안정화 + MySQL 채팅 테이블 제거

#### 5-1. 안정화 기간 (1-2주)

- MongoDB가 source of truth인 상태로 운영
- MySQL 역방향 동기화는 유지 (롤백 보험)
- 모든 지표 정상 확인

#### 5-2. MySQL 채팅 테이블 정리

```sql
-- Flyway migration: V20__archive_chat_tables.sql
-- 즉시 DROP하지 않고 rename으로 아카이빙 (롤백 보험)
RENAME TABLE messages TO _archived_messages;
RENAME TABLE chatting_rooms TO _archived_chatting_rooms;
RENAME TABLE chatting_room_members TO _archived_chatting_room_members;
RENAME TABLE room_rounds TO _archived_room_rounds;
RENAME TABLE quizzes TO _archived_quizzes;
RENAME TABLE quiz_choices TO _archived_quiz_choices;

-- 2주 후 문제 없으면 최종 삭제
-- V21__drop_archived_chat_tables.sql
-- DROP TABLE _archived_messages, _archived_chatting_rooms, ...;
```

#### 5-3. Rollback Plan

| 시점 | 롤백 방법 | 데이터 손실 | 소요 시간 |
|------|----------|-----------|----------|
| Phase 1 (Dual Write) | Feature flag OFF, MongoDB 무시 | 없음 | 즉시 |
| Phase 2 (Shadow Read) | Feature flag OFF, Shadow read 중단 | 없음 | 즉시 |
| Phase 3 (Read Cutover) | `readSource=mysql`, MySQL 읽기 복귀 | 없음 | 즉시 |
| Phase 4 (Write Cutover) 초기 | `mysqlWriteEnabled=true` + `mongoReadEnabled=false` | 역방향 동기화 중이면 없음 | 즉시 |
| Phase 4 이후 (역동기화 중단 후) | MySQL 역방향 동기화 이미 중단, MongoDB->MySQL backfill 필요 | 역동기화 중단 이후 데이터 | 수 분~수 시간 |
| Phase 5 (테이블 아카이빙 후) | RENAME TABLE로 복원 + MongoDB->MySQL backfill | 아카이빙 이후 데이터 | 수 시간 |
| Phase 5 (테이블 삭제 후) | **롤백 불가** | - | - |

**롤백 불가 지점 (Point of No Return)**: MySQL 채팅 테이블 DROP 시점. 이 전까지는 항상 MySQL로 돌아갈 수 있다.

---

## 5. 데이터 모델 설계 — MySQL vs MongoDB

### 5.1 현재 MySQL 모델 (6 테이블, 3NF)

```
chatting_rooms          room_rounds            messages
+--------------+       +--------------+       +------------------+
| id (PK)      |--+    | id (PK)      |   +---| id (PK)          |
| topic        |  +----| room_id (FK) |   |   | room_id (FK)     |
| description  |  |    | round_number |   |   | round_id (FK)    |
| capacity     |  |    | started_at   |   |   | sender_id (FK)   |
| current_cnt  |  |    | ended_at     |   |   | client_msg_id    |
| book_id (FK) |  |    | summary      |   |   | message_type     |
| duration     |  |    +--------------+   |   | text_message     |
| status       |  |                       |   | file_path        |
| created_at   |  |    chatting_room_     |   | created_at       |
+--------------+  |    members            |   +------------------+
                  |    +--------------+   |
                  +----| id (PK)      |   |   quizzes
                  |    | room_id (FK) |   |   +--------------+
                  |    | user_id (FK) |   |   | room_id (PK) |
                  |    | nickname     |   |   | question     |
                  |    | profile_url  |   |   | correct_num  |
                  |    | status       |   |   +--------------+
                  |    | role         |   |
                  |    | position     |   |   quiz_choices
                  |    | created_at   |   |   +--------------+
                  |    | updated_at   |   |   | room_id (PK) |
                  |    +--------------+   |   | choice_num   |
                  |                       |   | choice_text  |
                  +-----------------------+   +--------------+
```

### 5.2 MongoDB 문서 모델 (2 컬렉션)

**설계 원칙**:
1. **Room 관련 데이터는 하나의 문서에 임베딩**: room + members + rounds + quiz는 함께 생성/조회되므로 단일 문서가 자연스러움
2. **Messages는 별도 컬렉션**: append-heavy이고, room 문서가 무한정 커지는 것을 방지
3. **최대 6명 x 30분**: room 문서 크기가 제한적 (16MB 제한에 전혀 도달하지 않음)

#### 컬렉션 1: `chat_rooms`

```javascript
{
  "_id": ObjectId("..."),           // MongoDB 고유 ID
  "mysqlId": 123,                   // 마이그레이션 기간 매핑용 (이후 제거 가능)
  "topic": "인공지능은 인간의 일자리를 대체할까?",
  "description": "AI와 고용 시장의 미래",
  "capacity": 6,
  "currentMemberCount": 4,
  "duration": 30,
  "status": "CHATTING",             // WAITING | CHATTING | ENDED | CANCELLED
  "createdAt": ISODate("2026-03-07T10:00:00Z"),

  // Book 스냅샷 (MySQL books 테이블 참조 대신 비정규화)
  "book": {
    "mysqlBookId": 42,
    "title": "호모 데우스",
    "authors": ["유발 하라리"],
    "thumbnailUrl": "https://..."
  },

  // Members 임베딩 (최대 6명 — 문서 크기 문제 없음)
  "members": [
    {
      "userId": 1001,
      "nickname": "독서왕",
      "profileImageUrl": "https://...",
      "status": "JOINED",          // WAITING | JOINED | DISCONNECTED | LEFT
      "role": "HOST",              // HOST | PARTICIPANT
      "position": "AGREE",         // AGREE | DISAGREE
      "joinedAt": ISODate("..."),
      "updatedAt": ISODate("...")
    },
    {
      "userId": 1002,
      "nickname": "책벌레",
      "profileImageUrl": "https://...",
      "status": "JOINED",
      "role": "PARTICIPANT",
      "position": "DISAGREE",
      "joinedAt": ISODate("..."),
      "updatedAt": ISODate("...")
    }
  ],

  // Rounds 임베딩 (최대 3개)
  "rounds": [
    {
      "roundNumber": 1,
      "startedAt": ISODate("2026-03-07T10:05:00Z"),
      "endedAt": ISODate("2026-03-07T10:15:00Z"),
      "summary": "{\"key_points\": [...]}"
    },
    {
      "roundNumber": 2,
      "startedAt": ISODate("2026-03-07T10:15:00Z"),
      "endedAt": null
    }
  ],

  // Quiz 임베딩 (1개, room과 1:1)
  "quiz": {
    "question": "이 책의 저자는?",
    "correctChoiceNumber": 2,
    "choices": [
      { "number": 1, "text": "제러드 다이아몬드" },
      { "number": 2, "text": "유발 하라리" },
      { "number": 3, "text": "리처드 도킨스" }
    ]
  }
}
```

#### 컬렉션 2: `messages`

```javascript
{
  "_id": ObjectId("..."),            // MongoDB 고유 ID (시간순 정렬 가능)
  "mysqlId": 45678,                  // 마이그레이션 기간 매핑용
  "roomId": ObjectId("..."),         // chat_rooms._id 참조
  "roundNumber": 1,                  // roundId FK 대신 roundNumber 직접 저장
  "senderId": 1001,
  "senderNickname": "독서왕",        // 비정규화 — JOIN 제거
  "clientMessageId": "uuid-...",     // 멱등성 키
  "messageType": "TEXT",
  "textMessage": "저는 AI가 새로운 일자리를 만들 거라고 생각합니다.",
  "createdAt": ISODate("2026-03-07T10:06:23Z")
}
```

#### 인덱스 설계

```javascript
// messages 컬렉션
db.messages.createIndex({ "roomId": 1, "_id": -1 })          // 커서 페이지네이션
db.messages.createIndex(
  { "roomId": 1, "senderId": 1, "clientMessageId": 1 },
  { unique: true }                                             // 중복 방지
)
db.messages.createIndex({ "roomId": 1, "roundNumber": 1 })    // 라운드별 조회

// chat_rooms 컬렉션
db.chat_rooms.createIndex({ "status": 1, "_id": -1 })         // 상태별 목록
db.chat_rooms.createIndex({ "mysqlId": 1 }, { unique: true }) // 마이그레이션 매핑
```

### 5.3 모델링 시 주의점

| 주의점 | 현재 서비스 영향도 | 대응 |
|--------|-------------------|------|
| **Document 크기 16MB 제한** | 방 최대 6명, 30분, 메시지를 임베딩하지 않으므로 문제 없음 | Messages 별도 컬렉션으로 분리 |
| **Hot Shard 문제** | 활성 방에 쓰기 집중 가능 | 단일 노드에서는 해당 없음. 향후 sharding 시 roomId 기반 shard key |
| **Secondary Index 남발** | 현재 3-4개 인덱스면 충분 | 필요한 쿼리 패턴만 인덱스 생성 |
| **Aggregation 비용** | 만료된 방 조회에 aggregation 필요 | 간단한 match+compare로 충분 |
| **ObjectId 정렬 = 시간순** | 메시지 ID 정렬이 곧 시간순 | 기존 AUTO_INCREMENT 정렬과 동일한 효과 |
| **비정규화로 인한 데이터 불일치** | nickname/profileImage 변경 시 | 이미 MySQL에서도 스냅샷 저장 중 — 동일한 설계 |

### 5.4 ID 생성 전략

| 전략 | 장점 | 단점 | 적합도 |
|------|------|------|--------|
| **ObjectId (기본)** | 시간순 정렬 내장, 분산 환경 충돌 없음 | 기존 Long ID와 호환 불가 | **추천** |
| **기존 MySQL Long ID 유지** | 마이그레이션 간 매핑 불필요 | 분산 환경에서 충돌 가능, MongoDB 철학과 불일치 | 마이그레이션 기간 한정 |
| **TSID (이미 common 모듈에 존재)** | Long 타입, 시간순 정렬, 분산 안전 | MongoDB에서는 ObjectId가 더 자연스러움 | 대안 |

**추천**: ObjectId 사용 + `mysqlId` 필드로 마이그레이션 기간 매핑. Cutover 완료 후 `mysqlId` 필드와 인덱스 제거.

---

## 6. 애플리케이션 구조 변경

### 6.1 Repository 추상화

**현재 구조** (JPA only):
```
ChatRoomService -> ChattingRoomRepository (JPA)
MessageService  -> MessageRepository (JPA)
```

**변경 후 구조** (추상화 레이어 추가):
```
ChatRoomService -> ChatRoomPersistenceAdapter -> ChattingRoomRepository (JPA)
                                                -> MongoChatRoomRepository (MongoDB)
MessageService  -> MessagePersistenceAdapter  -> MessageRepository (JPA)
                                                -> MongoMessageRepository (MongoDB)
```

```java
// Port (인터페이스)
public interface ChatRoomPersistencePort {
    ChatRoomData save(ChatRoomData room);
    Optional<ChatRoomData> findById(Long id);
    Optional<ChatRoomData> findByIdWithLock(Long id);
    List<ChatRoomData> findByStatusWithCursor(
        String status, Long cursorId, int size);
}

// Adapter (구현체 — Feature Flag로 라우팅)
@Component
public class ChatRoomPersistenceAdapter implements ChatRoomPersistencePort {

    private final ChattingRoomRepository mysqlRepo;
    private final MongoChatRoomRepository mongoRepo;
    private final ChatMigrationConfig config;

    @Override
    public ChatRoomData save(ChatRoomData room) {
        ChatRoomData result;

        if (config.isMysqlWriteEnabled()) {
            ChattingRoom entity = toMysqlEntity(room);
            result = fromMysqlEntity(mysqlRepo.save(entity));
        } else {
            MongoChatRoom doc = toMongoDocument(room);
            result = fromMongoDocument(mongoRepo.save(doc));
        }

        // Dual write
        if (config.isDualWriteEnabled() && config.isMysqlWriteEnabled()) {
            try {
                mongoRepo.save(toMongoDocument(result));
            } catch (Exception e) {
                log.error("Dual write failed", e);
            }
        }

        return result;
    }

    @Override
    public Optional<ChatRoomData> findById(Long id) {
        if (config.isMongoReadEnabled()) {
            return mongoRepo.findByMysqlId(id)
                .map(this::fromMongoDocument);
        }
        return mysqlRepo.findById(id).map(this::fromMysqlEntity);
    }
}
```

### 6.2 서비스 분리 여부

**현재 상태**: 채팅 서버는 이미 별도 모듈(`chat/`, port 8081)로 분리되어 있다.

**추천**: 별도 서비스로의 추가 분리는 불필요. 같은 chat 모듈 내에서 Repository 레이어만 추상화.

**이유**:
1. 이미 독립 마이크로서비스로 분리됨
2. DB 변경은 인프라 레이어 변경이지 서비스 아키텍처 변경이 아님
3. 추가 서비스 분리는 네트워크 홉 증가, 배포 복잡도 증가
4. 한 번에 두 가지(DB 변경 + 서비스 분리)를 하면 리스크 증가

### 6.3 동시성 제어 변경

| 현재 (MySQL) | 변경 후 (MongoDB) |
|-------------|------------------|
| `@Lock(PESSIMISTIC_WRITE)` | `findAndModify` atomic operation 또는 `@Version` Optimistic Locking |
| JPA `@Transactional` | `@Transactional` (MongoDB 4.0+ multi-doc) 또는 단일 문서 atomic update |

```java
// MongoDB에서의 동시성 제어 — 방 참여 예시
public void joinChatRoom(Long roomId, Long userId, Position position) {
    // findAndModify로 atomic하게 memberCount 증가 + member 추가
    Update update = new Update()
        .inc("currentMemberCount", 1)
        .push("members", new MemberDoc(
            userId, nickname, position, "WAITING", "PARTICIPANT"));

    Query query = Query.query(
        Criteria.where("_id").is(roomId)
            .and("currentMemberCount").lt(capacity)
            .and("members.userId").ne(userId)  // 중복 참여 방지
    );

    MongoChatRoom result = mongoTemplate.findAndModify(
        query, update,
        FindAndModifyOptions.options().returnNew(true),
        MongoChatRoom.class);

    if (result == null) {
        throw new RoomFullOrAlreadyJoinedException();
    }
}
```

### 6.4 멱등성 처리

**현재 구현**: `clientMessageId` + MySQL UNIQUE constraint + `DataIntegrityViolationException` catch

**MongoDB에서도 동일 패턴 유지**:
```java
// MongoDB unique index로 중복 방지
// { roomId: 1, senderId: 1, clientMessageId: 1 } unique index

public MongoMessage saveMessageIdempotent(MongoMessage message) {
    try {
        return mongoRepo.save(message);
    } catch (DuplicateKeyException e) {
        // 이미 존재하는 메시지 반환
        return mongoRepo.findByRoomIdAndSenderIdAndClientMessageId(
            message.getRoomId(),
            message.getSenderId(),
            message.getClientMessageId()
        ).orElseThrow();
    }
}
```

### 6.5 메시지 유실/중복 방지 전략

| 시나리오 | 방지 메커니즘 |
|----------|--------------|
| **Dual write 중 MongoDB 쓰기 실패** | 재시도 큐 + 스케줄러 (1분 간격, 최대 3회) |
| **Dual write 중 MySQL 성공 후 앱 크래시** | 재시작 시 MySQL->MongoDB 갭 감지 + backfill |
| **클라이언트 재전송** | `clientMessageId` unique index로 멱등성 보장 |
| **Shadow read 중 불일치 감지** | 자동 보정 job (MySQL -> MongoDB 동기화) |
| **Write cutover 시점의 인-플라이트 요청** | Feature flag 전환은 새 요청부터 적용, 진행 중 요청은 기존 경로 완료 |

---

## 7. 리스크 목록

### 7.1 기술적 리스크

| # | 리스크 | 발생 가능성 | 영향도 | 대응 |
|---|--------|-----------|--------|------|
| 1 | Dual write 중 MongoDB 장애로 쓰기 실패 누적 | 중 | 중 | 재시도 큐 + 알림. MySQL이 SoT이므로 데이터 유실 없음 |
| 2 | Shadow read에서 지속적 불일치 | 중 | 고 | 원인 분석 후 수정. 불일치 0이 될 때까지 cutover 진행하지 않음 |
| 3 | MongoDB 연결 풀 소진 | 저 | 고 | 연결 풀 모니터링 + 적절한 maxPoolSize 설정 |
| 4 | Write cutover 시점에 인-플라이트 메시지 유실 | 저 | 고 | Feature flag는 새 요청부터 적용. clientMessageId로 멱등성 보장 |
| 5 | ObjectId 정렬과 기존 Long ID 정렬 불일치 | 저 | 중 | 마이그레이션 기간 중 mysqlId로 정렬, cutover 후 ObjectId로 전환 |
| 6 | MongoDB 인덱스 누락으로 full collection scan | 중 | 고 | Mongock으로 인덱스 관리. slow query 모니터링 |
| 7 | 앱 재시작 시 Feature flag 기본값으로 롤백 | 저 | 고 | Parameter Store에서 읽으므로 재시작 시에도 유지 |
| 8 | Chat 모듈에서 MySQL Flyway 마이그레이션 충돌 | 중 | 중 | Chat 모듈의 `flyway.enabled: false` 유지 |

### 7.2 운영 리스크

| # | 리스크 | 대응 |
|---|--------|------|
| 1 | 마이그레이션 기간 중 양쪽 DB 운영 부담 | 자동화된 모니터링 + 명확한 runbook |
| 2 | MongoDB 운영 경험 부족 | 사전 학습 + staging 환경 충분한 테스트 |
| 3 | 전환 기간 장기화로 기술 부채 | Phase별 명확한 완료 기준 + 타임박스 |
| 4 | Blue/Green 배포 중 feature flag 불일치 | 배포 전 Parameter Store 값 확인을 배포 체크리스트에 포함 |

### 7.3 장애 시나리오와 탐지 방법

| 시나리오 | 증상 | 탐지 방법 | 대응 |
|----------|------|----------|------|
| MongoDB 인스턴스 다운 | Dual write 에러 급증, Shadow read 타임아웃 | `migration.dual_write.failure` 카운터 급증 알림 | MySQL fallback (feature flag OFF) |
| MongoDB 디스크 풀 | 쓰기 에러 증가 | 디스크 사용률 > 80% 알림 | 디스크 확장 또는 오래된 데이터 정리 |
| 네트워크 파티션 | MongoDB 연결 타임아웃 | 연결 에러율 모니터링 | Security Group / VPC 설정 확인 |
| 데이터 불일치 | Shadow read mismatch 발생 | `migration.shadow_read.mismatch` > 0 알림 | 즉시 cutover 중단, 원인 분석 |
| 쓰기 성능 저하 | 메시지 전송 응답 시간 증가 | p99 latency > 500ms 알림 | Dual write 비동기 처리 확인, 필요 시 dual write 중단 |

---

## 8. 모니터링 지표

### 8.1 필수 Prometheus 메트릭

```yaml
# Dual Write 관련
- migration_dual_write_success_total{entity="message|room|member"}
- migration_dual_write_failure_total{entity="message|room|member"}
- migration_dual_write_retry_total{entity="message|room|member"}
- migration_dual_write_dead_letter_total{entity="message|room|member"}
- migration_dual_write_latency_seconds{entity="message|room|member"}

# Shadow Read 관련
- migration_shadow_read_match_total
- migration_shadow_read_mismatch_total
- migration_shadow_read_error_total
- migration_shadow_read_latency_seconds{source="mysql|mongo"}

# MongoDB 운영
- mongodb_connection_pool_size
- mongodb_connection_pool_active
- mongodb_command_duration_seconds{command="find|insert|update"}
- mongodb_cursor_open_total

# 비즈니스 메트릭 (이상 탐지용)
- chat_message_send_total
- chat_message_send_error_total
- chat_room_create_total
- chat_room_join_total
- chat_room_active_count
```

### 8.2 Grafana 대시보드 구성

```
+-------------------------------------------------------------+
|  Migration Health Dashboard                                   |
+-------------------------------------------------------------+
|                                                               |
|  +------------------+  +------------------+                   |
|  | Dual Write        |  | Shadow Read       |                 |
|  | Success Rate: 99% |  | Match Rate: 100%  |                 |
|  | Failure/min: 0.2  |  | Avg Latency Diff: |                 |
|  | Dead Letter: 0    |  |  MySQL: 12ms      |                 |
|  |                    |  |  Mongo: 8ms       |                 |
|  +------------------+  +------------------+                   |
|                                                               |
|  +------------------+  +------------------+                   |
|  | Data Sync Status  |  | MongoDB Health     |                |
|  | MySQL Rooms: 1234 |  | Connections: 23/50 |                |
|  | Mongo Rooms: 1230 |  | Disk: 45%          |                |
|  | Gap: 4 (syncing)  |  | Ops/sec: 156       |                |
|  |                    |  | Slow Queries: 0    |                |
|  +------------------+  +------------------+                   |
|                                                               |
|  +-------------------------------------------------------+   |
|  | Migration Phase Timeline                                |   |
|  | [Phase 0: Done] [Phase 1: Active] [Phase 2] [Phase 3]  |   |
|  +-------------------------------------------------------+   |
+-------------------------------------------------------------+
```

### 8.3 알림 규칙

| 알림 | 조건 | 심각도 | 액션 |
|------|------|--------|------|
| DualWriteFailureSpike | `rate(dual_write_failure[5m]) > 0.1` | Warning | 조사, MongoDB 상태 확인 |
| DualWriteDeadLetter | `dual_write_dead_letter > 0` | Critical | 즉시 조사, 수동 보정 필요 |
| ShadowReadMismatch | `shadow_read_mismatch > 0` | Critical | Cutover 중단, 원인 분석 |
| MongoDBDown | `mongodb_up == 0` | Critical | Feature flag OFF, MySQL fallback |
| MongoDBDiskHigh | `mongodb_disk_usage > 80%` | Warning | 디스크 확장 계획 |
| MessageSendLatencyHigh | `histogram_quantile(0.99, msg_send) > 0.5` | Warning | 성능 조사 |

---

## 9. Cutover Readiness 체크리스트

### Phase 1 -> Phase 2 전환 조건

- [ ] Backfill 완료: ENDED/CANCELLED 방 100% MongoDB에 존재
- [ ] Backfill 검증: 샘플 100개 이상 내용 비교 일치
- [ ] Dual write 가동 72시간 이상 경과
- [ ] Dual write 성공률 > 99.9%
- [ ] Dead letter 큐 비어 있음 (모두 재시도 성공 또는 수동 처리)
- [ ] MongoDB 인덱스 모두 생성 확인
- [ ] MongoDB 연결 풀 안정적

### Phase 2 -> Phase 3 전환 조건

- [ ] Shadow read 일치율 100% (최소 24시간 연속)
- [ ] MongoDB 읽기 지연 <= MySQL 읽기 지연
- [ ] Shadow read 에러 0건 (24시간 기준)
- [ ] 모든 쿼리 패턴 테스트 완료 (커서 페이지네이션, 방 목록, 메시지 조회)
- [ ] 커서 기반 페이지네이션이 ObjectId로 정상 동작 확인

### Phase 3 -> Phase 4 전환 조건

- [ ] MongoDB 읽기 전환 72시간 이상 안정 운영
- [ ] 사용자 보고 이슈 0건
- [ ] 에러율 전환 전 대비 동등 또는 감소
- [ ] 응답 시간 전환 전 대비 동등 또는 개선
- [ ] 롤백 테스트 완료 (MySQL로 복귀 시 정상 동작 확인)

### Phase 4 -> Phase 5 전환 조건

- [ ] MongoDB source of truth 운영 1주일 이상
- [ ] 역방향 MySQL 동기화 정상 (롤백 보험 확인)
- [ ] 모든 비즈니스 지표 정상
- [ ] 팀 전원 동의

---

## 10. Open Questions

### 의사결정이 필요한 항목

| # | 질문 | 선택지 | 영향도 | 권장 |
|---|------|--------|--------|------|
| 1 | **MongoDB 배포 형태** | EC2 self-managed vs Atlas vs DocumentDB | 인프라 비용, 운영 복잡도 | EC2 self-managed (포트폴리오 가치) |
| 2 | **MongoDB 버전** | 6.x vs 7.x | 기능 차이 미미 | 7.x (최신 안정 버전) |
| 3 | **Replica Set 구성** | Standalone vs PSA(3노드) | 가용성, 비용 | Dev: Standalone, Prod: PSA |
| 4 | **Cutover 완료 후 MySQL 채팅 데이터 보관 기간** | 1주 vs 2주 vs 4주 | 스토리지 비용, 롤백 가능 기간 | 2주 |
| 5 | **Vote/Quiz 데이터도 MongoDB로 이전?** | 함께 이전 vs MySQL 유지 | 데이터 일관성, 이전 범위 | 함께 이전 (room과 lifecycle 공유) |
| 6 | **마이그레이션 기간 중 ID 전략** | ObjectId + mysqlId 매핑 vs Long ID 유지 | 코드 변경 범위 | ObjectId + mysqlId 매핑 |
| 7 | **Feature flag 런타임 변경 방식** | Parameter Store reload vs 앱 재시작 | 운영 편의성 | Parameter Store + `@RefreshScope` |
| 8 | **역방향 동기화(MongoDB->MySQL) 필요 여부** | 필요 vs 불필요 | 롤백 안전성 | Phase 4 초기에는 필요, 안정화 후 제거 |

### 추가 확인 필요 사항

1. **현재 활성 채팅방 수**: 동시에 몇 개의 방이 WAITING/CHATTING 상태인지에 따라 dual-write 부하 예측
2. **일일 메시지 생성량**: MongoDB 스토리지/인덱스 사이징
3. **AI 요약 기능의 메시지 조회 패턴**: round별 TEXT 메시지 전체 조회가 MongoDB에서 어떤 쿼리가 되는지
4. **Vote 기능의 데이터 모델**: chat 모듈에 vote 패키지가 있으나, 이번 마이그레이션 범위에 포함할지 결정 필요
5. **Chat 모듈의 Flyway 비활성화 상태**: 현재 `flyway.enabled: false`로 설정되어 있어 스키마 관리가 API 모듈에 의존적. MongoDB 전환 후 이 의존성도 제거될 수 있음

---

## 부록 A: 운영자 Runbook 초안

### A-1. Dual Write 실패 대응

```
1. 알림 수신: DualWriteFailureSpike
2. 확인:
   - Grafana > Migration Health > Dual Write 패널
   - MongoDB 연결 상태: mongosh --eval "db.runCommand({ping: 1})"
3. MongoDB 정상인 경우:
   - 앱 로그 확인: grep "Dual write to MongoDB failed" /var/log/chat/app.log
   - 특정 컬렉션/인덱스 문제인지 확인
4. MongoDB 다운인 경우:
   - MongoDB 재시작: sudo systemctl restart mongod
   - 재시작 실패 시 EC2 인스턴스 확인
5. 장기 장애 시:
   - Feature flag OFF:
     aws ssm put-parameter \
       --name "/doktori/dev/MIGRATION_DUAL_WRITE_ENABLED" \
       --value "false" --overwrite
   - 채팅 서비스 재시작
   - MongoDB 복구 후 MySQL->MongoDB 갭 backfill 실행
```

### A-2. Shadow Read 불일치 대응

```
1. 알림 수신: ShadowReadMismatch
2. 확인:
   - Grafana > Shadow Read > Mismatch 패널
   - 어떤 roomId에서 불일치가 발생하는지 로그 확인
3. 원인 분석:
   a. Dual write 실패로 인한 갭 -> 재시도 큐 확인, 수동 backfill
   b. 데이터 변환 로직 버그 -> 변환 코드 수정 후 재배포
   c. 타이밍 이슈 (dual write 진행 중 shadow read) -> 허용 가능, 재확인
4. 조치:
   - 불일치 데이터 수동 보정: MySQL 기준으로 MongoDB 갱신
   - 수정 후 24시간 재관찰
5. 주의: Shadow read mismatch가 해소될 때까지 Phase 3(Read Cutover) 진행 금지
```

### A-3. Write Cutover 롤백

```
1. 문제 감지: 메시지 유실/에러율 증가/응답 지연
2. 즉시 롤백:
   aws ssm put-parameter \
     --name "/doktori/dev/MIGRATION_MONGO_READ_ENABLED" \
     --value "false" --overwrite
   aws ssm put-parameter \
     --name "/doktori/dev/MIGRATION_MYSQL_WRITE_ENABLED" \
     --value "true" --overwrite
3. 채팅 서비스 재시작 (parameter 반영):
   aws ssm send-command \
     --instance-ids "i-xxx" \
     --document-name "AWS-RunShellScript" \
     --parameters 'commands=["docker restart doktori-chat"]'
4. 롤백 확인:
   - 메시지 전송 정상 확인
   - MySQL에 새 메시지 저장 확인
5. MongoDB->MySQL 갭 데이터 보정:
   - 역방향 동기화가 가동 중이었다면 갭 최소
   - 그렇지 않다면 MongoDB에만 있는 데이터를 MySQL로 backfill
```

---

## 부록 B: 데이터 정합성 보장 전략

### B-1. 정합성 수준 결정

| 데이터 유형 | 필요한 정합성 수준 | 이유 |
|------------|-------------------|------|
| **메시지 내용** | 강한 정합성 (무유실) | 사용자가 보낸 메시지가 유실되면 안 됨 |
| **메시지 순서** | 강한 정합성 | 대화 흐름이 뒤섞이면 안 됨 |
| **방 상태 (status)** | 강한 정합성 | CHATTING->ENDED 전환이 정확해야 함 |
| **멤버 상태** | 최종적 일관성 (수 초 이내) | JOINED->DISCONNECTED 상태 지연은 허용 가능 |
| **멤버 수 (currentMemberCount)** | 최종적 일관성 | 실시간 UI 갱신 시 약간의 지연 허용 |
| **라운드 요약 (summary)** | 최종적 일관성 | AI 생성 결과이므로 약간의 지연 허용 |

### B-2. 사용자 경험 관점 허용 불일치

- **허용**: 방 목록에서 memberCount가 1-2초 지연 반영
- **허용**: DISCONNECTED 상태가 1-2초 지연 표시
- **불허용**: 메시지가 보이지 않거나 순서가 뒤바뀜
- **불허용**: 방 상태가 CHATTING인데 실제로는 ENDED
- **불허용**: 같은 메시지가 두 번 표시 (클라이언트 clientMessageId로 필터링 필요)

---

## 부록 C: AWS 환경 체크리스트

| 항목 | 필요 작업 | 담당 |
|------|----------|------|
| **VPC/Subnet** | MongoDB EC2를 Chat 서비스와 같은 VPC Private Subnet에 배치 | 인프라 |
| **Security Group** | MongoDB(27017) -> Chat SG 인바운드 허용. 나머지 차단 | 인프라 |
| **IAM** | Chat 서비스 EC2에 MongoDB 접속 관련 추가 권한 불필요 (직접 연결) | - |
| **Parameter Store** | MongoDB URI, migration flag 파라미터 추가 | 인프라 |
| **백업** | mongodump cron job (일 1회) + EBS 스냅샷 (주 1회) | 인프라 |
| **모니터링** | MongoDB Exporter -> Prometheus -> Grafana 연동 | 모니터링 |
| **EBS** | gp3, 20GB 초기, 자동 확장 알림 설정 | 인프라 |
| **AMI** | MongoDB 설치된 AMI 생성 (재구축 용이) | 인프라 |
| **Blue/Green 배포** | Chat 서비스 배포 시 MongoDB 연결 정상 확인을 health check에 포함 | CI/CD |

---

## 부록 D: 비용 추정 (EC2 Self-Managed MongoDB)

| 항목 | 사양 | 월 예상 비용 (서울 리전) |
|------|------|------------------------|
| EC2 (t4g.small) | 2vCPU, 2GB RAM | ~$15 |
| EBS (gp3, 20GB) | 3000 IOPS, 125MB/s | ~$2 |
| 데이터 전송 | 같은 VPC 내 무료 | $0 |
| **합계** | | **~$17/월** |

> Atlas Free Tier(512MB)도 대안이지만, VPC Peering 설정과 "직접 운영" 포트폴리오 가치를 고려하면 EC2가 적합.