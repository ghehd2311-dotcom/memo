
    # Statements Vs. Expressions

    링크:
    https://www.joshwcomeau.com/javascript/statements-vs-expressions/

    ## AI 요약

    ## 자바스크립트의 핵심 개념: **표현식(Expression)**과 **문(Statement)**

자바스크립트를 공부하다 보면 혼동하기 쉬운 개념 중 하나가 바로 **표현식(Expression)**과 **문(Statement)**의 차이점입니다. 이 둘의 차이를 정확히 이해하는 것은 자바스크립트의 기본기를 다지는 것은 물론, **React** 개발 시 마주하는 다양한 규칙과 오류를 해결하는 데 매우 중요합니다.

---

## 1. **표현식(Expression)**이란?

**표현식**은 실행 결과로 **값을 생성(produce a value)**하는 자바스크립트 코드 조각입니다. 
값, 연산, 함수 호출 등이 모두 표현식에 해당하며, 다른 표현식 내부의 구성 요소로 포함될 수 있습니다.

**표현식의 예시:**
- `1` (값 1을 생성)
- `"hello"` (문자열 생성)
- `5 * 10` (값 50을 생성)
- `num > 100` (true 또는 false 생성)
- `isHappy ? "🙂" : "🙁"` (이모지 생성)

---

## 2. **문(Statement)**이란?

**문**은 컴퓨터에게 특정 작업을 수행하도록 지시하는 **명령어(Instruction)**입니다. 자바스크립트 프로그램은 이러한 문의 연속으로 이루어져 있습니다. 

문은 프로그램의 전체적인 구조를 지탱하는 뼈대 역할을 하며, 내부적으로 **표현식**이 들어갈 수 있는 "슬롯(Slot)"을 가지고 있습니다.

**문의 예시:**
```javascript
let hi = 5;

if (hi > 10) {
  // 조건문 블록
}

throw new Error('Something exploded!');
```

---

## 3. 표현식과 문의 구분 방법: 유용한 팁

특정 코드 조각이 표현식인지 문인지 확인하고 싶다면 **`console.log()`** 함수에 넣어보면 됩니다.

```javascript
console.log(/* 코드 조각 */);
```

- 코드가 정상 실행되면 **표현식**입니다. (함수의 인자로는 값을 생성하는 표현식만 전달할 수 있기 때문입니다.)
- 에러가 발생한다면 **문**입니다.

---

## 4. **React**에서의 실제 적용과 중요성

React의 **JSX** 내부에서 중괄호(`{}`)를 사용할 때 자바스크립트 코드를 삽입할 수 있습니다. 하지만 이 중괄호는 **표현식 슬롯(Expression slot)**의 역할을 하므로, **표현식만 작성할 수 있고 문(Statement)은 작성할 수 없습니다.**

예를 들어, JSX 안에서 `if/else` 문을 직접 사용하면 문은 값을 생성하지 못하기 때문에 `SyntaxError`가 발생합니다.

**잘못된 예시 (문 사용):**
```jsx
// 🚫 에러 발생 (if/else는 문이기 때문)
<div>
  {if (secondsRemaining > 0) {
    `${secondsRemaining} seconds left`
  } else {
    "Time expired!"
  }}
</div>
```

**올바른 예시 (표현식 사용):**
대신 값을 생성하는 **삼항 연산자(Ternary operator)** 같은 표현식을 사용해야 합니다.
```jsx
// ✅ 정상 작동 (삼항 연산자는 표현식)
<div>
  {secondsRemaining > 0
    ? `${secondsRemaining} seconds left`
    : "Time expired!"
  }
</div>
```

React에서 마주하는 많은 규칙과 에러는 사실 React 자체의 제약이라기보다, 이러한 자바스크립트의 **표현식과 문의 이중성(duality)**에서 비롯된 것입니다. 이 둘의 차이를 명확히 이해하면 코드의 오류를 쉽게 진단하고 해결할 수 있습니다.
    