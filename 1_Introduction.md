# 1. 개요 (Introduction)

---

## 1.1 배경 및 목적 (Background & Objectives)

### 전통적 개발의 한계

기존 소프트웨어 개발 프로세스에서는 사양(Specification) 정의와 실제 구현(Implementation) 사이의 간극이 고질적인 문제로 존재합니다. 사양이 변경될 때마다 수동으로 코드를 수정해야 하며, 이 과정에서 휴먼 에러로 인한 사양과 코드의 불일치(**Specification Drift**) 문제가 빈번하게 발생합니다.

### AI 기술의 진보와 기회

최근 대규모 언어 모델(LLM)의 발전으로 자연어 사양을 정밀하게 해석하고 고품질의 소스 코드를 생성하는 것이 가능해졌습니다. 이는 단순한 코드 자동 완성을 넘어, 사양(Spec) 자체를 **"실행 가능한 코드(Executable Spec)"** 로 변환할 수 있는 패러다임 전환의 기회를 제공합니다.

---

## 1.2 방법론 비교: SDD vs TDD (Comparative Analysis)

본 시스템이 지향하는 AI 기반 SDD는 전통적인 TDD의 가치를 계승하면서도, AI의 자동화 능력을 결합하여 한 단계 높은 추상화 계층에서 개발을 진행합니다.

| 비교 항목 | TDD (Test-Driven Development) | AI 기반 SDD (Spec-Driven Development) |
|-----------|-------------------------------|---------------------------------------|
| **출발점** | 실패하는 테스트 코드 작성 | 구조화된 사양(Specification) 정의 |
| **주도권** | 개발자 (인간) | AI 오케스트레이터 + 인간(Reviewer) |
| **개발 루프** | Red → Green → Refactor ¹ | Spec → AI Gen (Code/Test) → Validation |
| **추상화 수준** | 로우레벨 구현 단위 중심 | 비즈니스 로직 및 아키텍처 중심 |
| **변경 대응** | 테스트 코드 수정 후 구현 수정 | 사양(Spec) 수정 시 코드/테스트 일괄 재생성 |
| **장점** | 견고한 코드 품질 및 설계 개선 | 개발 속도 극대화 및 사양-코드 일치성 보장 |

> ¹ **Red → Green → Refactor:** 테스트 러너가 실패 시 빨간색, 통과 시 초록색으로 결과를 표시하는 데서 유래한 TDD 고유 표현입니다. Red = 실패하는 테스트 작성, Green = 테스트를 통과할 최소 구현 코드 작성, Refactor = 동작을 유지하면서 코드 품질 개선.

**핵심 차이점:**  
TDD는 "코드가 올바르게 작동하는가?"에 집중하는 반면, SDD는 **"코드가 원래의 의도(사양)를 충실히 반영하고 있는가?"** 에 더 큰 가치를 둡니다.  
SDD 환경에서 TDD는 AI가 코드를 생성하기 전 테스트를 먼저 생성하는 **TDG(Test-Driven Generation)** 형태로 내재화됩니다.

---

## 1.3 개발 패러다임 정의 (Development Paradigm)

본 프로젝트는 SDD의 철학을 유지하면서도, LLM을 통해 사양에서 구현까지의 과정을 자동화하는 새로운 패러다임을 제안합니다.

- **기존 SDD:** 사양을 작성한 후 이를 수동으로 코드로 변환하거나 규칙 기반 코드 생성기를 사용하는 방식.
- **AI 기반 SDD (Spec-to-Implementation):** 자연어 또는 정형화된 사양을 입력하면, AI가 이를 해석하여 비즈니스 로직, 테스트 케이스, API 문서 등을 통합적으로 생성하는 방식.

### AI 활용 전략

| 전략 | 설명 |
|------|------|
| **Prompt-as-Spec** | 정교하게 설계된 프롬프트를 사양의 일부로 간주하여 관리합니다. |
| **Context Optimization** | 모델의 컨텍스트 윈도우 내에 도메인 지식(RAG)을 주입하여 생성 정확도를 극대화합니다. |
| **TDG(Test-Driven Generation)** | 구현 코드 생성 전 테스트를 먼저 생성하여 사양 일치도를 검증합니다. |

---

## 1.4 범위 (Scope)

본 AI 기반 SDD 시스템이 자동 생성 및 검증 대상으로 처리하는 사양의 범위는 다음과 같습니다.

| # | 범위 영역 | 생성 결과물 |
|---|-----------|-------------|
| 1 | **데이터 모델 (Data Model)** | 엔티티 관계도(ERD), DDL, DTO |
| 2 | **비즈니스 로직 (Business Logic)** | 서비스 레이어 로직, 유효성 검증 규칙 |
| 3 | **인터페이스 (Interface)** | RESTful API 엔드포인트, 클라이언트 연동 코드 |
| 4 | **사용자 인터페이스 (UI)** | 사양 기반 화면 레이아웃, 컴포넌트 구조 |
| 5 | **테스트 (Validation)** | 단위 테스트 및 통합 테스트 시나리오 |

---

## 1.5 용어 정의 (Definitions)

| 용어 | 정의 |
|------|------|
| **프롬프트 (Prompt)** | AI 모델에게 전달하는 지시사항 및 사양 정보의 총합. |
| **컨텍스트 윈도우 (Context Window)** | AI 모델이 한 번에 처리할 수 있는 정보의 최대 양. |
| **할루시네이션 (Hallucination)** | AI가 사실과 다르거나 논리적이지 않은 정보를 생성하는 현상. |
| **RAG (Retrieval-Augmented Generation)** | 외부 데이터를 검색하여 AI의 답변 정확도를 높이는 기법. |
| **Chain-of-Thought (CoT)** | AI가 중간 추론 과정을 거치도록 유도하는 프롬프트 기법. |
| **Specification Drift** | 사양 변경 시 코드가 이를 반영하지 못해 발생하는 사양-코드 불일치 현상. |
| **TDG (Test-Driven Generation)** | AI가 구현 코드 생성 전 테스트 코드를 먼저 생성하는 SDD 내재화 전략. |
| **IR (Intermediate Representation)** | 자연어 사양을 JSON/YAML 등 구조화된 형태로 변환한 중간 표현. |

---

## 1.6 참고 문헌 (References)

1. OpenAPI Specification (OAS) 3.1.0 — https://spec.openapis.org/oas/v3.1.0
2. Google / OpenAI LLM Documentation & Best Practices
3. *Domain-Driven Design* — Eric Evans
4. *Test-Driven Development: By Example* — Kent Beck
5. LangChain Documentation — https://docs.langchain.com
6. RAG (Retrieval-Augmented Generation) — Lewis et al., 2020
