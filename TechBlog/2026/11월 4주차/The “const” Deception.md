
    # The “const” Deception

    링크:
    https://www.joshwcomeau.com/javascript/the-const-deception/

    ## AI 요약

    ## 자바스크립트의 `const`, 재할당, 그리고 변이(Mutation)

자바스크립트에서 **`const`** 키워드는 상수를 선언할 때 사용됩니다. 흔히 `const`로 선언된 변수는 "절대 변하지 않는 값"이라고 생각하기 쉽지만, 객체나 배열을 생성할 때는 내부 값이 변경되는 것을 볼 수 있습니다. 

```javascript
const person = {
  name: 'Hassan',
};
person.name = 'Sujata'; // 정상 작동!
console.log(person); // -> { name: 'Sujata' }
```

이러한 현상을 이해하려면 자바스크립트의 핵심 개념인 **재할당(Re-assignment)**과 **변이(Mutation)**의 차이를 반드시 알아야 합니다.

---

## 1. 변수명은 '상자'가 아니라 '라벨'이다

프로그래밍을 처음 배울 때 변수를 '데이터를 담는 빈 상자'로 비유하곤 합니다. 하지만 더 정확한 모델은 **데이터가 메모리에 먼저 생성되고, 변수명은 그 데이터 가리키는 '라벨' 역할**을 한다는 점입니다.

```javascript
// 데이터가 먼저 생성되고, fruits 라벨이 이 배열을 가리킵니다.
const fruits = ['apple', 'banana', 'cherry'];
```

---

## 2. 재할당(Re-assignment) vs 변이(Mutation)

### 재할당 (Re-assignment)
* `let` 키워드로 만든 변수는 라벨이 가리키는 대상(값)을 완전히 다른 것으로 바꿀 수 있습니다.
* 반면, **`const`로 선언된 변수는 재할당이 불가능**합니다. 변수 이름과 데이터 사이에 파괴되지 않는 연결고리가 생기는 것입니다.

### 변이 (Mutation)
* `const`는 재할당을 막아주지만, **데이터 자체를 수정(변이)하는 것은 막지 못합니다.**
* 배열에 요소를 추가/삭제하거나, 객체의 프로퍼티 값을 변경하는 것은 라벨(`const`)이 여전히 같은 배열이나 객체를 가리키고 있는 한 허용됩니다.

```javascript
const event = {
  title: 'Change me!',
  confirmed: true,
};

// 라벨은 그대로 유지한 채 내부 데이터만 수정(Mutation)하는 것은 가능합니다.
event.title = 'Updated Title';
```

즉, **`const`는 재할당을 100% 방지하지만, 변이(Mutation)는 전혀 막지 못합니다.**

---

## 3. 원시 데이터 타입 (Primitive Data Types)

숫자, 문자열, 불리언(Boolean) 같은 **원시 값은 불변(Immutable)**입니다. 

```javascript
let age = 36;
age = 37;
```

위 코드에서 숫자 `36` 자체가 `37`로 바뀌는(변이되는) 것이 아닙니다. 자바스크립트의 모든 원시 타입은 수정이 불가능하므로, `age`라는 라벨이 가리키는 대상을 숫자 `36`에서 다른 숫자 `37`로 **재할당**한 것입니다.
    