# 3. 사양-to-구현 상세 설계 (Spec-to-Implementation Design)

### 3.1 모듈 및 컴포넌트 설계 (Module & Component Design)

본 시스템은 상호 독립적인 **3대 핵심 모듈**로 구성됩니다.

1.  **사양 해석 모듈 (Spec Interpreter):**
    *   사용자의 자연어 요구사항을 비구조화된 텍스트에서 구조화된 **Intermediate Representation (IR)**으로 변환합니다.
    *   Entity, API Endpoint, Logic Constraints 등을 추출합니다.
2.  **코드 생성 모듈 (Code Generator):**
    *   IR과 프로젝트의 **Code Template**을 결합하여 실제 소스 코드를 생성합니다.
    *   프로젝트의 코딩 컨벤션(Lint 규칙 등)을 준수하도록 유도합니다.
3.  **검증 모듈 (Validator):**
    *   생성된 코드가 원래 사양과 일치하는지 **AST(Abstract Syntax Tree)** 분석 및 단위 테스트를 통해 검증합니다.
    *   불일치 발생 시 원인을 파악하여 '수정 요청' 프롬프트를 다시 생성 모듈로 전달합니다.

### 3.2 시퀀스 다이어그램 (Sequence Flow)

1.  **[User]** -> 자연어 사양 입력 (예: "로그인 기능을 만들어줘. 이메일 형식 체크가 필요해.")
2.  **[Spec Interpreter]** -> JSON 형태의 명세서 생성 (`{ "feature": "login", "validation": ["email_format"] }`)
3.  **[Code Generator]** -> IR을 바탕으로 `LoginService.ts` 코드 생성
4.  **[Validator]** -> 생성된 코드에 'email_format' 로직이 포함되었는지 정적 분석
5.  **[Validator]** -> (성공 시) 코드 저장 및 배포 준비 / (실패 시) 2단계로 다시 피드백 전달

### 3.3 알고리즘 및 로직 (Algorithms & Logic)

*   **사양 일치도 검증 알고리즘:**
    *   **Keyword Extraction:** 사양의 핵심 키워드가 코드 내 심볼(변수명, 함수명)로 존재하는지 확인.
    *   **Unit Test Matching:** 사양의 비즈니스 규칙(Rule)마다 최소 하나 이상의 테스트 케이스가 생성되었는지 확인.
*   **코드 생성 의사코드 (Pseudocode):**
    ```python
    def generate_code_flow(user_input):
        spec_json = interpret_natural_language(user_input)
        context = retrieve_project_knowledge(spec_json)
        
        raw_code = llm.generate(prompt=spec_json + context)
        
        while not validate(raw_code, spec_json):
            error_feedback = analyze_failure(raw_code, spec_json)
            raw_code = llm.refine(raw_code, error_feedback)
            
        return raw_code
    ```

### 3.4 클래스 다이어그램 (AI-Domain Relationship)

*   **SpecModel:** 사양의 메타데이터(Version, Author, Requirements) 관리.
*   **CodeEntity:** 생성된 소스 파일 정보와 매핑된 사양 정보(Traceability) 관리.
*   **AIPromptContext:** LLM에 전달되는 동적 컨텍스트(History, RAG data) 관리.
