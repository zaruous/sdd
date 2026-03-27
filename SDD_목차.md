# 📂 AI 기반 사양 주도 개발 (Spec-Driven Development) SDD 목차

> 본 문서는 AI 기반 SDD(Spec-Driven Development) 프로젝트의 전체 설계 문서 목차입니다.  
> 모든 장(章)은 실제 작성된 문서 내용을 기준으로 동기화되어 있습니다.

---

## 1. 개요 (Introduction) → `1_Introduction.md`

- **1.1 배경 및 목적:** 전통적 개발의 한계(Specification Drift)와 LLM 기술 진보를 통한 SDD 패러다임의 필요성
- **1.2 방법론 비교 (SDD vs TDD):** TDD와 AI 기반 SDD의 개발 루프, 주도권, 추상화 수준, 변경 대응 방식 비교표
- **1.3 개발 패러다임 정의:** 기존 SDD vs AI 기반 SDD(Spec-to-Implementation), AI 활용 전략 (Prompt-as-Spec, Context Optimization, RAG)
- **1.4 범위:** 데이터 모델(ERD/DDL/DTO), 비즈니스 로직, 인터페이스, UI, 테스트 등 AI가 처리하는 사양의 범위
- **1.5 용어 정의:** 프롬프트, 컨텍스트 윈도우, Hallucination, RAG, Chain-of-Thought(CoT) 등 AI 특유 용어 정리
- **1.6 참고 문헌:** OpenAPI OAS 3.1.0, Google/OpenAI LLM 문서, DDD(Eric Evans), TDD(Kent Beck)

---

## 2. AI 및 시스템 아키텍처 설계 (AI & System Architecture) → `2_Architecture.md`

- **2.1 전체 시스템 구조:** 3-Layer Orchestration 구조 (Input & Spec Layer / AI Orchestration Layer / Generation & Validation Layer)
- **2.2 기술 스택:** AI 엔진(Gemini/GPT-4o), Orchestration 프레임워크(LangChain/LlamaIndex), 언어/런타임, 벡터 DB(Pinecone/Chroma), 인프라 선정 이유
- **2.3 디자인 패턴:** RAG, Agentic ReAct(Reasoning and Acting), Spec-to-JSON Pipeline 적용 패턴
- **2.4 배포 구조:** Hybrid Cloud 아키텍처 (프라이빗 + 퍼블릭 AI API), CI/CD Pipeline 자동화 통합 전략

---

## 3. 사양-to-구현 상세 설계 (Spec-to-Implementation Design) → `3_Implementation_Design.md`

- **3.1 모듈 및 컴포넌트 설계:** Spec Interpreter(IR 변환) / Code Generator(코드 생성) / Validator(AST 검증) 3대 핵심 모듈 정의
- **3.2 시퀀스 다이어그램:** 자연어 사양 입력 → JSON 명세 생성 → 코드 생성 → 정적 검증 → 피드백 루프 전체 흐름
- **3.3 알고리즘 및 로직:** 사양 일치도 검증 알고리즘 (Keyword Extraction, Unit Test Matching), 코드 생성 Pseudocode (자가 수정 루프 포함)
- **3.4 클래스 다이어그램:** SpecModel / CodeEntity / AIPromptContext AI-Domain 객체 관계 및 Traceability 구조

---

## 4. 인터페이스 및 프롬프트 설계 (Interface & Prompt Design) → `4_Interface_Prompt_Design.md`

- **4.1 외부 인터페이스:** RESTful API 명세 (`POST /v1/spec/interpret`, `POST /v1/code/generate`, `GET /v1/validation/status`)
- **4.2 프롬프트 설계:** 계층형 프롬프트 구조 (System Persona Prompt / Few-Shot Context / Template-based Spec Prompt), 제약 조건 및 규칙 정의
- **4.3 내부 인터페이스:** Spec-to-Code Traceability (`@spec-id` 주석), 표준화된 Feedback Loop 에러 프로토콜 (`ERR_VAL_*`)
- **4.4 사용자 인터페이스 (UI/UX):** 실시간 Spec 구조화 렌더링, Confidence Score(%) 시각화 가이드

---

## 5. 데이터 설계 (Data Design) → `5_Data_Design.md`

- **5.1 논리 데이터 모델:** Specification / Requirement / GeneratedEntity / ValidationResult 엔티티 관계 및 N:1 관계 구조 (ERD)
- **5.2 데이터 사전:** 표준 명칭 가이드 (user_id UUID, created_at DateTime, spec_version Semantic, status Enum: PENDING/GENERATED/VALIDATED/FAILED)
- **5.3 AI 및 벡터 데이터 설계:** Vector DB Index(`project-knowledge-base`) 구조, Feedback Loop Storage `(Wrong/Correct Code, Error Reason)` 쌍, Fine-tuning 및 Few-shot 활용 전략
- **5.4 물리 데이터 구조:** PostgreSQL (정형 사양 메타데이터/로그) / AWS S3 (코드 스냅샷/AI 응답 로그) / Redis (세션 컨텍스트/실시간 검증 상태)

---

## 6. 비기능적 요구사항 및 제약사항 (Non-functional Requirements) → `6_NonFunctional_Requirements.md`

- **6.1 성능 및 확장성:** 추론 응답 시간 30초 이내, 메시지 큐(RabbitMQ/Kafka) 비동기 처리, Token Optimization 전략
- **6.2 보안 설계:** Prompt Injection 전처리 방지, 생성 코드 정적 보안 스캔(SonarQube/Snyk), PII 데이터 가명화(Masking) 처리
- **6.3 가용성 및 복구:** Model Fallback 전략 (주 모델 장애 시 보조 모델 자동 전환), Spec Versioning(Git 방식), Hallucination Monitoring(80% 임계값 경고)
- **6.4 제약사항:** 초기 버전 TypeScript/Python 한정, 클라우드 AI API 점검 시간에 따른 서비스 일부 제한 가능

---

## 7. 검증 및 테스트 계획 (Validation & Test Plan) → `7_Validation_Test_Plan.md`

- **7.1 TDG(Test-Driven Generation) 전략:** Phase 1 테스트 생성(Spec-to-Test, Red) → Phase 2 구현 생성(Spec-to-Code) → Phase 3 자동 실행 및 자가 수정(Green & Healing)
- **7.2 TDD vs TDG 프로세스 비교:** 테스트 작성 주체(인간 vs AI), 코드 작성 순서, 실패 처리 방식, 최종 목표 비교표
- **7.3 요구사항 추적표 (Traceability Matrix):** 사양 ID ↔ 구현 파일/심볼 ↔ 테스트 코드 ↔ 검증 상태 매핑 관리
- **7.4 AI 성능 및 품질 지표:** TDG Success Rate, Self-Correction Efficiency(목표: 2회 이내), Code Coverage(기준: 85% 이상)
- **7.5 최종 승인 및 배포:** Staging 전이 조건, 인간 개발자 Reasoning Path 리뷰(Human-in-the-loop), 메인 브랜치 병합 기준

---

## 8. AI 컨텐츠 적용 가이드 (AI Content Application Guide) → `8_AI_Content_Application_Guide.md`

- **8.1 가이드 개요:** 가치 창출이 크고 리스크가 낮은 영역부터 단계적으로 AI를 적용하는 전략의 필요성
- **8.2 AI 적용 컨텐츠 분류:** 인프라/데이터(최상) / 비즈니스 로직(상) / 인터페이스(중) / 품질·문서(최상) / 핵심 엔진(하) 적합도 분류표
- **8.3 AI 적용 적합성 판단 매트릭스:** 표준화 정도 × 비즈니스 가산점 기준 Type A(무조건 적용) / B(단계적) / C(선택적) / D(수동 권장) 분류
- **8.4 도입 로드맵:** Step 1 Pilot(인프라 자동화) → Step 2 Expansion(비즈니스 로직/테스트) → Step 3 Optimization(UI/도메인 지식 내재화)
- **8.5 주의 사항 및 제약:** 보안 규정 준수(PII 마스킹), Human-in-the-loop 원칙, 할루시네이션 경계 영역(암호화/수학 로직) 명시

---

## 💡 변경 이력 (Changelog)

| 버전 | 변경 내용 | 비고 |
|------|-----------|------|
| v1.0 | 최초 목차 작성 | AI 기반 SDD 패러다임 반영 |
| v1.1 | 실제 문서 내용 기준으로 전체 목차 동기화 | 1장 절 재정렬, 3~5장 순서 수정, 6.4 추가, 7장 전면 재작성, 8장 신규 추가 |

---

> 본 SDD는 전통적인 설계 문서 구조를 유지하면서, AI 기반 사양 주도 개발 흐름을 완전히 반영하도록 설계되었습니다.
