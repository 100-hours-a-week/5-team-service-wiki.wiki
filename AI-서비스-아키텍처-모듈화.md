# 3. 서비스 아키텍처 모듈화

<h2>1. 서비스 아키텍처 다이어그램</h2>
<h2>2. 각 모듈의 Domain과 분리 이유</h2>

모듈 | 주요 책임 | 분리 사유 (설계 관점)
-- | -- | --
Spring 서비스 | 유저 활동 로그 기록, 모임 정보 관리, DB 저장된 추천 리스트 UI 서빙. | 안정성: 무거운 AI 연산과 사용자 요청 처리를 분리하여, 모델 업데이트 중에도 서비스 중단 방지.
FastAPI 추천 엔진 | 주간 단위 배치 데이터 수집, SBERT 임베딩 및 유사도 검색, LightGBM(임시)으로 재정렬. | 자원 효율성: 고성능 연산이 필요한 AI 모델을 독립시켜, 연산 시에만 리소스를 집중 할당 가능.


<hr>
<h2>3. 모듈 간 인터페이스 설계</h2>
<h3>1. 데이터 수집 (Pull Strategy)</h3>
<ul>
<li><strong>통신 방식</strong>: Direct DB Query (FastAPI → Spring MySQL).</li>
<li><strong>내용</strong>: 매주 월요일, FastAPI가 읽기 전용 계정으로 접속하여 유저 선호도 및 행동 로그 전량 추출.</li>
</ul>
<h3>2.  추천 결과 적재 (Push Strategy)</h3>
<ul>
<li>
<p><strong>통신 방식</strong>: REST API (HTTP POST, FastAPI → Spring).</p>
</li>
<li>
<p><strong>데이터 포맷</strong>: JSON</p>
</li>
<li>
<p>예</p>
<pre><code class="language-json">{
  &quot;week_start_date&quot;: &quot;2026-01-05&quot;,
  &quot;results&quot;: [
    {
      &quot;user_id&quot;: 505,
      &quot;recommendations&quot;: [
        { &quot;rank&quot;: 1, &quot;meeting_id&quot;: 101 },
        { &quot;rank&quot;: 2, &quot;meeting_id&quot;: 204 },
        { &quot;rank&quot;: 3, &quot;meeting_id&quot;: 55 },
        { &quot;rank&quot;: 4, &quot;meeting_id&quot;: 12 }
      ]
    },
    {
      &quot;user_id&quot;: 506,
      &quot;recommendations&quot;: [
        { &quot;rank&quot;: 1, &quot;meeting_id&quot;: 88 },
        { &quot;rank&quot;: 2, &quot;meeting_id&quot;: 12 },
        { &quot;rank&quot;: 3, &quot;meeting_id&quot;: 311 },
        { &quot;rank&quot;: 4, &quot;meeting_id&quot;: 407 }
      ]
    }
  ]
}

</code></pre>
</li>
</ul>
<hr>
<h2>4. 모듈화로 기대되는 효과와 장점</h2>
<ul>
<li><strong>독립적 확장성</strong>: 연산량이 많은 LightGBM(임시) 학습 시에만 RunPod(GPU)을 연동하거나 인스턴스를 확장함으로써 인프라 비용 최적화.</li>
<li><strong>배포 유연성</strong>: 추천 알고리즘 수정(예: SBERT에서 다른 임베딩 모델로 교체) 시에도 메인 서비스(Spring)의 재배포 없이 FastAPI 모듈만 업데이트 가능.</li>
<li><strong>기술 최적화</strong>: Java(Spring)가 약한 머신러닝 생태계를 Python(FastAPI) 모듈로 분리하여 각 도메인에 최적화된 언어 및 라이브러리(FAISS, LightGBM) 활용.</li>
</ul>
<hr>
<h2>5. 서비스 시나리오 부합 근거 (구체 사례)</h2>
<ul>
<li><strong>사례: 실시간성 보장</strong></li>
<li>배치(Batch) 연산을 통해 미리 결과를 MySQL에 적재해두므로, 유저가 메인 페이지에 접속했을 때 AI 연산 대기 시간 없이 즉시 추천 리스트 노출 가능.</li>
</ul>
</li>
</ul>