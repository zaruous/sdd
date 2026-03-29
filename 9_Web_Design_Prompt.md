# 9 웹디자인 적용 예시: Targo Hero Section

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

## 9.2 TDD 기반 웹페이지 디자인 가이드

### 목표
TDD(Test-Driven Development) 접근법으로 웹페이지 UI/UX 설계, 컴포넌트 개발, 스타일을 안정적으로 구현하고 유지보수성을 높입니다.

### 단계별 플로우
1. **요구사항 명세 (Specification)**
   - 핵심 디자인 시나리오 작성
   - 인터랙션, 반응형 동작, 접근성 요구 포함
2. **테스트 케이스 먼저 작성**
   - 유닛 테스트: 컴포넌트 렌더링, 텍스트/버튼 존재 여부
   - 통합 테스트: 레이아웃 포지셔닝, 스타일 클래스, 이벤트 핸들러
   - E2E 테스트: 사용자 시나리오(페이지 로드, 버튼 클릭, 모달 오픈)
3. **테스트 실패 확인 후 구현 시작**
   - 초기 테스트가 실패하는지 확인 (Red)
   - 컴포넌트 및 스타일 작성 (Green)
   - 리팩터 후 모든 테스트 통과 (Refactor)

### 테스트 도구 스택
- React: `@testing-library/react`, `@testing-library/jest-dom`
- 스타일/유효성: `tailwindcss`, `@testing-library/user-event`
- E2E: `Cypress` 또는 `Playwright`
- 디자인 규칙 검증: `jest-axe` (접근성), `percy` (시각 회귀)

### 예시: Targo Hero Section을 TDD로 구축
1. 유닛 테스트
   - `targoHero` 컴포넌트가 `Swift and Simple Transport` 머리글을 표시하는지
   - `Get Started` 버튼이 존재 및 클릭 가능한지
   - `Book a Free Consultation` 카드가 하단 표시인지
2. 통합 테스트
   - 비디오 백그라운드가 `muted`, `loop`, `playsInline` 속성을 가졌는지
   - 버튼 `clip-path` CSS가 정확히 적용되어 있는지
   - 반응형 브레이크포인트에서 폰트 사이즈 64px → 42px으로 감소
3. E2E 시나리오
   - 데스크탑 뷰로 접속 시 헤드라인 상단 1/3 위치 확인
   - 모바일 뷰로 전환 시 패딩 조정 및 버튼 접근성 확인
   - `Book a Free Consultation` 버튼 클릭 시 전화 아이콘 + 모달/폼 오픈

### TDD 검증 기준
- 테스트 커버리지: UI 렌더링 100%, 인터랙션 90% 이상
- 회귀 방지: 주요 시각 요소(색상, 위치, 반응형 상태) 자동화 검증
- 접근성: `axe` 기준 위반 0

### 팀 운영 팁
- 디자인 시스템 컴포넌트(버튼, 카드, 모달)를 작은 단위로 모듈화하고 테스트 우선 작성
- AI 생성 코드도 동일 TDD 워크플로에서 검증 후 병합
- PR 템플릿에 `TDD 테스트 목록` 항목 추가 (Red-Green-Refactor 기록)

