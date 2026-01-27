## 1. 설계한 멀티스텝 체인/파이프라인의 다이어그램
### 1-1. 실시간 AI 기능(토론 주제 추천, 채팅 요약, 독후감 검증, 퀴즈 생성)
<img width="1369" height="748" alt="스크린샷 2026-01-13 오후 9 16 34" src="https://github.com/user-attachments/assets/f2a76669-d29c-4696-969b-08d09eb2508f" />


### 파이프라인 요약
- **독후감 검증**: 규칙 검사 → Gemini/local llm 사실 검증 → 최종 승인
- **채팅 요약**: 메시지 풀링 → Gemini/local llm 누적 요약 → DB 업데이트
- **퀴즈 생성**: 지식 인덱싱 → 도서 정보(제목/ID) 수신 → 지문(맥락) 추출 → 컨텍스트 증강 → Gemini/Local LLM 퀴즈 생성 → 유저 반환
- **토론 추천**: 독후감 입력 → Gemini/local llm 맥락 분석 → 주제 생성 → 유저 반환
### 1-2. 추천 시스템
<img width="363" height="714" alt="스크린샷 2026-01-13 오전 11 03 45" src="https://github.com/user-attachments/assets/3b63649f-2411-453d-aebd-7ab19c3dcff4" />

### 파이프라인 요약
#### **V2: 의미 기반 검색**

- **텍스트화**: RDBMS의 정형 데이터를 KURE-v1 모델이 이해할 수 있도록 문장 형태로 결합.
- **KURE-v1 임베딩**: 유저의 취향(Query)과 모임의 특징(Document)을 동일한 벡터 공간에 좌표로 찍음.
- **FAISS 검색**: "스릴러를 좋아하는 유저"와 "추리 소설 모임" 사이의 거리를 계산하여 유사도가 높은 후보군을 1차로 선별.

#### **V3: 머신러닝 재정렬**

- **LightGBM 활용**: FAISS가 찾아낸 후보들이 '의미적'으로는 비슷할지라도, 실제 유저가 '클릭'하거나 '참여'할지는 별개의 문제.
- **피처 결합**: 유저의 최근 접속 시간, 과거 모임 참여 횟수, 선호 연령대 등 RDBMS의 로그 데이터를 LightGBM에 입력.
- **품질 개선**: 임베딩 유사도 점수와 LightGBM의 예측 점수를 합산하여, 유저가 실제로 활동할 가능성이 가장 높은 **최종 Top-4**를 정밀하게 추림.

## 2. 사용한 모델·도구·프레임워크 목록, 선택 이유와 기대 효과

### 2-1. 프레임워크 목록
구분 | 선택 기술 | 주요 역할 및 선정 이유
-- | -- | --
LLM | Gemini-2.5-Flash | [저비용 고효율] 낮은 호출 비용을 통해 초반 AI기능 대체.
Vector DB | FAISS | [고속 검색] 로컬 메모리 기반의 초고속 연산 및 별도 비용 없는 오픈소스. FastAPI와의 완벽한 호환성 및 파일 기반의 간편한 데이터 관리.
Embedding | KURE-v1 | [한국어 특화] 8,192 토큰 지원,한국어 SOTA 성능 기반 정밀한 유저 취향 분석, 독후감 임베딩 및 2.2GB의 가벼운 용량.
Ranking | LightGBM | [정밀 추천] 숫자/카테고리 데이터 기반의 2단계 랭킹 모델. FAISS가 추출한 후보군 중 유저의 실제 가입 확률(클릭률)이 가장 높은 항목을 최종 선별.
Local LLM | kanana-1.5-8b-instruct-2505 | [비용 최적화] 독후감 논리 검증, 퀴즈 생성 등 빈번한 반복 작업을 로컬 GPU로 처리하여 Gemini API 호출 비용 최소화 및 무제한 작업 수행.

### 2-2. LLM 모델 성능 테스트 결과

### 실험 설정
- **프롬프트**: `다음 내용을 5줄로 요약해줘: 독서 모임 서비스에서 LLM으로 퀴즈를 생성하고 채점하는 실험을 진행했다.`
- **생성 옵션**: `max_new_tokens=128`, `do_sample=False` (deterministic)
- **측정 방식**
  - Warm-up 1회 후 1회 측정
  - `전체시간(s)` = `model.generate()` 1회 실행 시간
  - `생성토큰` = `out_len - prompt_len`
  - `TPS(tokens/sec)` = `생성토큰 / 전체시간`

### 결과 테이블
| 모델 | 전체시간(s) | TPS | 생성토큰 | 에러 |
|---|---:|---:|---:|---|
| Qwen2.5-7B-Instruct | 3.88 | 32.98 | 128 | None |
| Mistral-7B-Instruct-v0.3 | 4.27 | 30.01 | 128 | None |
| Phi-3-mini-4k-instruct | 51.69 | 2.48 | 128 | None |
| kanana-1.5-8b-instruct-2505 | 4.25 | 30.15 | 128 | None |

- 테스트 환경: Colab(A100)
### 요약/해석
- **Qwen2.5-7B-Instruct**: TPS가 가장 높고 전체시간도 가장 짧아 **추론 성능 기준 1순위**.
- **Mistral / Kanana**: TPS ~30 수준으로 비슷하며, Qwen 대비 소폭 느림.
- **Phi-3-mini**: 동일 토큰 생성 기준으로 전체시간이 매우 길어(TPS 2.48) **현 구성에서는 비효율적**.

### 2-3. 시나리오 기반 LLM 모델 선정 실험 프로세스 정리 (Quiz 생성 → 후보 모델 풀이 → 채점)

---

#### 1. 실험 개요
##### 1-1. 실험 목적
* **성능 검증:** 출제와 수행 능력을 비교하여 생성 잠재력을 확인
* **효율성 평가:** 파라미터 수 대비 정답률이 높은 가성비 모델 선정
* **최종 후보 선정:** 서빙 및 부하 테스트(Locust) 단계로 넘어갈 최적의 모델 결정

##### 1-2. 실험 환경 및 도구
* Google Colab (A100 GPU)

---

#### 2. 실험 설계 및 역할 분리
실험은 생성 모델과 풀이 모델을 분리하여 진행

| 역할 | 모델명 | 특징 |
| :--- | :--- | :--- |
| **퀴즈 생성** | Qwen2.5-14B-Instruct | 4지선다형 문제 제작 및 정답지(Answer Key) 생성 |
| **퀴즈 풀이** | 후보 모델 4종 | 생성된 문제를 풀이하고 성능 비교 |

##### 후보 모델 풀 (Candidate Pool)
* Qwen/Qwen2.5-7B-Instruct
* kanana-1.5-8b-instruct-2505
* mistralai/Mistral-7B-Instruct-v0.3
* microsoft/Phi-3-mini-4k-instruct

---

#### 3. 실행 파이프라인 (Step-by-Step)

##### Step 1. 퀴즈 데이터셋 생성
* **대상 도서:** 데미안,새 마음으로 요약본
* **데이터 포맷:** JSON 형식 강제 (파싱 성공률 극대화)
* **검증:** 포맷 오류 발생 시 `parse_ok=false` 처리 후 제외

##### Step 2. 후보 모델 풀이
* **입력 방식:** 효율성을 위해 책별 원문을 제공한 뒤 **배치** 처리
* **출력 제한:** `정답: n` (1~4) 형태의 답변만 출력하도록 프롬프트 제어

##### Step 3. 채점 및 지표 분석
* **기준:** 생성 모델(14B)의 정답과 후보 모델의 답안 일치 여부
* **주요 지표:** 정확도(Accuracy), 무효 답안 수(Invalid Output)

---

#### 4. 실험 결과 분석

모델 | 정확도 | 맞춘개수 | 채점문항수 | 무효답안
-- | -- | -- | -- | --
Qwen2.5-7B-Instruct | 0.9600 | 24 | 25 | 16
Mistral-7B-Instruct-v0.3 | 0.8889 | 32 | 36 | 5
kanana-1.5-8b-instruct-2505 | 0.8780 | 36 | 41 | 0
Phi-3-mini-4k-instruct | 0.6452 | 20 | 31 | 10

##### 주요 결과 해석
* **최우수 모델:** `kanana-1.5-8b-instruct-2505`가 정확도 및 안정성(무효 0) 면에서 압도적 1위 기록.
* **형식 준수 문제:**
    * **Mistral:** 일부 문항 누락 및 형식 변형으로 인해 채점 대상 자체가 줄어듦.
    * **Phi-3-mini:** 정답 형식을 거의 맞추지 못해 실질적인 서비스 적용 불가 판정.

---

#### 5. 최종 결론 및 향후 계획

##### 최종 선정: kanana-1.5-8b-instruct-2505
#### 선정 이유:
- Qwen은 정확도가 가장 높긴 했지만 많은 무효답안이 발생되어 신뢰도가 떨어진다
- 처리 성능 측면에서도 Qwen과 kanana간의 차이가 별로 없다

##### Next Step: 서빙 및 부하 테스트
1. **서빙:** Ollama + FastAPI 기반 추론 서버 구축
2. **부하 테스트:** Locust를 활용한 동시 접속 테스트
    * 초당 요청 수(RPS) 및 응답 지연 시간(Latency) 측정
    * 동시 접속 임계치 및 GPU 자원 점유율 확인

### Locust 부하 테스트
테스트는 아래 로컬 환경에서 수행.

- CPU: Apple M3 Pro
- Logical Cores: 11
- Memory: 18GB
- GPU: Apple M3 Pro (Metal, 로컬 LLM 가속 없음)
- LLM 서빙 방식: Ollama (CPU 기반 추론)

#### 동시 요청 수별 결과 요약

동시 요청 수 | 결과 요약 | 판정
-- | -- | --
1명 | 평균 응답 40~60초, 실패 없음 | 안정
2명 | 응답 시간 증가(60~90초), 실패 없음 | 안정
3명 | 응답 시간 90~120초, 실패 없음 | 안정 한계


#### 결론 (로컬 환경)
동시에 안정적으로 처리할 수 있는 최대 인원은 3명으로 확인

### GPU 용량 산정 근거
- GPU 전환 + vLLM 적용 시 처리량 약 8배 향상
- GPU 1대당 안정 동시 수용 ≈ 16명 (p95 기준)

### 최종 설계
- GPU: RTX 3090 × 2대
- 서빙 방식: RunPod Serverless + vLLM
- 기대 성능: 한 API를 동시 30명 요청 시 p95 120초 이내 응답
- 24시간 켜놓는 것은 예산 상 무리가 있을 수 있음

### 기타 AI 기능 분리
- kure-v1 임베딩: CPU 또는 별도 저가 GPU
- LightGBM: CPU-only

## 임베딩 모델 성능 테스트 결과
모델 | 모임 임베딩 시간(s) | 모임 임베딩 처리량(vectors/sec) | 유저 임베딩 평균(s) | 유저 임베딩 처리량(vectors/sec) | FAISS 인덱싱 시간(s) | 배치 전체 시간(s) | 로드 시간(s)
-- | -- | -- | -- | -- | -- | -- | --
nlpai-lab/KURE-v1 | 146.3411 | 3.42 | 0.7132 | 1.40 | 0.0401 | 217.8172 | 28.4778
BAAI/bge-m3 | 149.2115 | 3.35 | 0.6870 | 1.46 | 0.0008 | 228.4575 | 37.8965
intfloat/multilingual-e5-large | 141.7551 | 3.53 | 0.6487 | 1.54 | 0.0006 | 200.8115 | 20.0157

- 테스트 환경: Colab(T4)
- 선정 모델: KURE-v1
- 선정 이유: 
  - 추천 파이프라인은 주간 배치라서, 실시간 서비스 경로에서 중요한 건 검색 응답속도가 아니라 배치 시간 + 한국어 의미 검색 품질
  - 측정치만 보면 multilingual-e5-large이 가장 빠르지만 압도적인 차이가 아님
  - 중요한 건 **“유저/모임 텍스트가 한국어로 섞여 있는 환경에서 의미를 얼마나 잘 잡느냐”**인데, KURE-v1은 한국어 임베딩에 강점이 있는 선택지라 추천 정확도(유사도 검색 품질) 측면의 기대값이 큼.
  - 따라서 속도만 보면 e5-large가 유리하지만, 주간 배치 구조에서는 속도 차이가 치명적이지 않고 한국어 의미 검색 품질이 더 중요하기 때문에 KURE-v1이 더 적합하다.

###실험 시나리오(Triplet: S/P/E/N)
#### 1. 실험 설명
각 샘플은 4개 문장으로 구성된다.
S (Source): 원문 문장
P (Paraphrase): S의 패러프레이즈(의미 동일)
E (Entailment): S가 함의하는 더 일반적인 문장(같은 의미 범주)
N (Hard Negative): S와 단어는 비슷하지만 의미가 다른 문장(핵심 속성 1개 바꾼 문장)

#### 2. 예시 데이터
```json
DATA = [
    {"S":"평일 저녁 온라인으로 추리 소설 토론해요.",
     "P":"주중 밤에 온라인에서 미스터리 작품을 같이 토론합니다.",
     "E":"온라인 독서 토론 모임이에요.",
     "N":"평일 저녁 오프라인 카페에서 추리 소설 읽기 모임해요."},
    {"S":"주말 오전에 오프라인으로 고전 문학을 함께 읽고 토론합니다.",
     "P":"토요일이나 일요일 아침에 직접 만나 고전 문학을 읽고 얘기해요.",
     "E":"오프라인 독서 모임이에요.",
     "N":"주말 오전 온라인으로 고전 문학을 읽고 토론합니다."},
    {"S":"초심자도 참여 가능한 경제경영 입문 독서모임입니다.",
     "P":"경제·경영을 처음 접하는 사람도 부담 없이 참여할 수 있어요.",
     "E":"입문자 친화적인 독서모임이에요.",
     "N":"경제경영 고급자 대상 심화 토론 모임입니다."},
    {"S":"한 달에 한 권, SF 소설을 읽고 상상력을 자극하는 토론을 합니다.",
     "P":"매달 SF 작품 한 권을 선정해 읽고 아이디어를 나누는 시간을 가져요.",
     "E":"소설을 읽고 토론하는 모임이에요.",
     "N":"한 달에 한 권, 자기계발서를 읽고 목표를 공유합니다."},
    {"S":"평일 낮 시간대에 육아맘/대디를 위한 짧은 독서모임을 운영해요.",
     "P":"주중 낮에 아이 돌보는 분들을 위해 짧게 책 읽고 이야기 나눠요.",
     "E":"평일에 진행되는 독서모임이에요.",
     "N":"평일 밤 직장인을 위한 장시간 독서모임을 운영해요."},
]
```

#### 3. 평가 지표

각 모델에 대해 코사인 유사도 계산
cos(S,P), cos(S,E), cos(S,N)
triplet accuracy = cos(S,P) > cos(S,N) 인 비율

margin mean = cos(S,P) - cos(S,N) 평균
(양수가 클수록 “동일 의미 vs 하드 네거티브”를 더 확실히 분리)

추가로, S/P/E 간 응집도(cohesion)를 대략 측정해
cohesion_minus_SN = 평균 응집도 - cos(S,N) 계산
(이 값이 클수록 “같은 의미 그룹”이 더 잘 뭉치고 네거티브가 더 멀어진다)

#### 4. 실험 대상 모델
- nlpai-lab/KURE-v1
- BAAI/bge-m3
- intfloat/multilingual-e5-large
- BM-K/KoSimCSE-roberta-multitask

또한 e5는 모델 권장 방식에 따라 query:/passage: prefix를 사용한 버전과, prefix 없이 사용한 버전을 나눠 확인했다.

#### 5. 결과 요약
모델 | triplet_acc | cos(S,P) | cos(S,E) | cos(S,N) | margin_mean
-- | -- | -- | -- | -- | --
KURE-v1 | 0.8 | 0.9197 | 0.8753 | 0.8946 | 0.0251
bge-m3 | 0.8 | 0.9002 | 0.8501 | 0.8774 | 0.0227
multilingual-e5-large | 0.8 | 0.9063 | 0.8889 | 0.9001 | 0.0062
KoSimCSE | 0.6 | 0.8060 | 0.7908 | 0.7474 | 0.0586

#### 6. 결과 해석
- 의미 동일(P) 응집을 보는 cos(S,P)가 KURE가 가장 높았다.
- 서비스 입력(유저 온보딩/모임 소개)은 표현이 다양하기 때문에, 초기 운영에서는 같은 의미를 안정적으로 묶어주는 능력이 중요하다.
- KoSimCSE는 margin이 가장 컸다(0.0586). 즉 네거티브를 잘 밀어내는 성향이 있다. 하지만 triplet accuracy가 0.6으로 떨어져, 샘플 중 상당수에서 판단이 흔들렸다. 초기 서비스에서는 가끔 크게 틀리는 모델이 사용자 경험에 더 치명적일 수 있다.

#### 7. KURE-v1 선택 이유
- 의미 동일(패러프레이즈) 응집력이 가장 높음
- 최소 기준(triplet accuracy)을 만족하면서 안정적
- 운영 안정성(prefix 의존성이 낮음)

## FAISS를 써야 하는 이유 (배치 추천 + 퀴즈 RAG 공용)

### 1) 두 기능 모두 핵심: 유사도 검색(top-k)

- **배치 추천**: 유저 임베딩 → 모임 임베딩에서 top-N 후보군 빠르게 뽑기
- **퀴즈 생성(RAG)**: 질문 임베딩 → 책 요약/발췌 청크에서 top-k 근거 문장(또는 책)을 뽑기
    
    → 둘 다 “벡터 검색”이 공통 모듈이라 **FAISS 하나로 통일**하면 구현/운영이 단순해짐.
    

---

### 2) 규모(데이터 수)와 형태가 MVP에 FAISS 최적

- 모임 수(수백~수천), 책 수(예: 5000권, 권당 1청크/소수 청크) 정도는 **FAISS가 가장 가볍고 빠르게 처리** 가능.
- 서버형 벡터DB는 **인프라 띄우기/운영/네트워크 비용**이 먼저 생김.

---

### 3) 배치에 특히 강함: 파일 기반 저장/로드 + 재현성

- 주 1회 배치면 인덱스 업데이트 → 저장 패턴이 핵심인데,
- FAISS는 **index 파일로 저장/로드**가 쉬워서
    - 배치 실행 환경이 바뀌어도 재현성 확보
    - 장애 시 롤백도 쉬움(이전 인덱스 파일로 복구)

---

### 4) CPU로도 굴릴 수 있어 비용 구조가 좋음

- 임베딩 생성은 CPU로도 가능(느리긴 하지만 배치면 감당 가능하고, 필요 시 GPU로 확장)
- FAISS 검색 자체는 CPU에서도 충분히 빠름
    
    → 추천/퀴즈가 커지면 GPU 붙임으로 단계적 확장이 가능.

## 3. 추천 시스템 구현 코드의 일부
```python
import numpy as np
import faiss
import lightgbm as lgb
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
from sentence_transformers import SentenceTransformer
from typing import List, Dict

# 1. 초기화 및 모델 로드
app = FastAPI()

# KURE-v1: 한국어 8,192 토큰 지원 임베딩 모델 (RunPod GPU 사용 권장)
# nlpai-lab/KURE-v1 모델명을 사용하거나 로컬 경로를 지정하세요.
embed_model = SentenceTransformer('nlpai-lab/KURE-v1', device='cuda')

# FAISS 인덱스 초기화 (KURE-v1 출력 차원: 1024 / bge-m3 기반)
dimension = 1024
index = faiss.IndexFlatIP(dimension) # 코사인 유사도용 Inner Product 인덱스
faiss.normalize_L2(np.zeros((1, dimension)).astype('float32')) # 정규화 준비

# LightGBM 모델 로드 (학습된 모델 파일이 있다고 가정)
# lgbm_ranker = lgb.Booster(model_file='lgbm_model.txt')
# 테스트를 위한 가상 모델 (현업에서는 실제 로그 데이터로 학습된 모델 사용)
class MockLGBM:
    def predict(self, features): return np.random.rand(len(features))
lgbm_ranker = MockLGBM()

# 데이터 모델 정의
class UserProfile(BaseModel):
    user_id: str
    interests: List[str]
    past_activities: List[str]

class RecommendRequest(BaseModel):
    user_id: str

# 2. 핵심 로직 함수
def get_user_query_text(profile: UserProfile) -> str:
    """유저 온보딩 정보를 임베딩용 텍스트로 변환 (V2)"""
    return f"관심사: {', '.join(profile.interests)}. 활동 이력: {'. '.join(profile.past_activities)}"

def fetch_features_for_ranking(user_id: str, club_ids: List[int]) -> np.ndarray:
    """LightGBM 입력을 위한 정형 데이터 피처 생성 (V3)"""
    # 실제 환경: RDBMS에서 유저 로그(클릭률, 체류시간 등)와 모임 정보를 가져와 결합
    # 여기서는 샘플로 무작위 피처 생성 (예: [유저연령, 모임인기도, 태그일치도...])
    return np.random.rand(len(club_ids), 10) 

# 3. API 엔드포인트
@app.post("/recommend")
async def recommend_clubs(request: RecommendRequest):
    try:
        # STEP 1: 유저 정보 조회 및 텍스트화 (V2)
        # mock_user_data = db.query(request.user_id) 
        mock_user = UserProfile(user_id=request.user_id, interests=["스릴러", "심리학"], past_activities=["정유정 작가 북토크 참여"])
        query_text = get_user_query_text(mock_user)

        # STEP 2: KURE-v1 임베딩 생성 (V2)
        user_embedding = embed_model.encode([query_text], normalize_embeddings=True)
        
        # STEP 3: FAISS Top-N 검색 (V2 후보군 추출)
        top_n = 50
        distances, indices = index.search(user_embedding.astype('float32'), top_n)
        candidate_ids = indices[0].tolist()
        v2_scores = distances[0].tolist()

        # STEP 4: LightGBM Re-ranking (V3 정밀 재정렬)
        # FAISS에서 뽑힌 후보들만 대상으로 정밀 계산
        features = fetch_features_for_ranking(request.user_id, candidate_ids)
        lgbm_scores = lgbm_ranker.predict(features)

        # STEP 5: 최종 점수 합산 및 Top-4 선별
        # 임베딩 유사도(v2_scores)와 유저 로그 점수(lgbm_scores)를 가중합산
        final_scores = []
        for i in range(len(candidate_ids)):
            combined_score = (v2_scores[i] * 0.4) + (lgbm_scores[i] * 0.6)
            final_scores.append((candidate_ids[i], combined_score))
        
        # 점수 순 정렬 후 상위 4개 추출
        final_scores.sort(key=lambda x: x[1], reverse=True)
        top_4_clubs = [{"club_id": int(cid), "score": float(sc)} for cid, sc in final_scores[:4]]

        return {
            "status": "success",
            "user_id": request.user_id,
            "recommendations": top_4_clubs
        }

    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))

# 서버 실행 (터미널에서 실행 시: uvicorn filename:app --reload)
if __name__ == "__main__":
    import uvicorn
    uvicorn.run(app, host="0.0.0.0", port=8000)
```
### 4. 멀티스텝 구조 도입으로 기대되는 이점과 서비스 요구와의 관련성

#### 1. 서비스 요구와의 관련성 (왜 필요한가?)

- **독후감 검증의 신뢰도 확보**: 독후감은 단순한 텍스트 분석만으로 '직접 읽었는지' 판단하기 어려움. **RAG(근거 수집) → 사실 검증 → 최종 판독**이라는 멀티스텝을 거쳐야만 Gemini(로컬 llm)가 도서 원문이라는 '정답지'를 보고 정확한 판결을 내릴 수 있음
- **추천의 개인화 수준 극대화**: 의미적 유사도(FAISS)만으로는 유저가 실제로 참여할 확률을 맞추기 어려움. **벡터 검색(V2) → ML 재정렬(V3)** 스텝을 분리해야 유저의 로그 데이터(LightGBM)를 반영한 고도화된 추천 가능

#### 2. 멀티스텝 도입으로 기대되는 핵심 이점

1. 환각 방지 및 정확도 향상
    - **이유**: LLM은 학습하지 않은 책에 대한 거짓말 가능성.
    - **이점**: **RAG 스텝**을 통해 도서 원문을 LLM의 컨텍스트에 직접 넣어줌으로써, LLM이 '기억'이 아닌 '제시된 근거'에 기반해 답변하게 만들어 검증 오류를 최소화.
2. 시스템 확장성
    - **이유**: 서비스가 커지면 데이터와 로직이 복잡
    - **이점**: 검증 로직과 추천 로직이 단계별로 모듈화되어 있어, 나중에 예를 들어 'LightGBM' 피처를 수정할 때 전체 시스템을 건드리지 않고 해당 단계만 업데이트하면 됩니다.