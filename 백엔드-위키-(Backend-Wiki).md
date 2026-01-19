# 프로젝트 이름 Backend Wiki

### [서비스 바로가기](여기에_서비스_URL_삽입)
[Backend Repository](여기에_백엔드_레포_URL_삽입)

<br />

## 목차
> - [개발 일정](#개발-일정)
> - [컨벤션 룰](#컨벤션-룰)
>   - [1. 코드 스타일 가이드](#1-코드-스타일-가이드)
>   - [2. CheckStyle 설정](#2-checkstyle-설정)
>   - [3. 커밋 메시지 컨벤션](#3-커밋-메시지-컨벤션)
>   - [4. 코드 리뷰 운영 규칙](#4-코드-리뷰-운영-규칙)
> - [트러블 슈팅](#트러블-슈팅)
> - [ERD](#ERD)
> - [API](#API)
> - [기술 검토 및 선정](#기술-검토-및-선정)
> - [테크 스펙](#테크-스펙)
> - [배포 환경 및 CI/CD 파이프라인](#배포-환경-및-CI/CD-파이프라인)
> - [코드 품질 관리 도구](#코드-품질-관리-도구)

<br />

## 개발 일정
| 기간 | 주요 작업 |
|------|-------------|
| MM/DD ~ | 작업 내용 작성 |

<br />

## 컨벤션 룰

### 1. 코드 스타일 가이드
1) EditorConfig 설정

설정 항목 | 값 | 설명
-- | -- | --
charset | utf-8 | 파일 인코딩
end_of_line | lf | OS 상관없이 LF 통일
indent_size | 4 | Java 기본 4칸
continuation_indent_size | 8 | 줄바꿈 이어쓰기 들여쓰기
insert_final_newline | true | 파일 끝 줄바꿈 강제
trim_trailing_whitespace | true | 라인 끝 공백 제거
max_line_length | 120 | 한 줄 최대 길이
<br>

2) 기본 코드 룰

- 들여쓰기: 4 spaces
- 최대 라인 길이: 120
- 제어문(if/for/while): 중괄호 {} 생략 금지
- DI: 생성자 주입 사용 (@RequiredArgsConstructor + final)
- 로깅: log.info/debug/error 사용, System.out.println 금지

### 2. CheckStyle 설정

항목 | 규칙
-- | --
클래스명 | PascalCase (예: UserService, AuthController)
인터페이스명 | PascalCase, 접두어 I 금지
테스트 클래스명 | {Target}Test
변수명/메서드명 | camelCase (예: findByEmail, userId)
Boolean 변수명 | isXxx / hasXxx / canXxx 권장
상수명 | UPPER_SNAKE_CASE (예: MAX_RETRY_COUNT)
패키지명 | 소문자만, 단어 구분은 . (예: com.team.app.user.api)
줄 바꿈 | 메서드/클래스 사이 1줄 공백 권장
최대 라인 길이 | 120
제어문 블록 {} | 항상 사용 (한 줄 if 금지)
연산자 배치 | 연산자는 줄 끝에 두지 않음(가독성 우선)
주석 스타일 | “무엇”보다 “왜”를 설명
예외 처리 | 의미 없는 catch (Exception) 지양
로깅 | 개인정보/토큰/비밀번호 로깅 금지
Lombok | @Data 지양(특히 Entity/Domain), 필요한 조합만 사용

### 3. 커밋 메시지 컨벤션
커밋 메시지는 type: 제목 (#이슈번호) 형식을 따릅니다.

1) 제목 규칙
- 제목 끝에 마침표(.) 금지
- 제목은 최소 5자 이상
- 전체 헤더(첫 줄)는 72자 이하 권장
- 가능하면 동사로 시작 (추가/수정/개선/삭제/리팩터 등)

2) 타입 정의

타입 | 설명
-- | --
feat | 기능 추가 (API/비즈니스 로직/도메인 기능)
fix | 버그 수정
refactor | 리팩토링(기능 동일, 구조 개선)
test | 테스트 추가/수정
docs | 문서 수정(README/노션/주석)
style | 포맷/컨벤션 수정(로직 변경 없음)
chore | 설정/빌드/의존성/잡무(gradle, yml 등)
content | 시드/리소스 파일 변경(선택)


3) 커밋 메시지 형식
```text
type: 제목 (#이슈번호)

본문 (선택)
- 변경 이유/배경
- 주요 변경점
- 주의 사항(마이그레이션/호환성)
```

4) 커밋 예시
```text
feat: 카카오 로그인 콜백 처리 추가 (#123)

- OAuth2 성공 핸들러 구현
- refresh token을 HttpOnly 쿠키로 설정
- access token 발급 로직 추가
```
```text
fix: 토큰 재발급 시 만료 시간 계산 오류 수정 (#128)

- refresh token 만료 시간 계산 로직 수정
- 만료 임박 케이스 테스트 추가
```
```text
refactor: 게시글 조회 서비스 책임 분리 (#210)

- 조회/조회수 증가 로직 분리
- 트랜잭션 범위 조정
- 메서드/클래스 네이밍 정리
```
```text
chore: Checkstyle 및 EditorConfig 설정 적용 (#12)

- 라인 길이 120 적용
- import 정렬 규칙 추가
- 탭 사용 금지 규칙 반영
```
### 4. 코드 리뷰 운영 규칙

> 목표: **2주 MVP** 기간 동안 빠르게 기능을 구현하되, **치명적인 실수(보안/데이터 정합성/배포 사고)** 는 최소화합니다.

<br />

#### 4.1 브랜치 역할

- **main**
  - 배포/시연 가능한 **안정 버전**
  - **직접 push 금지**, PR로만 반영
- **develop**
  - 기능 통합 브랜치(다음 배포 후보)
  - 일반 작업 PR의 **기본 타겟**

<br />

#### 4.2 기본 작업 흐름 (권장)

1. 작업 브랜치 생성  
   - `feature/<키워드>` / `fix/<키워드>` / `refactor/<키워드>` / `chore/<키워드>`
2. PR 생성: **작업 브랜치 → develop**
3. 리뷰/수정 후 **Squash merge**로 develop에 머지
4. 릴리즈 시점에 PR 생성: **develop → main**
   - 릴리즈 PR은 별도 체크리스트로 운영

<br />

#### 4.3 PR 생성 규칙

- **PR 1개 = 1목적**
  - 기능 + 리팩토링 + 포맷을 한 PR에 섞지 않습니다.
- **PR 크기 권장**
  - 변경 라인 수가 과도하면(권장: 약 300줄 이상) PR을 쪼갭니다.
- PR 템플릿 작성 최소 기준
  - **요약(What/Why)** 필수
  - **테스트 방법(How to Test)** 필수(한 줄이라도 작성)

<br />

#### 4.4 승인(Approval) 기준

##### A) 작업 PR (작업 브랜치 → develop)

- 기본: **1명 승인 후 머지**
- 아래 “고위험 변경”은 **2명 모두 확인 후 머지**

**고위험 변경(2명 확인 필수)**
- 인증/인가/권한(JWT, 세션, Security 설정)
- DB 스키마 변경/마이그레이션(DDL, 인덱스, 컬럼 추가/변경)
- 트랜잭션/동시성/정합성(중복 방지, 멱등성, 락)
- 외부 연동의 핵심 플로우(로그인, 알림, 결제 등)
- 운영 설정 변경(환경변수, 시크릿, CORS, 보안 헤더)
- 배포/인프라 관련 파일(Docker, 배포 스크립트)

##### B) 릴리즈 PR (develop → main)

- **2명 모두 확인 후 머지**
- 체크리스트(최소)
  - [ ] CI(빌드/테스트) 통과
  - [ ] 핵심 플로우 스모크 테스트 완료
  - [ ] DB 변경 시 적용/롤백 계획 확인
  - [ ] 환경변수/시크릿 변경 여부 확인

<br />

#### 4.5 머지 방식(Merge Strategy)

- 기본: **Squash merge 고정**
  - 커밋 히스토리를 단순화하고, PR 단위로 변경을 추적합니다.
- PR 제목은 커밋 메시지 규칙을 따릅니다.
  - 예: `feat: 카카오 로그인 콜백 처리`

<br />

#### 4.6 리뷰 응답 규칙(속도)

- PR 상태 표기
  - `[WIP]` : 리뷰 요청 아님(진행 중)
  - `[READY]` : 리뷰 요청
- READY PR은 가능한 **당일 1차 피드백**을 남깁니다.
  - “방향 OK + 수정 1~2개” 수준의 빠른 피드백을 우선합니다.

<br />

#### 4.7 리뷰 코멘트 룰(명확한 의사소통)

코멘트는 아래 태그로 의도를 구분합니다.

- `[must]` : 머지 전 반드시 수정
- `[should]` : 가능하면 수정(이번 PR이 아니어도 됨)
- `[nit]` : 사소한 제안(취향/스타일), **머지를 막지 않음**
- `[q]` : 질문(의도/근거 확인)

<br />

#### 4.8 긴급 수정(Hotfix) 규칙

- 원칙: `fix/<키워드>` 브랜치로 작업 후 **develop에 먼저 반영**
- main에 즉시 반영이 필요한 경우
  1. `hotfix/<키워드>` 브랜치 생성
  2. PR: **hotfix → main** (최소 빌드 확인 후 머지)
  3. PR: **main → develop 역머지(sync)** 필수  
     - develop과 main의 내용이 어긋나는 것을 방지합니다.

<br />

#### 4.9 브랜치 보호(권장 설정)

- **main**
  - PR 필수
  - (가능하면) 승인 2명
  - CI 통과 필수
- **develop**
  - PR 필수
  - 승인 1명
  - (가능하면) CI 통과 필수




<br />

## ERD
- [ERD 다이어그램](https://www.erdcloud.com/d/r4Z6Ryjou2Qb2GPH2)
- [테이블 정의서](https://boatneck-parent-637.notion.site/2df65db607aa8022ae73d734a8b48f4d?source=copy_link)

<br />

## API
- [API 명세서](https://docs.google.com/spreadsheets/d/1cnS_QCVJoRe6UooJ0VIt2gO441mxl1cPYNdnPD8476c/edit?gid=1878554884#gid=1878554884)

<br />

## 기술 검토 및 선정
- [기술 검토 및 선정](https://boatneck-parent-637.notion.site/v2-2e865db607aa802c9bb4e49122a7fc59?source=copy_link)

<br />

## 테크 스펙
- [테크 스펙](https://boatneck-parent-637.notion.site/4-2e865db607aa80658438eddc58e7e7da?source=copy_link)




## 배포 환경 및 CI/CD 파이프라인
> 관련 구성 및 파이프라인 설명 작성

<br />

## 코드 품질 관리 도구
> 예시 <br>

| 도구 | 역할 | 목적 |
|------|-------------|-------------|
| .editorconfig |  |  |
| Checkstyle |  |  |
| JaCoCo |  |  |
| Java Test Fixtures |  |  |
| SonarQube |  |  |