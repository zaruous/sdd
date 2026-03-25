# 7. 검증 및 테스트 계획 (Validation & Test Plan)

### 7.1 SDD 기반 테스트 전략: Test-Driven Generation (TDG)

본 시스템은 전통적인 TDD(Test-Driven Development)를 AI 자동화 환경에 맞게 재해석한 **TDG** 프로세스를 핵심 검증 전략으로 채택합니다.

1.  **Phase 1: Test Case Generation (Spec-to-Test)**
    *   AI가 사양(Spec)을 해석하여 비즈니스 시나리오별 테스트 코드를 먼저 생성합니다.
    *   이 단계에서는 구현 코드가 없으므로 테스트는 실패(Red) 상태로 간주됩니다.
2.  **Phase 2: Implementation Generation (Spec-to-Code)**
    *   생성된 테스트 코드와 사양을 컨텍스트로 활용하여 구현 코드를 생성합니다.
3.  **Phase 3: Automated Execution & Self-Correction (Green & Healing)**
    *   생성된 구현 코드를 대상으로 테스트를 실행합니다.
    *   실패 시, AI는 테스트 실패 로그를 분석하여 코드를 수정(Refactor)하고 재실행합니다. (목표: Green 상태 달성)

### 7.2 TDD vs TDG 프로세스 비교

| 항목 | 전통적 TDD | AI 기반 TDG (SDD 내재화) |
| :--- | :--- | :--- |
| **테스트 작성 주체** | 개발자 (인간) | AI 오케스트레이터 |
| **코드 작성 순서** | 테스트 -> 구현 -> 리팩토링 | 사양 -> 테스트 -> 구현 -> 자가 수정 |
| **실패 처리** | 인간이 로그 분석 후 수정 | AI가 에러 메시지 분석 후 코드 재생성 |
| **최종 목표** | 기능의 동작 보장 | 사양과 코드의 일치 및 품질 보장 |

### 7.3 요구사항 추적표 (Traceability Matrix)

사양(Spec)과 생성된 코드, 테스트 간의 연결 고리를 명시적으로 관리하여 'Single Source of Truth'를 유지합니다.

| 사양 ID | 요구사항 명칭 | 구현 파일/심볼 | 테스트 코드 (TDG) | 검증 상태 |
| :--- | :--- | :--- | :--- | :--- |
| REQ-001 | 사용자 로그인 | `auth.service.ts` / `login()` | `auth.test.ts` | **PASS** |
| REQ-002 | 이메일 형식 검증 | `validation.util.ts` / `isEmail()` | `val.test.ts` | **RETRYING** |

### 7.4 AI 성능 및 품질 지표 (Quality Metrics)

*   **TDG Success Rate:** AI가 한 번의 시도로 테스트를 통과하는 구현 코드를 생성할 확률.
*   **Self-Correction Efficiency:** AI가 평균 몇 번의 리트라이(Retry)를 거쳐 테스트를 통과하는지 측정. (목표: 2회 이내)
*   **Code Coverage:** AI 생성 코드에 대한 구문 및 경로 커버리지. (기준: 85% 이상)

### 7.5 최종 승인 및 배포 (Approval)

*   모든 TDG 테스트가 통과된 코드는 'Staging' 상태로 전이됩니다.
*   최종적으로 인간 개발자가 AI의 생성 과정(Reasoning Path)과 결과물을 리뷰한 후 메인 브랜치에 병합합니다.
