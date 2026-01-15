# Auth + Profile 도메인 테크 스펙(Authentication & Authorization)
## 배경(Background)

### 프로젝트 목표(Objective)
- 사용자가 서비스 진입 시 로그인/회원가입(OAuth) 과정을 빠르고 안정적으로 완료할 수 있도록 하여 메인기능으로의 진입 장벽을 최소화한다.
- 인증 상태를 일관되게 관리하여 보안성, UX 안정성, 개발 생산성을 동시에 확보한다.
- OAuth 인증 이후 필수 사용자 정보를 빠르고 명확하게 수집하여 서비스의 핵심 기능 사용이 가능한 상태로 전환된다.
- 회원가입 과정에서 발생할 수 있는 이탈을 최소화하기 위해 단일 화면 기반, 명확한 유효성 검증, 실패 복구 가능한 플로우를 제공한다.

### 핵심 결과(Key Results)
- KR1 : 로그인 페이지 진입 → 인증 완료까지 평균 소요시간 20% 단축
- KR2: OAuth 로그인 실패율 5% 이하 유지
- KR3: 인증 관련 공통 로직 재사용률 80% 이상 확보(Hook, Store 기준)
- KR4: OAuth 로그인(PENDING) → 프로필 설정 완료까지 평균 완료율 90% 이상
- KR5: 프로필 입력 유효성 오류 발생 시 사용자 즉시 인지율 100%

### 문제정의(Problem)

- 인증 로직 분석 문제
    - 로그인, 토큰 저장, 사용자 정보 조회 로직이 여러 컴포넌트에 흩어질 경우 유지보수 비용 증가
- 인증 상태 불명확
    - 새로고침 또는 직접 URL 접근 시 로그인 여부 판별이 늦어 UX 저하 가능
- OAuth 예외 케이스 다수
    - 인증 취소, 코드 만료, 서버 오류 등 다양한 실패 시나리오 존재
- 인가 처리의 복잡성
    - 비로그인 사용자 접근 제한이 필요한 페이지가 다수 존재
- OAuth 인증만으로는 서비스 이용 불가
    - 닉네임, 신체 정보 등 서비스 핵심 도메인에 필요한 정보가 누락됨.
- 프로필 입력 단계에서 이탈 가능성
    - 입력 항목 과다
    - 실패 시 어디서 잘못됐는지 인지하기 어려움.

## 목표가 아닌 것(Non- goals)

- **ID / Password 기반 로그인 기능** : 본 프로젝트는 OAuth 기반 인증 흐름을 전제로 설계되었다. 자체 계정 생성, 비밀번호 암호화 및 재설정 플로우는 보안 정책 및 설계 범위가 커지므로 이번 범위에서는 제외한다.
- **다중 OAuth Provider(구글, 네이버 등) 지원** : 향후 확장 가능성을 고려한 구조는 설계에 반영하되, 실제 구현 범위는 단인 OAuth Provider로 제한한다.
- 계정 연동/해제 및 계정 병합 기능 : 서로 다른 인증 수단 간 계정 병합, 연동 해제 로직은 사용자 데이터 정합성과 보안이슈가 복잡하게 얽혀있어 후속 과제로 분리한다.
- **프로필 다중 수정 플로우 :** 마이페이지에서의 프로필 수정은 별도 도메인으로 분리
- **소셜 프로필 자동 완성 :** OAuth Provider에서 제공하는 정보 자동 매핑은 이번 범위에서 제외
- **프로필 공개 범위 설정:** 공개/비공개, 차단 등은 후속 과제로 분리


## 설계 및 기술 자료 (Architecture and Technical Documentation)

### 아키텍처 개요(Architecture Overview)
- 프레임워크/라우팅
    - Next.js 16(App Router) 기반으로 인증 관련 페이지를 구성한다.
    - App Router의 Layout 계층을 활용하여 인증이 필요한 영역과 비로그인 접근 가능 영역을 명확히 분리한다.
    - 인증 상태에 따른 서버/클라이언트 공통 리다이렉트 기준을 유지한다.
    - `/profile/setup`은 OAuth 인증 이후에만 접근 가능
    - 인증되지 않은 사용자는 접근 불가

- 언어(Language)
    - TypeScript 5.x 를 사용하여 인증상태, 사용자 정보, API 응답 타입을 명확히 정의한다.
    - 인증 로직에서 발생할 수 있는 상태 불일치 및 런타임 오류를 최소화하기 위해 모든 인증 관련 데이터는 명시적인 타입을 갖도록 설계한다.
- 클라이언트 상태 관리
    - Zustand를 사용하여 인증 상태를 전역으로 관리한다.
    - 인증상태는 여러 페이지에서 공통으로 사용되므로 React Context 대신 가볍고 예측 가능한 전역 상태 관리 방식을 선택한다.
    - 입력 중인 프로필 데이터는 Local State + React Hook Form
- 서버 상태 관리
    - Tanstack Query v5를 사용하여 로그인 사용자 정보를 서버 상태로 관리한다.
    - 서버 데이터는 Single Source of Truth로 취급하며 인증 상태가 유효한 경우에만 쿼리를 활성화한다.

- 인증 방식
    - OAuth 2.0의 Authorization Code Flow를 사용한다.
    - 토큰 재발급, Refresh Token 관리 등은 백엔드로 두고, 트론트엔드는 Access Token 사용 및 인증 상태 제어에 집중한다.

- 데이터 검증
    - Zod를 사용하여 OAuth 로그인 응답 및 사용자 정보 API 응답을 런타임에서 검증한다.
    - 외부 시스템으로부터 전달 받은 데이터는 신뢰하지 않고 항상 스키마 검증을 거친 후 상태에 반영한다.

- 스타일링
    - Tailwid CSS를 사용하여 인증 관련 UI를 구상한다.
    - CSS-in-JS보다 유틸리티 클래스 기반 스타일링을 적용하여 빠른 개발과 일관된 반응형 대응을 목표로 한다.

- SSR/CSR 적용 범위
    - `/login`
        - 정적 성격의 페이지로 CSR 기반 렌더링
    - `/auth/callback`
        - 사용자 인터랙션이 없는 로직 중심 페이지
        - CSR 기반으로 OAuth 토큰 교환 및 상태 초기화 처리
    - 보호된 페이지
        - App Router Layout 단계에서 인증 상태를 확인하여 비로그인 사용자는 `/login`으로 리다이렉트


## 주요 페이지 / 컴포넌트 구조
### 페이지(Pages)
**Auth domain**

### `/home` : 홈페이지(로그인 유도 바텀시트 포함)

> Auth 도메인 관점에서 로그인은 독립된 페이지가 아닌, 홈 페이지 내에서 인증이 필요한 시점에 노출되는 UI 플로우로 제공된다.
> 

**주요 기능**

- 홈 피드 기본 레이아웃 및 일부 콘텐츠 렌더링
- 비로그인 사용자 접근 허용 범위내 콘텐츠 표시
- 인증이 필요한 사용자 액션 발생 시 로그인 유도 바텀시트 노출
- 로그인 완료 후 바텀시트 자동 닫힘 및 홈 UI 상태 갱신

**사용 컴포넌트**

- `LoginRequiredBottomSheet` (로그인 필요 안내 바텀시트)
- `OAuthLoginButton` (카카오 OAuth 로그인 버튼)

**데이터 로딩 시점**

- 페이지 진입 시
    - 홈 피드 프리뷰 데이터 로딩(비로그인 사용자 허용 범위)
- 로그인 유도 바텀시트 자체는 API 호출 없이 UI만 렌더링

**라우팅**

- 홈페이지 유지(URL 변경 없음)
- OAuth 로그인 버튼 클릭 시에만 외부 인증 플로우 진입

### `/auth/callback` : OAuth 콜백 처리 페이지
> 사용자에게 직접 노출되는 UI 페이지가 아닌, OAuth 인증을 완료하기 위한 로직 전용 페이지
> 

**주요 기능**

- OAuth Provider로부터 전달된 Authorization Code 수신
- 백엔드 소셜 로그인 API 호출을 통한 인증 처리
- Access Token 발급 및 저장
- 사용자 상태(PENDING / ACTIVE)에 따른 분기 처리

**사용 컴포넌트**
- 별도의 UI 컴포넌트 없음.

**데이터 로딩 시점**

- 페이지 진입 즉시 다음 비동기 로직 실행
1. Authorization Code 파싱
2. 소셜 로그인 API 호출
3. Access Token 저장
4. 사용자 상태 분기 처리

**라우팅**

- 신규 사용자 (status === PENDING)
    - `/profile/setup`
- 기존 사용자 (status === ACTIVE)
    - `/home`

**에러 처리 / 엣지 케이스**

- Authorization Code 누락
- 로그인 API 실패
- 탈퇴 후 재가입 유예 상태(403)

→ 인증 상태 초기화 후 홈으로 이동 및 로그인 유도 바텀시트 노출

### 주요 컴포넌트
**`LoginRequiredBottomSheet`**
- **개요(Overview)**
    - 역할
        - 비로그인 사용자가 인증이 필요한 기능을 시도했을 때 로그인 필요 상태를 안내하는 바텀시트 컴포넌트
    - 책임
        - 로그인 필요 UI 제공
        - OAuth 로그인 진입 트리거 제공
        - 인증 로직 자체는 포함하지 않음
- **디자인 시안**
    - 첨부된 바텀시트 UI 기준
    - 화면 하단에서 슬라이드 업 형태로 노출
    - 구성 요소
        - 제목 : “로그인이 필요합니다.”
        - 서브 문구 : “패션에 진심인 SNS에 참여하세요.”
        - `OAuthLoginButton`
        - 에러 토스트 메세지 : “로그인 실패, 잠시 후 다시 이용해주세요.”

- **Props & Interface**
    
    ```tsx
    interface LoginRequiredBottomSheetProps {
      isOpen: boolean;
      onClose: () => void;
    }
    
    ```
    
    - **`isOpen` (required)**
        
        바텀시트 노출 여부
        
    - **`onClose` (required)**
        
        외부 영역 클릭 또는 제스처로 바텀시트 닫기

- **내부 상태 & 이벤트**
    - 내부 상태 없음
    - 상태 제어는 상위(Home 페이지 또는 UI Store)에서 관리
    - 이벤트 흐름
        - OAuth 버튼 클릭 → OAuth 인증 플로우 진입
        - 바텀시트 외부 클릭 → `onClose` 호출

- **에러 처리 / 엣지 케이스**
    - OAuth 인증 실패 후 홈 복귀 시
        - 바텀시트 재노출
        - 토스트 메시지 표시
    - 네트워크 오류로 OAuth 진입 실패 시
        - 바텀시트 유지
        - 토스트 메시지 표시

- **스타일링**
    - Tailwind CSS 사용
    - 모바일 UX 고려
        - Safe Area 대응
        - 드래그/스크롤 충돌 방지
        - 슬라이드 애니메이션 적용

- **스타일링**
    - Tailwind CSS 사용
    - 모바일 UX 고려
        - Safe Area 대응
        - 드래그/스크롤 충돌 방지
        - 슬라이드 애니메이션 적용
---
`OAuthLoginButton`
- **개요(Overview)**
  - 역할
    - OAuth 인증을 시작하는 버튼 컴포넌트
  - 책임
    - OAuth 인증 URL로의 리다이렉트만 담당
    - 인증 이후 처리 로직은 포함하지 않음
- **props & Interface**

```tsx
interface OAuthLoginButtonProps {
  provider: 'kakao';
}
```
- **내부 상태 & 이벤트**
```tsx
const OAUTH_LOGIN_URL =
`${process.env.NEXT_PUBLIC_API_BASE_URL}/oauth/kakao`;

window.location.href =OAUTH_LOGIN_URL;

```
- OAuth URL은 환경 변수 또는 `auth.config.ts`에서 관리

- **에러 처리 / 엣지 케이스**
  - 브라우저 리다이렉트 실패 시
    - 토스트 메시지 노출
  - OAuth Provider 장애는 `/auth/callback` 단계에서 공통 처리

### 컴포넌트 간 관계
- HomePage
    - 인증 상태 확인
    - 인증 필요 액션 발생 시 `LoginRequiredBottomSheet` 노출
- `LoginRequiredBottomSheet`
    - `OAuthLoginButton` 포함
- 로그인 성공 후
    - 인증 상태 업데이트
    - 바텀 시트 닫힘
    - 홈 UI 정상 상태로 전환

**Profile domain**
### 페이지(Pages)
### `/profile/setup` : 프로필 설정 페이지
> OAuth 인증은 완료되었으나 서비스 이용을 위한 필수 정보 입력이 필요한 사용자를 위한 페이지
>
**주요 기능**

- 프로필 이미지 업로드 및 미리보기
- 닉네임 입력
- 키,몸무게 입력
- 성별 선택
- 입력값 실시간 유효성 검증
- 프로필 저장 API 호출
- 저장 성공 시 사용자 상태 ACTIVE 전환
- 저장 실패 시 입력값 유지 및 재시도 가능

**페이지 구성**

- Step 기반 단일 페이지
    - Step 1: 기본 프로필 정보 입력
        - 프로필 이미지
        - 닉네임 + 중복 확인
    - Step 2 : 추가 개인정보 입력
        - 성별 / 키 / 몸무게
        - 선호 스타일
        - 약관 동의

**사용 컴포넌트**

- `ProfileSetupLayout`
    - 진행 단계 표시(Progress Indicator)
- `ProfileImageUploader`
- `NicknameInput`
- `NicknameCheckButton`
- `GenderSelector`
- `BodyInfoInput` (키 / 몸무게)
- `StylePreferenceSelector`
- `TermsAgreement`
- `ProfileSubmitButton`

**페이지 로딩 시점**

- 페이지 진입 시
    - OAuth 로그인 직후 전달된 인증 상태(`authStore`) 확인
    - 사용자 상태가 `PENDING` 인 경우에만 접근 허용
- 초기 데이터
    - 서버 데이터 사전 로딩 없음
    - 모든 입력 데이터는 클라이언트 입력 기반

**API 호출 시점**

- **닉네임 중복 확인**
    - GET /api/members/nickname/check
    - 호출 시점: 닉네임 입력 후 “중복 확인” 버튼 클릭
- **프로필 저장**
    - POST /api/members/profile
    - 호출 시점: Step 2에서 “회원가입” 버튼 클릭

**접근제어**

- 비로그인 사용자 접근 안됨.
    - /home으로 리다이렉트 후 로그인 유도
- 로그인 상태이나 ACTIVE 사용자 접근 안됨.
    - /home으로 리다이렉트
- PENDING 사용자만 접근가능

**상태 초기화 / 전환**

- 프로필 저장 성공 시
    - 사용자 상태 ACTIVE로 변경
    - authStore 인증 상태 유지
    - 서버 기준 사용자 정보 갱신
- 실패 시
    - 입력 데이터 유지
    - 상태 초기화 안됨.

**에러 처리 / 엣지 케이스**

- 필수 입력값 누락
    - 헬퍼텍스트 표시
- 닉네임 중복
    - 중복 확인 실패 메시지 노출
- 프로필 저장 API 실패
    - 토스트 메시지 표시
    - 재시도 가능
- 네트워크 오류
    - 입력값 유지 + 재시도 유도

### `/mypage/profile` : 내 프로필 조회 / 수정 진입 페이지
> 인증된 사용자가 자신의 계정 정보 및 프로필 상태를 확인하고 프로필 수정, 로그아웃, 회원탈퇴 액션으로 진입하는 페이지
**주요 기능**

- 로그인 사용자 프로필 정보 조회
- 현재 계정 상태 표시 (ACTIVE)
- 프로필 수정 페이지로 이동
- 로그아웃 트리거 제공
- 회원탈퇴 진입 버튼 제공

**사용 컴포넌트**

- `ProfileSummaryCard`
- `EditProfileButton`
- `LogoutButton`
- `WithdrawAccountButton`

**데이터 로딩 시점**

- 페이지 진입 시
    - `GET /api/members/{id}` 호출
    - TanStack Query 기반 사용자 정보 조회

**라우팅**

- `/mypage/profile`
    - → `/mypage/profile/edit` (프로필 수정)
    - → 로그아웃 (페이지 이동 없음)
    - → `/mypage/profile/withdraw` (회원탈퇴 확인)

**접근 제어**

- 비로그인 사용자 접근 불가
    - `/home` 리다이렉트 + 로그인 바텀시트 노출
- 로그인 상태 + `ACTIVE` 사용자만 접근 가능

### `/mypage/profile/edit` : 프로필 수정 페이지
> 기존 사용자 정보 기반으로 입력 필드를 초기화하여 프로필 설정(/profile/setup)과 동일한 구조를 재사용하되 서버 반영용 Mutation 플로우로 동작
**주요 기능**

- 기존 사용자 프로필 정보 프리필(pre-fill)
- 닉네임 수정 + 중복 확인
- 프로필 이미지 변경
- 신체 정보 수정
- 스타일 선호 정보 수정
- 수정 완료 시 서버 반영

**사용 컴포넌트**

- `ProfileEditLayout`
- `ProfileImageUploader`
- `NicknameInput`
- `NicknameCheckButton`
- `GenderSelector`
- `BodyInfoInput`
- `StylePreferenceSelector`
- `ProfileSaveButton`

**데이터 로딩 시점**

- 페이지 진입 시
    - `GET /api/members/{id}` 결과를 기반으로
    - `profileEditStore` 초기값 세팅

**API 호출 시점**

- **프로필 저장**
    - `PATCH /api/members`
    - 호출 시점: “저장” 버튼 클릭

**라우팅**

- 저장 성공 시
    - `/mypage/profile` 이동
- 취소 시
    - `/mypage/profile` 이동 (상태 초기화)

**상태 초기화**

- 저장 성공 시
    - `profileEditStore.reset()`
    - 사용자 정보 Query 무효화


---
### 주요 컴포넌트
**`ProfileSetupLayout`**
- **개요(Overview)**
  - **역할**
    - 프로필 설정 페이지 전체 레이아웃을 담당
    - 현재 진행 단계를 시각적으로 표시
    - 하위 입력 컴포넌트를 공통 레이아웃 안에서 렌더링
  - **디자인 시안**
    - 상단 Progress Bar 형태
    - 프로필 설정(1/2), 추가 정보 입력(2/2) 표시
- **props & Interface**
```tsx
interface ProfileSetupLayoutProps {
currentStep: 1 | 2;
children: React.ReactNode;
}

```
- `currentStep` (required)
현재 진행 중인 단계
- `children` (required)
각 Step별 콘텐츠

**스타일링**

- TailwindCSS로 모바일 우선 레이아웃
- Progress Bar는 width 비율로 단계 표현


***


`ProfileImageUploader`
- **개요(Overview)**

  - 역할
      - 사용자 프로필 이미지를 업로드하고 미리보기를 제공
      - 이미지 파일 유효성 검증 수행
  - 디자인 시안
      - 원형 이미지 영역 “+” 버튼
      - 최대 용량 안내 텍스트 표시

- **props & Interface**

```tsx
interface ProfileImageUploaderProps {
  value?: File | null;
  onChange: (file: File | null) => void;
}
```

- **내부 상태 & 이벤트**

  - 이미지 미리보기 URL
  - 파일 선택 → onChange(file) 호출

- **에러 처리 / 엣지 케이스**

  - 파일 용량 초과 (예) 5MB 초과)
  - 이미지 타입이 아닌 파일 업로드
  - 에러 시 하단 인라인 메시지 표시

- **스타일링**

  - 원형 이미지 Crop UI

---

`NicknameInput`

- **개요(Overview)**
  - 역할
    - 사용자 닉네임 입력 필드 제공
    - 닉네임 형식 검증

- **props & Interface**
```tsx
interface NicknameInputProps {
  value: string;
  onChange: (value: string) => void;
  error?: string;
}
```

- **내부 상태 & 이벤트**
  - 입력값 변경 시 `onChange` 호출
  - 길이 / 허용 문자 실시간 검증
- **에러처리 / 엣지케이스**
  - 2자 미만 / 10자 초과
  - 특수문자 포함
  - 에러 메시지 즉시 노출

---
`NicknameCheckButton`
- **개요(Overview)**
  - 역할
   - 닉네임 중복 여부를 서버에 요청하여 확인
- **props & Interface**
```tsx
interface NicknameCheckButtonProps {
  nickname: string;
  onSuccess: () => void;
  onError: (message: string) => void;
}
```
- **내부 상태 & 이벤트**
  - 클릭 시 `GET /api/members/nickname/check`
  - 로딩 중 버튼 disabled
- **에러처리 / 엣지케이스**
  - 중복 닉네임
  - 서버 오류
  - 네트워크 오류

---
`GenderSelector`  : 성별 선택(단일 선택)

`BodyInfoInput`  : 키, 몸무게 입력( 숫자 입력만 허용, 단위 고정 표시(cm, kg) )

`StylePreferenceSelector` : 선호 스타일 다중 선택(최대 2개)

****

`TermsAgreement`
- **개요(Overview)**
  - 역할
    - 회원가입 및 프로필 설정 과정에서 이용약관, 개인정보 수집/이용 동의 등 약관 종의 항목을 체크박스 형태로 제공
    - 필수 약관 동의 여부를 상위 페이지에서 판단할 수 있도록 상태를 전달
  - 디자인 시안
    - 약관 항목 리스트 + 체크 박스 UI
    - 약관 제목 클릭 시 전문 확인 가능 (모달 또는 새 화면)
    - 필수 항목은 * 또는 강조 스타일로 구분

- **props & Interface**
```tsx
interface TermsAgreementProps {
  terms: {
    id: string;
    title: string;
    contentUrl: string; // 약관 전문 링크
    required: boolean;
  }[];
  onAgreeChange: (agreedIds: string[]) => void;
}

```

  - terms(required)
    - 화면에 표시할 약관 목록
    - 각 약관은 고유 id를 가지며, 필수/선택 여부를 포함
  - onAgreeChange(required)
    - 사용자가 체크 박스를 변경할 때 마다 호출
    - 현재 동의된 약간 id 목록을 상위 컴포넌트로 전달

- **내부 상태 & 이벤트**
  - 내부 상태
    - agreeIds : string[]
        - 현재 사용자가 동의한 약관 id 목록
  - 이벤트 흐름
    1. 체크 박스 클릭
    2. agreeIds 업데이트
    3. onAgreeChange(agreeIds) 호출
  - 약관 제목 클릭 시
    - contentUrl을 기준으로 약관 전문 UI 노출
    - 모달 또는 라우트 이동 방식(구현 선택)

- **에러처리/엣지케이스**
  - 필수 약관 미동의 상태
    - 버튼 비활성화(ProfileSubmitButton disabled)
    - 또는 제출 시 상위 페이지에서 에러 메시지 표시
  - 약관 목록이 비어 있는 경우
    - 컴포넌트 렌더링 생략 또는 경고 로그 출력
  - 약관 전문 로딩 실패
    - 토스트 또는 인라인 에러 메시지 표시

- **스타일링**
  - tailwind CSS 사용
  - 체크박스 영역 터치 영역 확대(모바일 UX 고려)
  - 약관 전문은 Lazy Loading 적용 가능(모달 방식일 경우)

- **StoryBook**
  - Only Required Terms
    - 필수 약관만 존재하는 경우
  - Required + Optional Mixed
    - 필수 + 선택 약관 혼합
  - Unchecked Required
    - 필수 미동의 상태
  - All checked
    - 모든 약관 동의 완료 상태

---
**`ProfileSubmitButton`**
- **개요(Overview)**
    - 역할
        - 프로필 설정 플로우의 최종 제출 트리거 역할
        - 필수 입력값 약관 동의 상태에 따라 버튼 활성/ 비활성 상태를 명확히 표현하고, 사용자가 현재 진행 가능 여부를 즉시 인지하도록 함.
    - 설계 의도
        - 단순 UI 버튼이 아닌, 프로필 설정 완료 가능 여부를 시각적으로 전달하는 컨트롤 컴포넌트
        - 실제 검증 로직은 상위 페이지에서 관리하고, 버튼은 상태 표현과 이벤트 전달에만 집중
- **디자인 시안**
    - 기본 상태 : 비활성
    - 모든 조건 충족 시 : 활성 상태
    - 로딩 중 : 스피너 또는 로딩 텍스트 표시

- **Props & Interface**

```tsx
interface ProfileSubmitButtonProps {
disabled:boolean;
isLoading?:boolean;
onSubmit:() =>void;
}
```

- **`disabled` (required)**
    - 필수 입력값 또는 약관 동의가 충족되지 않았을 경우 `true`
    - 버튼 비활성화 및 클릭 방지
- **`isLoading` (optional)**
    - 프로필 저장 API 호출 중 여부
    - `true`일 경우 버튼 클릭 비활성 + 로딩 UI 표시
- **`onSubmit` (required)**
    - 버튼 클릭 시 실행할 제출 이벤트 핸들러
    - 실제 프로필 저장 API 호출은 상위 페이지에서 처리

- **내부 상태 & 이벤트**
    - 내부 상태 없음 (Stateless Component)
    - 이벤트 흐름
        1. 버튼 클릭
        2. `disabled === false && isLoading !== true` 인 경우에만
        3. `onSubmit()` 호출
    - 클릭 방지 조건
        - `disabled === true`
        - `isLoading === true`
- **에러 처리 / 엣지 케이스**
    - 필수 조건 미충족 상태
        - 버튼 비활성화
        - 추가 에러 메시지는 상위 컴포넌트에서 표시
    - API 요청 실패
        - `isLoading` 해제
        - 토스트 메시지 또는 인라인 에러는 상위 페이지에서 처리
    - 중복 제출 방지
        - `isLoading === true` 동안 클릭 차단

- **스타일링**
    - Tailwind CSS 사용
    - 상태별 스타일 구분
        - Disabled
            - 흐린 색상
            - `cursor-not-allowed`
        - Enabled
            - Primary Color
            - 터치 영역 확대 (모바일 UX)
        - Loading
            - 버튼 내부 스피너 또는 “처리 중…” 텍스트
    - 하단 고정 버튼 레이아웃(Safe Area 고려)

- **Storybook**
    - Disabled
        - 필수 입력 미완료 상태
    - Enabled
        - 모든 조건 충족 상태
    - Loading
        - 제출 중 상태
    - Mobile Viewport
        - 모바일 기준 하단 고정 버튼 UX 확인
---

**`LogoutButton`** 

- **개요(Overview)**
    - 역할
        - 인증된 사용자의 세션을 종료하는 트리거 컴포넌트
    - 책임
        - 로그아웃 의도 전달
        - 인증 상태 초기화는 Store에 위임
- **Props & Interface**

```tsx
interface LogoutButtonProps {
onLogout:() => void;
}
```

- **내부 상태 & 이벤트**
    - 내부 상태 없음
    - 클릭 시
        - `authStore.clearAuth()`
        - Query Cache clear
        - `/home` 이동
- **에러 처리 / 엣지 케이스**
    - 네트워크 오류와 무관하게
        - 클라이언트 인증 상태 우선 종료
    - 중복 클릭 시
        - 추가 처리 없음 (idempotent)

---
**`WithdrawAccountButton`**
- **개요(Overview)**
    - 역할
        - 회원탈퇴 최종 실행 트리거
    - 책임
        - 사용자 의도 명확화 이후 API 호출
- **Props & Interface**

```tsx
interface WithdrawAccountButtonProps {
  disabled: boolean;
  isLoading?: boolean;
  onWithdraw: () => void;
}
```

- **내부 이벤트 흐름**
    1. 모달창 확인
    2. 탈퇴 확인 버튼 클릭 시 `DELETE /api/members` 호출
- **에러 처리 / 엣지 케이스**
    - API 실패
        - 인증 상태 유지
        - 재시도 가능
    - 탈퇴 성공
        - 모든 상태 초기화
        - Query Cache clear

---

## 상태 관리 전략 (State Management Strategy)
### Global State (Zustand) 
### `authStore`

> 인증 상태는 여러 페이지 및 컴포넌트에서 공통으로 참조되므로 전역 상태로 관리한다.
> 

```tsx
interface AuthState {
  isAuthenticated:boolean;
  accessToken:string |null;
  user:User |null;

  setAuth:(token:string,user:User) =>void;
  clearAuth:() => void;
}

```

**관리 대상**

- 로그인 여부
- Access Token (메모리 기반)
- 로그인 사용자 정보

**상태 변경 시점**

- OAuth 로그인 성공 시 → `setAuth` 호출, 인증 상태 활성화
- 토큰 만료 / 인증 실패 시 → `clearAuth` , 인증상태 초기화
- 로그아웃 시 → `clearAuth` , 사용자 정보 및 토큰 제거

**설계 의도**

- 인증 여부와 사용자 데이터 책임을 분리
- `memberId` 를 단일 진입점으로 사용하여 모든 사용자 관련 API 호출의 기준점으로 활용
- Access Token은 메모리 기반 저장으로 보안 리스크 최소화

---

### **Server Cache State (TanStack Query)**

- **대상 API**
    - `GET /api/members/{id}`
- **관리 대상**
    - 로그인 사용자 상세 정보
        - 프로필 정보
        - 팔로워, 팔로잉, 게시글 집계 정보
- **설계 의도**
    - 사용자 정보는 서버를 Single Source of Truth로 유지
    - 사용자 정보 변경 가능성이 높고 보안 민감하므로 클라이언트 전역 상태에 저장하지 않음.
    - `memberId` 기반 명시적 조회로 API 책임 명확화

### **Query 설정 예시**

```tsx
const memberId = authStore.memberId;

useQuery({
queryKey: ['member', memberId],
queryFn:() =>fetchMember(memberId),
enabled: authStore.isAuthenticated && !!memberId,
staleTime:0,
});

```

### `profileSetupStore`

> 프로필 설정은 여러 입력 컴포넌트에서 단계적으로 누적되는 임시 상태이므로 페이지 단위 로컬 상태가 아닌 전역 상태로 관리한다.
> 

```tsx
interface ProfileSetupState {
  profileImageUrl: string | null;
  nickname: string;
  isNicknameChecked: boolean;
  gender: 'M' | 'F' | null;
  heightCm: number | null;
  weightKg: number | null;
  stylePreferences: string[];
  agreedTermIds: string[];

  setProfileImage: (url: string | null) => void;
  setNickname: (nickname: string) => void;
  confirmNickname: () => void;
  setGender: (gender: 'M' | 'F') => void;
  setBodyInfo: (height: number, weight: number) => void;
  setStylePreferences: (styles: string[]) => void;
  setAgreedTerms: (termIds: string[]) => void;

  resetProfileSetup: () => void;
}

```

**관리대상**

- 프로필 설정 진행 중 사용자 입력 값
    - 프로필 이미지
    - 닉네임 및 중복 확인 완료 여부
    - 성별
    - 키 / 몸무게
    - 스타일 선호 정보
    - 필수 약관 동의 상태
- 프로필 설정 플로우 전반에서 공유되는 임시 클라이언트 상태

**상태 변경 지점**

- 프로필 설정 페이지(`/profile/setup`) 진입 시
    - 초기 상태 로드(기본값)
- 각 입력 컴포넌트 동작 시
    - `setNickname`, `setGender`, `setBodyInfo` 등 개별 액션 호출
- 프로필 설정 완료 시
    - `resetProfileSetup()` 호출 → 모든 상태 초기화
- 인증 상태 초기화 시
    - 프로필 설정 상태도 함께 초기화

**설계의도**

- Profile Setup은 서버에 아직 저장되지 않은 데이터
    - 서버 상태로 관리하지않음
- 여러 입력 컴포넌트 간 상태 공유 필요
    - (NicknameInput, GenderSelector, BodyInfoInput 등)
- 페이지 이탈/리렌더링에도 상태 유지
- API 실패 시에도 사용자가 입력한 값 보존
- 추후 **프로필 수정(Edit Profile)** 플로우로 확장 가능

### `profileEditStore`

> `/mypage/profile/edit`는 “서버에 이미 존재하는 프로필”을 수정하는 플로우다.
> 

**관리대상**

- 프로필 설정과 동일하지만, 초기값을 서버 데이터로부터 hydrate
- nickname 변경 시 “중복 확인” 다시 요구

**Interface**

```tsx
interface ProfileEditState {
  profileImageFile: File | null;
  profileImagePreviewUrl: string | null;
  profileImageUrl: string | null; // 기존 이미지 URL

  nickname: string;
  isNicknameChecked: boolean;

  gender: Gender | null;
  heightCm: number | null;
  weightKg: number | null;

  stylePreferences: string[];
  dirtyFields: Record<string, boolean>;

  hydrateFromMember: (member: any) => void;
  setField: (key: string, value: any) => void;

  reset: () => void;
}

```

**설계의도**

- “수정 중 임시 상태”는 서버 캐시와 분리해야 함
    - 서버 캐시를 직접 수정하면 롤백/취소/실패 처리 어려움

---

### Local state(Component-level State)

> 단일 컴포넌트 내부 UI 표현에만 필요한 상태는 로컬 상태로 관리한다.
> 

예)

- `ProfileImageUploader`
    - 파일 업로드 중 로딩 상태
    - 이미지 미리보기 표시 여부
- `NicknameInput`
    - 입력 포커스 상태
    - 실시간 유효성 경고 메시지 표시 여부
- `ProfileSubmitButton`
    - 내부 상태 없음

### Server Cache State (TanStack Query)

**대상 API** 

- `GET /api/members/{id}`

**관리 대상**

- 프로필 설정 완료 이후의 사용자 상태
    - 사용자 식별자
    - 계정상태
    - 프로필 정보
        - 이메일
        - 닉네임
        - 프로필 이미지 URL
        - 성별
        - 키 / 몸무게

**설계의도**

- 사용자 정보는 서버를 Single Source of Truth로 유지한다.
- 프로필 정보는 변경 가능성이 높고, 보안 및 정합성이 중요한 데이터이므로 Zustand 전역 상태에 저장하지 않는다.
- 프론트엔드는 사용자 ID(memberId)만을 기준으로 항상 서버로부터 최신 사용자 정보를 조회한다.
- 프로필 설정 완료, 프로필 수정, 알림 설정 변경 등
    - 사용자 정보에 영향을 주는 모든 이벤트 이후에는 해당 Query를 무효화 하여 재조회한다.

### **Query 설정 예시**

```tsx
const memberId = authStore.memberId;

useQuery({
queryKey: ['member', memberId],
queryFn:() =>fetchMember(memberId),// GET /api/members/{id}
enabled: authStore.isAuthenticated && !!memberId,
staleTime:0,// 항상 최신 데이터 기준
});

```

## **API 연동 (API Integration)**
<h3><strong>호출할 백엔드 API 목록</strong></h3>
<p><strong>Auth Domain</strong></p>

Method | Endpoint | 설명 | 호출 시점
-- | -- | -- | --
GET | /api/members/{id} | 로그인 사용자 정보 조회 | 로그인 완료 직후 / 앱 진입 시
POST | /api/auth/tokens | Access Token 재발급 (RTR) | AT 만료 시
(OAuth Redirect) | 소셜 로그인 제공 경로 | OAuth 인증 수행 | 로그인 바텀시트 버튼 클릭 시
POST | /api/auth/logout | 로그아웃 처리 | 사용자가 로그아웃 버튼 클릭 시


<blockquote>
<p>OAuth 로그인 경로는 백엔드에서 제공하는 소셜 로그인 엔드 포인트를 사용하며 프론트엔드에서는 직접 토큰을 발급하지 않는다.</p>
</blockquote>

</br>
<p><strong>Profile Domain</strong></p>

Method | Endpoint | 설명 | 호출 시점
-- | -- | -- | --
POST | /api/members | 프로필 설정 (회원가입 완료) | /profile/setup 최종 제출 시
GET | /api/members/{id} | 사용자 프로필 정보 조회 | 앱 진입 시 / 프로필 설정·수정 후
PATCH | /api/members/{id} | 사용자 프로필 수정 | /mypage/profile/edit 저장 시
DELETE | /api/members/{id} | 회원 탈퇴 | 회원 탈퇴 확인 후
GET | /api/members/nickname/check | 닉네임 중복 확인 | 프로필 설정/수정 중 중복 확인 버튼 클릭 시


### **API 호출 처리 방식**

- Axios 기반 공통 API Client 사용
- 모든 인증 요청은 Access Token 기반 Bearer 인증
- Refresh Token은 HttpOnly Cookie로만 전달됨.

**Mutation / Cache 처리 전략**

- `POST /api/members`
    - Mutation API
    - 성공 시:
        - 사용자 상태 변경 발생
        - 기존 사용자 정보 캐시 무효화 필요
- `GET /api/members/{id}`
    - Server Cache APi
    - Tanstack Query로 관리
    - 항상 최신 상태 유지
- `PATCH /api/members/{id}` *(또는 PUT, 백엔드 명세 기준)*
    - Mutation API
    - 성공 시:
        - 사용자 프로필 정보 변경
        - 기존 사용자 정보 캐시 무효화 후 재조회
    - 실패 시:
        - 입력값 유지
        - 에러 헬퍼텍스트 또는 토스트로 표시
- `DELETE /api/members`
    - Mutation API
    - 성공 시:
        - 서버 기준 사용자 비활성화 / 탈퇴 처리
        - 클라이언트 인증 상태 강제 초기화
        - 모든 사용자 관련 캐시 제거
- `DELETE /api/auth/tokens`
    - Mutation API
    - 성공시:
       1. 서버 측 Refresh Token 무효화 완료
       2. 클라이언트 인증 상태 강제 초기화
       3. 사용자 관련 모든 캐시 제거
       4. 홈(`/home`)으로 이동
### 라우팅

- Next.js App Router 기반 File-based Routing
- 인증 필요 페이지 접근 시
    - 비로그인 사용자 → 로그인 바텀 시트 노출
- OAuth 콜백 페이지(/auth/callback)
    - UI 없이 로직만 수행하는 처리 전용 Route

### 프로필 관련 페이지 접근 제어

- `/profile/setup`
    - OAuth 인증 완료
    - 사용자 상태 `PENDING` 인 경우만 접근 가능
- `/profile/edit`
    - OAuth 인증 완료
    - 사용자 상태 `ACTIVE` 인 경우만 접근 가능
- 로그아웃 또는 회원탈퇴 이후
    - 모든 보호된 라우트 접근 차단
    - `/home`으로 이동

<h2><strong>비동기 처리 (Async Handling)</strong></h2>
<hr>
<h3><strong>OAuth 로그인 처리</strong></h3>
<ul>
<li>방식: 단발성 비동기 요청</li>
<li>중복 방지: <code>useEffect</code> 내 1회 실행</li>
<li>재시도: 사용자 재로그인 유도</li>
</ul>
<h3>프로필 설정 처리(Profile Setup)</h3>
<ul>
<li>방식 : 사용자 입력 기반 Mutation</li>
<li>중복 방지 : 제출 버튼 Disabled 처리</li>
<li>재시도 : 닉네임 수정 후 재시도 가능</li>
</ul>
<h3><strong>프로필 수정 처리 (Profile Edit)</strong></h3>
<ul>
<li>방식: 사용자 입력 기반 Mutation</li>
<li>변경 가능한 항목:
<ul>
<li>프로필 이미지</li>
<li>닉네임</li>
<li>성별</li>
<li>신체 정보</li>
<li>선호 스타일</li>
</ul>
</li>
<li>중복 방지:
<ul>
<li>제출 중 버튼 Disabled</li>
</ul>
</li>
<li>성공 시:
<ul>
<li>사용자 정보 Query 무효화 → 최신 정보 반영</li>
</ul>
</li>
<li>실패 시:
<ul>
<li>입력값 유지</li>
<li>에러 메시지 표시</li>
</ul>
</li>
</ul>
<hr>
<h3><strong>로그아웃 처리</strong></h3>
<ul>
<li>방식: 동기적 클라이언트 처리</li>
<li>처리 목적:
    <ul>
      <li>서버 측 Refresh Token 무효화</li>
      <li>현재 인증 세션 종료</li>
    </ul>
  </li>
<li>중복 방지:
    <ul>
      <li>로그아웃 요청 중 버튼 Disabled 처리</li>
    </ul>
  </li>
  <li>성공 시 처리:
    <ul>
      <li>인증 상태 초기화 (<code>authStore.clearAuth()</code>)</li>
      <li>사용자 관련 서버 캐시 제거</li>
      <li>홈(<code>/home</code>)으로 이동</li>
    </ul>
  </li>
  <li>실패 시 처리:
    <ul>
      <li>클라이언트 인증 상태는 강제로 초기화</li>
    </ul>
  </li>
</ul>
<hr>
<h3><strong>회원탈퇴 처리 (Withdraw)</strong></h3>
<ul>
<li>방식: Mutation 기반 비동기 요청</li>
<li>중복 방지:
<ul>
<li>확인 모달 + 버튼 Disabled</li>
</ul>
</li>
<li>성공 시:
<ul>
<li>인증 상태 초기화</li>
<li>모든 사용자 데이터 제거</li>
</ul>
</li>
<li>실패 시:
<ul>
<li>사용자 상태 유지</li>
<li>에러 토스트 메시지 표시</li>
</ul>
</li>
</ul>
<hr>
<h3><strong>예외 처리 시나리오</strong></h3>

상황 | 처리 방식
-- | --
OAuth 인증 취소 | /home 이동 + 로그인 바텀시트 노출
인증 코드 없음 | 인증 상태 초기화
토큰 교환 실패 | 인증 상태 초기화
사용자 정보 조회 실패 | 인증 상태 초기화
프로필 설정 실패 | 에러 메시지 표시 + 입력값 유지
프로필 수정 실패 | 입력값 유지 + 에러 표시
로그아웃 중 오류 | 클라이언트 상태 우선 초기화
Access Token 누락 | 클라이언트 상태 초기화 후 홈 이동
Access Token 만료 | 클라이언트 상태 초기화 후 홈 이동
회원탈퇴 실패 | 인증 유지 + 에러 메시지 표시

---
## **용어 정의 (Glossary)**

- **OAuth 2.0:** 제3자 인증을 위한 표준 인증 프로토콜
- **Access Token:** API 인증에 사용되는 토큰
- **Refresh Token (RT)**: AT 재발급을 위한 토큰 (HttpOnly Cookie)
- **Authorization Code Flow:** OAuth 인증 방식 중 하나
- **PENDING**: OAuth 인증은 완료되었으나 프로필 설정이 완료되지 않은 상태
- **ACTIVE**: 프로필 설정이 완료되어 서비스 이용이 가능한 상태
- **유틸리티 클래스 기반 스타일링** : 하나의 속성만 담당하는 아주 작은 단위의 클래스들을 조합하여 스타일을 완성하는 방식
- **프리필(pre-fill)** : 입력창에 값을 미리 채워두는 기능