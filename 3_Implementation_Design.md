# 3. 사양-to-구현 상세 설계 (Spec-to-Implementation Design)

---

## 3.1 모듈 및 컴포넌트 설계 (Module & Component Design)

본 시스템은 상호 독립적인 **3대 핵심 모듈**로 구성됩니다.

```
┌─────────────────────────────────────────────────────────┐
│                   SDD 처리 파이프라인                     │
│                                                         │
│  [자연어 사양 입력]                                       │
│         │                                               │
│         ▼                                               │
│  ┌──────────────────┐                                   │
│  │ Spec Interpreter │  ← 자연어 → IR(JSON) 변환         │
│  └────────┬─────────┘                                   │
│           │ IR (Intermediate Representation)            │
│           ▼                                             │
│  ┌──────────────────┐    ┌───────────────────┐          │
│  │  Code Generator  │◄───│  Vector DB (RAG)  │          │
│  └────────┬─────────┘    └───────────────────┘          │
│           │ 생성된 코드                                   │
│           ▼                                             │
│  ┌──────────────────┐                                   │
│  │    Validator     │  ← AST 분석 + 단위 테스트          │
│  └────────┬─────────┘                                   │
│           │                                             │
│     ┌─────┴──────┐                                      │
│     ▼            ▼                                      │
│  [성공: 저장]  [실패: 피드백 → Code Generator 재시도]    │
└─────────────────────────────────────────────────────────┘
```

### 모듈별 상세 정의

**1. 사양 해석 모듈 (Spec Interpreter)**
- 사용자의 자연어 요구사항을 비구조화된 텍스트에서 구조화된 **IR(Intermediate Representation)** 으로 변환합니다.
- Entity, API Endpoint, Logic Constraints, Validation Rule 등을 추출합니다.
- 출력 형식: 엄격한 JSON 스키마 (Single Source of Truth)

**2. 코드 생성 모듈 (Code Generator)**
- IR과 프로젝트의 **Code Template** 을 결합하여 실제 소스 코드를 생성합니다.
- RAG를 통해 검색된 프로젝트 컨벤션(Lint 규칙, 코딩 스타일)을 준수하도록 유도합니다.
- 생성된 모든 파일 상단에 `@spec-id` 주석을 삽입하여 원본 사양과의 연결을 유지합니다.

**3. 검증 모듈 (Validator)**
- 생성된 코드가 원래 사양과 일치하는지 **AST(Abstract Syntax Tree)** 분석 및 단위 테스트를 통해 검증합니다.
- 불일치 발생 시 원인을 분석하여 '수정 요청' 피드백 프롬프트를 코드 생성 모듈로 전달합니다.

---

## 3.2 시퀀스 다이어그램 (Sequence Flow)

자연어 사양이 최종 코드로 변환되기까지의 전체 상호작용 흐름입니다.

```
[User]          [Spec Interpreter]     [Code Generator]     [Validator]
  │                    │                      │                  │
  │── 자연어 사양 입력 ──►│                      │                  │
  │  "로그인 기능,        │                      │                  │
  │   이메일 검증 필요"   │                      │                  │
  │                    │                      │                  │
  │             JSON IR 생성                   │                  │
  │         { "feature": "login",              │                  │
  │           "validation":                   │                  │
  │            ["email_format"] }             │                  │
  │                    │── IR + RAG Context ──►│                  │
  │                    │                      │                  │
  │                    │               LoginService.ts 생성       │
  │                    │                      │── 코드 전달 ──────►│
  │                    │                      │                  │
  │                    │                      │  AST 분석:        │
  │                    │                      │  email_format     │
  │                    │                      │  로직 존재 확인   │
  │                    │                      │                  │
  │                    │            [실패 시] ◄─│── 에러 피드백 ───│
  │                    │                      │  ERR_VAL_001     │
  │                    │                      │  재생성 루프      │
  │                    │                      │                  │
  │◄─────────── 최종 코드 반환 + 검증 완료 ──────────────────────│
```

**단계별 설명**

| 단계 | 처리 주체 | 내용 |
|------|-----------|------|
| 1 | User | 자연어 사양 입력 |
| 2 | Spec Interpreter | JSON 형태의 IR 생성 |
| 3 | Code Generator | IR + RAG 컨텍스트 기반 소스 코드 생성 |
| 4 | Validator | AST 분석으로 사양 키워드·로직 포함 여부 확인 |
| 5-A | (성공) | 코드 저장 및 배포 준비 |
| 5-B | (실패) | 에러 피드백을 Code Generator에 주입 → 재생성 루프 |

---

## 3.3 알고리즘 및 로직 (Algorithms & Logic)

### 사양 일치도 검증 알고리즘

**Keyword Extraction**
- 사양의 핵심 키워드(비즈니스 용어, 기능명)가 생성된 코드 내 심볼(변수명, 함수명, 클래스명)로 존재하는지 확인합니다.

**Unit Test Matching**
- 사양의 비즈니스 규칙(Rule)마다 최소 하나 이상의 테스트 케이스가 생성되었는지 확인합니다.

### 코드 생성 Pseudocode (자가 수정 루프 포함)

```python
def generate_code_flow(user_input: str) -> str:
    # Step 1: 자연어 → 구조화된 IR 변환
    spec_json = interpret_natural_language(user_input)
    
    # Step 2: RAG - 프로젝트 지식 베이스 검색
    context = retrieve_project_knowledge(spec_json)
    
    # Step 3: LLM 코드 생성
    raw_code = llm.generate(prompt=build_prompt(spec_json, context))
    
    # Step 4: 자가 수정 루프 (최대 재시도 횟수: MAX_RETRY)
    retry_count = 0
    while not validate(raw_code, spec_json):
        if retry_count >= MAX_RETRY:
            raise ValidationError("최대 재시도 횟수 초과 - 수동 검토 필요")
        
        error_feedback = analyze_failure(raw_code, spec_json)
        raw_code = llm.refine(
            code=raw_code,
            feedback=error_feedback,
            spec=spec_json
        )
        retry_count += 1
    
    # Step 5: @spec-id 주석 삽입 후 반환
    return inject_spec_id(raw_code, spec_json["id"])
```

### 검증 판정 기준

| 검증 항목 | 판정 기준 | 실패 시 처리 |
|-----------|-----------|-------------|
| 키워드 존재 여부 | 사양 키워드 100% 심볼 매핑 | 재생성 피드백 주입 |
| 테스트 케이스 매핑 | 규칙 당 테스트 1개 이상 | 테스트 추가 생성 요청 |
| 정적 코드 분석 | Lint 오류 0건 | Lint 오류 목록 피드백 |
| 보안 취약점 스캔 | Critical/High 취약점 0건 | 보안 수정 요청 |

---

## 3.4 클래스 다이어그램 (AI-Domain Relationship)

```
┌──────────────────────────────────────────────────────────────┐
│                       도메인 클래스 관계                        │
│                                                              │
│  ┌─────────────────┐          ┌──────────────────────┐       │
│  │   SpecModel     │  1    N  │    Requirement       │       │
│  │─────────────────│◄─────────│──────────────────────│       │
│  │ id: UUID        │          │ id: UUID             │       │
│  │ version: String │          │ spec_id: UUID (FK)   │       │
│  │ author: String  │          │ name: String         │       │
│  │ status: Enum    │          │ description: String  │       │
│  │ created_at: DT  │          │ priority: Enum       │       │
│  └─────────────────┘          └──────────┬───────────┘       │
│                                          │ 1                  │
│                                          │                    │
│                                          │ N                  │
│                               ┌──────────▼───────────┐       │
│                               │    CodeEntity        │       │
│                               │──────────────────────│       │
│                               │ id: UUID             │       │
│                               │ req_id: UUID (FK)    │       │
│                               │ file_path: String    │       │
│                               │ symbol: String       │       │
│                               │ spec_id_tag: String  │       │
│                               └──────────┬───────────┘       │
│                                          │ 1                  │
│                                          │                    │
│                                          │ 1                  │
│                               ┌──────────▼───────────┐       │
│                               │  ValidationResult    │       │
│                               │──────────────────────│       │
│                               │ id: UUID             │       │
│                               │ entity_id: UUID (FK) │       │
│                               │ score: Float (0~1)   │       │
│                               │ test_passed: Boolean │       │
│                               │ retry_count: Integer │       │
│                               └──────────────────────┘       │
│                                                              │
│  ┌──────────────────────────────────────────────────┐        │
│  │              AIPromptContext                     │        │
│  │──────────────────────────────────────────────────│        │
│  │ session_id: UUID                                 │        │
│  │ spec_json: JSON           (현재 처리 중인 IR)      │        │
│  │ rag_context: List[String] (검색된 프로젝트 지식)   │        │
│  │ history: List[Message]    (대화 히스토리)          │        │
│  │ retry_count: Integer                             │        │
│  └──────────────────────────────────────────────────┘        │
└──────────────────────────────────────────────────────────────┘
```

### 클래스 책임 요약

| 클래스 | 책임 |
|--------|------|
| **SpecModel** | 사양의 최상위 메타데이터(버전, 작성자, 상태) 관리 |
| **Requirement** | 사양을 구성하는 개별 기능 요구사항 단위 관리 |
| **CodeEntity** | AI가 생성한 소스 파일·함수·클래스 정보 및 원본 사양과의 Traceability 관리 |
| **ValidationResult** | 각 CodeEntity의 검증 결과(점수, 테스트 통과 여부, 재시도 횟수) 저장 |
| **AIPromptContext** | LLM에 전달되는 동적 컨텍스트(IR, RAG 데이터, 대화 이력) 관리 |
