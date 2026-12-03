
    # Making Sense of React Server Components

    링크:
    https://www.joshwcomeau.com/react/server-components/

    ## AI 요약

    ## React Server Components (RSC) 요약

React 출시 10주년을 맞아 등장한 **React Server Components(RSC)**는 React 생태계의 거대한 패러다임 전환입니다. 이 문서는 **RSC**의 개념과 동작 방식, 기존 SSR(Server Side Rendering)과의 차이점, 그리고 주요 장점을 다룹니다.

---

## 1. 기존 렌더링 방식의 진화와 한계

* **Client-Side Rendering (CSR):** 브라우저가 빈 HTML과 거대한 자바스크립트 번들을 다운로드한 뒤 DOM을 생성합니다. 사용자는 빈 화면을 오래 보게 되는 단점이 있습니다.
* **Server Side Rendering (SSR):** 서버가 초기 HTML을 미리 렌더링하여 보내주어 빈 화면 문제를 개선합니다. 이후 브라우저에서 자바스크립트가 실행되면서 이벤트와 상호작용을 연결하는 **hydration**(하이드레이션) 과정을 거칩니다.
* **기존 메타 프레임워크의 한계:** Next.js 등의 프레임워크는 라우트 레벨(`getServerSideProps` 등)에서 서버 코드를 실행할 수 있게 했으나, 컴포넌트 내부에서 직접 서버 전용 로직을 수행할 표준화된 방법은 부재했습니다.

---

## 2. React Server Components란?

**RSC**는 컴포넌트가 **오직 서버에서만 실행**되도록 허용하는 새로운 패러다임입니다. 이를 통해 컴포넌트 내부에서 직접 데이터베이스 쿼리를 작성할 수 있습니다.

* **서버 컴포넌트 (Server Components):** 서버에서 단 한 번 실행되어 UI를 생성하고 고정(immutable)됩니다. **상태(state)**나 **효과(effect)**를 사용할 수 없으며, 자바스크립트 번들에 포함되지 않아 하이드레이션이 필요 없습니다.
* **클라이언트 컴포넌트 (Client Components):** 기존의 친숙한 React 컴포넌트로, 서버와 클라이언트 양쪽에서 렌더링되며 클라이언트 번들에 포함됩니다.

클라이언트 컴포넌트를 지정하려면 파일 상단에 아래와 같은 지시어(directive)를 사용합니다.

```javascript
'use client';

import React from 'react';

function Counter() {
  const [count, setCount] = React.useState(0);
  return (
    <button onClick={() => setCount(count + 1)}>
      Current value: {count}
    </button>
  );
}

export default Counter;
```

---

## 3. 핵심 규칙과 클라이언트 경계 (Boundaries)

* **기본값:** **RSC** 패러다임에서는 모든 컴포넌트가 기본적으로 **서버 컴포넌트**입니다.
* **클라이언트 경계:** 클라이언트 컴포넌트 내부에서 임포트된 하위 컴포넌트들도 암시적으로 클라이언트 컴포넌트가 됩니다(`use client` 경계 형성).
* **구조적 해결책:** 상태를 상위에서 관리해야 할 경우, 자식 컴포넌트를 `children` prop 형태로 전달하는 방식을 통해 서버 컴포넌트 영역을 유지하고 불필요한 클라이언트 전환을 방충할 수 있습니다.

---

## 4. RSC의 주요 장점

* **성능 향상 및 번들 크기 감소:** 서버 컴포넌트의 코드는 클라이언트 자바스크립트 번들에 포함되지 않으므로 다운로드할 자바스크립트 용량이 줄어듭니다.
* **기능과 용량의 타협 제로:** 구문 강조 라이브러리(예: **Bright**)처럼 용량이 큰 라이브러리를 서버에서 실행하고 결과만 클라이언트에 전달함으로써 번들 크기에 부담을 주지 않고 고기능 구현이 가능합니다.
* **개발의 단순함:** 서버 컴포넌트는 재렌더링되지 않으므로 의존성 배열(dependency arrays), stale closures, 메모이제이션 등의 복잡한 고민에서 자유로워집니다.
    