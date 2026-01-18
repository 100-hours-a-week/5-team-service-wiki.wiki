> 노션에 더 읽기 편하게 정리해두었으니, 자세한 내용은 링크를 참고해주세요 🙇🏻‍♀️ 

[Notion Link](https://www.notion.so/2e665db607aa8056bd18d05a7180e3a3?source=copy_link)


<br />

# **1. 배경 (Background)**

## 1.1 요약

공통 도메인이 다루는 핵심 범위는 다음과 같다.

- 공통 레이아웃 → 헤더, 네비게이션 바
- 공통 UI 패턴 → Modal
- 공통 데이터 패칭 규칙 → API 호출, 에러 처리
- 공통 목록 패턴 → 무한 스크롤
- 공통 입력 폼 처리

공통 도메인에서는 **여러 페이지에서 반복적으로 사용되는 UI·상호작용·네트워크 처리 로직을 일관된 규칙과 공용 컴포넌트로 제공**한다. 이를 통해 화면별 구현 편차를 줄이고, 유지보수성과 개발 속도를 높이고자 한다.

<br />

## 1.2 목표

공통 도메인의 목표는 다음과 같다.

- 사용자는 하단 네비게이션바를 통해 주요 섹션간 빠른 이동이 가능하다.
- 사용자는 모달을 통해 확인/경고 등 공통 인터랙션을 일관된 경험으로 수행할 수 있다.
- 사용자는 목록형 페이지에서 무한 스크롤을 통해 끊김 없이 컨텐츠를 탐색할 수 있다.
- 개발자는 통일된 규칙으로 API 호출과 응답을 처리할 수 있다.

위 목표를 달성하기 위해 공통 도메인은 페이지별로 **중복되기 쉬운 UI 패턴과 데이터 패칭 로직**(API 요청·응답)을 공통 컴포넌트와 규약으로 표준화한다. 이를 통해 화면 간 사용자 경험을 통일하고, 구현 방식의 편차로 발생하는 버그와 유지보수 비용을 줄인다. 또한 기능 확장 시, 동일한 방식으로 빠르게 적용할 수 있는 기반을 마련한다.

<br />


# **2. 목표가 아닌 것 (Non-goals)**

- **개별 도메인의 비지니스 로직**
    
    공통 도메인에서는 네비게이션, 모달, 입력 폼, 데이터 패칭 등 여러 페이지에서 재사용이 가능한 패턴과 규칙을 제공한다. 따라서 모임 참여 조건, 채팅방 생성 규칙 등 도메인 고유 정책 결정과 비지니스 로직은 각 도메인에서 정의한다.
    
- **컴포넌트 UI 디자인**
    
    네비게이션, 모달과 같은 공통 컴포넌트는 동작과 구조의 표준화에 집중하고, 디자인 관련 요소는 정의하지 않는다.
    
- **API 호출 엔드포인트**
    
    공통 도메인에서는 apiFetch와 TanStack Query를 사용한 호출 방식, 응답 파싱, 에러 표준화 등을 정의한다. 엔드포인트별 파라미터, 응답 DTO, 에러 코드 정의 등은 각 도메인의 API 명세서 및 하위 도메인 테크 스펙에서 정의한다.

<br />

# **3. 설계 및 기술 자료 (Architecture and Technical Documentation)**

## 3.1 모달

### 3.1.1 모달 컴포넌트 설명
<img width="305" height="182" alt="image" src="https://github.com/user-attachments/assets/9d60960b-f225-4dc2-b587-145457f0ae85" />

▲ Confirm Modal (취소/확인 버튼 2개)

<img width="305" height="182" alt="image" src="https://github.com/user-attachments/assets/741ff8b0-568e-4e3f-b1e7-cd4b521ee2be" />

▲ Alert Modal (확인 버튼 1개)

<img width="305" height="680" alt="image" src="https://github.com/user-attachments/assets/e69677fc-974c-46e1-9615-4a76b922c776" />


▲ 모달이 열린 페이지 예시

<br />


**📍 역할 및 목적**

- 사용자에게 중요한 행동 결정을 요구하는 상황에서 확인·취소 선택 흐름을 제공한다.
- 의도하지 않은 사용자 동작이 즉각 실행(오조작/이탈)되지 않도록하는 안전 장치의 역할을 한다.
- 경고·안내와 같은 메세지를 강조하여 사용자에게 효과적으로 전달할 수 있게 한다.
- 여러 페이지에서 반복적으로 사용되는 모달의 UI·동작을 공통화하여 일관된 UX를 제공한다.

**📍 적용 범위**

사용하는 모달의 종류는 Confirm, Alert 2가지가 존재하고, 각각이 사용되는 경우는 다음과 같다.

- **Confirm Modal**: 삭제, 탈퇴 등 사용자의 의사결정이 필요한 경우
    
    → 모임 신청 완료 후 돌아가기 or 나의 모임으로 이동
    
    → 로그인 안된 상태로 모임을 신청하는 경우 닫기 or 로그인 페이지로 이동
    
    → 모임 생성 중 뒤로가기를 누르는 경우 취소 or 확인
    
    → 모임장이 모임원을 강퇴 시키는 경우 취소 or 확인
    
    → 로그아웃/회원탈퇴를 하는 경우 취소 or 확인
    
    → 채팅 토론방(대기방)에서 나가는 경우 취소 or 확인
    
- **Alert Modal**: 정보 안내, 경고 메세지, 처리 결과 안내가 필요한 경우
    
    → 채팅 토론방 생성시 Ai 퀴즈 추천 일일 한도를 초과한 경우
    

### 3.1.2 모달 컴포넌트 설계

**📍 컴포넌트 구조**

- `ModalPortal` : createPortal로 모달을 루트에 렌더링 가능하게 해주는 컴포넌트
    
    ```tsx
    export type ModalPortalProps = {
    	children: React.ReactNode;
    }
    ```
    
- `BaseModal` : overlay, close 정책 등 공통 레이어를 제공하는 컴포넌트
    
    ```tsx
    export type BaseModalProps = {
    	children: React.ReactNode;
    	isOpen: boolean;
    	title: string;
    	description?: React.ReactNode;
    	onClose: () => void;
    	closeOnOverlayClick: boolean;
    }
    ```
    
- `AlertModal` : BaseModal을 기반으로 “확인” 단일 버튼 시나리오를 제공하는 모달
    
    ```tsx
    export type AlertModalProps = {
    	confirmText?: string; //default: 확인
    	onConfirm?: () => void | Promise<void>;
    }
    ```
    
- `ConfirmModal` : BaseModal을 기반으로 “취소/확인” 선택 시나리오를 제공하는 모달
    
    ```tsx
    export type ConfirmModalProps = {
    	cancleText?: string; //default: 취소
    	onCancle?: () => void | Promise<void>;
    	confirmText?: string; //default: 확인
    	onConfirm?: () => void | Promise<void>;
    }
    ```
    

**📍 닫힘 정책**

공통 원칙: 모달의 닫힘은 `onClose` 호출을 통해 처리한다.

- Alert Modal: confirm 버튼 클릭, overlay(배경) 클릭
- Confirm Modal: cancle 버튼 클릭, overlay(배경) 클릭, confirm 버튼 클릭 및 비동기 작업 실행

**📍 비동기 처리**

`onConfirm`이 Promise를 반환하는 비동기 작업인 경우, 처리 상태에 따른 UI/동작 정책은 다음과 같다.

- 처리 중:  `confirm` 버튼 비활성화 (재클릭 방지) + 로딩 상태 표시
- 처리 성공: 작업 완료 후 모달 자동 닫힘
- 처리 실패: 모달 자동 닫힘 + 실패 사유를 토스트 메세지로 노출

<br />

## 3.2 입력 폼 처리 React Hook Form

### 3.2.1 입력 폼 컴포넌트 설명

**📍 역할 및 목적**

- 여러 화면에서 반복되는 입력 UI를 공통 컴포넌트로 제공하여 폼 UX를 일관성 있게 제공한다.
- react-hook-form 기반으로 검증·에러 메세지·제출 상태 처리 규칙을 표준화한다.
- 입력 필드 수가 많은 화면에서 폼 처리의 복잡도를 줄이고 유지보수를 쉽게 한다.

**📍 적용 범위**

입력 필드 수의 많고 적음의 분류 기준은 전체 입력 필드 수가 7개 이상인지 여부로 정의했다.

- **입력 필드 수가 많은 폼**: 모임 생성(10+), 채팅방 생성(9)
- **입력 필드 수가 적은 폼**: 독후감 제출(1), 후기 작성(4)

### 3.2.2 입력 폼 컴포넌트 설계

**📍 컴포넌트 구조**

- FormProvider: 폼 하위 컴포넌트들이 useFromContext()를 사용할 수 있도록 context 제공
    
    ```tsx
    export type FormProviderProps = {
    	methods: UseFormReturn<TFieldValues>;
    	onSubmit: SubmitHandler<TFieldValues>;
      children: React.ReactNode;
    }
    ```
    
- FieldWrapper: label, required, helper text 등 필드 공통 레이아웃을 표준화하는 컴포넌트
    
    ```tsx
    export type FieldWrapperProps = {
    	children: React.ReactNode;
    	label?: string;
    	required?: boolean;
    	helperText?: string;
    	errorMessage?: string;
    }
    ```
    
- TextField: 단순 텍스트 입력을 위한 필드 컴포넌트, register 기반 연결
- TextAreaField: 긴 텍스트 입력을 위한 필드 컴포넌트, register 기반 연결
- SelectField: 선택형 입력을 위한 필드 컴포넌트, controller 기반 연결
- DateTimeField: 날짜/시간 입력을 위한 필드 컴포넌트, controller 기반 연결

폼 구현은 세부 입력 필드 컴포넌트의 조합하는 구조를 따른다. 각 페이지에서 `useForm()` 으로 폼 인스턴스를 생성하고, 생성한 methods 를 `FormProvider`로 전달하여 하위 컴포넌트에 폼 context를 제공한다. 이후 페이지 요구 사항에 맞춰 `TextField`, `TextAreaField` 등 필드 컴포넌트를 조합해 폼을 구성하며, 각 필드는 `useFormContext()` 를 통해 동일한 폼 상태를 공유하게 된다.

이를 통해 **폼이 여러 컴포넌트로 분리되더라도 한 개의 폼 상태로 일관되게 관리**할 수 있다.

```tsx
<FormProvider methods={methods} onSubmit={onSubmit}>
	<TextField />
	<TextField />
	<SelectField />
	<TextAreaField />
</FormProvider>
```

> App Router 기준으로 폼을 사용하는 컴포넌트는 브라우저 이벤트 및 상태를 다루기 때문에 클라이언트 컴포넌트로 작성해야한다. 따라서 파일 최상단에 `“use client”` 명시가 필요하다.

**📍 입력 폼 상태 관리**

폼의 상태는 React Hook Form의 `useForm()`을 사용하여 methods 객체로 단일화한다. 각 필드의 상태(입력값·검증·에러·제출 등)는 methods와 `useFormContext()`를 통해 관리한다.

```tsx
const methods = useForm<FormValues>({
	resolver: zodResolver(schema),
	mode: "onSubmit",
	defaultValues: {...},
});
```

**📍 검증 및 에러 메세지 정책**

유효성 검증은 **Zod 스키마 기반**으로 수행한다. zodResolver 를 사용하여 React Hook Form과 연결하고, 폼 제출 시 스키마 검증을 통과한 경우만 실제 제출 API 요청이 나가도록 설정한다.

필드별 검증 규칙은 각 페이지의 schema에 정의한다. 

```tsx
import { z } from "zod";

const meetingSchema = z.object({
	title: z.string().min(2, "모임명은 2자 이상 필수 입력 해야합니다").max(30, "모임은 30자 이내로 입력 해야합니다."),
	description: z.string().min(2, "모임명은 2자 이상 필수 입력 해야합니다.").max(30, "모임은 30자 이내로 입력 해야합니다.")
});
```

에러 메세지의 위치 및 형식은 FieldWrapper 컴포넌트에서 공통 적용한다.

- **공통 적용**: 입력 필드 하단에 1줄로 표시
    
    <img width="350" height="100" alt="image" src="https://github.com/user-attachments/assets/033e4d6c-c292-4c7b-be20-b533931a5a92" />
    
- **우선 순위**: 에러가 발생한 경우 helperText 보다 errorMessage를 우선 노출

제출 시 유효성 검증에 통과하지 못하면 사용자가 문제를 바로 인지할 수 있도록 **첫 번째 에러 필드로 자동 스크롤 이동**을 발생시킨다. 입력 필드 수가 많은 폼에서는 해당 스크롤 이동을 기본 적용하며, 필드수가 적은 폼은 UI 구성에 따라 선택적으로 적용한다.

**📍 제출 및 상태 처리 정책**

폼 제출 흐름은 다음과 같이 진행된다.

1. 사용자가 `onSubmit()` 을 트리거한다.
2. React Hook Form이 Zod 스키마로 유효성 검증을 수행한다.
3. 검증 실패 시 필드 별 에러 메세지를 노출시키고, 첫 에러 필드로 스크롤 이동한다.
    
    이 경우 API 요청을 보내지 않는다.
    
4. 검증 성공 시에만 실제 API 요청(비동기)을 수행한다.

**📍 비동기 처리**

API 요청에 따라 비동기 작업이 수행되는 경우, `isSubmitting` 상태에 따른 UI/동작 정책은 다음과 같다.

- 처리 중:  `confirm` 버튼 비활성화 (재클릭 방지) + 로딩 상태 표시
- 처리 성공: 작업 완료 후 정책에 따라 페이지 이동 (ex. 모임 생성 완료 → 나의 모임 페이지 이동)
- 처리 실패: 실패 사유를 토스트 메세지로 노출 + 현재 페이지 유지

<br />

## 3.3 하단 네비게이션바

<img width="450" height="110" alt="image" src="https://github.com/user-attachments/assets/2597aefd-80df-4c61-afe1-77aed1baf63b" />

▲ V3 기준 하단 네비게이션바 와이어프레임

### 3.3.1 하단 네비게이션바 설명

**📍 역할 및 목적**

- 사용자가 주요 페이지(관심모임/나의모임/홈/채팅토론/마이페이지)으로 빠르게 이동할 수 있도록 한다.
- 페이지 전환 시 하단 네비게이션을 유지하여 현재 위치 인지를 돕는다.
- 모바일 환경에서 한 손 조작을 고려하여 주요 이동 페이지를 화면 하단에 고정한다.

**📍 적용 범위**

- **적용**: 하단 네비게이션바로 이동 가능한 최상위 섹션 페이지, 읽기/탐색 중심 페이지
    
    → 관심 모임 목록, 나의 모임 목록, 독서 모임 목록(메인), 채팅 토론 목록, 마이 페이지
    
- **미적용**: 입력·작성·제출 등 작업 중심 페이지, 집중·완료가 중요한 플로우 중심 페이지
    
    → 로그인, 온보딩, 모임 상세 조회, 모임 생성, 후기 작성, 프로필 수정, 후기 조회, 토론방 생성, 채팅 토론방 
    

### 3.3.2 하단 네비게이션바 컴포넌트 설계

**📍 레이아웃 정책**

**Route Groups** 기반으로 레이아웃을 분리한다.

- BottomNav가 필요한 페이지: (with-nav) 하위로 배치
- BottomNav가 필요 없는 페이지: (no-nav) 하위로 배치


**Page Groups**

URL 경로에 영향을 주지 않으면서 경로를 그룹화 하는 방법으로 폴더 이름을 괄호로 묶어 생성한다.

주로 다음과 같은 목적으로 사용된다.

- 레이아웃 분리: Page Group 별로 적용하는 레이아웃 분리
- 구조 정리: 도메인/기능별로 라우트를 묶어 폴더를 깔끔하게 관리
- 같은 URL prefix여도 서로 다른 UI 프레임 적용

**🔽 프로젝트 파일 구조**

```
**src/app**
├── (with-nav)
│		└── layout.tsx 
│		└── BottomNav.tsx 
│		└── page.tsx # / 모임 목록 조회 (메인)
│		└── **my-meetings** 
│		│		└── page.tsx # /my-meetings 나의 모임 목록 조회
│		└── **bookmarks** 
│		│		└── page.tsx # /bookmarks 관심 모임 목록
│		└── **chats**
│		│		└── page.tsx # /chats 채팅 토론 목록 조회 
│		└── **my**
│				└── page.tsx # /my 마이페이지
│				└── **reviews**
│						└── page.tsx # /my/reviews 나의 후기 목록 조회 
└── (no-nav)
		└── **login**   
		│		└── page.tsx # /login 로그인
		└── **onboarding**   
		│		└── page.tsx # /onboarding 온보딩
		│		└── [step]
		│				└── page.tsx 	# /onboarding/:step 단계별 온보딩 설문 	
		└── **meetings**
		│		└── [meetingId] 
		│				└── page.tsx # /meetings/:meetingId 모임 상세 조회
		└── **my-meetings**
		│		└── [meetingId] 
		│				└── page.tsx # /my-meetings/:meetingId 나의 모임 관리
		└── **chats**
		│		└── [roomId]
		│				└── waiting
		│				│		└── page.tsx # /chats/:roomId/waiting 채팅 토론 대기방
		│				└── debate
		│						└── page.tsx # /chats/:roomId/debate 채팅 토론방
		└── **my**
				└── **edit**
				│		└── page.tsx # /my/edit 프로필 수정
				└── **reviews**
						└── [reviewId]
								└── page.tsx # /my/reviews/:reviewId 나의 후기 상세 조회			
```

**📍 라우팅 방식**

BottomNav의 각 탭은 Next.js의 `<Link />` 컴포넌트를 사용해 페이지 이동을 수행한다.

```jsx
<Link href="/my-meetings">나의 모임</Link>
```

1. 사용자가 BottomNav의 탭을 클릭한다.
2. `<Link href=”…”>` 가 지정한 경로로 Client-Side Navigation(Soft Navigation)이 수행된다.
3. Next.js는 가능한 경우 prefetch된 리소스를 활용하여 빠르게 화면을 전환한다.
4. 이동 대상 페이지가 같은 Route Group 내부라면 레이아웃은 유지되고, 페이지만 갱신된다.


**📍 활성 탭 계산**

현재 선택된(위치하는) 탭의 경우 URL을 기준으로 계산한다. 즉 탭의 선택 상태는 라우터의 상태에 의해 결정된다.

ex. `/my-meeting` → 나의 모임 탭,  `/my` → 마이페이지 탭

<br />

## 3.4 API 호출

### 3.4.1 API 호출 설명

**📍 역할 및 목적**

- API 호출 로직을 UI 레이어에서 분리하여 API 호출과 UI 간의 관심사를 분리한다.
- apiFetch 유틸 함수 사용을 통해 요청/응답 파싱 및 에러 변환 규칙으로 표준화한다.
- Tanstack Query 사용을 통해 서버 상태를 일관된 규칙으로 관리한다.
- Query Key, 캐시 무효화, 재요청 정책을 공통 규칙으로 정의하여 불필요한 중복 요청을 줄이고, 데이터의 최신성을 유지한다.
- 반복되는 목록 조회 패턴에서 useInfiniteQuery 기반의 무한 스크롤을 구현한다.

**📍 적용 범위**

- 조회(Read)
    - 목록, 상세 등 서버 데이터 조회가 필요한 모든 페이지
    
    → 전체 모임 목록, 나의 모임 목록, 관심 모임 목록, 채팅방 목록, 모임 상세, 후기 목록, 후기 상세
    
- 작성/변경(Write)
    - 생성, 수정, 삭제 등 서버 상태 변경이 발생하는 모든 페이지
    
    → 모임 생성·수정·삭제, 채팅방 생성, 독후감 제출, 후기 생성·수정·삭제, 북마크

### 3.4.2 API 호출 방식

**📍 API 호출 원칙**

- 페이지 및 컴포넌트 내부에서는 fetch를 직접 호출하지 않는다.
- 도메인별 API 함수는 apiFetch만 호출한다.
    - 경로: `src/services/api/*` (ex. src/services/api/meetings)
- 도메인별 Query Hook은 API 함수를 `queryFn/mutationFn`으로 호출한다.
    - 경로: `src/queries/*` (ex. src/queries/meetings)

**📍 역할 분리**

1. **apiFetch 유틸 함수**
    
    fetch 함수를 통한 네트워크 요청을 수행하고 응답에 대한 파싱, 에러 표준화를 담당한다.
    
    클라이언트·서버 컴포넌트 어디서든 호출 가능하지만, 특성에 맞춰 별도의 apiFetch를 사용한다.
    
    - `apiFetch.client.ts`: 브라우저 환경 기본값 (ex. credentials/include)
    - `apiFetch.server.ts`: 서버 환경 기본값 (ex. 쿠키/헤더 전달 지원)
    
    ```tsx
    export type ApiError = {
    	status: number;
    	code: string;
    	message: string;
    }
    
    export async function apiFetch<T>(path: string, options?: ReqeustInit): Promise<T> {
    	const res = await fetch(path, ...options,
    		headers: {
    			"Content-Type": "application/json",
    			...(options.header ?? {}),
    		},
    	);
    	
    	if(res.status === 204) return null as T;
    	
    	const data = await res.json().catch(() => null);
    	
    	if(!res.ok) { //...에러 처리 로직 }
    	
    	return (data?.data) as T;
    }
    ```
    
2. **도메인별 API 함수** `src/services/api/*` 
    
    1번의 apiFetch 함수를 사용하여 엔드포인트별 호출을 정의하고 HTTP 세부사항을 캡슐화한다.
    
    ```tsx
    // src/services/api/meeting.ts
    import { apiFetch } from "@/services/http/apiFetch.client";
    
    export function getMeetingDetail(meetingId: string) {
    	return apiFetch<{ id: string, title: string }>(`/meetings/${meetingId}`, { method: "GET" });
    }
    ```
    
3. **Query Hook - TanStack Query** `src/queries/*`
    
    API 호출에 대한 로딩·에러·성공 상태를 관리하고 캐시 및 재시도 정책을 관리한다.
    
    ```tsx
    // src/queries/meetings.ts
    import { useQuery } from "@tanstack/react-query";
    import { getMeetingDetail } from "@/services/api/meetings";
    
    export function useMeetingDetailQuery(meetingId: string) {
    	return useQuery({
    		queryKey: ["meetings", "detail", meetingId],
    		queryFn: () => getMeetingDetail(meetingId),
    		enabled: !!meetingId,
    	});
    }
    ```
    

**📍 API 호출 시나리오 별 사용 전략**

<img width="350" height="450" alt="image" src="https://github.com/user-attachments/assets/8610237c-5b34-4b99-94b5-425db8e21c66" />


**시나리오 1. 클라이언트 컴포넌트에서 API 호출**

UI(Client Component) → Query Hook → 도메인 API 함수 → apiFetch → BE

- UI는 useQuery, useMutation을 직접 쓰지 않고 `src/queries/*`에서 제공하는 도메인 훅 사용

**시나리오 2. 클라이언트 사이드에서 Server Action 호출 → Server Action 내부에서 BE 호출**

UI(Client Component) → Server Action → 도메인 APi 함수 → apiFetch → BE

- Server Action 호출 자체는 함수 실행이므로 보통 Tanstack Query로 감싸지 않음

**시나리오 3. 서버 컴포넌트에서 API 호출**

Server Component → 도메인 APi 함수 → apiFetch → BE

- 서버 컴포넌트에서의 API 호출은 TanStack Query를 사용하지 않음
- 서버에서 사용자 인증이 필요한 API를 호출한 경우, 요청 컨텍스트의 쿠키/헤더를 명시적으로 전달

### 3.5.2 응답 처리

apiFetch는 모든 요청에 대해 다음을 표준화한다.

- `res.ok === true` 인 경우
    - 응답 body가 있는 경우 res.json() 을 통해 파싱하여 data 필드만 반환한다.
    - 204 No Content 인 경우 null을 반환한다.
- `res.ok === false` 인 경우
    - 응답 body를 파싱하여 에러 코드, 메세지를 추출한다.

**📍 공통 응답 포맷**

```tsx
{
  "code": "OK",
  "message": "요청이 성공적으로 처리되었습니다.",
  "**data**": {
    "book": {...},
    "bookReport": {...}
  }
}
```

- code: 서버 응답 코드
- message: 추가 응답 메세지
- data: 실제 payload

### 3.5.3 에러 처리

클라이언트의 모든 API 에러는 아래 형태로 표준화한다.

```tsx
{
    "code" : "AUTH_UNAUTHORIZED",
    "message" : "인증이 필요합니다."
}
```

```tsx
export type ApiError = {
	status: number; //응답 상태 코드
	code: string; //서버 응답 코드 ex. "AUTH_UNAUTHORIZED"
	message: string: //추가 응답 메세지 ex. "인증이 필요합니다." 
}
```

**📍 에러 분류**

에러는 HTTP status 기준으로 아래와 같이 분류한다.

- **인증/인가**
    - `401 Unauthorized` : 인증 정보 없음
    - `403 Forbidden` : 권한 없음
- **요청 오류** (클라이언트 입력/상태 문제)
    - `400 Bad Request` : 요청 파라미터 및 본문 오류
    - `404 Not Found` : 요청 리소스 없음
    - `409 Conflict` : 서버 상태와 충돌
    - `422 Unprocessable Entity` : 의미적으로 유효하지 않은 요청
- **서버 오류**
    - `500 Internal Server Error` : 서버 내부 오류
- **네트워크 오류**
    - 연결 실패: 네트워크 끊어짐, 서버 도달 불가
    - Timeout: 일정 시간 내에 응답이 오지 않음
    - CORS: 브라우저 정책상 차단

**📍 Query Key 규칙**

TanStack Query의 캐시는 Query Key 기준으로 구분된다. 동일한 Key를 사용하는 요청은 동일한 캐시를 공유한다. 따라서 Key 설계는 데이터 일관성과 캐시 효율에 직접적인 영향을 준다.

- Query Key는 도메인 / 리소스 / 식별자 / 파라미터 순으로 구성한다.
    - 모임 목록: [ ”meetings”, “list”, filterKey ]
    - 모임 상세: [ ”meetings”, “detail”, meetingId ]
    - 사용자 프로필: [ “my”, “profile” ]

**✚ Query Key Factory**

오타 방지 및 규칙 강화를 위해 도메인 별로 Key 생성 함수를 제공한다.

- **오타 방지**: `"meeting"` vs `"meetings"`, `"details"` vs `"detail"` 등 문자열 실수 제거
- **규칙 강제**: 도메인/리소스/식별자/파라미터 구조를 일관되게 유지
- **무효화 편의**: `all` 키를 통해 도메인 단위 invalidate가 가능
- **타입 안정성**: `as const`를 사용해 key를 리터럴 타입으로 고정하여 안정적인 사용 보장

```tsx
export const meetingsKeys {
	all: ["meetings"] as const,
  list: (filterKey: string) => ["meetings", "list", filterKey] as const,
  detail: (meetingId: string) => ["meetings", "detail", meetingId] as const,
}

// 사용
useQuery({
	queryKey: meetingsKeys.detail(meetingId),
	queryFn: () => getMeetingDetail(meetingId),
});
```

**📍 Mutation 및 캐시 정책**

Mutation 쓰기 작업은 서버 상태를 변경하므로, 요청 ↔ 응답 성공 후 클라이언 캐시를 갱신해야한다.

- Muatation 성공 시, 관련 Query를 무효화 시켜서 서버에서 최신 데이터를 새로 받아오도록 한다.
- 무효화의 범위는 최대한 좁게 설정한다.
    
    무효화의 범위가 불필요하게 넓은 경우 네트워크 요청이 증가하기 때문
    
    ex. 모임 생성·수정·삭제 작업
    
    → 모임 목록 최신화 meetingsKeys.list(filterKey)
    
    → 모임 상세 최신화 meetingsKeys.detail(meetingId)
    

**📍 무한 스크롤 연동**

목록형 페이지에서는 `useInfiniteQuery` 사용하여 무한 스크롤을 구현한다. 

- 목록 조회: `useInfiniteQuery`
- 스크롤 트리거: `IntersectionObserver` 사용
- 다음 페이지 요청 조건:
    - `hasNextPage === true`
    - `isFetchingNextPage === false`
    

무한 스크롤이 사용되는 페이지는 다음과 같다.

- 전체 모임 목록 조회 페이지 (메인 페이지)
- 관심 목임 목록 조회 페이지
- 채팅방 목록 조회 페이지
- 후기 목록 조회 페이지