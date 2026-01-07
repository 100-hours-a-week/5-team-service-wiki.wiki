# 3. 서비스 아키텍처 모듈화

## 1. 서비스 아키텍처 다이어그램

<img width="1474" height="401" alt="image" src="https://github.com/user-attachments/assets/f8b02496-7bee-4ef8-a827-4ab9284a0548" />

## 2. 각 모듈의 Domain과 분리 이유

| 모듈 | 주요 책임 | 분리 사유 (설계 관점) |
| --- | --- | --- |
| Spring 서비스 | 유저 활동 로그 기록, 모임/회차/채팅/독후감 등 핵심 도메인 관리, DB에 저장된 추천/AI 결과를 조회하여 UI 서빙 | 안정성: 무거운 AI 연산(모델 추론/배치/요약 등)과 사용자 요청 처리를 분리하여, 모델 장애/업데이트 중에도 핵심 서비스가 중단되지 않도록 보호 |
| FastAPI AI 엔진 | (배치) 주간 단위 추천 파이프라인: 데이터 수집, SBERT 임베딩·유사도 검색(FAISS), LightGBM(임시) 재정렬, 추천 결과 Push 적재. (실시간) 로컬 LLM/open api 기반 기능: 퀴즈 생성, 토론 주제 추천, 채팅 요약, 독후감 검증 API 제공 | 자원 효율성/격리: AI 기능은 연산량·비용 변동이 크고 모델 교체가 잦아, Python 서비스로 분리해 필요 시에만 리소스를 확장(RunPod 등)하고 Spring의 응답 지연/스레드 점유로 전이되는 문제를 방지 |

---

## 3. 모듈 간 인터페이스 설계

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
## 4. 모듈화로 기대되는 효과와 장점

- 독립적 확장성: 연산량이 많은 LightGBM(임시) 학습 시에만 RunPod(GPU)을 연동하여 인프라 비용 최적화.

- 기술 최적화: Java(Spring)가 약한 머신러닝 생태계를 Python(FastAPI) 모듈로 분리하여 각 도메인에 최적화된 언어 및 라이브러리(FAISS, LightGBM(임시)) 활용.

## 5. 서비스 시나리오 부합 근거 (구체 사례)

사례: 실시간성 보장

배치(Batch) 연산을 통해 미리 결과를 MySQL에 적재해두므로, 유저가 메인 페이지에 접속했을 때 AI 연산 대기 시간 없이 즉시 추천 리스트 노출 가능.
