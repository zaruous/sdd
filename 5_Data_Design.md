# 5. 데이터 설계 (Data Design)

---

## 5.1 논리 데이터 모델 (Logical Data Model)

시스템은 **사양(Spec)** 을 중심으로 모든 데이터가 연결되는 구조를 가집니다.

### 엔티티 관계도 (ERD)

```
┌──────────────────┐       ┌──────────────────────┐
│  Specification   │ 1   N │     Requirement      │
│──────────────────│◄──────│──────────────────────│
│ id (PK)          │       │ id (PK)              │
│ title            │       │ spec_id (FK)         │
│ version          │       │ name                 │
│ author           │       │ description          │
│ status           │       │ priority             │
│ created_at       │       │ created_at           │
│ updated_at       │       └──────────┬───────────┘
└──────────────────┘                  │ 1
                                      │
                                      │ N
                           ┌──────────▼───────────┐
                           │    CodeEntity        │
                           │──────────────────────│
                           │ id (PK)              │
                           │ req_id (FK)          │
                           │ file_path            │
                           │ symbol_name          │
                           │ spec_id_tag          │
                           │ generated_at         │
                           └──────────┬───────────┘
                                      │ 1
                                      │
                                      │ 1
                           ┌──────────▼───────────┐
                           │  ValidationResult    │
                           │──────────────────────│
                           │ id (PK)              │
                           │ entity_id (FK)       │
                           │ score (Float)        │
                           │ test_passed (Bool)   │
                           │ retry_count (Int)    │
                           │ validated_at         │
                           └──────────────────────┘
```

### 엔티티 책임 정의

| 엔티티 | 역할 |
|--------|------|
| **Specification** | 프로젝트의 최상위 명세. 버전 정보와 전체 상태 관리. |
| **Requirement** | 사양을 구성하는 개별 기능 요구사항 단위. (예: "로그인 유효성 검사") |
| **CodeEntity** | AI가 생성한 파일·함수·클래스 정보. 원본 Requirement와 N:1 관계. |
| **ValidationResult** | 각 CodeEntity의 테스트 통과 여부 및 사양 일치도 점수 저장. |

---

## 5.2 데이터 사전 (Data Dictionary)

AI가 사양을 정확히 해석하고 일관된 코드를 생성하기 위한 **표준 명칭 가이드**입니다.

### 공통 필드

| 항목명 | 물리명 | 데이터 타입 | 제약 조건 | 설명 |
|--------|--------|-------------|-----------|------|
| 식별자 | `id` | UUID | PK, NOT NULL | 모든 엔티티의 고유 식별자 |
| 생성일시 | `created_at` | DateTime (UTC) | NOT NULL, DEFAULT NOW() | 데이터가 생성된 서버 UTC 시간 |
| 수정일시 | `updated_at` | DateTime (UTC) | NOT NULL | 데이터가 마지막으로 변경된 시간 |

### Specification 엔티티

| 항목명 | 물리명 | 데이터 타입 | 제약 조건 | 설명 |
|--------|--------|-------------|-----------|------|
| 사양버전 | `version` | VARCHAR(20) | NOT NULL | 시멘틱 버저닝 형식 (예: 1.0.2) |
| 작성자 | `author` | VARCHAR(100) | NOT NULL | 사양 작성자 식별자 |
| 처리상태 | `status` | ENUM | NOT NULL | `DRAFT` / `ACTIVE` / `DEPRECATED` |

### CodeEntity 엔티티

| 항목명 | 물리명 | 데이터 타입 | 제약 조건 | 설명 |
|--------|--------|-------------|-----------|------|
| 파일경로 | `file_path` | VARCHAR(500) | NOT NULL | 생성된 소스 파일의 상대 경로 |
| 심볼명 | `symbol_name` | VARCHAR(200) | NOT NULL | 생성된 함수/클래스/변수의 이름 |
| 사양태그 | `spec_id_tag` | VARCHAR(50) | NOT NULL | 소스 파일 내 `@spec-id` 주석 값 |

### ValidationResult 엔티티

| 항목명 | 물리명 | 데이터 타입 | 제약 조건 | 설명 |
|--------|--------|-------------|-----------|------|
| 일치도 점수 | `score` | FLOAT (0.0~1.0) | NOT NULL | 사양과 코드의 일치도 (1.0 = 100%) |
| 테스트 통과 | `test_passed` | BOOLEAN | NOT NULL | 단위 테스트 전체 통과 여부 |
| 재시도 횟수 | `retry_count` | INTEGER | DEFAULT 0 | AI 자가 수정 재시도 횟수 |
| 구현상태 | `impl_status` | ENUM | NOT NULL | `PENDING` / `GENERATED` / `VALIDATED` / `FAILED` |

---

## 5.3 AI 및 벡터 데이터 설계 (AI & Vector Data)

### Vector Database (RAG용)

| 항목 | 내용 |
|------|------|
| **Index Name** | `project-knowledge-base` |
| **저장 컨텐츠** | 기존 프로젝트 코드 스니펫, 코딩 규칙 가이드, 도메인 용어집, 설계 패턴 예시 |
| **Embedding Model** | `text-embedding-3-large` 또는 동급 모델 |
| **검색 방식** | Cosine Similarity 기반 Top-K 검색 (K=5 기본값) |
| **업데이트 주기** | 코드 리뷰 통과 후 신규 코드 자동 인덱싱 |

```
[사양 IR 입력]
      │
      ▼ 임베딩 생성
[Vector DB 검색] → Top-5 유사 코드 패턴 반환
      │
      ▼ RAG Context 구성
[Code Generator 프롬프트에 주입]
```

### Feedback Loop Storage

AI가 잘못 생성하여 수정된 사례를 체계적으로 저장하여 지속적 개선에 활용합니다.

```json
{
  "feedback_id": "uuid",
  "spec_id": "REQ-002",
  "wrong_code": "// 잘못 생성된 코드...",
  "correct_code": "// 수정된 올바른 코드...",
  "error_reason": "ERR_VAL_001: Missing email validation regex",
  "retry_count": 2,
  "recorded_at": "2026-03-27T10:30:00Z"
}
```

**활용 전략**
- **Few-shot Prompt:** 유사 사양 처리 시 성공 사례를 Layer 2 프롬프트에 우선 삽입
- **Fine-tuning:** 충분한 데이터 축적 후 도메인 특화 모델 파인튜닝에 활용
- **품질 지표 분석:** 반복적으로 실패하는 패턴 분석을 통한 프롬프트 개선

---

## 5.4 물리 데이터 구조 (Physical Storage)

### 저장소별 역할 분담

```
┌──────────────────────────────────────────────────────────┐
│                    물리 데이터 저장 구조                     │
│                                                          │
│  ┌─────────────────┐  ┌──────────────┐  ┌─────────────┐ │
│  │  PostgreSQL     │  │   AWS S3     │  │    Redis    │ │
│  │─────────────────│  │──────────────│  │─────────────│ │
│  │ - Specification │  │ - 코드 스냅샷 │  │ - 세션 컨텍스트│ │
│  │ - Requirement   │  │ - AI 응답 로그│  │ - 실시간 검증 │ │
│  │ - CodeEntity    │  │ - 버전별 아카이브│ │   상태      │ │
│  │ - Validation    │  │              │  │ - 작업 큐   │ │
│  │   Result        │  │              │  │   캐시      │ │
│  │ - 사용자 계정    │  │              │  │             │ │
│  │ - 감사 로그      │  │              │  │             │ │
│  └─────────────────┘  └──────────────┘  └─────────────┘ │
│         정형 데이터          비정형 대용량            고속 임시 │
└──────────────────────────────────────────────────────────┘
```

| 저장소 | 기술 | 저장 데이터 | 선정 이유 |
|--------|------|-------------|-----------|
| **Relational DB** | PostgreSQL | 사양 메타데이터, 검증 결과, 사용자 계정, 감사 로그 | 트랜잭션 무결성, 복잡한 관계 쿼리 |
| **Object Storage** | AWS S3 | 생성된 소스 코드 파일 스냅샷, AI 응답 원문 로그 | 대용량 비정형 데이터 저비용 저장 |
| **In-memory Cache** | Redis | AI 추론 세션 컨텍스트, 실시간 검증 상태, 작업 큐 캐시 | 밀리초 단위 응답 속도, TTL 기반 자동 만료 |
| **Vector DB** | Pinecone / Chroma | 코드 임베딩, 도메인 지식 벡터 | 유사도 기반 고속 검색 (RAG) |
