
    # How to Add an Event Handler in React

    링크:
    https://codefrontend.com/event-handler-in-react/

    ## AI 요약

    ## React에서 이벤트 핸들러 추가하는 방법

React는 자체적인 **Event System(이벤트 시스템)**을 가지고 있으며, 이는 DOM 이벤트 시스템과 유사하게 작동하지만 별도로 병행해서 실행됩니다. 따라서 React 이벤트 핸들러는 일반적인 DOM 이벤트 리스너와는 다른 방식으로 할당됩니다.

### 1. React 이벤트 핸들러 (React Event Handlers)

React에서는 JSX 요소에 **prop**으로 이벤트 핸들러 함수를 전달하여 이벤트를 처리할 수 있습니다.

- 이벤트 핸들러 prop은 모두 **camelCase(카멜케이스)**로 작성되며 콜백 함수를 인자로 받습니다.
- 자주 사용되는 예시: `onClick`, `onChange`, `onSubmit`
- 콜백 함수는 매개변수로 **SyntheticEvent**를 전달받습니다.

### 2. React에서 DOM 이벤트 핸들러 사용하기 (DOM Event Handlers in React)

서드파티 라이브러리 연동이나 `window` 이벤트 리스닝 등 예외적인 경우에는 DOM 이벤트 시스템을 직접 사용해야 할 수 있습니다. 이럴 때는 **useEffect** 훅을 사용해야 합니다.

`window` 객체에 이벤트를 등록하는 방법은 다음과 같습니다:

```javascript
useEffect(() => {
  const handleResize = () => {
    console.log(window.innerWidth);
  };

  window.addEventListener('resize', handleResize);

  // 컴포넌트 언마운트 시 이벤트 제거 (Cleanup function)
  return () => {
    window.removeEventListener('resize', handleResize);
  };
}, []);
```

- **useEffect**를 호출하고 빈 배열 `[]`을 의존성 배열로 전달하여, 컴포넌트가 마운트될 때 단 한 번만 이벤트 리스너가 등록되도록 합니다.
- **useEffect** 내부에서 핸들러 함수를 생성합니다.
- DOM 요소에 **addEventListener**를 사용하여 이벤트 핸들러를 바인딩합니다.
- **Cleanup function(정리 함수)**을 반환하여 할당된 이벤트 핸들러를 제거합니다.

### 3. React 요소에 DOM 이벤트 할당하기

React 요소에 직접 DOM 이벤트 리스너를 할당하려면, 먼저 **useRef** 훅을 사용해 내부 DOM 요소에 대한 참조를 가져와야 합니다.

- **useRef**를 호출하고 반환된 값을 React 요소의 `ref` prop에 할당합니다.
- **useEffect** 훅 안에서 `ref.object`의 `current` 속성을 통해 DOM 요소를 가져오며, `null`이 아닌지 확인합니다.
- 이전에 한 것처럼 **addEventListener**를 사용하여 DOM 이벤트 리스너를 추가합니다.

---

### 결론 (Conclusion)

일관성 문제를 해결하고 작업이 더 수월하기 때문에 **항상 React 이벤트 시스템을 사용하는 것을 권장**합니다. 

DOM 이벤트 리스너가 꼭 필요한 드문 경우에만 **useEffect** 훅 안에서 할당해야 합니다. 이때는 **useRef** 훅을 사용하거나 `window`, `document.body`, `document.querySelector(...)` 같은 방식으로 직접 DOM 요소를 쿼리하여 참조를 먼저 확보해야 합니다.
    