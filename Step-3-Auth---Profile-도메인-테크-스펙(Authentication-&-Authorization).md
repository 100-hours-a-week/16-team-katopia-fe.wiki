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

- 내부 상태 & 이벤트
  - 입력값 변경 시 `onChange` 호출
  - 길이 / 허용 문자 실시간 검증

