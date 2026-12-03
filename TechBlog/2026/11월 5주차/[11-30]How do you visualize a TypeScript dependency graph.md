
    # How do you visualize a TypeScript dependency graph?

    링크:
    https://blog.logrocket.com/typescript-dependency-graph/

    ## AI 요약

    ## TypeScript 의존성 그래프 시각화 도구 만들기 요약

이 글은 **TypeScript Compiler API**를 활용하여 프로젝트의 파일 간 의존성을 분석하고, 이를 바탕으로 간단한 **의존성 그래프(Dependency Graph)**를 생성하는 CLI 유틸리티(`ts-graph`) 제작 과정을 설명합니다.

---

## 1. 핵심 개념 (Compiler API Concepts)

TypeScript 프로젝트를 분석하기 위해 다음의 네 가지 핵심 개념을 사용합니다.

*   **Program**: 분석 중인 전체 TypeScript 프로젝트를 나타냅니다.
*   **SourceFile**: 단일 TypeScript 파일과 그 파일의 **AST(Abstract Syntax Tree)**를 나타냅니다.
*   **ImportDeclaration**: `import` 문을 나타내는 AST 노드입니다.

---

## 2. 주요 구현 과정

### 프로그램 객체 생성
Compiler API를 사용하려면 가장 먼저 프로젝트를 대표하는 **`Program`** 객체를 생성해야 합니다.

```typescript
const program = ts.createProgram(
  [],
  {}
);
```
`program.getSourceFiles()`를 통해 로드된 모든 소스 파일을 가져올 수 있으며, 외부 라이브러리나 선언 파일(`.d.ts`)을 필터링하여 분석 대상 프로젝트 파일만 남깁니다.

### 소스 파일 순회 및 AST 탐색
각 `SourceFile`은 코드 구조를 담은 **AST**의 루트 역할을 합니다. `ts.forEachChild()`를 활용한 재귀 함수를 통해 트리 구조를 순회합니다.

```typescript
function visit(node: ts.Node) {
  if (ts.isImportDeclaration(node)) {
    // 의존성 추출 로직
  }
  ts.forEachChild(node, visit);
}
```

### 의존성 맵(Map) 구축
방문자 패턴(Visitor Pattern)을 통해 **`ImportDeclaration`** 노드를 만나면 모듈 지정자(module specifier)를 추출하여 의존성 목록에 추가합니다. 결과 데이터 구조는 다음과 같은 단순한 `Map` 형태로 저장됩니다.

```typescript
Map<string, string[]>
// 예시: App.ts → [Home.ts, Button.ts, utils.ts]
```

---

## 3. 결론 및 활용

이러한 간단한 **의존성 그래프**는 단순한 장난감이 아니라, 다음과 같은 고급 개발자 도구를 만드는 강력한 기초가 됩니다.

*   아키텍처 시각화 도구
*   순환 의존성(Circular Dependency) 탐지기
*   사용되지 않는 모듈 분석 및 번들러

여기서 추출한 파일 수준의 의존성을 바탕으로 내보낸 심볼(symbol) 메타데이터까지 확장한다면, 더욱 정교한 **TypeScript Compiler API** 기반 도구로 발전시킬 수 있습니다.
    