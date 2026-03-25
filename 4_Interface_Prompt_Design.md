# 4. 인터페이스 및 프롬프트 설계 (Interface & Prompt Design)

### 4.1 외부 인터페이스 (External Interface)

본 시스템은 RESTful API를 통해 외부 시스템(IDE 플러그인, CI/CD 툴 등)과 연동됩니다.

*   **API 명세:**
    *   `POST /v1/spec/interpret`: 자연어 사양을 입력받아 구조화된 JSON 반환.
    *   `POST /v1/code/generate`: JSON 사양을 입력받아 소스 코드 파일 목록 반환.
    *   `GET /v1/validation/status`: 생성된 코드의 사양 일치도 및 테스트 통과 여부 조회.

### 4.2 프롬프트 설계 (Prompt Engineering Strategy)

AI 모델의 성능을 극대화하기 위해 다음과 같은 **계층형 프롬프트** 구조를 사용합니다.

1.  **System Persona Prompt:**
    *   역할 부여: "당신은 10년 차 시니어 풀스택 개발자이자 사양 준수를 최우선으로 하는 코드 아키텍트입니다."
    *   제약 조건: "항상 사양에 명시되지 않은 기능을 임의로 추가하지 마십시오."
2.  **Few-Shot Prompt (Context):**
    *   이전 성공 사례(사양-코드 쌍)를 제공하여 일관된 코드 스타일을 유지합니다.
3.  **Template-based Spec Prompt:**
    ```text
    [Project Info]
    Language: TypeScript
    Framework: Express.js
    
    [User Specification]
    { 구조화된 사양 데이터 }
    
    [Rules]
    1. 모든 서비스 함수에는 JSDoc 주석을 포함할 것.
    2. 오류 처리는 반드시 전역 미들웨어를 활용할 것.
    ```

### 4.3 내부 인터페이스 (Internal Data Protocol)

*   **Spec-to-Code Mapping:**
    *   모든 생성된 소스 파일 상단에 `@spec-id` 주석을 추가하여 원본 사양과의 추적성(Traceability)을 확보합니다.
*   **Feedback Loop Protocol:**
    *   검증 모듈에서 발견된 오류는 `{ "code": "ERR_VAL_001", "message": "Missing email validation logic" }`와 같은 표준화된 에러 객체로 변환되어 AI의 재생성 프롬프트에 자동 주입됩니다.

### 4.4 사용자 인터페이스 (UI/UX) 가이드

*   **Spec Input Interface:** 사용자가 자연어를 입력하면서 실시간으로 구조화된 사양(Entity 리스트 등)이 옆 화면에 렌더링되어 즉각적인 피드백을 제공합니다.
*   **Confidence Score Visualization:** AI가 생성한 코드의 '사양 준수 확신도'를 %로 표시하여 개발자가 리뷰 우선순위를 정할 수 있도록 돕습니다.
