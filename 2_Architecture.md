# 2. AI 및 시스템 아키텍처 설계 (AI & System Architecture)

### 2.1 전체 시스템 구조 (Overall System Structure)

본 시스템은 사용자의 자연어 사양을 입력받아 정형 데이터로 변환하고, 이를 기반으로 코드를 생성하는 **3-Layer Orchestration** 구조를 따릅니다.

1.  **Input & Spec Layer:** 사용자의 요구사항(Spec)을 입력받아 구조화(JSON/YAML)합니다.
2.  **AI Orchestration Layer (Core):** LLM 엔진이 사양을 해석하고, 코드 생성 전략을 수립합니다. (Agentic Workflow)
3.  **Generation & Validation Layer:** 최종 코드를 출력하고, 정적 분석 및 단위 테스트를 통해 유효성을 검사합니다.

### 2.2 기술 스택 (Tech Stack)

*   **AI Engine:** Google Gemini (Pro/Flash) 또는 OpenAI GPT-4o
*   **Orchestration Framework:** LangChain 또는 LlamaIndex (RAG 연동용)
*   **Language & Runtime:** Python (FastAPI) 또는 Node.js (TypeScript)
*   **Vector Database:** Pinecone 또는 Chroma (도메인 지식 및 코드 템플릿 저장용)
*   **Infrastructure:** AWS Lambda/Fargate 또는 Docker 기반 온프레미스 GPU 서버

### 2.3 디자인 패턴 (Design Patterns)

*   **RAG (Retrieval-Augmented Generation):** 기존 소스 코드 패턴과 도메인 사전을 검색하여 AI가 '이 프로젝트의 스타일'에 맞는 코드를 생성하도록 유도합니다.
*   **Agentic ReAct (Reasoning and Acting):** AI가 사양을 보고 바로 코드를 짜는 것이 아니라, "설계 -> 검토 -> 구현 -> 수정"의 단계를 스스로 밟도록 설계합니다.
*   **Spec-to-JSON Pipeline:** 모든 자연어 사양은 우선 엄격한 JSON 스키마로 변환되어 시스템 내부의 'Single Source of Truth' 역할을 수행합니다.

### 2.4 배포 구조 (Deployment Structure)

*   **Hybrid Cloud Architecture:**
    *   보안이 중요한 사양 데이터는 프라이빗 클라우드에서 처리.
    *   대규모 추론이 필요한 부분은 퍼블릭 AI API(Gemini API 등)를 활용.
*   **CI/CD Pipeline Integration:** AI가 생성한 코드는 즉시 Git에 커밋되기 전, 자동화된 Linting 및 Test 단계를 거칩니다.
