
    # How to Use Resize Observer in React

    링크:
    https://codefrontend.com/resize-observer-react/

    ## AI 요약

    # React에서 Resize Observer 사용하기

이 문서는 JavaScript와 **React**에서 **DOM 요소의 크기 변화(dimensions)**를 추적하는 방법을 설명합니다.

## 1. JavaScript에서의 Resize Observer 사용
`window` 객체와 달리, 일반 **DOM 요소**는 직접 부착할 수 있는 `resize` 이벤트가 없습니다. 따라서 DOM 요소의 크기 변화를 감지하려면 **ResizeObserver API**를 사용해야 합니다.

- `new ResizeObserver(...)`를 통해 **resize observer**를 생성합니다.
- 요소의 크기가 변경될 때 실행될 **콜백 함수**를 전달합니다.
- `.observe(element)` 함수를 호출하여 요소의 크기 추적을 시작합니다.

## 2. React에서의 Resize Observer 사용
React에서 **Resize Observer**를 사용하는 가장 일반적인 방법은 컴포넌트가 마운트될 때 **`useEffect` 훅**을 사용하여 크기 추적을 시작하는 것입니다.

구현 단계:
1. `useRef` 훅을 사용하여 **ref 객체**를 생성하고 관찰하려는 DOM 요소에 할당합니다.
2. 빈 배열 `[]`을 의존성 배열로 갖는 **`useEffect` 훅**을 호출합니다.
3. `useEffect` 내부에서 `new ResizeObserver(...)`를 사용하여 핸들러 함수를 전달합니다.
4. `ResizeObserver.observe(element)`를 호출하여 크기 추적을 시작합니다.
5. 컴포넌트가 언마운트될 때 `ResizeObserver.disconnect()`를 호출하는 **클린업 함수(cleanup function)**를 반환합니다.

```javascript
// 예시 코드 구조
useEffect(() => {
  const observer = new ResizeObserver((entries) => {
    // 크기 변경 시 처리 로직
  });
  
  if (elementRef.current) {
    observer.observe(elementRef.current);
  }

  return () => {
    observer.disconnect();
  };
}, []);
```

## 3. 커스텀 훅(`useResizeObserver`) 활용
동일한 코드가 반복되는 것을 방지하기 위해, **재사용 가능한 커스텀 훅**으로 분리하여 관리할 수 있습니다.

- **`useCallback` 훅**을 사용하여 `onResize` 함수의 **참조(reference)**를 리렌더링 간에 유지해야 합니다. 그렇지 않으면 매 렌더링마다 observer가 재생성되어 **성능 저하**를 유발할 수 있습니다.

## 4. 결론
React에서 **Resize Observer**를 사용하는 것은 기본 JavaScript와 유사하며, **`useEffect`**를 통해 컴포넌트 라이프사이클에 맞출 수 있습니다. 

버튼 클릭 등 특정 이벤트 발생 시 관찰을 시작하고 싶다면, **`useRef`**를 사용하여 `ResizeObserver` 인스턴스의 **참조를 유지**하는 것이 중요합니다.
    