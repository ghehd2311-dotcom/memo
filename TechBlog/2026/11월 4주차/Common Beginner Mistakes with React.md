
    # Common Beginner Mistakes with React

    링크:
    https://www.joshwcomeau.com/react/common-beginner-mistakes/

    ## AI 요약

    ## React 개발 시 자주 겪는 9가지 실수와 해결 방법

이 문서는 React를 사용하면서 개발자들이 흔히 겪는 **9가지 대표적인 실수(Gotchas)**와 그 해결 방법을 요약한 가이드입니다.

---

### 1. 숫자 0을 조건부 렌더링할 때 (`Evaluating with zero`)
* **문제점:** 배열의 길이를 이용해 조건부 렌더링을 할 때 `items.length && <ShoppingList />`를 사용하면, 배열이 비었을 때 `0`이 falsy 값으로 처리되어 화면에 느닷없이 숫자 **`0`**이 렌더링됩니다.
* **해결 방법:** 명시적인 비교 연산자나 삼항 연산자를 사용해 **boolean** 값을 반환하도록 수정합니다.

```javascript
// ✅ 해결 코드 (비교 연산자 사용)
{items.length > 0 && <ShoppingList items={items} />}

// ✅ 해결 코드 (삼항 연산자 사용)
{items.length ? <ShoppingList items={items} /> : null}
```

---

### 2. 상태 직접 수정하기 (`Mutating state`)
* **문제점:** React는 상태의 **메모리 주소(Identity)** 변경을 통해 갱신을 감지합니다. `push()` 등으로 기존 배열이나 객체를 직접 수정하면 React가 변경을 알아차리지 못합니다.
* **해결 방법:** 스프레드 문법(`...`)을 사용하여 완전히 새로운 배열이나 객체를 만들어 전달합니다.

```javascript
// ✅ 해결 코드 (새로운 배열 생성)
function handleAddItem(value) {
  const nextItems = [...items, value];
  setItems(nextItems);
}
```

---

### 3. 고유한 key 속성 누락하기 (`Not generating keys`)
* **문제점:** 리스트를 렌더링할 때 `key`를 지정하지 않거나 배열의 `index`를 `key`로 사용하면 성능 저하나 예기치 않은 버그가 발생할 수 있습니다.
* **해결 방법:** 데이터가 생성될 때(`crypto.randomUUID()` 등을 이용해) 고유한 ID를 부여하고 이를 `key`로 사용합니다.

```javascript
// ✅ 해결 코드
const nextItem = {
  id: crypto.randomUUID(),
  label: value,
};
```

---

### 4. 공백 누락 문제 (`Missing whitespace`)
* **문제점:** JSX 컴파일러는 가독성을 위한 들여쓰기 공백과 문법적 공백을 구분하지 못해 텍스트와 링크가 붙어버립니다.
* **해결 방법:** 명시적인 공백 문자(`{' '}`)를 삽입하거나 Prettier 포맷터를 활용합니다.

```javascript
// ✅ 해결 코드
<p>
  Welcome to Corpitech.com!
  {' '}
  <a href="/login">Log in to continue</a>
</p>
```

---

### 5. 상태 변경 직후 값 접근하기 (`Accessing state after changing it`)
* **문제점:** React의 상태 설정 함수(`setCount` 등)는 **비동기(Asynchronous)**로 동작하므로, 호출 직후 콘솔에 기존 값이 출력됩니다.
* **해결 방법:** 변경될 값을 별도의 변수(`nextCount`)에 미리 담아두고 상태 설정과 출력을 진행합니다.

```javascript
// ✅ 해결 코드
function handleClick() {
  const nextCount = count + 1;
  setCount(nextCount);
  console.log({ nextCount });
}
```

---

### 6. 여러 최상위 요소 반환하기 (`Returning multiple elements`)
* **문제점:** 컴포넌트는 하나의 부모 요소만 반환해야 하므로, 인접한 여러 요소를 그냥 반환하면 에러가 발생합니다.
* **해결 방법:** 불필요한 DOM 생성을 막는 **Fragment (`<>...</>`)**를 사용합니다.

```javascript
// ✅ 해결 코드
function LabeledInput({ id, label, ...delegated }) {
  return (
    <>
      <label htmlFor={id}>{label}</label>
      <input id={id} {...delegated} />
    </>
  );
}
```

---

### 7. 비제어 컴포넌트를 제어 컴포넌트로 전환하기 (`Flipping from uncontrolled to controlled`)
* **문제점:** 초기 상태값을 `undefined`로 설정한 채 `value` 속성에 바인딩하면 에러가 발생합니다.
* **해결 방법:** 상태를 초기화할 때 빈 문자열(`''`) 등의 정의된 값을 기본값으로 지정합니다.

```javascript
// ✅ 해결 코드
const [email, setEmail] = React.useState('');
```

---

### 8. 스타일 속성 중괄호 누락 (`Missing style brackets`)
* **문제점:** HTML과 달리 JSX의 `style` 속성은 문자열이 아닌 **객체(Object)**를 전달해야 합니다.
* **해결 방법:** 바깥쪽 중괄호(JSX 표현식)와 안쪽 중괄호(객체 리터럴)를 합쳐 **이중 중괄호(`{{ }}`)**를 사용합니다.

```javascript
// ✅ 해결 코드
<button style={{ color: 'red', fontSize: '1.25rem' }}>
  Hello World
</button>
```

---

### 9. useEffect에서 async 함수 직접 사용하기 (`Async effect function`)
* **문제점:** `useEffect`의 콜백 함수에 직접 `async`를 붙이면 Promise를 반환하게 되어 정리 함수(Cleanup function) 에러가 발생합니다.
* **해결 방법:** `useEffect` 내부에서 별도의 `async` 함수를 정의하고 호출합니다.

```javascript
// ✅ 해결 코드
React.useEffect(() => {
  async function runEffect() {
    const res = await fetch(url);
    const json = await res.json();
    setUser(json);
  }
  runEffect();
}, [userId]);
```
    