
    # How to clean up AI-generated code with Fallow

    링크:
    https://blog.logrocket.com/clean-ai-code-fallow/

    ## AI 요약

    ## AI 시대의 코드 품질 관리와 분석 도구: Fallow

AI 코딩 어시스턴트는 개발 속도를 높여주지만, 중복 로직, 거대한 파일, 지나치게 복잡한 함수 등 **유지보수성**이 떨어지는 코드를 생성하는 경향이 있습니다. 이러한 기술 부채가 쌓이면 프로젝트 전체가 큰 부담으로 다가오게 됩니다. 본문에서는 TypeScript와 JavaScript 프로젝트의 코드 건강 상태를 유지해 주는 코드 분석 도구 **Fallow**의 기능과 활용법을 다룹니다.

---

## 1. Fallow란 무엇인가?

**Fallow**는 Rust 기반으로 제작된 무료 **코드베이스 인텔리전스(Codebase Intelligence) 도구**로, TypeScript 및 JavaScript 프로젝트를 분석합니다.

- **시스템 단위 분석**: 개별 파일을 따로 보는 린터(Linter)나 포매터(Formatter)와 달리, 프로젝트를 상호 연결된 시스템으로 파악합니다.
- **압도적인 속도**: Oxc 파서 생태계를 기반으로 하여 서브초(sub-second) 단위의 빠른 분석 속도를 자랑합니다.
- **AI 친화적 디자인**: LLM의 제한된 컨텍스트 윈도우 문제를 해결하기 위해 AI의 **단 하나의 진실의 원천(Source of Truth)** 역할을 수행합니다.

---

## 2. Fallow 시작하기 및 사용법

프로젝트 루트 디렉토리에서 간단한 명령어만으로 별도의 설정 없이 바로 실행할 수 있습니다.

```bash
# 기본 전체 분석 실행 (Dead Code, Duplication, Health 통합 리포트)
npx fallow

# 개별 분석 실행
npx fallow dead code
npx fallow dupes
npx fallow health
```

개발 의존성으로 설치하여 팀원 모두가 사용하게 하려면 아래 명령어를 사용합니다.
```bash
npm install --save-dev fallow
```

---

## 3. Fallow 리포트의 주요 섹션

Fallow가 생성하는 종합 리포트는 크게 세 가지 영역으로 나뉩니다.

### ① Dead Code (죽은 코드)
프로젝트 내 다른 요소와 구조적으로 연결되지 않은 **사용되지 않는 파일, 수출(exports), 의존성, 타입** 등을 감지합니다. 안전하게 제거할 수 있는 대상을 찾아주며, 자동 정리를 위해 다음 명령어를 활용할 수 있습니다.
```bash
fallow fix --dry-run
```

### ② Duplication (코드 중복)
단순한 텍스트 비교를 넘어 **AST(Abstract Syntax Tree) 기반 토큰 매칭**을 사용하여 변수명이나 문자열이 바뀌어도 중복된 로직(클론 그룹)을 정확하게 탐지해 냅니다.

### ③ Health (코드 건강도 및 복잡도)
개별 함수와 파일의 유지보수 용이성을 측정합니다.
- **Large Functions**: 크기 임계값을 초과하는 거대한 함수 식별
- **High Complexity Functions**: 이해와 테스트가 어려운 복잡한 함수 측정
- **File Health Score**: 복잡도, 사용되지 않는 코드, 종속성 등을 결합하여 위험 수준 평가
- **Hotspots**: Git 히스토리를 분석하여 자주 수정되면서 유지보수 점수가 낮은 위험 파일 순위 제공

---

## 4. 설정 및 오탐지(False Positives) 방지

정적 분석 특성상 테스트 파일이나 엔트리 포인트 등을 오탐지할 수 있습니다. 이를 해결하기 위해 프로젝트 루트에 `.fallowrc.json` 파일을 생성하여 커스텀할 수 있습니다.

```bash
npx fallow init
```

설정 예시:
```json
{
  "$schema": "https://raw.githubusercontent.com/fallow-rs/fallow/main/schema.json",
  "entry": ["src/workers/*.ts", "scripts/*.ts"],
  "ignorePatterns": [
    "src/data/data/**",
    "**/*.generated.ts",
    "**/__tests__/**"
  ],
  "rules": {
    "unused-files": "error",
    "unused-exports": "warn",
    "unused-types": "off"
  }
}
```
또한, JSDoc 태그(`@public`, `@internal`, `@expected-unused`)나 인라인 주석(`// fallow-ignore-next-line`)을 통해 특정 코드의 경고를 예외 처리할 수 있습니다.

---

## 5. AI 및 CI/CD 워크플로우 통합

Fallow는 AI 어시스턴트 및 CI 파이프라인과 완벽하게 통합되어 자동화된 품질 관리를 지원합니다.

### AI 에이전트 연동
`--format json` 플래그를 사용하여 AI가 쉽게 파싱할 수 있는 구조화된 JSON 리포트를 얻을 수 있습니다.
```bash
npx fallow --format json
```
JSON 결과물에는 수정 제안을 담은 `actions` 배열과 자동 수정 가능 여부를 나타내는 `auto_fixable` 플래그가 포함되어 있어, AI가 커밋 전에 스스로 코드를 자가 수정하도록 유도할 수 있습니다. Claude, Cursor, Copilot 등의 에이전트에 공식 **Fallow Skill**이나 **MCP 서버**를 연동하여 에이전트가 직접 코드를 분석하고 리팩토링하게 만들 수 있습니다.

### CI/CD 품질 게이트(Quality Gate) 구축
AI가 놓칠 수 있는 품질 문제를 방지하기 위해 GitHub Actions 등의 CI 파이프라인에 최종 품질 게이트로 추가할 수 있습니다.

```yaml
name: Fallow analysis
on: [push, pull_request]
jobs:
  fallow:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: fallow-rs/fallow@v2
        with:
          format: sarif
```

---

## 6. 결론
AI 생성 코드가 보편화된 시대에도 **유지보수성**과 **깨끗한 코드(Clean Code)**는 프로젝트의 장기적 성공을 위해 필수적입니다. **Fallow**를 개발 워크플로우와 AI 에이전트, CI 파이프라인에 통합함으로써 기술 부채를 사전에 방지하고 프로젝트를 건강하고 지속가능하게 유지할 수 있습니다.
    