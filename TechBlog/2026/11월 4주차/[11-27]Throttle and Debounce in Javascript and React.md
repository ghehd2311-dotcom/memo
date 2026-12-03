
    # Throttle and Debounce in Javascript and React

    링크:
    https://codefrontend.com/debounce-throttle-js-react/

    ## AI 요약

    제공된 데이터(JavaScript와 React에서의 **Throttle**과 **Debounce** 최적화 기법)를 바탕으로 한 요약 내용입니다.

## # 자바스크립트와 리액트의 Throttle 및 Debounce 최적화

**Debounce**와 **Throttle**은 자주 실행되는 무거운 작업의 성능을 최적화하기 위해 사용되는 대표적인 기술입니다.

---

## ## 1. 디바운스(Debounce)란?
**디바운스**는 연속해서 호출되는 함수들 중 마지막(또는 시작)에 호출된 함수만 실행하도록 하는 기술입니다. 
* **주요 사용 사례**: 검색 입력창(자동완성)에서 사용자가 타이핑을 멈출 때까지 백엔드 요청을 지연시키고 최종 값만 전송할 때 사용합니다.
* **작동 원리**: 타이머를 사용하여 일정 시간(timeout) 내에 함수가 다시 호출되면 이전 타이머를 취소하고 새로 타이머를 시작합니다.

```javascript
// 기본 디바운스 개념 예시 코드
function debounce(func, delay) {
  let timeoutId;
  return (...args) => {
    clearTimeout(timeoutId);
    timeoutId = setTimeout(() => func(...args), delay);
  };
}
```

* **Flushing**: 대기 중인 작업을 지연 시간 기다리지 않고 즉시 실행(`flush`)해야 할 경우, 캐시된 인자를 사용해 강제로 실행하고 타이머를 초기화하는 추가 메서드를 구현할 수 있습니다.

---

## ## 2. 스로틀(Throttle)이란?
**스로틀**은 일정 시간 동안 함수가 최대 한 번만 호출되도록 강제하는 기술입니다.
* **주요 사용 사례**: 화면 크기 조절(`resize`)이나 스크롤(`scroll`) 이벤트 핸들러 최적화에 주로 사용됩니다. 리액트에서는 잦은 상태 업데이트로 인한 불필요한 재렌더링을 방지합니다.
* **작동 원리**: 쿨다운(cooldown) 타이머를 두어, 지정된 주기 동안 발생한 이벤트 중 가장 최신의 인자만 저장해 두었다가 타이머가 끝날 때 실행합니다.

---

## ## 3. React에서 Throttle과 Debounce 사용하기
리액트에서는 컴포넌트가 렌더링될 때마다 새로운 함수가 생성되므로, 클로저 유지를 위해 주의가 필요합니다.

* **useMemo 활용**: 리액트에서 사용할 때는 클로저 상태를 유지하기 위해 **`useMemo`** 훅으로 감싸주어야 합니다.
* **커스텀 훅(`useDebounce`, `useThrottle`)**: 이를 재사용 가능한 커스텀 훅으로 만들어 컴포넌트 내부에서 간편하게 활용할 수 있습니다.

```javascript
// React에서 useMemo를 활용한 예시 개념
const debouncedSearch = useMemo(
  () => debounce((value) => fetchResults(value), 300),
  []
);
```

---

## ## 4. 요약: 언제 무엇을 써야 할까?
* **Debounce 사용 시점**: 중간 결과는 중요하지 않고, **마지막 결과**만 필요한 경우 (예: **검색 결과** 쿼리)
* **Throttle 사용 시점**: 중간 결과도 필요하지만, 약간의 지연을 허용하여 **실행 주기를 제한**해야 하는 경우 (예: **창 크기 조절**, **스크롤** 이벤트)
    