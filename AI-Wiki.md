# AI 추천/모델 서빙 위키

> 목적: FastAPI 기반 추천 기능을 팀이 동일한 기준으로 개발/운영할 수 있도록 API, 성능, 아키텍처 설계를 문서화한다.  
> 범위: (1) 모델 API 설계 (2) 모델 추론 성능 최적화 (3) 서비스 아키텍처 모듈화

---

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


