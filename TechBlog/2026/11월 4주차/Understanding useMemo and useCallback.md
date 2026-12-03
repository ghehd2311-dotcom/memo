
    # Understanding useMemo and useCallback

    링크:
    https://www.joshwcomeau.com/react/usememo-and-usecallback/

    ## AI 요약

    ## React의 `useMemo`와 `useCallback` 완벽 가이드

리액트(React) 개발자들이 자주 헷갈려 하는 **`useMemo`**와 **`useCallback`** 훅의 핵심 개념과 올바른 사용법을 요약합니다.

---

## 1. 리액트 렌더링과 최적화의 기본 개념

리액트의 주요 역할은 애플리케이션 상태(State)와 UI를 동기화하는 것입니다. 이를 위해 리액트는 **리렌더링(re-render)**을 수행하며, 각 렌더링은 특정 시점의 UI 스냅샷(Virtual DOM)을 생성합니다. 

리액트는 기본적으로 최적화가 잘 되어 있어 대부분의 리렌더링이 큰 문제가 되지 않지만, 비용이 큰 작업이 포함된 경우 성능 저하가 발생할 수 있습니다. **`useMemo`**와 **`useCallback`**은 이러한 리렌더링을 최적화하기 위해 사용되는 도구입니다.

---

## 2. `useMemo`의 주요 활용 사례

### ① 무거운 연산(Heavy Computations) 최적화
소수(Prime numbers) 찾기처럼 복잡하고 반복적인 연산이 포함된 경우, 상태가 바뀔 때마다 매번 연산을 수행하면 메인 스레드가 바빠져 앱이 느려집니다. 이때 **`useMemo`**를 사용하여 연산 결과를 캐싱할 수 있습니다.

```javascript
const allPrimes = React.useMemo(() => {
  const result = [];
  for (let counter = 2; counter < selectedNum; counter++) {
    if (isPrime(counter)) {
      result.push(counter);
    }
  }
  return result;
}, [selectedNum]);
```
- **`useMemo`**는 연산 결과(첫 번째 인자)와 의존성 배열(두 번째 인자)을 받습니다.
- 의존성 배열의 값이 변경될 때만 연산을 다시 수행하고, 그렇지 않으면 캐싱된 기존 값을 재사용합니다.

### ② 참조 유지(Preserved References)를 통한 순수 컴포넌트 보호
자바스크립트에서 객체와 배열은 값(Value)이 아니라 **참조(Reference)**를 통해 비교됩니다. 리렌더링 시 매번 새로 생성되는 객체나 배열을 자식 컴포넌트에 props로 전달하면, **`React.memo`**로 감싼 **순수 컴포넌트**라 할지라도 불필요한 리렌더링이 발생합니다.

```javascript
const boxes = React.useMemo(() => {
  return [
    { flex: boxWidth, background: 'hsl(345deg 100% 50%)' },
    { flex: 3, background: 'hsl(260deg 100% 40%)' },
    { flex: 1, background: 'hsl(50deg 100% 60%)' },
  ];
}, [boxWidth]);
```
- **`useMemo`**로 배열이나 객체의 참조를 유지하면, 불필요한 자식 컴포넌트의 리렌더링을 방지할 수 있습니다.

---

## 3. `useCallback` 훅

**`useCallback`**은 함수(Function)를 위한 **`useMemo`**입니다. 함수도 객체처럼 참조로 비교되기 때문에 컴포넌트 내부에서 정의된 함수는 리렌더링 마다 새로 생성됩니다.

```javascript
const handleMegaBoost = React.useCallback(() => {
  setCount((currentValue) => currentValue + 1234);
}, []);
```
- **`useCallback`**은 함수 자체를 메모이제이션하며, 아래 두 코드는 기능적으로 완전히 동일합니다.
```javascript
// useCallback 사용
React.useCallback(function helloWorld(){}, []);

// useMemo 사용
React.useMemo(() => function helloWorld(){}, []);
```
- 즉, **`useCallback`**은 콜백 함수를 최적화할 때 코드를 더 깔끔하게 작성할 수 있도록 돕는 **문법적 설탕(Syntactic Sugar)**입니다.

---

## 4. 이 훅들을 언제 사용해야 할까?

모든 객체, 배열, 함수에 이 훅들을 남발하는 것은 시간 낭비입니다. 리액트는 기본적으로 매우 빠르기 때문입니다. 

**권장되는 사용 시점:**
1. **성능 문제가 실제로 발생할 때**: 리액트 프로파일러(React Profiler)를 통해 느린 렌더링을 확인한 후 적용합니다.
2. **범용 커스텀 훅 내부 (`Inside generic custom hooks`)**: 재사용되는 커스텀 훅(`useToggle` 등)의 경우, 어디서 어떻게 쓰일지 모르므로 효율성을 위해 내부 함수를 `useCallback`으로 감싸는 것이 좋습니다.
3. **컨텍스트 프로바이더 내부 (`Inside context providers`)**: `Context.Provider`의 `value`로 큰 객체를 전달할 때 `useMemo`를 사용하지 않으면, 컨텍스트를 구독하는 모든 순수 컴포넌트가 불필요하게 리렌더링될 수 있습니다.
    