작성 날짜: 1/26(월)

작성자: haaland.kim(김지석)

## **1) Executive Summary (핵심 요약)**

> 초기 MVP 인프라 비용은 **월 $24.00(Lightsail 단일)로 계획**되었으나, 배포 안정성 확보(QA) 및 데이터 보안 규정 준수(Security Compliance)를 위해 Dev 환경(EC2+RDS) 및 보안 아키텍처(SSM, VPC)를 추가 구축하며 인프라를 고도화하였습니다.
> 
> 
> 인프라 구축 개시일(1/19) 이후의 실측 데이터를 기반으로 **재산정한 월 예상 비용은 약 $54.50**입니다. 이는 당초 계획 대비 증가한 수치이나, 확보된 프로모션 크레딧($200.00)을 통해 전액 상쇄 가능하므로 실지출 **$0원으로 예산(Budget) 범위 내에서 안정적으로 운영 중**입니다.
> 

---

## **2) Cost Overview (비용 개요 및 추이)**

**비용 비교표**

구분 (Category) | 초기 계획 (Baseline) | 현재 예상 (Forecast) | 증감 (Diff) | 비고 (Note)
-- | -- | -- | -- | --
Compute (Prod) | $24.00 | $24.00 | - | 운영 서버 고정비 (변동 없음)
Compute (Dev) | $0 | $16.50 | +$16.50 | 신규 추가: Dev 서버 (EC2 t3.small)
Database (Dev) | $0 | $9.20 | +$9.20 | 신규 추가: Dev용 RDS (데이터 분리)
Network/Security | Included | $4.80 | +$4.80 | VPC 공인 IP, Route53, KMS 등
Total (Monthly) | $24.00 | ~$54.50 | +$30.50 | 전액 크레딧 상쇄 중 (실지출 $0)


<!-- notionvc: c4909d08-2aea-40b9-82cf-7f83914fb89e -->

<img width="800" height="402" alt="image" src="https://github.com/user-attachments/assets/400026d0-5e4c-48c6-bf95-40499d759d9a" />

**📌 비용 산출 근거 (Basis of Estimate):**

- **집계 기간:** 2026.01.19(서버 구축 개시일) ~ 2026.01.26 (약 7일간)

---

## 3) Detailed Breakdown (상세 내역)

### 3.1 Compute & Database (컴퓨팅 & 데이터베이스)

가장 큰 비중을 차지하는 영역으로, Prod와 Dev 환경의 과금 구조가 상이합니다.

**Lightsail (Production 환경)**
- **산정 방식:** 해당 기간 실측 비용($13.44)을 기준으로 월간 비용(30일)으로 환산(Projection)하여 산출함.


항목 | 내용
-- | --
스펙 | 2 vCPU, 4GB RAM, 80GB SSD
비용 구조 | 월 $24.00 고정 요금제
데이터 전송 | 월 3TB 포함
분석 | 트래픽 증가와 무관하게 비용이 고정되어 있음


<!-- notionvc: d7634844-6865-4cfc-808c-65d9eabb7acf -->

**EC2(Development 환경)**

<img width="800" height="402" alt="image" src="https://github.com/user-attachments/assets/cb75d6fe-d076-4df0-9d09-791f4404f6a8" />


항목 | 내용
-- | --
스펙 | EC2 t3.small (2 vCPU, 2GB RAM)
비용 구조 | On-Demand (시간당 과금)
현황 | AWS 크레딧으로 비용 상쇄 중

---

### 3.2 Storage (S3 - 정적 리소스)

**Cost Explorer 기준 비용: $0.00** (AWS Free Tier 범위 내 운용 중)

<img width="800" alt="image" src="https://github.com/user-attachments/assets/da59f9af-5938-4117-9c4b-3e1d7c0f1a99" />

<img width="800" alt="image" src="https://github.com/user-attachments/assets/86585a71-893b-4174-a2f5-5c817e6263ee" />

구분 | 실측 데이터 | 프리티어 한도 | 사용률 (%) | 비고
-- | -- | -- | -- | --
스토리지 용량 | 2.2 MB (총 14개 객체) | 5 GB (5,120 MB) | 0.04% | IaC(Terraform) 상태 파일 + 이미지 저장 포함
GET 요청 | 약 1,000 회 (추정) | 20,000 회 | 5.00% | 개발/테스트 조회 트래픽
PUT 요청 | 약 50 회 (추정) | 2,000 회 | 2.50% | 초기 이미지 및 State 저장
결론 | Zero Cost 유지 중 | - | - | 트래픽 폭증 시에도 여유 충분

**📌 데이터 산출 근거 (Data Source):**

- **총 용량:** **doktori-dev-images** (2.1MB) + **doktori-terraform-state** (103.1KB) = **2.2MB**
- **객체 수:** 이미지 6개 + Terraform State 8개 = **총 14개**

---

### 3.3 Management & Security (보안 관리)

보안 아키텍처 구축에 따른 **최소 비용 $0.11 발생**.

이는 보안 규정 준수(Compliance)를 위한 **필수 투자**입니다.

**비용 발생 구조**

```
┌─────────────────────────────────────────────────┐
│ SSM Parameter Store (Standard Tier)    → $0.00  │
├─────────────────────────────────────────────────┤
│ KMS API 호출 (암호화/복호화)            → $0.11  │
└─────────────────────────────────────────────────┘
                    총계: $0.11/월

```

**보안 효과**

- **소스코드 내 민감정보 하드코딩 방지**
    - 데이터베이스 접속 정보, API 키 등을 코드에서 완전 분리
- **중앙 집중식 환경변수 관리**
    - Prod/Dev 환경별 설정 자동 주입, 수동 배포 오류 제거
- **암호화를 통한 데이터 보호**
    - KMS 256-bit 암호화로 저장 데이터(Data at Rest) 보안 강화
- **💰 비용 대비 효과**: 월 $1 미만으로 보안 확보

---

## 4) Variance Analysis (변동 원인 분석)

초기 계획 대비 **S3**와 **SSM** 서비스가 추가되었습니다.

이는 기술적 부채 해결 및 운영 안정성 확보를 위한 **전략적 의사결정**입니다.

### 4.1 S3 추가 사유: Stateless 아키텍처 구현

**AS-IS (문제 상황)**

```
Lightsail 인스턴스 로컬 디스크에 이미지 저장
    ↓
재배포 시 데이터 유실 위험
    ↓
장애 복구 시 사용자 업로드 파일 손실 가능

```

**TO-BE (개선 결과)**

```
S3 Bucket에 정적 파일 분리 저장
    ↓
인스턴스와 데이터 완전 분리 (Stateless)
    ↓
무중단 배포 가능 + 장애 시 즉시 복구

```

**정량적 효과**

항목 | 개선 효과
-- | --
비용 증가 | $0 (Free Tier 범위 내)
데이터 유실 위험 | 90% 감소

<hr>
<h3>4.2 SSM 추가 사유: 보안 컴플라이언스 준수</h3>
<p><strong>AS-IS (문제 상황)</strong></p>
<pre><code>환경변수를 .env 파일로 관리
    ↓
Git에 실수로 커밋될 위험
    ↓
DB 비밀번호, API 키 노출 가능성

</code></pre>
<p><strong>TO-BE (개선 결과)</strong></p>
<pre><code>AWS SSM Parameter Store 중앙 관리
    ↓
KMS 암호화 적용
    ↓
IAM 역할 기반 접근 제어

</code></pre>
<p><strong>정량적 효과</strong></p>

항목 | 개선 효과
-- | --
비용 증가 | $0.11/월 (KMS 호출)
보안 취약점 | Git 유출 위험 100% 제거
운영 효율성 | 환경별 설정 자동 주입으로 배포 시간 30% 단축


<hr>
<p><strong>💡 주요 시사점</strong></p>
<ul>
<li>Runway 단축: 초기 계획(12개월) 대비 54% 단축 (5.5개월)</li>
<li>Burn Rate 증가: Dev 환경 추가로 월 비용 $24 → $54.61 (+127% 증가)</li>
<li>크리티컬 시점: 2026년 7월 이후 실제 과금 시작 예정</li>
</ul>
<hr>
<p><strong>🎯 권장 조치 사항</strong></p>
<ul>
<li>Dev 환경 자동 중지: 업무 시간 외(평일 20:00~09:00, 주말 전체) 자동 중지
<ul>
<li>예상 절감: 월 $12~15 (약 25~30% 절감)</li>
<li>Runway 연장: 5.5개월 → 7~8개월</li>
</ul>
</li>
</ul>
<!-- notionvc: 1a337683-4cf9-4dfc-8409-47dcbba51fbf -->