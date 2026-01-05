# AI 추천/모델 서빙 위키

> 목적: FastAPI 기반 추천 기능을 팀이 동일한 기준으로 개발/운영할 수 있도록 API, 성능, 아키텍처 설계를 문서화한다.  
> 범위: (1) 모델 API 설계 (2) 모델 추론 성능 최적화 (3) 서비스 아키텍처 모듈화

---

## 1. 모델 API 설계
## FastAPI API 명세서

RAG 기반, 주간 단위 batch, 캐싱 통한 추천 서비스 설계

### 1. 데이터 동기화 API (Spring → FastAPI)

추천의 근거인 지식 베이스, 유저 온보딩 정보 구축

### ① 모임 정보 동기화 (`POST /api/sync/meetings`)

- **기능**: 새로운 모임 생성 및 정보 변경 시 호출하여 Vector DB와 메타데이터 DB를 업데이트합니다.
- **핵심 로직**:
    - title + category + description을 합쳐 **SBERT 임베딩** 후 **FAISS**에 저장.
    - `meeting_id`, `status` 등 필터링용 데이터는 **FastAPI 내 Postgres**에 저장.
- **Request Body**:JSON
    
    `{
      "meeting_id": 101,
      "title": "경제 자유를 위한 레버리지 독서회",
      "category": "경영/경제",
      "description": "자본주의의 원리를 이해하고 실제 투자에 적용할 분들을 모집합니다.",
      "status": "RECRUITING" 
    }`
    

### ② 유저 온보딩 정보 동기화 (`POST /api/sync/users`)

- **기능**: 가입 직후 유저의 선호 정보를 전송받아 주간 배치 연산의 입력값으로 저장합니다.
- **핵심 로직**: 유저의 취향 정보를 Postgres에 저장하고, 이를 **추천용 검색 쿼리(문장)**로 변환하여 보관합니다.
    - 예)
    
    ```python
    # 유저의 선택을 자연어로 조합
    user_query = f"선호하는 분야는 {', '.join(preferences)}이며, " \
                 f"독서 습관은 {reading_volume} 정도 읽습니다. " \
                 f"주로 {', '.join(purpose)}을 목적으로 모임을 찾는 유저를 위한 추천."
    ```
    
- **Request Body**:JSON
    
    `{
      "user_id": 505,
      "preferences": ["경영/경제", "인문/철학"],
      "reading_volume": "한 달 2~3권",
      "purpose": ["지식 성장", "자기 계발"]
    }`
    

---

### 2. 추천 서비스 API (Spring ↔ FastAPI)

사전 연산된 결과를 반환 → 메인페이지 캐러셀에 띄움

### ③ 맞춤 추천 리스트 요청 (`GET /api/recommendations/{user_id}`)

- **기능**: 사용자에게 최적화된 모임 ID 리스트 4개를 반환합니다.
- **추천 알고리즘 (Internal Logic)**:
    1. **Batch (매주 월요일)**: SBERT와 LightGBM(V2)을 이용해 미리 계산된 추천 결과를 **Postgres(Redis?) 캐시 테이블**에서 조회.
    2. **Efficiency**: 실시간 AI 추론 과정을 생략하고 인덱싱된 DB 조회만 수행하여 **5ms 내외의 응답 속도** 보장.
    3. **Fallback**: 캐시 데이터 부재 시, “추천 모임이 준비 중입니다” 카드 노출
- **Response**:JSON
    
    `{
      "user_id": 505,
      "recommendation_ids": [101, 204, 55, 12]
    }`
    

---

### 3. 사후 분석용 API (Spring → FastAPI)

*차주 월요일 배치 연산 시 고도화된 개인화를 위한 데이터를 수집합니다.*

### ④ 사용자 행동 로그 전송 (`POST /api/sync/logs`)

- **기능**: 추천된 모임에 대한 유저의 반응(클릭 등)을 수집합니다.
- **핵심 로직**: 로그를 Postgres에 적재하여, 차주 월요일 **LightGBM(V2) 모델의 재정렬(Ranking) 피처**로 활용합니다.
- **Request Body**:JSON
    
    `{
      "user_id": 505,
      "meeting_id": 101,
      "action_type": "CLICK", 
      "timestamp": "2026-01-05T13:00:00"
    }`

