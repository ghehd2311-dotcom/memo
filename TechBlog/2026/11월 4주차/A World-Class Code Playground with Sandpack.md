
    # A World-Class Code Playground with Sandpack

    링크:
    https://www.joshwcomeau.com/react/next-level-playground/

    ## AI 요약

    ## Sandpack 소개 및 핵심 개념

개발자 블로그나 기술 문서에서 **코드 플레이그라운드(Sandbox)**는 사용자가 직접 코드를 수정하고 결과를 즉시 확인할 수 있게 해주는 필수 요소입니다. 저자는 최근 블로그와 강의 플랫폼의 플레이그라운드를 CodeSandbox 팀이 개발한 모던 프레임워크인 **Sandpack**으로 재구축했습니다.

CodeSandbox의 핵심 비밀은 브라우저 내에서 NPM 의존성을 가져오고 JSX를 트랜스파일하며 핫 모듈 리로딩을 지원하는 **브라우저 내장 번들러**입니다. Sandpack은 이 검증된 오픈소스 번들러를 기반으로 합니다.

## 주요 기능 및 활용 방법

### 1. 컴포저블 API와 추상화 수준
Sandpack은 다양한 추상화 수준을 제공합니다.
- **고수준 컴포넌트**: `<Sandpack>` 컴포넌트를 사용하면 단 한 줄의 코드로 전체 플레이그라운드를 생성할 수 있습니다. React뿐만 아니라 Vue, Svelte, Angular 등 다양한 템플릿을 지원합니다.
- **저수준 컴포넌트**: `SandpackProvider`, `SandpackFileExplorer`, `SandpackConsole` 등 레고 블록처럼 조합하여 커스텀 레이아웃을 만들 수 있습니다.
- **커스텀 훅**: `useSandpack` 훅과 액션 디스패처를 통해 상태를 읽고 업데이트(예: 새로고침, 포맷팅, 리셋 버튼 구현)를 직접 제어할 수 있습니다.

### 2. 에디터 커스텀 및 번들러 셀프 호스팅
- **코드 에디터**: 기본적으로 **CodeMirror**를 사용하며, 필요시 Monaco 에디터로 전환하거나 린트(Lint) 기능을 확장할 수 있습니다.
- **번들러 셀프 호스팅**: 기본적으로 미리보기는 CodeSandbox 도메인의 iframe에서 실행되어 보안상 이점이 있습니다. 하지만 외부 서비스 의존성을 피하고 싶다면 아래와 같이 **셀프 호스팅**을 구성할 수 있습니다.

```jsx
<Sandpack
  options={{
    bundlerURL: 'https://my-hosted-bundler.com',
  }}
>
```

### 3. MDX 통합
**MDX** 환경에서 커스텀 플레이그라운드 컴포넌트를 만들어 블로그 포스트 내에 직접 임베드할 수 있습니다.

```jsx
<Playground
  preset="react"
  files={{
    '/App.js': 'Code goes here',
  }}
/>
```

## 단점 및 결론

Sandpack은 번들 기반의 JavaScript(React, Vue 등) 생태계에서는 완벽하지만, Codepen 스타일의 단순 HTML/CSS/JS(Static 템플릿) 용도로는 서비스 워커 제약과 연결 끊김 문제 등으로 인해 다소 아쉬움이 있습니다.

그럼에도 불구하고 인터랙티브한 학습 환경 구축에 있어 **Sandpack**은 개발자 교육과 문서화에 매우 강력하고 유연한 도구입니다.
    