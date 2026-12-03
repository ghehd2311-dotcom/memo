
    # Snappy UI Optimization with useDeferredValue

    링크:
    https://www.joshwcomeau.com/react/use-deferred-value/

    ## AI 요약

    ## React 성능 최적화의 숨은 보석: **useDeferredValue**

React 애플리케이션의 성능을 최적화하는 강력하면서도 다소 생소한 도구인 **`useDeferredValue`** 훅에 대한 핵심 내용 요약입니다.

---

## 1. 해결하고자 하는 문제 (The Problem)

슬라이더 조작 등으로 실시간 피드백이 필요한 UI(예: 섀도우 제너레이터)에서는 초당 수십 번의 리렌더링이 발생합니다. 
* **고우선순위(High-priority) 영역:** 그림자 시각화 요소처럼 즉각적으로 반응해야 하는 부분.
* **저우선순위(Low-priority) 영역:** 구문 강조(Syntax highlighting)가 포함된 CSS 코드 스니펫처럼 연산이 무겁고 실시간 업데이트가 꼭 필요하지 않은 부분.

전통적인 **스로틀링(Throttling)** 기법은 강제로 렌더링 주기를 늦추지만, 기기 성능에 따라 불필요한 지연을 유발하거나 여전히 버벅이는 문제를 남깁니다.

---

## 2. **`useDeferredValue`** 도입하기

**`useDeferredValue`**는 UI를 고우선순위와 저우선순위 영역으로 분리하여, 중요한 작업이 발생할 때 React가 기존 렌더링을 중단(Interrupt)하고 중요한 작업에 먼저 리소스를 집중할 수 있게 돕습니다.

```javascript
function App() {
  const [count, setCount] = React.useState(0);
  const deferredCount = React.useDeferredValue(count);

  return (
    <>
      <ImportantStuff count={count} />
      <SlowStuff count={deferredCount} />
      <button onClick={() => setCount(count + 1)}>Increment</button>
    </>
  );
}
```

* **동작 방식:** 상태가 변하면 고우선순위 컴포넌트는 즉시 렌더링되고, 지연된 값(`deferredCount`)을 받는 저우선순위 컴포넌트는 이전 값을 유지한 채 리렌더링이 연기됩니다. 이후 여유가 생길 때 저우선순위 영역이 업데이트됩니다.

---

## 3. 핵심 주의사항 (Gotchas)

### ① 메모이제이션(`React.memo`) 필수
**`useDeferredValue`**는 저우선순위 컴포넌트가 **`React.memo()`**로 감싸져 있어야만 제대로 동작합니다.
```javascript
import React from 'react';

function SlowComponent({ count }) {
  // 컴포넌트 로직
}

export default React.memo(SlowComponent);
```
`React.memo()`가 없다면 부모 컴포넌트가 리렌더링될 때 자식 컴포넌트도 무조건 다시 그려지므로 지연 훅의 이점을 전혀 얻을 수 없습니다.

### ② 다중 상태 변수 다루기
여러 개의 상태 변수가 존재할 때 각각에 대해 훅을 쓸 필요 없이, 파생된 값(Derived value) 자체를 감싸는 것이 더 간단합니다.
```javascript
const cssCode = generateShadows(oomph, crispy, background, tint, resolution, lightPosition);
const deferredCssCode = React.useDeferredValue(cssCode);

return <CodeSnippet lang="css" code={deferredCssCode} />;
```

---

## 4. 응용 및 최신 기능

* **로딩 표시 (Stale UI 감지):**
  현재 값과 지연된 값이 다를 때(`count !== deferredCount`) UI가 지연(Stale) 상태임을 감지하여 스피너나 투명도 조절로 사용자에게 피드백을 줄 수 있습니다.
* **React 19의 초기값 지원:**
  React 19부터는 **`useDeferredValue(value, initialValue)`**와 같이 초기값을 직접 지정할 수 있게 되어, 초기 렌더링 시 무거운 컴포넌트의 렌더링을 건너뛰고 앱 전체의 반응성을 더욱 빠르게 만들 수 있습니다.
    