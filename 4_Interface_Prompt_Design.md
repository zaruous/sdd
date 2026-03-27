# 4. 인터페이스 및 프롬프트 설계 (Interface & Prompt Design)

---

## 4.1 외부 인터페이스 (External Interface)

본 시스템은 RESTful API를 통해 외부 시스템(IDE 플러그인, CI/CD 툴, 웹 클라이언트 등)과 연동됩니다.

### API 명세

| Method | Endpoint | 설명 | 입력 | 출력 |
|--------|----------|------|------|------|
| `POST` | `/v1/spec/interpret` | 자연어 사양을 구조화된 JSON IR로 변환 | `{ "text": "자연어 사양" }` | `{ "spec_id": "...", "ir": { ... } }` |
| `POST` | `/v1/code/generate` | JSON 사양을 기반으로 소스 코드 파일 목록 생성 | `{ "spec_id": "...", "ir": { ... } }` | `{ "files": [ { "path": "...", "content": "..." } ] }` |
| `GET` | `/v1/validation/status` | 생성된 코드의 사양 일치도 및 테스트 통과 여부 조회 | `?spec_id=...` | `{ "score": 0.92, "test_passed": true, "retry_count": 1 }` |
| `POST` | `/v1/spec/versions` | 사양 변경 이력 저장 및 버전 관리 | `{ "spec_id": "...", "changes": { ... } }` | `{ "version": "1.1.0" }` |

### 연동 흐름

```
[ IDE 플러그인 / 웹 UI ]
         │
         │ POST /v1/spec/interpret
         ▼
  [Spec Interpreter]
         │
         │ POST /v1/code/generate
         ▼
  [Code Generator + Validator]
         │
         │ GET /v1/validation/status
         ▼
  [검증 결과 반환 → 클라이언트 표시]
```

---

## 4.2 프롬프트 설계 (Prompt Engineering Strategy)

AI 모델의 성능을 극대화하기 위해 **계층형 프롬프트(Layered Prompt)** 구조를 사용합니다.

### 계층 구조

```
┌─────────────────────────────────────────────────┐
│  Layer 1: System Persona Prompt (고정)           │
│  - AI 역할 및 행동 원칙 정의                      │
├─────────────────────────────────────────────────┤
│  Layer 2: Few-Shot Context (프로젝트별 조정)      │
│  - 이전 성공 사례(사양-코드 쌍) 예시 제공          │
├─────────────────────────────────────────────────┤
│  Layer 3: Template-based Spec Prompt (동적 주입) │
│  - 현재 처리 중인 사양 IR + 규칙 + RAG 컨텍스트   │
└─────────────────────────────────────────────────┘
```

### Layer 1: System Persona Prompt

```
당신은 10년 차 시니어 풀스택 개발자이자 사양 준수를 최우선으로 하는 코드 아키텍트입니다.

[행동 원칙]
- 항상 사양(Spec)에 명시된 내용만 구현하십시오.
- 사양에 명시되지 않은 기능을 임의로 추가하지 마십시오.
- 생성하는 모든 함수와 클래스에는 JSDoc/Docstring 주석을 포함하십시오.
- 오류 처리는 반드시 전역 에러 핸들러를 통해 처리하십시오.
- 코드 최상단에 @spec-id: {SPEC_ID} 주석을 반드시 삽입하십시오.
```

### Layer 2: Few-Shot Context (예시)

```
[성공 사례 예시]

사양: { "feature": "email_validation", "rule": "RFC 5321 형식 준수" }

생성 코드:
/**
 * @spec-id: REQ-002
 * 이메일 형식 유효성 검사 (RFC 5321)
 */
export function isValidEmail(email: string): boolean {
  const regex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  return regex.test(email);
}

검증 결과: PASS (score: 1.0)
```

### Layer 3: Template-based Spec Prompt

```
[Project Info]
Language: {LANGUAGE}
Framework: {FRAMEWORK}
Project Style Guide: {RAG_CONTEXT}

[User Specification]
{SPEC_IR_JSON}

[Generation Rules]
1. 모든 서비스 함수에는 JSDoc/Docstring 주석을 포함할 것.
2. 오류 처리는 반드시 전역 미들웨어를 활용할 것.
3. 사양에 명시된 모든 유효성 검사 규칙을 빠짐없이 구현할 것.
4. 파일 최상단에 @spec-id: {SPEC_ID} 주석을 삽입할 것.
5. 사양에 없는 기능을 임의로 추가하지 말 것.

[Output Format]
소스 코드만 출력하십시오. 설명이나 마크다운 코드 블록을 포함하지 마십시오.
```

---

## 4.3 내부 인터페이스 (Internal Data Protocol)

### Spec-to-Code Traceability

모든 생성된 소스 파일 상단에 `@spec-id` 주석을 추가하여 원본 사양과의 추적성(Traceability)을 확보합니다.

```typescript
// @spec-id: REQ-001
// @generated-by: SDD-AI v1.1.0
// @spec-version: 1.0.2
// @generated-at: 2026-03-27T10:30:00Z

export class AuthService {
  // ...
}
```

### Feedback Loop Protocol

검증 모듈에서 발견된 오류는 표준화된 에러 객체로 변환되어 AI의 재생성 프롬프트에 자동 주입됩니다.

**에러 코드 체계**

| 에러 코드 | 의미 | 재생성 전략 |
|-----------|------|-------------|
| `ERR_VAL_001` | 사양 키워드 미포함 | 누락된 키워드 명시 후 재생성 |
| `ERR_VAL_002` | 테스트 케이스 부재 | 해당 규칙의 테스트 추가 생성 요청 |
| `ERR_LINT_001` | Lint 규칙 위반 | Lint 오류 목록 주입 후 수정 요청 |
| `ERR_SEC_001` | 보안 취약점 탐지 | 취약점 유형 및 위치 명시 후 수정 요청 |

**피드백 객체 예시**

```json
{
  "spec_id": "REQ-001",
  "retry_count": 1,
  "errors": [
    {
      "code": "ERR_VAL_001",
      "message": "Missing email validation logic",
      "expected_keyword": "isValidEmail",
      "location": "auth.service.ts"
    }
  ]
}
```

---

## 4.4 사용자 인터페이스 (UI/UX) 가이드

### Spec Input Interface

사용자가 자연어를 입력하면 실시간으로 구조화된 사양(Entity 리스트, 규칙 목록 등)이 옆 패널에 렌더링되어 즉각적인 피드백을 제공합니다.

```
┌─────────────────────┬──────────────────────────────┐
│  📝 사양 입력창       │  🔍 구조화된 사양 미리보기     │
│                     │                              │
│  로그인 기능을 만들   │  Feature: login              │
│  어줘. 이메일 형식   │  Validations:                │
│  체크가 필요해.      │    ✅ email_format            │
│                     │  Entities:                   │
│  [실시간 파싱 중...] │    - User { email, password } │
└─────────────────────┴──────────────────────────────┘
```

### Confidence Score Visualization

AI가 생성한 코드의 **사양 준수 확신도(Confidence Score)** 를 %로 표시하여 개발자가 리뷰 우선순위를 정할 수 있도록 돕습니다.

| 점수 범위 | 표시 색상 | 의미 | 권장 조치 |
|-----------|-----------|------|-----------|
| 95% 이상 | 🟢 초록 | 높은 신뢰도 | 빠른 검토 후 병합 가능 |
| 80~94% | 🟡 노랑 | 보통 신뢰도 | 주요 로직 중점 검토 |
| 80% 미만 | 🔴 빨강 | 낮은 신뢰도 | 전체 코드 수동 검토 필수, 재생성 권장 |
