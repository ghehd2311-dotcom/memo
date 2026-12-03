
    # Promises From The Ground Up

    링크:
    https://www.joshwcomeau.com/javascript/promises/

    ## AI 요약

    ## 자바스크립트 비동기 프로그래밍과 **Promises** 이해하기

이 글은 자바스크립트 학습 과정에서 가장 까다로운 주제 중 하나인 **Promises**의 개념과 필요성, 그리고 이를 효과적으로 다루는 방법을 설명합니다.

---

### 1. 자바스크립트의 단일 스레드(Single-threaded) 한계
자바스크립트는 **단일 스레드** 언어입니다. 즉, 한 번에 하나의 작업만 처리할 수 있습니다. 
만약 다른 언어들처럼 코드를 강제로 멈추게 하는 `sleep()` 같은 동기 함수가 존재한다면, 브라우저는 UI 렌더링이나 이벤트 처리를 하지 못한 채 완전히 멈춰버리게 됩니다(예: `window.prompt()` 실행 시 페이지가 응답하지 않는 현상). 따라서 자바스크립트에서는 메인 스레드를 차단하지 않고 비동기적으로 작업을 처리할 수 있는 방법이 필수적입니다.

---

### 2. 콜백(Callbacks)과 **Callback Hell**
비동기 작업을 처리하기 위해 초기에는 `setTimeout`이나 `addEventListener` 같은 **콜백(Callback)** 패턴을 사용했습니다.

```javascript
console.log('Start');
setTimeout(() => {
  console.log('After one second');
}, 1000);
```

하지만 시간 지연이나 순차적인 비동기 처리를 위해 콜백 함수 안에 또 다른 콜백 함수를 지속적으로 중첩시키면 코드가 복잡해지는 **Callback Hell(콜백 지옥)** 현상이 발생하게 됩니다.

---

### 3. **Promises**의 등장과 핵심 개념
**Promises**는 콜백 지옥을 해결하기 위해 2015년에 도입된 특별한 자바스크립트 객체입니다. 
비동기 작업이 완료되면 미래에 값을 반환할 것을 약속(I.O.U)하는 구조로, `.then()` 메서드를 통해 체이닝(Chaining) 방식으로 코드를 작성할 수 있습니다.

**Promises**는 내부적으로 다음 3가지 상태(State) 중 하나를 가집니다:
* **pending** (대기 중): 비동기 작업이 아직 진행 중인 상태
* **fulfilled** (이행됨): 비동기 작업이 성공적으로 완료된 상태
* **rejected** (거부됨): 작업 중 문제가 발생하여 실패한 상태

#### 💡 커스텀 **Promise** 생성 예시
```javascript
function wait(duration) {
  return new Promise((resolve) => {
    setTimeout(resolve, duration);
  });
}

wait(1000).then(() => {
  console.log('1초 뒤 실행');
});
```
* **Promises**는 한 번만 해결(Resolve) 또는 거부(Reject)될 수 있으므로, 마우스 움직임 감지(`mousemove`)처럼 여러 번 발생하는 이벤트에는 적합하지 않습니다.
* 실패한 작업은 `.catch()` 메서드를 통해 처리할 수 있습니다.

---

### 4. **Async / Await**로 더 직관적인 비동기 처리
최신 자바스크립트에서 제공하는 **async / await** 구문은 **Promises**를 기반으로 작동하는 문법적 설탕(Syntactic sugar)입니다. 이를 통해 비동기 코드를 동기 코드처럼 직관적이고 읽기 쉽게 작성할 수 있습니다.

```javascript
async function countdown() {
  console.log("3…");
  await wait(1000);
  console.log("2…");
  await wait(1000);
  console.log("1…");
  console.log("Happy New Year!");
}
```

* `async` 키워드가 붙은 함수는 항상 **Promise**를 반환합니다.
* `await` 키워드는 **Promises**의 `.then()`을 대체하여 비동기 작업의 완료를 기다리게 만듭니다.
    