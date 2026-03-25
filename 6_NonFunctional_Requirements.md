# 6. 비기능적 요구사항 및 제약사항 (Non-functional Requirements)

### 6.1 성능 및 확장성 (Performance & Scalability)

*   **추론 시간 관리:** 평균적인 코드 생성 응답 시간을 30초 이내로 유지하며, 복잡한 로직의 경우 단계별 생성(Incremental Generation) 방식을 적용합니다.
*   **동시성 처리:** 대량의 사양을 처리할 때 메시지 큐(RabbitMQ/Kafka)를 도입하여 비동기로 작업을 수행하고 진행 상황을 클라이언트에 푸시합니다.
*   **Token Optimization:** 불필요한 컨텍스트를 제거하고 사양의 핵심 데이터만 프롬프트에 주입하여 토큰 비용과 추론 속도를 최적화합니다.

### 6.2 보안 설계 (Security Design)

*   **Prompt Injection 방지:** 사용자의 입력값에 시스템 명령어나 모델의 설정을 강제로 변경하는 패턴이 포함되어 있는지 전처리 단계에서 검사합니다.
*   **Generated Code Scanning:** 생성된 코드가 저장되기 전, 정적 분석 도구(SonarQube, Snyk 등)를 통해 보안 취약점(SQL 인젝션, XSS 등)이 없는지 자동 스캔합니다.
*   **Data Masking:** AI 모델로 사양을 전달하기 전, 개인정보(PII)나 프로젝트 기밀 데이터는 가명화(Masking) 처리합니다.

### 6.3 가용성 및 복구 (Availability & Recovery)

*   **Model Fallback 전략:** 주 모델(예: GPT-4o)의 장애 발생 시, 보조 모델(예: Gemini Flash)로 자동 전환하여 서비스 중단을 방지합니다.
*   **Spec Versioning:** 모든 사양 변경 이력은 Git과 유사한 버전 관리 시스템에 저장되어 언제든 특정 시점의 사양과 구현 코드로 복구가 가능해야 합니다.
*   **Hallucination Monitoring:** AI의 응답이 사양과 80% 이하의 일치도를 보일 경우, 사용자에게 경고 알림을 보내고 수동 검토를 요청합니다.

### 6.4 제약사항 (Constraints)

*   **언어 제한:** 초기 버전은 TypeScript와 Python 프로젝트에 최적화됩니다.
*   **모델 의존성:** 특정 클라우드 벤더의 AI API 점검 시간 동안은 서비스의 일부 기능이 제한될 수 있습니다.
