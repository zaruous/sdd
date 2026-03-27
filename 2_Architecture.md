# 2. AI 및 시스템 아키텍처 설계 (AI & System Architecture)

---

## 2.1 전체 시스템 구조 (Overall System Structure)

본 시스템은 사용자의 자연어 사양을 입력받아 정형 데이터로 변환하고, 이를 기반으로 코드를 생성하는 **3-Layer Orchestration** 구조를 따릅니다.

```
┌─────────────────────────────────────────────────────┐
│           Layer 1: Input & Spec Layer                │
│   사용자 자연어 입력 → JSON/YAML 구조화 사양 변환     │
└─────────────────────┬───────────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────────┐
│        Layer 2: AI Orchestration Layer (Core)        │
│   LLM 엔진 · RAG · Agentic ReAct · 코드 생성 전략    │
└─────────────────────┬───────────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────────┐
│      Layer 3: Generation & Validation Layer          │
│   코드 출력 · 정적 분석 · 단위 테스트 · 피드백 루프  │
└─────────────────────────────────────────────────────┘
```

### 각 레이어 역할

| 레이어 | 역할 | 주요 처리 내용 |
|--------|------|----------------|
| **Input & Spec Layer** | 사양 정규화 | 자연어 요구사항을 JSON/YAML 구조로 변환, 버전 관리 |
| **AI Orchestration Layer** | 핵심 AI 처리 | LLM 엔진이 사양 해석 및 코드 생성 전략 수립 (Agentic Workflow) |
| **Generation & Validation Layer** | 코드 생성 및 검증 | 최종 코드 출력 후 정적 분석, 단위 테스트 유효성 검사 |

---

## 2.2 기술 스택 (Tech Stack)

| 영역 | 선택 기술 | 선정 이유 |
|------|-----------|-----------|
| **AI Engine** | Google Gemini (Pro/Flash) 또는 OpenAI GPT-4o | 높은 코드 생성 품질, 대용량 컨텍스트 윈도우 지원 |
| **Orchestration Framework** | LangChain 또는 LlamaIndex | RAG 파이프라인 구성 및 에이전트 워크플로우 관리 |
| **Language & Runtime** | Python (FastAPI) 또는 Node.js (TypeScript) | 초기 지원 언어와의 통일성, 생태계 성숙도 |
| **Vector Database** | Pinecone 또는 Chroma | 도메인 지식 및 코드 템플릿 임베딩 저장·검색 |
| **Infrastructure** | AWS Lambda/Fargate 또는 온프레미스 GPU 서버 | 트래픽 탄력성 확보 및 고성능 추론 환경 지원 |
| **Static Analysis** | SonarQube, Snyk | 생성 코드의 보안 취약점 및 품질 자동 검사 |
| **CI/CD** | GitHub Actions 또는 GitLab CI | AI 생성 코드의 Lint·Test·병합 자동화 |

---

## 2.3 디자인 패턴 (Design Patterns)

### RAG (Retrieval-Augmented Generation)
기존 소스 코드 패턴과 도메인 사전을 벡터 DB에서 검색하여 AI가 **"이 프로젝트의 스타일"** 에 맞는 코드를 생성하도록 유도합니다.  
→ 할루시네이션 감소 및 프로젝트 코딩 컨벤션 준수율 향상.

### Agentic ReAct (Reasoning and Acting)
AI가 사양을 보고 바로 코드를 작성하는 것이 아니라, **"설계 → 검토 → 구현 → 수정"** 의 단계를 스스로 밟도록 설계합니다.  
→ 복잡한 비즈니스 로직에서의 오류율 감소.

### Spec-to-JSON Pipeline
모든 자연어 사양은 우선 엄격한 **JSON 스키마(IR)** 로 변환되어 시스템 내부의 **Single Source of Truth** 역할을 수행합니다.  
→ 사양-코드 간 추적성(Traceability) 확보의 기반.

```
자연어 사양 입력
       │
       ▼
  JSON Schema 변환 (IR 생성)  ←── Single Source of Truth
       │
  ┌────┴────┐
  ▼         ▼
코드 생성  테스트 생성
  │         │
  └────┬────┘
       ▼
   검증 (Validator)
```

---

## 2.4 배포 구조 (Deployment Structure)

### Hybrid Cloud Architecture

```
[ 사용자 / IDE 플러그인 / CI-CD 도구 ]
               │
        API Gateway (HTTPS)
               │
   ┌───────────┴───────────┐
   │                       │
[ Private Cloud ]    [ Public AI API ]
  - 사양 데이터 저장       - Gemini / GPT-4o 추론
  - PII 마스킹 처리        - 대규모 컨텍스트 처리
  - 감사 로그 관리         - 임베딩 생성
```

- **보안이 중요한 사양 데이터**는 프라이빗 클라우드에서 처리하여 데이터 유출 위험을 차단합니다.
- **대규모 추론**이 필요한 부분은 퍼블릭 AI API(Gemini API 등)를 활용하여 비용과 성능을 최적화합니다.

### CI/CD Pipeline Integration

AI가 생성한 코드는 Git에 커밋되기 전, 다음 자동화 단계를 거칩니다.

```
AI 코드 생성
    │
    ▼
Linting (ESLint / Pylint)
    │
    ▼
Unit Test 실행 (TDG 생성 테스트)
    │
    ▼
Security Scan (Snyk / SonarQube)
    │
    ▼
Staging 브랜치 커밋 → 인간 리뷰 → Main 브랜치 병합
```
