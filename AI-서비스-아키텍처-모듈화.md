# 3. 서비스 아키텍처 모듈화

## 1. 서비스 아키텍처 다이어그램

<img width="1474" height="401" alt="image" src="https://github.com/user-attachments/assets/f8b02496-7bee-4ef8-a827-4ab9284a0548" />

## 2. 각 모듈의 Domain과 분리 이유

| 모듈 | 주요 책임 | 분리 사유 (설계 관점) |
| --- | --- | --- |
| Spring 서비스 | 유저 활동 로그 기록, 모임/회차/채팅/독후감 등 핵심 도메인 관리, DB에 저장된 추천/AI 결과를 조회하여 UI 서빙 | 안정성: 무거운 AI 연산(모델 추론/배치/요약 등)과 사용자 요청 처리를 분리하여, 모델 장애/업데이트 중에도 핵심 서비스가 중단되지 않도록 보호 |
| FastAPI AI 엔진 | (배치) 주간 단위 추천 파이프라인: 데이터 수집, SBERT 임베딩·유사도 검색(FAISS), LightGBM(임시) 재정렬, 추천 결과 Push 적재. (실시간) 로컬 LLM/open api 기반 기능: 퀴즈 생성, 토론 주제 추천, 채팅 요약, 독후감 검증 API 제공 | 자원 효율성/격리: AI 기능은 연산량·비용 변동이 크고 모델 교체가 잦아, Python 서비스로 분리해 필요 시에만 리소스를 확장(RunPod 등)하고 Spring의 응답 지연/스레드 점유로 전이되는 문제를 방지 |

---

## 3-1. 모듈 간 인터페이스 설계

### 1. API 요약

| 구분 | Endpoint | 기능 |
| --- | --- | --- |
| Sync/Batch | `POST /api/internal/recommendations` | 추천 결과 적재 |

### 2. 데이터 수집 (Pull Strategy)

- 통신 방식: Direct DB Query (FastAPI → Spring MySQL).
- 내용: 매주 월요일, FastAPI가 읽기 전용 계정으로 접속하여 유저 선호도 및 행동 로그 전량 추출.

### 3. 추천 결과 적재 (Push Strategy)

- 통신 방식: REST API (HTTP POST, FastAPI → Spring).
- 데이터 포맷: JSON
- 예

```json
{
  "rows": [
    { "user_id": 505, "meeting_id": 101, "week_start_date": "2026-01-05", "rank": 1 },
    { "user_id": 505, "meeting_id": 204, "week_start_date": "2026-01-05", "rank": 2 },
    { "user_id": 505, "meeting_id": 55,  "week_start_date": "2026-01-05", "rank": 3 },
    { "user_id": 505, "meeting_id": 12,  "week_start_date": "2026-01-05", "rank": 4 },

    { "user_id": 506, "meeting_id": 88,  "week_start_date": "2026-01-05", "rank": 1 },
    { "user_id": 506, "meeting_id": 12,  "week_start_date": "2026-01-05", "rank": 2 },
    { "user_id": 506, "meeting_id": 311, "week_start_date": "2026-01-05", "rank": 3 },
    { "user_id": 506, "meeting_id": 407, "week_start_date": "2026-01-05", "rank": 4 }
  ]
}
```

## 3-2. 모듈 간 인터페이스 설계 (추가 AI 기능 4종)

### 1. API 요약

| 구분 | 호출 방향 | Endpoint | 기능 |
|---|---|---|---|
| Realtime AI | Frontend → FastAPI | `POST /api/quiz/generate` | 퀴즈 생성(문제/4지선다/정답) + 일일 횟수 제한 |
| Realtime AI | Frontend → FastAPI | `POST /api/meeting-sessions/{meeting_session_id}/discussion-topics/generate` | 회차 독후감 기반 토론 주제 3개 생성 및 저장 |
| Realtime AI | Frontend → FastAPI | `POST /api/rooms/{room_id}/discussion-summary` | 채팅방 대화 요약(찬/반/쟁점/남은 질문) 생성 |
| Validation/운영 | Spring → FastAPI | `POST /api/book-reports/{report_id}/validate` | 독후감 검증(통과/반려) 결과 반환 |

---

### 2. 데이터 수집 (Pull Strategy)

> 실시간 AI 기능은 “필요한 최소 데이터”만 요청 바디로 전달하거나, 상황에 따라 FastAPI가 DB를 조회하여 보강합니다.

- **통신 방식**: REST API 기반 (Frontend/Spring → FastAPI)
- **내용(기본 원칙)**  
  - 퀴즈/주제/요약은 **프론트가 필요한 데이터만 전달**
  - 검증은 `report_id` 기반으로 **Spring이 요청**하거나, 요청 바디로 `book_title + content`를 전달
- **추가 고려**  
  - 채팅 요약은 메시지 전체 전달 시 토큰이 폭증하므로 **최근 N개 + 핵심 메시지 top-k** 형태로 최소화 가능

---

### 3. 처리 결과 반환 (Response Strategy)

> 추천 결과 적재처럼 “Spring에 적재(Push)”하는 케이스는 아니고, **FastAPI가 생성/검증 결과를 즉시 응답**하는 구조입니다.  
> 단, 토론 주제는 생성 후 `meeting_session_discussion_topic`에 저장된 row를 반환합니다.

- **통신 방식**: REST API (HTTP Response, FastAPI → Frontend/Spring)
- **데이터 포맷**: JSON
- **공통 응답 정책**  
  - 성공: `status: "success"` + `data: {...}`
  - 실패: `status: "error"` + `message`
  - 제한 초과: `429` + `status: "limit_exceeded"`

---

### 4. Request/Response 예시 (4개 API)

4-1. 퀴즈 생성 (Frontend → FastAPI)

**Request (JSON)**

```json
{
  "room_id": 10,
  "user_id": 505,
  "title": "1984",
  "author": "조지 오웰"
}
```
Response (200 OK)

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
      { "room_id": 10, "choice_number": 1, "choice_text": "빅 브라더" },
      { "room_id": 10, "choice_number": 2, "choice_text": "오브라이언" },
      { "room_id": 10, "choice_number": 3, "choice_text": "골드스타인" },
      { "room_id": 10, "choice_number": 4, "choice_text": "윈스턴 스미스" }
    ]
  }
}
```
Response (429 Too Many Requests)
```json
{
  "status": "limit_exceeded",
  "remaining_count": 0,
  "message": "일일 퀴즈 추천 횟수를 초과하였습니다."
}
```
4-2. 토론 주제 추천 (Frontend → FastAPI)
Request (JSON)
```json
{
  "reports": [
    { "id": 9001, "content": "이 책은 주인공이 밝은 세계와 어두운 세계 사이에서..." },
    { "id": 9002, "content": "나는 특히 '새는 알에서 나오려고 투쟁한다'라는 문장이..." }
  ]
}
```
Response (200 OK, DB row 반환)
```json
{
  "status": "success",
  "meeting_session_id": 10,
  "data": {
    "topics": [
      { "id": 501, "meeting_session_id": 10, "topic_no": 1, "topic": "‘알’은 무엇을 상징하나요?", "source": "AI" },
      { "id": 502, "meeting_session_id": 10, "topic_no": 2, "topic": "밝은 세계/어두운 세계를 가르는 기준은 무엇인가요?", "source": "AI" },
      { "id": 503, "meeting_session_id": 10, "topic_no": 3, "topic": "선과 악을 함께 본다는 관점은 선택을 어떻게 바꾸나요?", "source": "AI" }
    ]
  }
}
```
4-3. 채팅 요약 (Frontend → FastAPI)
Request (JSON)
```json
{
  "session_id": "sess_20260106_01",
  "topic": "AI가 토론을 중재하는 기능의 장단점",
  "messages": [
    {
      "id": 1001,
      "sender_id": 101,
      "text_message": "AI가 끼어들면 흐름이 끊길 수도 있지 않을까?",
      "created_at": "2026-01-06T20:10:01+09:00"
    },
    {
      "id": 1002,
      "sender_id": 102,
      "text_message": "오히려 대화가 멈췄을 때 주제를 던져주면 도움이 될 것 같아.",
      "created_at": "2026-01-06T20:10:20+09:00"
    }
  ]
}
```
Response (200 OK)
```json
{
  "status": "success",
  "room_id": 10,
  "session_id": "sess_20260106_01",
  "summary": {
    "pro": ["..."],
    "con": ["..."],
    "issues": ["..."],
    "open_questions": ["..."]
  }
}
```
4-4. 독후감 검증 (Spring → FastAPI)
Request (JSON)
```json
{
  "user_id": 505,
  "meeting_session_id": 10,
  "book_title": "데미안",
  "content": "헤르만 헤세의 '데미안'은 ..."
}
```
Response (200 OK)
```json
{
  "status": "success",
  "id": 9001,
  "user_id": 505,
  "meeting_session_id": 10,
  "status_after": "SUBMITTED",
  "rejection_reason": null
}
```
## 4. 모듈화로 기대되는 효과와 장점

- 독립적 확장성: 연산량이 많은 LightGBM(임시) 학습 시에만 RunPod(GPU)을 연동하여 인프라 비용 최적화.

- 기술 최적화: Java(Spring)가 약한 머신러닝 생태계를 Python(FastAPI) 모듈로 분리하여 각 도메인에 최적화된 언어 및 라이브러리(FAISS, LightGBM(임시)) 활용.

## 5. 서비스 시나리오 부합 근거 (구체 사례)

사례: 실시간성 보장

배치(Batch) 연산을 통해 미리 결과를 MySQL에 적재해두므로, 유저가 메인 페이지에 접속했을 때 AI 연산 대기 시간 없이 즉시 추천 리스트 노출 가능.
