
    # Data Binding in React

    링크:
    https://www.joshwcomeau.com/react/data-binding/

    ## AI 요약

    ## React에서 폼 필드와 상태(State) 동기화하기

이 문서는 **React**에서 폼 필드(Form field)와 컴포넌트의 **state**(상태)를 동기화하는 양방향 데이터 바인딩(Two-way data binding) 개념과 다양한 폼 컨트롤 구현 방법을 설명합니다.

---

## 1. 제어 컴포넌트(Controlled Elements)와 데이터 바인딩

React는 기본적으로 DOM을 직접 관리하지 않는 "hands off" 방식을 취하지만, 폼 필드의 경우 **제어 컴포넌트**로 만들어 React가 상태를 관리하도록 만들 수 있습니다.

- **단방향 바인딩**: 상태(state)가 바뀌면 UI는 업데이트되지만, 입력창을 수정해도 상태는 변하지 않는 상태입니다.
- **양방향 바인딩**: **value** 속성과 **onChange** 이벤트 리스너를 결합하여 완성합니다.

```jsx
const [state, setState] = React.useState('Hello World');

return (
  <input
    value={state}
    onChange={(event) => {
      setState(event.target.value);
    }}
  />
);
```

---

## 2. 다양한 폼 컨트롤별 구현 방법

### 텍스트 입력창 및 텍스트 영역 (`<input>`, `<textarea>`)
- **value**와 **onChange** 조합을 사용하여 상태와 동기화합니다.
- 초기값은 반드시 **빈 문자열 (`''`)**로 설정해야 콘솔 경고나 버그를 방지할 수 있습니다.

### 라디오 버튼 (`Radio Buttons`)
- 여러 개의 입력이 하나의 **state**를 공유하는 **1:many 관계**입니다.
- **value** 대신 **checked** 속성을 boolean 값(`hasAgreed === 'yes'`)과 연결하여 제어합니다.
- 반복문(`.map()`)을 사용할 때는 state 변수명과 매개변수명이 겹쳐 스코프가 가려지는 **쉐도잉(Shadowing)** 현상을 조심해야 합니다.

### 체크박스 (`Checkboxes`)
- **단일 체크박스**: boolean 상태값과 **checked** 속성을 연결합니다.
- **체크박스 그룹**: 여러 항목을 선택할 수 있으므로, 각 옵션의 boolean 값을 담은 **객체(Object)** 형태의 state를 사용합니다.

```jsx
const [pizzaToppings, setPizzaToppings] = React.useState({
  anchovies: false,
  chicken: false,
  tomatoes: false,
});
```

### 선택 목록 (`<select>`)
- 텍스트 입력창과 유사하게 **value**와 **onChange**를 사용합니다.
- 타이포(오타)로 인한 버그를 방지하기 위해 `OPTIONS` 배열 같은 단일 진실 공급원(Single Source of Truth)을 만들어 동적으로 `<option>` 태그를 생성하는 것이 좋습니다.

### 특수 입력창 (`Specialty Inputs`)
- 슬라이더(`<input type="range">`), 날짜 선택기(`<input type="date">`), 색상 선택기(`<input type="color">`) 등도 기본 텍스트 입력창과 동일하게 **value**와 **onChange** 패턴을 따릅니다.

---

## 3. 접근성과 고유 ID 생성 (`useId`)

- 폼 필드는 웹 **접근성(Accessibility)**과 **사용성(Usability)**을 위해 `<label>`과 연결되어야 하며, 이때 `id`와 `htmlFor` 속성을 사용합니다.
- 컴포넌트가 재사용될 때 중복 ID가 발생하는 문제를 해결하기 위해 React의 **`useId`** 훅을 사용해 전역적으로 고유한 ID를 자동으로 생성할 수 있습니다.

```jsx
const id = React.useId();
const usernameId = `${id}-username`;

return (
  <>
    <label htmlFor={usernameId}>Username:</label>
    <input id={usernameId} value={username} onChange={...} />
  </>
);
```
    