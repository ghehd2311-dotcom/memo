
    # How to Upgrade to React 18

    링크:
    https://react.dev/blog/2022/03/08/react-18-upgrade-guide

    ## AI 요약

    # **React 18 업그레이드 가이드 및 주요 변경 사항 요약**

이 문서는 기존 애플리케이션을 **React 18**로 업그레이드하는 방법과 주요 변경 사항(Breaking Changes), 새로운 API에 대한 핵심 내용을 담고 있습니다.

## 1. **설치 방법**
React 18의 최신 버전을 설치하려면 아래 명령어를 사용합니다.

```bash
npm install react react-dom
# 또는 yarn을 사용하는 경우
yarn add react react-dom
```

---

## 2. **클라이언트 렌더링 API 변경 (Root API)**
React 18에서는 동시성 렌더링(Concurrent Renderer)을 활성화하기 위해 새로운 **Root API**를 도입했습니다. 기존 `ReactDOM.render` 방식은 지원 중단(Deprecated)되었습니다.

* **Before (`ReactDOM.render`)**
```javascript
import { render } from 'react-dom';
const container = document.getElementById('app');
render(<App tab="home" />, container);
```

* **After (`createRoot`)**
```javascript
import { createRoot } from 'react-dom/client';
const container = document.getElementById('app');
const root = createRoot(container);
root.render(<App tab="home" />);
```

* **기타 주요 변경 API**
  * `unmountComponentAtNode` $\rightarrow$ `root.unmount()`
  * 서버 사이드 렌더링 시 `hydrate` $\rightarrow$ `hydrateRoot`

---

## 3. **자동 배치 (Automatic Batching)**
React 18은 성능 향상을 위해 기본적으로 여러 상태 업데이트를 하나의 리렌더링으로 묶어주는 **자동 배치** 기능을 제공합니다. 기존에는 React 이벤트 핸들러 내부에서만 배치 처리가 되었지만, 이제는 `setTimeout`, 프로미스(Promise), 네이티브 이벤트 등 어디서 발생하든 일괄 처리됩니다.

```javascript
// React 18에서는 setTimeout 내부에서도 상태 업데이트가 일괄 처리됩니다.
setTimeout(() => {
  setCount(c => c + 1);
  setFlag(f => !f);
  // 리렌더링이 마지막에 한 번만 발생합니다.
}, 1000);
```
배치를 적용하지 않고 즉시 DOM을 업데이트해야 하는 경우 **`flushSync`**를 사용할 수 있습니다.

---

## 4. **서버 렌더링 (SSR) API 변경**
서버에서 Suspense와 Streaming SSR을 완전히 지원하기 위해 `react-dom/server` API가 개편되었습니다.
* **Deprecated**: `renderToNodeStream` ⛔️
* **New (Node 환경)**: `renderToPipeableStream` ✨
* **New (Edge 런타임, Deno/Cloudflare)**: `renderToReadableStream` ✨

---

## 5. **TypeScript 정의 업데이트**
TypeScript를 사용하는 경우 `@types/react`와 `@types/react-dom`을 최신 버전으로 업데이트해야 합니다. 특히 컴포넌트 정의 시 **`children` prop**을 명시적으로 선언해야 합니다.

```typescript
interface MyButtonProps {
  color: string;
  children?: React.ReactNode; // 명시적 선언 필요
}
```

---

## 6. **엄격 모드(Strict Mode)의 변경 사항**
React 18의 Strict Mode는 향후 UI의 상태를 유지한 채 컴포넌트를 마운트/언마운트할 수 있는 기능을 대비하여, 개발 환경에서 **컴포넌트 마운트 시 자동으로 언마운트 후 재마운트**를 시뮬레이션하여 이펙트가 여러 번 실행되어도 안전한지 검사합니다.

---

## 7. **테스트 환경 설정 (`createRoot`)**
테스트 환경에서 `createRoot`를 사용할 때 `act` 관련 경고를 방지하려면 테스트 실행 전 아래 설정을 추가해야 합니다.

```javascript
// 테스트 설정 파일
globalThis.IS_REACT_ACT_ENVIRONMENT = true;
```

---

## 8. **인터넷 익스플로러(IE) 지원 중단**
React 18은 마이크로스크스크(Microtasks) 등 폴리필할 수 없는 최신 브라우저 기능을 사용하므로 **Internet Explorer 지원이 공식 중단**되었습니다. IE 지원이 필요한 경우 React 17을 유지해야 합니다.
    