# 5. 데이터 설계 (Data Design)

### 5.1 논리 데이터 모델 (Logical Data Model)

시스템은 **사양(Spec)**을 중심으로 모든 데이터가 연결되는 구조를 가집니다.

*   **Specification (사양):** 프로젝트의 최상위 명세. 버전 정보와 상태 관리.
*   **Requirement (요구사항):** 사양을 구성하는 개별 기능 단위. (예: "로그인 유효성 검사")
*   **GeneratedEntity (생성 엔티티):** AI가 생성한 파일, 함수, 클래스 정보. 원본 Requirement와 N:1 관계를 가짐.
*   **ValidationResult (검증 결과):** 각 엔티티의 테스트 통과 여부 및 사양 일치도 점수 저장.

### 5.2 데이터 사전 (Data Dictionary)

AI가 사양을 정확히 해석하기 위해 사용하는 표준 명칭 가이드입니다.

| 항목명 | 물리명 | 데이터 타입 | 설명 |
| :--- | :--- | :--- | :--- |
| 사용자ID | user_id | UUID | 시스템 사용자의 고유 식별자 |
| 생성일시 | created_at | DateTime | 데이터가 생성된 서버 시간 |
| 사양버전 | spec_version | String | 시멘틱 버저닝(예: 1.0.2) |
| 구현상태 | status | Enum | PENDING, GENERATED, VALIDATED, FAILED |

### 5.3 AI 및 벡터 데이터 설계 (AI & Vector Data)

1.  **Vector Database (RAG용):**
    *   **Index Name:** `project-knowledge-base`
    *   **Content:** 기존 프로젝트 코드 스니펫, 코딩 규칙 가이드, 도메인 용어집.
    *   **Embedding Model:** `text-embedding-3-large` 또는 유사 모델.
2.  **Feedback Loop Storage:**
    *   AI가 잘못 생성하여 수정된 사례를 `(Wrong Code, Correct Code, Error Reason)` 쌍으로 저장합니다.
    *   이 데이터는 추후 파인튜닝(Fine-tuning) 또는 퓨샷(Few-shot) 프롬프트 생성 시 우선적으로 활용됩니다.

### 5.4 물리 데이터 구조 (Physical Storage)

*   **Relational DB (PostgreSQL):** 정형화된 사양 메타데이터, 로그 및 사용자 계정 정보.
*   **Object Storage (AWS S3):** 생성된 소스 코드 파일의 스냅샷 및 AI 모델의 응답 로그.
*   **In-memory Cache (Redis):** AI 추론 중 유지되는 세션 컨텍스트 및 실시간 검증 상태 관리.
