
    # How to Get the Value From Input Field in React

    링크:
    https://codefrontend.com/reactjs-get-input-value/

    ## AI 요약

    # React에서 Input 필드의 값 가져오기

리액트(React)를 처음 배우는 개발자들이 가장 먼저 궁금해하는 것 중 하나는 HTML의 `<input>` 요소로부터 **사용자 입력 값(Value)**을 가져오는 방법입니다. 리액트에서는 일반적인 DOM 조작 방식과 다르게 **상태(State)**를 활용하여 입력을 관리해야 합니다.

## 핵심 구현 방법

리액트에서 Input 필드의 값을 처리하는 표준적인 방법은 다음과 같은 4단계로 구성됩니다.

1. **상태 변수 생성**: 입력 값을 저장할 **`state`** 변수를 생성합니다.
2. **변경 핸들러 생성**: 입력 값이 바뀔 때 호출될 **`change handler`** 함수를 만들고, **`e.target.value`**를 사용하여 상태를 업데이트합니다.
3. **onChange 연결**: 생성한 핸들러 함수를 input의 **`onChange`** prop에 할당합니다.
4. **value prop 전달**: input의 **`value`** prop에 상태 값을 전달하여 화면이 올바르게 리렌더링되도록 합니다.

## 예시 코드

다음은 위 단계를 적용한 기본적인 리액트 컴포넌트 코드입니다.

```jsx
import React, { useState } from 'react';

function InputExample() {
  // 1. 상태 변수 생성
  const setItems = useState('');
  const [inputValue, setInputValue] = useState('');

  // 2. 변경 핸들러 함수 생성
  const handleChange = (e) => {
    setInputValue(e.target.value);
  };

  return (
    <div>
      <input 
        type="text" 
        // 3. onChange prop에 핸들러 할당
        onChange={handleChange} 
        // 4. value prop에 상태 값 전달
        value={inputValue} 
      />
      <p>입력한 값: {inputValue}</p>
    </div>
  );
}
```

## 주의사항 및 추가 팁

* **단방향 데이터 흐름 (Uni-directional Flow)**: 이벤트 핸들러가 컴포넌트의 **`state`**를 업데이트하고, 해당 값이 `props`나 상태를 통해 다시 엘리먼트에 전달되는 방식은 리액트의 핵심 특징인 **단방향 데이터 흐름**의 대표적인 예시입니다.
* **숫자 타입 변환 (`type="number"`)**: input의 타입이 `number`인 경우에도 입력 값은 기본적으로 문자열로 취급됩니다. 따라서 숫자로 다루어야 할 때는 **`Number(e.target.value)`**를 사용해 적절한 타입으로 변환해주어야 합니다.
    