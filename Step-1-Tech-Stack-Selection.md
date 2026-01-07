# 📋 FITCHECK 프론트엔드 기술 스택 선정 제안서

---

## 프로젝트 성격과 기술 스택 선정 기준

본 프로젝트 **FITCHECK**는 이미지 중심의 패션 SNS로,  
**피드 · 투표 · 프로필**을 기반으로 한 고도의 인터랙션 웹 애플리케이션입니다.

기술 스택은 단순한 구현 편의성이 아닌, 실제 서비스 환경에서의  
**성능**, **확장성**, **운영 안정성**을 최우선 기준으로 선정했습니다.

### 핵심 고려 사항

- **고용량 이미지 데이터**
  - 피드 및 프로필에서 이미지 노출 비중이 매우 높음
- **잦은 사용자 인터랙션**
  - 좋아요, 댓글, 북마크, 투표 등 상태 변경에 따른 리렌더링 빈도 높음
- **권한별 UX 차등**
  - 비로그인 사용자에게는 콘텐츠 일부 공개
  - 핵심 기능은 로그인 세션 기반으로 제공

> 따라서 본 프로젝트는  
> **사용자 체감 성능과 인터랙션 안정성**을 핵심 판단 기준으로 삼았습니다.

---

## 사용자 체감 성능과 인터랙션 안정성에 대한 정의

사용자 체감 성능과 인터랙션 안정성은 단순한 페이지 로딩 시간만으로 판단하기 어렵습니다.

이미지 비중이 높고 상태 변경이 잦은 서비스에서는  
**“언제 보이기 시작했는지”**와 **“얼마나 즉각적으로 반응하는지”**가 핵심 기준이 됩니다.

이러한 체감 요소는 **Web Vitals 지표를 통해 정량적으로 관찰**합니다.

---

## 사용자 체감 성능 (Perceived Performance)

### LCP (Largest Contentful Paint)

- **측정 대상**
  - 패션 SNS의 핵심 콘텐츠인 메인 코디 이미지가 완전히 표시되는 시점
- **전략**
  - `next/image`를 통한 자동 리사이징 및 WebP 변환
  - 일반 `<img>` 대비 LCP 단축

### FCP (First Contentful Paint)

- **측정 대상**
  - 초기 진입 시 첫 콘텐츠가 화면에 나타나는 시점
- **전략**
  - Next.js의 Server-Side Rendering을 통해
  - CSR 기반 React + Vite 대비 빈 화면 노출 최소화

### CLS (Cumulative Layout Shift)

- **측정 대상**
  - 이미지 로딩 중 UI가 밀리는 현상
- **전략**
  - 이미지 비율 사전 확보
  - Placeholder 적용을 통한 레이아웃 안정성 확보

### TTI (Time to Interactive)

- **측정 대상**
  - 화면 노출 후 실제 투표/좋아요 버튼 클릭 가능 시점
- **전략**
  - Next.js 16 Streaming Rendering을 활용
  - 인터랙션 요소 우선 하이드레이션

---

## 인터랙션 안정성 (Interaction Stability)

### INP (Interaction to Next Paint)

- **측정 대상**
  - 투표 버튼 클릭 후 UI 반영까지의 지연 시간
- **전략**
  - TanStack Query v5의 낙관적 업데이트 적용
  - 서버 응답 이전에 UI 즉시 반영하여 INP 최소화

### FPS 및 메모리 안정성

- **측정 대상**
  - 홈 피드 무한 스크롤 시 프레임 드랍 여부
- **전략**
  - Zustand 4.x의 selector 기반 상태 구독
  - 필요한 컴포넌트만 리렌더링

---

## 성능 측정 및 검증 도구

- **Lighthouse**
  - Web Vitals 기반 초기 로딩 성능 점수 비교
- **React Profiler**
  - Zustand 적용 후 렌더링 범위 및 성능 시각적 검증

---

## 프레임워크 선택 검토

### React + Vite와 Next.js를 비교한 이유

FITCHECK는 단순 SPA가 아니라  
**콘텐츠 노출 구조와 앱형 인터랙션이 공존하는 서비스**입니다.

렌더링 방식과 프레임워크 선택에 따라  
성능, 확장성, 마케팅 효율이 크게 달라질 수 있어  
Next.js와 React + Vite를 주요 후보로 비교 검토했습니다.

### Next.js vs React + Vite

| 항목 | Next.js (확장성 우선) | React + Vite (효율성 우선) |
| --- | --- | --- |
| 핵심 철학 | 외부 유입 및 콘텐츠 노출 중심 | 내부 UX 및 개발 속도 중심 |
| 비로그인 피드 | SEO 기반 신규 유입 채널 | 체험용 페이지 성격 |
| 샘플 투표 | OG 태그 자동 생성, 공유 최적화 | 추가 서버 로직 필요 |
| 성장 전략 | 확장성과 마케팅 고려 | 초기 개발 효율 |
| 데이터 보안 | Server Component로 로직 은닉 | 모든 로직 클라이언트 노출 |

---

## 최종 프론트엔드 기술 스택

| 분류 | 기술 | 버전 | 비고 |
| --- | --- | --- | --- |
| Framework | Next.js (App Router) | `^16.x` | Turbopack & React 19 |
| Language | TypeScript | `^5.x` | 정교한 타입 추론 |
| Server State | TanStack Query | `^5.x` | 서버 상태 관리 |
| Client State | Zustand | `^4.x` | UI 전역 상태 |
| Form | React Hook Form | `^7.x` | 비제어 컴포넌트 |
| Validation | Zod | `^3.x` | 스키마 기반 검증 |
| Styling | Tailwind CSS | `^3.x` | Zero-runtime CSS |

---

## 핵심 기술별 선택 근거

### Next.js (App Router) ^16.x를 선택한 이유

| 구분 | Next.js 15 | Next.js 16 |
| --- | --- | --- |
| 기본 번들러 | Webpack | **Turbopack (기본)** |
| Turbopack 상태 | 실험적 | **정식 안정화** |
| React 버전 | React 18 | **React 19** |
| React Compiler | 미지원 / 실험적 | **기본 지원** |
| 렌더링 최적화 | 개발자 수동 | **컴파일러 자동** |
| Prefetch 전략 | 페이지 단위 | **Incremental Prefetching** |

Next.js 15까지는 번들러 선택, 렌더링 최적화, 프리페치 전략을  
개발자가 직접 설계하고 관리해야 했습니다.

즉, 성능을 구현할 수는 있었지만  
**기본 설정만으로 성능이 보장되지는 않았습니다.**

반면 Next.js 16에서는

- Turbopack
- React Compiler
- Incremental Prefetching

이 모두가 **프레임워크 기본 동작으로 포함**되어 있습니다.

이로 인해

- 개발 단계에서는 빌드 및 리로드 시간이 단축되고
- 렌더링 단계에서는 불필요한 리렌더링이 감소하며
- 네트워크 관점에서는 중복 요청이 최소화됩니다.

결과적으로 Next.js 16은  
**“잘 설계해야 빠른 프레임워크”가 아니라  
“기본값만으로도 빠르게 동작하는 프레임워크”**에 가깝습니다.

이미지와 인터랙션 비중이 높은 FITCHECK의 특성상,  
이와 같은 기본 성능 보장이 가능한 Next.js 16이 가장 적합한 선택이라고 판단했습니다.

---