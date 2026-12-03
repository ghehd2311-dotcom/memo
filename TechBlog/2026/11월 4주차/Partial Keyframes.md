
    # Partial Keyframes

    링크:
    https://www.joshwcomeau.com/animation/partial-keyframes/

    ## AI 요약

    ## CSS 키프레임 애니메이션의 고급 활용법 요약

이 글은 **CSS 키프레임 애니메이션(Keyframe Animation)**을 작성할 때 **`from`** 또는 **`to`** 블록을 생략하는 **부분 키프레임(Partial Keyframes)** 기법과 **CSS 변수(CSS Variables)**를 활용해 애니메이션을 더욱 역동적이고 유연하게 만드는 방법을 다룹니다.

---

### 1. `from` 또는 `to` 블록 생략하기 (부분 키프레임)

전통적인 방식은 시작점(`from`)과 끝점(`to`)을 모두 지정하지만, 한쪽을 생략해도 애니메이션이 정상적으로 작동합니다.

* **시작점(`from`) 생략:** 애니메이션의 시작 값이 요소의 **현재 컨텍스트(상속된 값)**에서 시작됩니다. 예를 들어, 투명도로 페이드 아웃하는 애니메이션에서 `from`을 생략하면 요소가 원래 가지고 있던 불투명도에서부터 서서히 사라집니다.

```css
@keyframes fadeToTransparent {
  to {
    opacity: 0;
  }
}

.to-transparent {
  animation: fadeToTransparent 1000ms forwards;
}
```

* **끝점(`to`) 생략:** 지정된 시작 값에서 요소의 **현재 설정된 값**까지 애니메이션이 진행됩니다. 상태 기반의 투명도(예: 버튼 호버 시 `opacity: 0.7`에서 `1`로 변경)를 처리할 때 유용합니다.

```css
@keyframes fadeFromTransparent {
  from {
    opacity: 0;
  }
}

.icon-btn {
  opacity: 0.7;
  animation: fadeFromTransparent 1000ms;
  &:hover {
    opacity: 1;
  }
}
```

---

### 2. 다중 애니메이션 조합 (동적 값으로 애니메이션 적용)

부분 키프레임을 사용하면 여러 개의 애니메이션이 서로 충돌하지 않고 **동일한 속성을 동시에 수정**할 수 있습니다. 

예를 들어, 요소가 깜빡이는 애니메이션(`twinkle`)과 투명도 `0`부터 시작하는 애니메이션(`fadeFromTransparent`)을 동시에 적용하여, 깜빡이는 효과를 서서히 등장시키는 것이 가능합니다.

```css
@keyframes twinkle {
  from { opacity: 0.25; }
  to { opacity: 0.75; }
}

@keyframes fadeFromTransparent {
  from { opacity: 0; }
}

.ball {
  animation: twinkle 250ms alternate infinite,
             fadeFromTransparent 2000ms;
}
```

---

### 3. 키프레임 내에서 CSS 변수 사용하기

기존에는 키프레임 내부의 값을 하드코딩해야 했기 때문에, 움직임의 폭이 다른 요소마다 별도의 애니메이션을 만들어야 하는 불편함이 있었습니다. 하지만 키프레임 안에서 **CSS 변수(`var()`)**를 직접 읽어와 사용할 수 있습니다.

`calc()` 함수를 함께 사용하면 변수 값의 양수/음수를 전환하여 동적인 왕복 운동(Oscillation)을 구현할 수 있습니다.

```css
@keyframes oscillate {
  from {
    transform: translateX(calc(var(--amount) * -1));
  }
  to {
    transform: translateX(var(--amount));
  }
}

.ball {
  animation: oscillate 1000ms infinite alternate;
}
```

이 방식을 사용하면 HTML 인라인 스타일 등으로 요소마다 다른 변수 값을 전달하여 하나의 애니메이션 정의로 다양한 크기의 움직임을 제어할 수 있습니다.

```html
<div class="ball" style="--amount: 8px"></div>
<div class="ball" style="--amount: 16px"></div>
<div class="ball" style="--amount: 32px"></div>
<div class="ball" style="--amount: 64px"></div>
```

---

### 💡 요약 정리
* **부분 키프레임(`from`/`to` 생략):** 요소를 현재 상태와 자연스럽게 연결하여 재사용성과 유연성을 높입니다.
* **다중 애니메이션 스태킹:** 여러 키프레임을 조합해 복잡하고 역동적인 효과를 만들 수 있습니다.
* **CSS 변수 활용:** 하드코딩의 한계를 극복하고, 동적이고 확장성 있는 애니메이션 코드를 작성할 수 있습니다. (현재 대다수 브라우저에서 완벽히 지원됨)
    