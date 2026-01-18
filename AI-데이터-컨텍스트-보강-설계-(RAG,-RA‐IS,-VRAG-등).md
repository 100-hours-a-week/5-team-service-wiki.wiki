## 전체 데이터 흐름도
### 독서 퀴즈 생성

- 입력(Input)
    
    프론트가 Spring에 퀴즈 생성 요청을 보낸다. (book_id 또는 title/author, n, 옵션: 난이도/유형)
    
- 지식 소스 존재 여부 확인(Check)
    
    Spring/FastAPI가 book_id 기준으로 “해당 책 청크(요약/발췌)가 저장돼 있는지” 조회한다.
    
- 지식 소스 생성·저장(Bootstrap/Upsert: Gemini → Save)
    
    청크가 없으면 Gemini로 책 요약/핵심 내용을 생성하고 400~800자 단위로 청킹한다.
    
    청크를 KURE-v1로 임베딩해 FAISS에 추가하고, 원문 청크+메타(chunk_id, book_id, 순서 등)는 저장소(MySQL 등)에 저장한다.
    
- 검색(Retrieve)
    
    유저 요청(또는 내부 쿼리)을 KURE-v1로 임베딩한 뒤 FAISS에서 top-k chunk_id를 찾는다.
    
    검색된 chunk_id로 저장소에서 원문 청크 텍스트를 가져온다.
    
- 증강(Augment)
    
    top-k 청크를 컨텍스트로 묶고 “근거 안에서만 생성”하도록 프롬프트를 구성한다.
    
    출력 형식(1문항/4지선다/정답 1개/중복 금지 등)을 함께 강제한다.
    
- 생성(Generate)
    
    기본은 로컬 Qwen으로 퀴즈를 생성해 비용과 지연을 줄인다.
    
    필요하면 Gemini로 생성/후처리를 수행해 품질과 안정성을 보강한다.
    
- 후처리·저장(Post-process/Save)
    
    결과를 JSON 스키마로 정리(파싱)하고 DB에 저장해 재사용/히스토리를 남긴다.
    
    Spring이 최종 결과를 프론트로 반환한다.
    

### 독후감 검증

- 입력(Input)
    
    사용자가 독후감을 제출하면 Spring이 DB에 저장하고, `report_id`로 검증을 트리거한다.
    
- 데이터 로드(Load)
    
    FastAPI가 `report_id`로 독후감 원문(content)과 최소 메타(id, user_id 등)를 조회/수신한다.
    
- 1차 규칙 검사(Pre-check)
    
    LLM 전에 규칙으로 빠르게 거른다: 길이 기준, 반복/도배, 무의미 문자열, 광고/링크/해시태그 나열.
    
    이 단계에서 반려면 `REJECTED`와 함께 간단한 반려 사유를 바로 확정한다.
    
- 모델 검증(Gemini 판단)
    
    규칙 검사를 통과한 독후감만 Gemini API로 보낸다.
    
    Gemini는 “독후감으로서 성의/의미가 있는지, 내용이 책을 읽은 흔적이 있는지”를 판단한다.
    
- 결과 생성(Output 생성)
    
    Gemini는 통과면 `SUBMITTED`만 반환한다.
    
    반려면 `REJECTED` + `rejection_reason`(반려 사유 문장 1개)만 생성한다.
    
- 저장/응답(Save & Return)
    
    FastAPI → Spring으로 결과 반환,
    

### 토론 주제 추천

- 입력(Input)
    
    프론트가 “토론 주제 추천”을 누르면 Spring이 해당 모임/세션의 독후감 목록(여러 개)과 기본 메타를 모아서 FastAPI로 요청한다.
    
- 데이터 로드(Load)
    
    FastAPI는 요청으로 받은 독후감들을 사용하거나, 필요하면 `meeting_session_id`로 Spring/DB에서 독후감 원문을 다시 조회한다.
    
- 전처리(Pre-process)
    
    독후감들을 정리한다: 중복 독후감/유사 문장 제거, 너무 짧은 글 제외(선택), 핵심 주장/인상적인 포인트/질문 후보를 짧게 압축한다.
    
- 증강(Augment)
    
    모델이 “토론 주제”로 뽑기 좋게 제약을 붙여 프롬프트를 구성한다.
    
    예: 주제 3개 고정, 서로 중복 금지, 논쟁 가능(찬반/관점 차이), 질문형 또는 “A vs B” 형태 포함.
    
- 모델 생성(Generate)
    
    LLM(로컬 Qwen 또는 Gemini)이 독후감 내용만 근거로 토론 주제 후보를 생성한다.
    
    출력: 주제 3개 + (선택) 각 주제의 한 줄 설명/발제 질문 1개.
    
- 후처리(Post-process)
    
    결과를 스키마로 파싱/검증하고(형식 깨짐 방지), 길이/중복/금칙어 등을 한 번 더 정리한다.
    
- 저장/응답(Output)
    
    FastAPI → Spring으로 주제 리스트 반환
    

### 채팅방 요약

- 입력(Input)
    
    라운드가 끝나면 Spring이 `room_id`, `round_no`(현재 라운드), `prev_summary`(이전 누적 요약, 있으면)를 FastAPI로 보낸다.
    
- 데이터 로드(Load: Redis)
    
    FastAPI가 Redis에서 해당 채팅방의 “이번 라운드 메시지들”을 가져온다.
    
    (필요하면 시간 범위/메시지 id 범위로 라운드 구간을 자름)
    
- 후보 추출(Condense / Candidate pick)
    
    라운드 메시지 전체를 그대로 넣지 않고, 규칙/간단한 점수로 핵심 후보만 압축한다.
    
    예: 질문/반박/결론 문장, 길이 긴 메시지, “동의/반대” 키워드 포함 메시지, 반복 제거.
    
- 증강(Augment)
    
    `prev_summary` + 이번 라운드 후보 메시지 묶어서 프롬프트 구성.
    
    출력 스키마 강제: 찬성 요약(최대 3문장), 반대 요약(최대 3문장), 핵심 쟁점(A vs B), 남은 질문.
    
- 모델 요약(Generate: Qwen)
    
    로컬 Qwen이 “라운드 요약”을 생성한다.
    
    결과는 이번 라운드 요약 + 누적 요약 갱신 형태로 만들 수 있음(예: `updated_summary`).
    
- 저장(Store)
    
    라운드 요약은 Redis에 저장(빠른 조회/이어쓰기), 최종적으로는 MySQL에도 저장(히스토리/리포트용).
    
    (prev_summary는 Redis에 누적 형태로 유지)
    
- 출력(Output)
    
    FastAPI → Spring 요약 JSON 반환. 프론트는 라운드 요약을 즉시 표시한다.
    
- 마지막 전체 요약(Final)
    
    토론 종료/마지막 라운드에서: Redis에 쌓인 `prev_summary(누적)`만 가져와 Qwen으로 “전체 요약” 1회 생성.
    
    전체 요약 결과는 MySQL에 최종 저장하고, 리포트 화면에 사용한다.
    

## 독서 모임 추천

- 입력(Input)
    
    추천 요청 → Spring이 `user_id`를 받고, 유저 온보딩 정보(주간 독서량/선호 장르/독서 목적)를 조회한다.
    
- 후보 대상 로드(Load: 모임 풀)
    
    Spring(MySQL)에서 추천 가능 모임만 조회한다(예: 모집중, 마감 전, 정원 미달 등).
    
- 텍스트화(Textify)
    
    FastAPI에서
    
    - 유저 프로필 → 유저 쿼리 텍스트(1~2문장)
    - 모임 정보 → 모임 소개 텍스트(제목/소개/장르/모임장 소개 등)
- 임베딩(Embed: KURE-v1)
    - 유저 텍스트 → 유저 벡터 1개 생성
    - 모임 텍스트 → 모임 벡터(운영에서는 사전 생성해 FAISS에 저장)
- 후보군 검색(Retrieve: FAISS)
    
    유저 벡터로 FAISS top-N 검색 → `candidate_meetings = {meeting_id, sim_score}` 획득
    
- 로그/피처 조립(Feature Join)
    
    Spring(MySQL/로그 테이블)에서 후보군에 대해 유저-모임 단위 피처를 조립한다.
    
- 재정렬(Re-rank: LightGBM)
    
    LightGBM이 각 후보의 “가입/클릭 가능성(또는 점수)”을 예측 → 예측 점수로 후보를 재정렬한다.
    
    최종 점수 예: `final = lgbm_score` (또는 `lgbm_score + α*sim_score`)
    
- 출력(Output)
    
    최종 top-4 모임을 반환

## 사용 데이터/지식 소스 설명과 선택 이유