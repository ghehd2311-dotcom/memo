
    # Understanding the JavaScript Modulo Operator

    링크:
    https://www.joshwcomeau.com/javascript/modulo-operator/

    ## AI 요약

    ## 모듈로 연산자(Modulo Operator) 이해하기

많은 개발자들이 프로그래밍을 처음 배울 때 **모듈로 연산자(%)**의 작동 원리를 헷갈려합니다. 이 연산자는 무작위처럼 보이는 값을 반환하는 것처럼 보이지만, **나눗셈의 나머지** 개념을 이해하면 명확해집니다.

### 나눗셈과 나머지 재정립하기

나눗셈을 단순히 추상적인 개념이 아니라 **"숫자를 균등한 크기의 그룹으로 나누는 과정"**으로 생각해보면 쉽습니다.

* `12 ÷ 4 = 3`: 12를 4개의 그룹으로 나누면 각 그룹에 정확히 3개씩 들어가고 남는 것이 없습니다. (`12 % 4 = 0`)
* `11 ÷ 4`: 아이템을 쪼갤 수 없다면, 각 그룹에 2개씩 들어가고 **3개의 나머지**가 남습니다. 이 남는 값을 반환하는 것이 바로 **모듈로 연산자**입니다. (`11 % 4 = 3`)

```javascript
const what = 10 % 4;  // 2
const the = 10 % 10;  // 0
const heck = 4 % 10;  // 4
```

---

## 실무에서의 활용: 순환 배열(Circular Arrays)

웹 개발에서 **모듈로 연산자**는 **순환 배열**을 다룰 때 매우 유용하게 쓰입니다. 예를 들어, 시간이 흐름에 따라 3개의 색상(`red`, `yellow`, `blue`)을 무한히 반복해서 바꾸고 싶다고 가정해 봅시다.

시간이 계속 증가하는 `timeElapsed` 값을 배열의 길이로 나누면 항상 배열의 인덱스 범위 내에서 순환하는 값을 얻을 수 있습니다.

```javascript
const COLORS = ['red', 'yellow', 'blue'];

function getColor({ timeElapsed }) {
  const colorIndex = timeElapsed % COLORS.length;
  return COLORS[colorIndex];
}

// 실행 예시
getColor({ timeElapsed: 0 }); // 'red' (0 % 3 = 0)
getColor({ timeElapsed: 1 }); // 'yellow' (1 % 3 = 1)
getColor({ timeElapsed: 2 }); // 'blue' (2 % 3 = 2)
getColor({ timeElapsed: 3 }); // 'red' (3 % 3 = 0)
```

이 방식을 사용하면 `timeElapsed` 값이 아무리 커지더라도 **나머지**는 항상 `0, 1, 2` 중 하나가 되므로, 배열의 인덱스를 초과하지 않고 무한히 순환할 수 있습니다.

---

## 결론

**모듈로 연산자(%)**는 단순히 수학적 호기심을 넘어 웹 개발에서 반복되는 패턴이나 순환 구조를 구현할 때 필수적으로 쓰이는 강력한 도구입니다.
    