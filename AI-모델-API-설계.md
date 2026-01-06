## 1. 모델 API 설계
## 1. 추천 결과 전송 API (FastAPI → Spring)

> FastAPI에서 주간 배치 연산이 완료된 추천 결과를 Spring 백엔드(MySQL)에 적재(Push)하기 위한 내부 API입니다.

---

### 맞춤 추천 결과 적재 (Push)

#### API 요약

| 항목 | 내용 |
|---|---|
| 호출 주체 | FastAPI (Batch Job) |
| 수신 주체 | Spring |
| Endpoint | `POST /api/recommendations` |
| 목적 | 유저별 추천 모임 Top4 결과를 Spring(MySQL)에 적재 |
| 호출 주기 | 매주 월요일 배치 종료 후 1회 (또는 재시도 포함) |

---

#### 처리 흐름(Internal Logic)

| 단계 | 이름 | 설명 | 입력 | 출력 |
|---|---|---|---|---|
| 1 | Candidate Retrieval | FAISS로 유저 취향에 부합하는 후보군 추출 | user_query / user_embedding | 모임 후보  N개 추출 |
| 2 | Ranking | SBERT + LightGBM으로 온보딩 + 로그 기반 최종 순위 결정 | user features + candidates | TOP 4 반환 |

---

#### Request Body Example (JSON)

```json
{
  "week_start_date": "2026-01-05",
  "results": [
    {
      "user_id": 505,
      "recommendations": [
        { "rank": 1, "meeting_id": 101 },
        { "rank": 2, "meeting_id": 204 },
        { "rank": 3, "meeting_id": 55 },
        { "rank": 4, "meeting_id": 12 }
      ]
    },
    {
      "user_id": 506,
      "recommendations": [
        { "rank": 1, "meeting_id": 88 },
        { "rank": 2, "meeting_id": 12 },
        { "rank": 3, "meeting_id": 311 },
        { "rank": 4, "meeting_id": 407 }
      ]
    }
  ]
}
```

## 2. AI 퀴즈 생성 및 제공 API (FastAPI → Frontend)

> 사용자가 **퀴즈 추천 버튼**을 클릭할 때, AI가 **도서 정보 + 독후감 텍스트**를 기반으로 **50자 이내 퀴즈(문제/4지선다/정답)**를 생성하여 프론트엔드에 반환하는 API입니다.

---

### AI 퀴즈 생성 및 제공

### API 요약

| 항목 | 내용 |
| --- | --- |
| 호출 주체 | Frontend |
| 수신 주체 | FastAPI |
| Endpoint | `POST /api/quiz/generate` |
| 목적 | 도서 및 독후감 기반 AI 퀴즈(문제, 4지선다 선택지, 정답) 생성 및 반환 |
| 제한 사항 | 사용자별 일일 최대 15회 (초과 시 429 응답 + 버튼 비활성화를 위한 데이터 반환) |

---

### 처리 흐름 (Internal Logic)

| 단계 | 이름 | 설명 | 입력 | 출력 |
| --- | --- | --- | --- | --- |
| 1 | Usage Check | 해당 유저의 당일 잔여 횟수 확인 | `user_id` | 잔여 횟수 (0~15) |
| 2 | Quiz Generation | api를 통해 50자 이내 문제 및 4개 선택지 생성 | `book_title`, `report_text` | JSON 형식의 퀴즈 raw 데이터 |
| 3 | Data Formatting | 정의된 DB 스키마(`quiz`, `quiz_choice`) 구조에 맞춰 데이터 가공 | raw 데이터 | 구조화된 JSON 응답 |

---

### Request Body Example (JSON)

```json
{
  "user_id": 505,
  "room_id": 10,
  "book_title": "1984",
  "description": "빅 브라더의 감시가 숨 막히는 전체주의 사회를 다룬 소설..."
}
```

Response Body Example (JSON)
성공 시 (200 OK)
```json
{
  "status": "success",
  "remaining_count": 14,
  "data": {
    "quiz": {
      "room_id": 10,
      "question": "소설 '1984'에서 모든 시민을 감시하는 가상의 통치자는?",
      "correct_choice_number": 1
    },
    "quiz_choices": [
      { "choice_number": 1, "choice_text": "빅 브라더" },
      { "choice_number": 2, "choice_text": "오브라이언" },
      { "choice_number": 3, "choice_text": "골드스타인" },
      { "choice_number": 4, "choice_text": "윈스턴 스미스" }
    ]
  }
}
```

횟수 초과 시 (429 Too Many Requests)
```json
{
  "status": "limit_exceeded",
  "remaining_count": 0,
  "message": "일일 퀴즈 추천 횟수를 초과하였습니다."
}
```
## 3. AI 토론 주제 추천 API (FastAPI → Frontend)

> 사용자가 **토론 주제 추천 버튼**을 클릭할 때, AI(LLM)가 해당 회차에 제출된 **독후감(id, content)** 을 기반으로 **토론 주제 3개**를 생성하여 프론트엔드에 반환하는 API입니다.  
> 생성된 주제는 DB 테이블 `meeting_session_discussion_topic`에 저장되며, `topic_no(1~3)`로 순서를 관리합니다.

---

### API 요약

| 항목 | 내용 |
| --- | --- |
| 호출 주체 | Frontend |
| 수신 주체 | FastAPI |
| Endpoint | `POST /api/meeting-sessions/{meeting_session_id}/discussion-topics/generate` |
| 목적 | 회차별 토론 주제 3개 생성 및 저장 후 반환 |
| 생성 개수 | 회차당 3개 고정 (`topic_no`: 1~3) |
| 저장 테이블 | `meeting_session_discussion_topic` |
| 제약 사항 | `UNIQUE(meeting_session_id, topic_no)` (동일 회차 내 topic_no 중복 방지) |
| 조회 규칙 | `deleted_at IS NULL`만 노출(소프트 삭제) |

---

### 처리 흐름 (Internal Logic)

| 단계 | 이름 | 설명 | 입력 | 출력 |
| --- | --- | --- | --- | --- |
| 1 | Validation | meeting_session 존재 여부 및 요청 payload 검증 | `meeting_session_id`, `reports[]` | 유효성 결과 |
| 2 | Prompt Build | 독후감 내용을 토대로 주제 생성 프롬프트 구성 | `reports[].content` | prompt |
| 3 | Topic Generation | LLM으로 토론 주제 3개 생성 | prompt | topics(3) |
| 4 | Persist | `topic_no=1..3`, `source='AI'`로 DB 저장(업서트/삽입) | topics | saved rows |
| 5 | Return | 저장된 주제 3개를 응답 | saved rows | response JSON |

---

### Request Body Example (JSON)

```json
{
  "room_id": 10,
  "reports": [
    {
      "id": 9001,
      "content": "이 책은 주인공이 밝은 세계와 어두운 세계 사이에서..."
    },
    {
      "id": 9002,
      "content": "나는 특히 '새는 알에서 나오려고 투쟁한다'라는 문장이..."
    }
  ]
}
```
Response Body Example (JSON)
성공 시 (200 OK)

응답은 DB 스키마(meeting_session_discussion_topic)에 맞춰 반환합니다.
```json
{
  "status": "success",
  "meeting_session_id": 10,
  "data": {
    "topics": [
      {
        "id": 501,
        "meeting_session_id": 10,
        "topic_no": 1,
        "topic": "주인공이 끝내 깨고 나온 ‘알’은 무엇을 상징한다고 생각하나요?",
        "source": "AI",
        "created_at": "2026-01-06T11:20:10",
        "updated_at": "2026-01-06T11:20:10",
        "deleted_at": null
      },
      {
        "id": 502,
        "meeting_session_id": 10,
        "topic_no": 2,
        "topic": "밝은 세계와 어두운 세계를 나누는 기준은 누가 만들었을까요?",
        "source": "AI",
        "created_at": "2026-01-06T11:20:10",
        "updated_at": "2026-01-06T11:20:10",
        "deleted_at": null
      },
      {
        "id": 503,
        "meeting_session_id": 10,
        "topic_no": 3,
        "topic": "선과 악을 함께 품는다는 관점은 우리의 선택을 어떻게 바꿀까요?",
        "source": "AI",
        "created_at": "2026-01-06T11:20:10",
        "updated_at": "2026-01-06T11:20:10",
        "deleted_at": null
      }
    ]
  }
}
```

# 4. 독후감 검증 API (AI Validation)

> 독후감이 **실제로 책을 읽고 작성된 글인지**와 **의미 없는 반복/성의 없는 내용인지**를 검증하는 단계입니다.  
> 검증 결과에 따라 `book_report.status`를 `SUBMITTED` 또는 `REJECTED`로 업데이트하며, 실패 시 `rejection_reason`을 저장합니다.

---

## API 요약

| 항목 | 내용 |
| --- | --- |
| 호출 주체 | Spring |
| 수신 주체 | FastAPI (AI 검증 서비스) |
| Endpoint | `POST /api/book-reports/{report_id}/validate` |
| 목적 | 독후감 AI 검증 수행 및 결과 반환(통과/반려 + 사유) |
| 반영 대상 | `book_report.status`, `rejection_reason`, `ai_validated_at` |
| 검증 포인트 | (1) 책 관련성 (2) 반복/의미 없음 여부 (3) 최소 분량/구체성 |

---

## 처리 흐름 (Internal Logic)

| 단계 | 이름 | 설명 | 입력 | 출력 |
| --- | --- | --- | --- | --- |
| 1 | Load Report | report_id로 독후감 조회 | `report_id` | report(content, meeting_session_id, user_id) |
| 2 | Validation | LLM 규칙 기반으로 검증 수행 | content + evidence | validation result |
| 3 | Return | 스프링에 결과 반환 | updated report | response |

---

### Request Body Example (JSON)
```json
{
  "book_title": "데미안",
  "strict": false
}
```

Response Body Example (JSON)
 통과 (200 OK)
```json
```json
{
  "id": 9001,
  "user_id": 505,
  "meeting_session_id": 10,
  "content": "헤르만 헤세의 '데미안'은 ...",
  "status": "SUBMITTED",
  "rejection_reason": null,
  "ai_validated_at": "2026-01-06T13:25:10",
  "created_at": "2026-01-06T13:10:00.123456",
  "updated_at": "2026-01-06T13:25:10.123456",
  "deleted_at": null
}
```
반려 (200 OK)

```json
{
  "id": 9002,
  "user_id": 506,
  "meeting_session_id": 10,
  "content": "재미있었다. 재미있었다. 재미있었다...",
  "status": "REJECTED",
  "rejection_reason": "의미 없는 문장이 반복되어 독후감으로 보기 어렵습니다.",
  "ai_validated_at": "2026-01-06T13:26:02",
  "created_at": "2026-01-06T13:12:10.000000",
  "updated_at": "2026-01-06T13:26:02.000000",
  "deleted_at": null
}
```

## 5. 채팅방 대화 요약 API (FastAPI → Frontend)

채팅방에서 진행된 토론 대화를 AI가 분석하여 아래 3가지를 생성해 반환합니다.

1) 찬/반 핵심 요약: 각 입장별 최대 3개 문장
2) 핵심 쟁점 정리: "A vs B" 형태의 짧은 문구
3) 남은 질문: 결론이 나지 않았거나 추가 논의가 필요한 질문

---

### API 요약

| 항목 | 내용 |
| --- | --- |
| 호출 주체 | Frontend |
| 수신 주체 | FastAPI |
| Endpoint | `POST /api/rooms/{room_id}/discussion-summary` |
| 목적 | 채팅방(토론방)의 대화 로그를 기반으로 요약(찬/반 요약, 쟁점, 남은 질문) 생성 및 반환 |
| 생성 규칙 | 찬/반 요약은 입장별 최대 3개, 문장이 길면 줄바꿈 처리, 항목은 1,2,3 또는 불릿 형태로 표시 |

---

### Request Body Example (JSON)

```json
{
  "session_id": "sess_20260106_01",
  "topic": "AI가 토론을 중재하는 기능의 장단점",
  "messages": [
    {
      "message_id": "m1",
      "user_id": 101,
      "role": "USER",
      "content": "AI가 끼어들면 흐름이 끊길 수도 있지 않을까?",
      "created_at": "2026-01-06T20:10:01+09:00"
    },
    {
      "message_id": "m2",
      "user_id": 102,
      "role": "USER",
      "content": "오히려 대화가 멈췄을 때 주제를 던져주면 도움이 될 것 같아.",
      "created_at": "2026-01-06T20:10:20+09:00"
    }
  ]
}
```

Response Body Example (JSON)
성공 시 (200 OK)
```json
{
  "room_id": 10,
  "session_id": "sess_20260106_01",
  "generated_at": "2026-01-06T20:12:00+09:00",
  "summary": {
    "pro": [
      "① 대화가 끊겼을 때 AI가 질문을 던지면 흐름을 다시 살릴 수 있다.",
      "② 논점을 정리해주면 참여자들이 서로의 입장을 빠르게 이해할 수 있다.",
      "③ 반복된 주장을 요약해 시간 대비 토론 효율을 높일 수 있다."
    ],
    "con": [
      "① AI의 개입이 잦으면 사람끼리의 자연스러운 흐름이 끊길 수 있다.",
      "② 잘못된 요약이나 편향된 정리가 나오면 토론이 왜곡될 위험이 있다.",
      "③ 사용자 맥락을 놓치면 엉뚱한 주제 전환이 발생할 수 있다."
    ],
    "issues": [
      "자연스러운 흐름 유지 vs 대화 단절 방지 개입",
      "요약의 속도/편의성 vs 요약의 정확성/편향 위험",
      "자동 주제 제안 vs 사용자 주도 토론"
    ],
    "open_questions": [
      "AI가 개입하는 타이밍을 어떤 조건(침묵 시간, 발화 간격 등)으로 정할 것인가?",
      "요약이 틀렸을 때 사용자가 수정/피드백할 수 있는 장치는 무엇이 적절한가?",
      "토론방 성격(가벼운 잡담/심화 토론)에 따라 개입 강도를 다르게 할 것인가?"
    ]
  },
  "meta": {
    "truncated": false,
    "cache_hit": false
  }
}
```