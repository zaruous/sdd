# 9 웹디자인 적용 예시: Targo Hero Section

## 9.1 SDD 기반 웹페이지 디자인 (Web Page Design Specification)

### 설계 목표 및 범위
본 웹페이지 설계는 사용자 요구사항을 구조화된 설계 문서로 변환하여 Targo 브랜드의 **Hero Section**을 일관되게 구현하기 위한 가이드입니다. 설계에서 최종 구현까지의 모든 단계에서 **요구사항 추적성(Traceability)**를 유지합니다.

### 설계 단계 및 산출물

```
┌─────────────────────────────────────────────────────────┐
│        웹페이지 설계-구현 파이프라인                       │
│                                                         │
│  [사용자 요구사항]                                        │
│    (외관, 인터랙션, 반응형)                                │
│         │                                               │
│         ▼                                               │
│  ┌──────────────────────┐                               │
│  │ 1. 요구사항 분석      │  ← 기능명세 + 비기능 요구사항    │
│  │    (UI Schema 정의)   │                               │
│  └────────┬─────────────┘                               │
│           │                                             │
│           ▼                                             │
│  ┌──────────────────────┐                               │
│  │ 2. 컴포넌트 설계      │  ← HTML/CSS 구조              │
│  │    (구조화 표현)      │  ← 재사용 가능한 단위 정의      │
│  └────────┬─────────────┘                               │
│           │                                             │
│           ▼                                             │
│  ┌──────────────────────┐    ┌───────────────────┐      │
│  │ 3. 기술 스펙 정의    │◄───│ 디자인 시스템     │      │
│  │ (CSS, 레이아웃 규칙) │    │ (색상, 타이포)    │      │
│  └────────┬─────────────┘    └───────────────────┘      │
│           │                                             │
│           ▼                                             │
│  ┌──────────────────────┐                               │
│  │ 4. 접근성/반응형     │  ← WCAG, 모바일 뷰포트         │
│  │    검증 규칙         │                               │
│  └────────┬─────────────┘                               │
│           │                                             │
│           ▼                                             │
│  [구현 코드 생성]                                         │
│  (React + Tailwind CSS)                                │
└─────────────────────────────────────────────────────────┘
```

### 1단계: 요구사항 분석 (UI Schema 정의)

| 요소 | 요구사항 ID | 설명 | 상태 |
|------|-----------|------|------|
| **Hero Headline** | REQ-UI-001 | "Swift and Simple Transport" 텍스트, 좌상단 1/3 위치 | ✓ 필수 |
| **Primary CTA** | REQ-UI-002 | "Get Started" 버튼, 브랜드 레드, 클립 모서리 | ✓ 필수 |
| **Video Background** | REQ-UI-003 | 루프 비디오 (URL 지정), muted, 배경 광 효과 없음 | ✓ 필수 |
| **Consultation Widget** | REQ-UI-004 | "Book a Free Consultation" 카드, 좌하단, Liquid Glass 효과 | ✓ 필수 |
| **Responsive Design** | REQ-UI-005 | 데스크탑 64px → 모바일 42px headline rescaling | ✓ 필수 |
| **Accessibility** | REQ-UI-006 | WCAG 2.1 AA 등급, 키보드 네비게이션, 스크린리더 | ✓ 필수 |

### 2단계: 컴포넌트 구조 설계

#### 컴포넌트 계층도

```
<HeroSection />
├── <VideoBackground />
│   └── video 요소 (muted, loop, playsInline)
├── <HeroContent />
│   ├── <Headline />
│   │   └── "Swift and Simple Transport"
│   └── <PrimaryButton />
│       └── "Get Started" (clip-path, hover 상태)
└── <ConsultationWidget />
    ├── Icon (Phone)
    └── Card Content (Liquid Glass 배경)
```

#### 컴포넌트별 책임

| 컴포넌트 | 책임 | 입력 Props | 출력 이벤트 |
|---------|------|-----------|-----------|
| `VideoBackground` | 배경 비디오 렌더링 및 최적화 | `videoUrl`, `autoPlay` | - |
| `Headline` | 텍스트 렌더링, 반응형 폰트 크기 | `text`, `variant` | - |
| `PrimaryButton` | CTA 버튼 렌더링, 클립 스타일 | `label`, `onClick` | `onClick` 이벤트 |
| `ConsultationWidget` | 상담 카드, 유리 효과 + 아이콘 | `iconType`, `cardText` | `onCardClick` 이벤트 |

### 3단계: 기술 스펙 정의

#### CSS & 스타일 규칙

**색상 팔레트**
- Primary Red: `#EE3F2C` (버튼, 강조)
- Background: `#000000` (검은색)
- Text: `#FFFFFF` (흰색)
- Glass Border: `rgba(255, 255, 255, 0.12)` (카드 보더)

**타이포그래피**
- 글꼴 패밀리: Rubik (모든 요소)
- Headline weight: Bold (700)
- Headline size: Desktop 64px / Mobile 42px
- Letter-spacing: -4% (headline)

**특수 효과**
- Clipped Corner Buttons: `clip-path: polygon()` (10-12px 대각선)
- Liquid Glass: `backdrop-filter: blur(40px) saturate(180%)`
- Box Shadow: 입체감을 위한 내부 그림자 + 외부 테두리

#### 브레이크포인트 및 반응형 규칙

| 뷰포트 | Headline 크기 | 패딩 | 레이아웃 |
|-------|--------------|------|---------|
| Desktop (1024px+) | 64px | 양측 40px | Flex Row |
| Tablet (768px~1023px) | 52px | 양측 32px | Flex Row |
| Mobile (<768px) | 42px | 양측 24px | Flex Column |

### 4단계: 검증 규칙 (Acceptance Criteria)

#### 기능 검증

- [ ] Hero headline이 정확한 위치(상단 1/3)에 렌더링됨
- [ ] 비디오 배경이 muted, loop, playsInline 속성을 가짐
- [ ] "Get Started" 버튼 클릭 시 `onCtaClick` 콜백 실행
- [ ] "Book a Free Consultation" 카드 클릭 시 모달/폼 오픈
- [ ] Liquid Glass 효과 (blur + border)가 정확히 적용됨

#### 접근성 검증 (WCAG 2.1 AA)

- [ ] 모든 버튼에 `aria-label` 속성 포함
- [ ] 이미지/비디오에 텍스트 대체 제공
- [ ] 색상 대비 비율 4.5:1 이상 (텍스트)
- [ ] 키보드 Tab 순서 일관성 유지
- [ ] 포커스 인디케이터 명확함 (최소 2px)

#### 반응형 검증

- [ ] Desktop (1920px): Headline 64px, 좌측 정렬
- [ ] Tablet (768px): Headline 52px, 패딩 조정
- [ ] Mobile (375px): Headline 42px, 중앙 정렬 또는 스택 레이아웃
- [ ] 터치 타겟 최소 44×44px (모바일)

### 설계-코드 추적성

각 생성 컴포넌트 파일의 상단에 설계 참조를 명시합니다:

```jsx
/**
 * @sdd-section: 9.1 SDD 기반 웹페이지 디자인
 * @req-id: REQ-UI-001, REQ-UI-002
 * @component: HeroSection
 * 
 * 사용자 요구사항 → HTML/CSS 구조 → React 컴포넌트
 * 접근성 검증: WCAG 2.1 AA 준수
 * 반응형: Mobile-first approach
 */
```

### 설계 산출물 체크리스트

- [ ] UI Schema 정의서 (요구사항 매핑 완료)
- [ ] 컴포넌트 계층도 및 책임 정의
- [ ] CSS 스타일 가이드 (색상, 타이포, 효과)
- [ ] 반응형 브레이크포인트 규칙
- [ ] 접근성 검증 체크리스트
- [ ] 설계-코드 추적성 주석 삽입

---

## 9.2 Design Prompt: Targo Hero Section

### Brand Identity
- 브랜드: targo (고급스러운 다크 테마 물류 브랜드)
- 색상 팔레트: deep black #000000, brand red #EE3F2C, white
- 타이포그래피: Rubik 글꼴 패밀리
  - 헤드라인: bold, uppercase, letter-spacing -4%

### Layout & Positioning
- Header
  - 왼쪽: white SVG 로고 (추상 심볼 + "targo" 워드마크)
  - 내비게이션 링크: Home, About, Contact Us
  - 오른쪽: 빨간색 "Contact Us" 버튼 (클립 모서리)

- Main Hero
  - 헤드라인: "Swift and Simple Transport"
  - "Get Started" 버튼
  - 왼쪽 정렬, 섹션 상단 1/3 위치

- Bottom Widget
  - 좌측 하단: "Book a Free Consultation" 카드

### Key Design Elements
- Video Background
  - URL: https://d8j0ntlcm91z4.cloudfront.net/user_38xzZboKViGWJOttwIXH07lWA1P/hf_20260227_042027_c4b2f2ea-1c7c-4d6e-9e3d-81a78063703f.mp4
  - auto-looping, muted
  - 100% opacity
  - no dark overlay

- Clipped-Corner Buttons
  - 공통: CSS clip-path, 10-12px 대각선 컷 (top-right, bottom-left)
  - Get Started: brand red
  - Book a Call: solid white

- Liquid Glass Effect (consultation card)
  - backdrop-filter: blur(40px) saturate(180%)
  - border: 1px rgba(255,255,255,0.12)
  - 서브 틴트: diagonal white-to-transparent shine gradient
  - inner box-shadow로 입체감 부여

- Scaled Proportions
  - 데스크탑 헤드라인 약 64px
  - 모바일 헤드라인 약 42px
  - 공간감: 과도한 패딩 지양, 컴팩트 전문적

### Technical Details
- Frameworks: React & Tailwind CSS
- Icons: lucide-react의 Phone 아이콘 (consultation button 내부)
- Responsiveness: 데스크탑 패딩 64px -> 모바일 32px

### AI Prompt Usage
이 프롬프트를 바탕으로 AI에게 다음을 생성하도록 지시:
- React/Tailwind 컴포넌트 구조
- 레이아웃과 배경 비디오 설정
- 클립코너 버튼 및 글래스모피즘 카드 스타일
- 반응형 폰트 및 패딩 스케일링
- 아이콘 삽입

---

## 9.3 프롬프트 엔지니어링 전략 (Prompt Engineering Strategy)

AI 모델이 일관되게 설계 사양을 준수하는 웹 컴포넌트를 생성하도록 하기 위해 **계층형 프롬프트(Layered Prompt)** 구조를 사용합니다.

### 계층 구조

```
┌────────────────────────────────────────────────────────┐
│  Layer 1: System Persona Prompt (고정, 역할 정의)       │
│  - AI 역할, 설계 준수 원칙, 출력 형식                   │
├────────────────────────────────────────────────────────┤
│  Layer 2: Few-Shot Context (프로젝트별 예시)            │
│  - 이전 성공 사례 (설계-코드 쌍)                         │
│  - 스타일 적용 예시, 반응형 패턴                         │
├────────────────────────────────────────────────────────┤
│  Layer 3: Dynamic Spec Prompt (현재 작업)              │
│  - Targo Hero Section 설계 스펙 (9.1, 9.2 내용)         │
│  - 요구사항 ID + 검증 기준                              │
│  - 설계-코드 추적성 주석 삽입 지시                       │
└────────────────────────────────────────────────────────┘
```

### Layer 1: System Persona Prompt (고정)

```
당신은 웹 UI/UX 디자인과 프론트엔드 개발 경험이 10년 이상인 시니어 개발자입니다.
당신의 역할은 구조화된 설계 문서(SDD)를 정확히 이해하여 React + Tailwind CSS 컴포넌트로 변환하는 것입니다.

[행동 원칙]
1. 설계(Design Specification)를 최우선으로 준수하십시오. 설계에 없는 기능을 추가하지 마십시오.

2. 모든 요구사항 ID(REQ-UI-xxx)를 파악하고, 생성 코드의 각 부분이 어떤 요구사항을 충족하는지 
   JSDoc 주석으로 명시하십시오.

3. 반응형 디자인은 Mobile-First 접근법으로 구현하십시오:
   - 모바일(< 768px)을 기본으로 작성
   - 태블릿(768px ~ 1023px), 데스크탑(1024px+)으로 점진적 확장
   - Tailwind CSS의 반응형 프리픽스(sm:, md:, lg:) 사용

4. 접근성(WCAG 2.1 AA)은 필수 검증 항목입니다:
   - 모든 버튼에 aria-label 또는 명확한 텍스트 포함
   - 색상 대비 비율 4.5:1 이상 검증
   - 키보드 네비게이션 지원 (tabIndex, focus visible)
   - 시맨틱 HTML 요소 사용 (button, a, nav, etc.)

5. 설계-코드 추적성 주석을 포함하십시오:
   /**
    * @sdd-section: 9.1, 9.2
    * @req-id: REQ-UI-001, REQ-UI-002
    * @component: HeroSection
    * 
    * 설계 요구사항: "Swift and Simple Transport" headline + CTA
    * 검증 기준: 포지셔닝(상단 1/3), 반응형(64px → 42px)
    */

6. 색상, 타이포그래피, 효과(clip-path, blur 등)는 설계 스펙을 정확히 따르십시오.
   임의로 수정하거나 추가하지 마십시오.
```

### Layer 2: Few-Shot Context (프로젝트별 예시)

```
[성공 사례 예시: Targo 브랜드 버튼 구현]

설계 요구사항 (REQ-UI-002):
- "Get Started" 버튼, 브랜드 레드(#EE3F2C), 클립 모서리(10-12px)
- 호버 시 밝기 증가
- 모바일 터치 타겟 최소 44×44px

React + Tailwind 구현:
┌─────────────────────────────────────────────────────────┐
│ function PrimaryButton({ label, onClick }) {             │
│   return (                                               │
│     <button                                              │
│       onClick={onClick}                                  │
│       aria-label={label}                                 │
│       className={`                                       │
│         px-8 py-3                          // 기본 패딩    │
│         sm:px-6 sm:py-2                    // 모바일 조정  │
│         bg-[#EE3F2C]                       // 브랜드 레드  │
│         hover:bg-[#FF5039]                 // 호버 상태    │
│         text-white font-rubik font-bold    // 타이포       │
│         focus:outline-2 focus:outline-offset-2            │
│         focus:outline-white                // 포커스 표시  │
│         transition-colors duration-200     // 부드러운 변화│
│         clip-path-[polygon(0_0,calc(100%_-_10px)_0,100% ... │
│       `}                                                  │
│     >                                       // 클립 효과    │
│       {label}                                            │
│     </button>                                            │
│   );                                                     │
│ }                                                        │
│                                                          │
│ @sdd-section: 9.1, 9.2                                   │
│ @req-id: REQ-UI-002                                      │
│ @wcag: WCAG 2.1 AA (색상 대비, 터치 타겟, 포커스)         │
└─────────────────────────────────────────────────────────┘

[성공 사례 예시: 반응형 Hero Headline 구현]

설계 요구사항 (REQ-UI-001):
- 데스크탑: 64px, Bold, 좌상단 1/3
- 태블릿: 52px
- 모바일: 42px
- Letter-spacing: -4%

React + Tailwind 구현:
┌─────────────────────────────────────────────────────────┐
│ function HeroHeadline() {                                │
│   return (                                               │
│     <h1 className={`                                     │
│       text-4xl sm:text-5xl md:text-6xl lg:text-7xl      │
│       font-rubik font-bold                               │
│       -tracking-[4%]              // letter-spacing     │
│       text-white                                         │
│       max-w-2xl                                          │
│       py-12 md:py-16 lg:py-24     // 상단 1/3 배치       │
│     `}>                                                  │
│       Swift and Simple Transport                         │
│     </h1>                                                │
│   );                                                     │
│ }                                                        │
│                                                          │
│ @sdd-section: 9.1, 9.2                                   │
│ @req-id: REQ-UI-001                                      │
│ @responsive: 42px(mobile) → 64px(desktop)                │
└─────────────────────────────────────────────────────────┘
```

### Layer 3: Dynamic Spec Prompt (현재 작업)

각 개발 작업 시 다음 정보를 AI에게 제공합니다:

```
[프롬프트 템플릿]

당신은 Targo 웹사이트의 Hero Section을 구현하는 개발자입니다.

## 설계 사양 (SDD 9.1, 9.2)

### 요구사항
- REQ-UI-001: Hero Headline "Swift and Simple Transport" (데스크탑 64px → 모바일 42px)
- REQ-UI-002: Primary CTA "Get Started" (브랜드 레드, 클립 모서리, 44×44px 터치 타겟)
- REQ-UI-003: Video Background (muted, loop, URL 저장)
- REQ-UI-004: Consultation Widget (Liquid Glass 효과, Phone 아이콘)
- REQ-UI-005: 반응형 설계 (모바일 24px → 데스크탑 40px 패딩)
- REQ-UI-006: 접근성 (WCAG 2.1 AA, aria-label, 색상 대비, 포커스)

### 색상/타이포
- Primary Red: #EE3F2C
- Background: #000000
- Text: #FFFFFF
- Font: Rubik
- Letter-spacing: -4%

### 검증 기준
1. 모든 주석에 @sdd-section, @req-id, @wcag 포함
2. Mobile-first Tailwind CSS 구현 (sm:, md:, lg: 프리픽스 사용)
3. 모든 버튼에 aria-label 또는 텍스트 포함
4. 색상 대비 4.5:1 이상 검증
5. 포커스 인디케이터 명확함 (최소 2px)
6. 터치 타겟 최소 44×44px

### 생성할 콘텐츠
다음 React 컴포넌트를 생성하십시오:
- HeroSection (메인 컨테이너)
- VideoBackground (배경 비디오)
- HeroContent (headline + CTA)
- Headline (반응형 텍스트)
- PrimaryButton (클립 코너 버튼)
- ConsultationWidget (Liquid Glass 카드)

### 코드 스타일
- JSDoc 주석 포함
- Tailwind CSS utility-first 패턴
- React Hooks 권장 (useState, useEffect)
- TypeScript 타입 정의 (선택사항)
```

### 프롬프트 사용 흐름

```
1. [사용자 요청] 
   모달 열기 기능 추가, Hero Section에 Subscribe 양식 추가

2. [Layer 1 + Layer 2 + Layer 3 조합]
   System Persona (설계 준수 원칙)
   + Few-Shot Examples (유사 컴포넌트 예시)
   + Dynamic Spec (새로운 요구사항 + 기존 설계)

3. [AI 응답]
   - Subscribe 양식 컴포넌트 생성
   - 설계 스펙에 맞춘 스타일링
   - @sdd-section, @req-id 주석 포함
   - WCAG 2.1 AA 준수 코드

4. [검증]
   - 요구사항 ID 추적성 확인
   - 반응형 브레이크포인트 확인
   - 접근성 체크리스트 검증
```

### 프롬프트 최적화 팁

1. **명확한 요구사항 ID 제시**: 
   - "REQ-UI-002에 따라 Get Started 버튼을 구현하세요"
   - 모호한 표현 피하기

2. **설계와 코드 간 매핑**:
   - "9.2의 Liquid Glass 효과를 구현하되, WCAG 색상 대비를 유지하세요"
   - 트레이드오프 명시하기

3. **검증 기준 명확히**:
   - "모든 요소의 포커스 인디케이터는 최소 2px이어야 합니다"
   - "모바일 터치 타겟은 44×44px 이상이어야 합니다"

4. **구현 예시 참고**:
   - Layer 2의 Few-Shot 예시를 참고하도록 지시
   - "PrimaryButton 예시와 같은 패턴으로 구현하세요"

5. **버전 관리**:
   - 프롬프트 변경 시 버전 번호 부여
   - "Prompt v1.2: Liquid Glass 효과에 color-overlay 제거 추가"

---