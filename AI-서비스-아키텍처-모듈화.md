# 3. 서비스 아키텍처 모듈화

## 1. 서비스 아키텍처 다이어그램

<img width="1344" height="254" alt="스크린샷 2026-01-15 오후 7 23 02" src="https://github.com/user-attachments/assets/d601398d-ef20-45da-986c-9c36c4df7be5" />

## 2. 각 모듈의 Domain과 분리 이유

| 모듈 | 주요 책임 | 분리 사유 (설계 관점) |
| --- | --- | --- |
| Spring 서비스 | 유저 활동 로그 기록, 모임/회차/채팅/독후감 등 핵심 도메인 관리, DB에 저장된 추천/AI 결과를 조회하여 UI 서빙 | 안정성: 무거운 AI 연산(모델 추론/배치/요약 등)과 사용자 요청 처리를 분리하여, 모델 장애/업데이트 중에도 핵심 서비스가 중단되지 않도록 보호 |
| FastAPI AI 엔진 | (배치) 주간 단위 추천 파이프라인: 데이터 수집, 임베딩·유사도 검색, 추천 모델을 통한 재정렬, 추천 결과 Push 적재. (실시간) 로컬 LLM/open api 기반 기능: 퀴즈 생성, 토론 주제 추천, 채팅 요약, 독후감 검증 API 제공 | 자원 효율성/격리: AI 기능은 연산량·비용 변동이 크고 모델 교체가 잦아, Python 서비스로 분리해 필요 시에만 리소스를 확장(RunPod 등)하고 Spring의 응답 지연/스레드 점유로 전이되는 문제를 방지 |

---

## 3. MVC 구조

### 3-1. Model

디렉토리/파일 | 역할 | 비고
-- | -- | --
models/__init__.py | models 패키지 초기화 |  
models/schemas/__init__.py | API 스키마 패키지 초기화 |
models/schemas/recommendations_schema.py | 추천 관련 Request/Response 스키마 | 예: 추천 결과 적재 요청, 추천 리스트 응답
models/schemas/quiz_schema.py | 퀴즈 생성 Request/Response 스키마 | remaining_count 포함
models/schemas/discussion_topics_schema.py | 토론 주제 추천 Request/Response 스키마 | reports 입력, topic_no(1~3) 반환
models/schemas/discussion_summary_schema.py | 채팅 요약 Request/Response 스키마 | messages 입력, pro/con/issues/open_questions 반환
models/schemas/book_report_schema.py | 독후감 검증 Request/Response 스키마 | status_after, rejection_reason 반환
models/entities/__init__.py | DB 엔티티 패키지 초기화 | FastAPI에서 DB 저장 안 하면 비워둠

### 3-2. Service

파일 | 역할 | 포함 로직
-- | -- | --
services/__init__.py | services 패키지 초기화 |  
services/recommendations_service.py | 추천 배치/후보 추출/랭킹 결과 생성 | 임베딩, 벡터DB 검색, 랭킹 점수 계산, Top4 결과 생성
services/quiz_service.py | 퀴즈 생성 로직 | 프롬프트 구성 → LLM 호출 → 50자/4지선다/정답 규칙 검증 → 응답 포맷팅
services/discussion_topics_service.py | 토론 주제 3개 생성 로직 | 독후감 리스트 기반 주제 생성 → 3개 고정/중복 방지 → 응답 포맷팅
services/discussion_summary_service.py | 채팅 요약 생성 로직 | 메시지 핵심 후보 추출 → 요약 생성 → 응답 포맷팅
services/book_report_validation_service.py | 독후감 검증 로직 | 반복/성의 없는 글 1차 체크(선택) → LLM 검증 → 통과/반려 상태 반환


### 3-3. Router

파일 | 역할 | 담당 Endpoint
-- | -- | --
routers/__init__.py | routers 패키지 초기화 및 라우터 묶음(export) | 
routers/recommendations_router.py | 추천 결과 적재(Push) 및 추천 관련 내부 API | POST /api/recommendations 
routers/quiz_router.py | 퀴즈 생성 API | POST /api/quiz/generate
routers/discussion_topics_router.py | 토론 주제 추천 API | POST /api/meeting-sessions/{id}/discussion-topics/generate
routers/discussion_summary_router.py | 채팅 요약 API | POST /api/rooms/{room_id}/discussion-summary
routers/book_report_validation_router.py | 독후감 검증 API | POST /api/book-reports/{id}/validate


### 3-4. Client

#### 사용 이유
- v1 -> v2 교체 시 공급자 교체가 쉬워짐 (Gemini → RunPod등)

디렉토리/파일 | 역할 | 사용처/비고
-- | -- | --
clients/__init__.py | clients 패키지 초기화 |  
clients/llm_client.py | LLM 호출 공통 인터페이스(추상화) | 서비스는 LLMClient.generate() 같은 단일 메서드만 사용
clients/providers/__init__.py | Provider 패키지 초기화 | 공급자별 구현 모음
clients/providers/gemini_provider.py | Gemini API 호출 구현 | 외부 API 방식
clients/providers/runpod_provider.py | RunPod(직접 서빙 모델) 호출 구현 | vLLM/FastAPI 등 엔드포인트 호출
clients/vector_client.py | 임베딩/벡터검색 클라이언트 | 추천 후보 검색용(임베딩 모델 + 벡터DB) — 추천 기능에서만 사용
clients/spring_client.py | Spring 내부 API 호출 클라이언트 | 추천 결과 Push 등 내부 통신에 사용

## 4. 모듈화로 기대되는 효과와 장점

- 독립적 확장성: 연산량이 많은 모델 학습 시에만 RunPod(GPU)을 연동하여 인프라 비용 최적화.

- 기술 최적화: Java(Spring)가 약한 머신러닝 생태계를 Python(FastAPI) 모듈로 분리하여 각 도메인에 최적화된 언어 및 라이브러리(벡터DB, 모델) 활용.

## 5. 서비스 시나리오 부합 근거 (구체 사례)

사례: 실시간성 보장

배치(Batch) 연산을 통해 미리 결과를 MySQL에 적재해두므로, 유저가 메인 페이지에 접속했을 때 AI 연산 대기 시간 없이 즉시 추천 리스트 노출 가능.
