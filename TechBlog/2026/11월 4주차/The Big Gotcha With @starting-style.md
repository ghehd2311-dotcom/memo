
    # The Big Gotcha With @starting-style

    링크:
    https://www.joshwcomeau.com/css/starting-style/

    ## AI 요약

    ## CSS `@starting-style`의 특수성(Specificity) 문제와 해결 방안

새로운 CSS 기능인 **`@starting-style`**은 요소가 생성될 때 진입 애니메이션(Enter Animation)을 **CSS 전환(Transitions)**으로 구현할 수 있게 해주는 유용한 툴입니다. 하지만 기존의 `@keyframes`와 달리 몇 가지 주의할 점이 존재합니다.

---

### 1. `@starting-style`의 작동 방식과 한계
* **기본 개념**: 요소를 생성할 때 초기 스타일을 지정하고, 생성 직후 이 선언이 제거되면서 메인 스타일로 전환(Transition) 효과를 발생시킵니다.
* **특수성(Specificity) 문제**: `@keyframes`의 스타일은 별도의 높은 우선순위 그룹으로 승격되지만, **`@starting-style` 내의 스타일은 일반적인 CSS 특수성 규칙을 따릅니다.**
* 결과적으로 ID 셀렉터나 JavaScript를 통한 인라인 스타일(Inline Styles) 등 더 구체적인 스타일이 적용되어 있으면, 초기 스타일이 무시되어 진입 애니메이션이 실행되지 않는 문제가 발생합니다.

---

### 2. 해결 방안 (Workarounds)

이 문제를 해결하기 위해 다음과 같은 세 가지 접근법을 사용할 수 있습니다.

#### ① `!important` 사용 (핵심 우선순위 높이기)
`!important`를 사용하여 `@starting-style` 선언의 우선순위를 강제로 높이는 방법입니다.
```css
.particle {
  transition: transform 500ms;
  @starting-style {
    transform: translate(0px, 0px) !important;
  }
}
```
* **장점**: 문제가 즉시 해결됩니다.
* **단점**: 유지보수 측면에서 코드가 지저분해질 수 있습니다.

#### ② CSS 커스텀 속성(Variables) 활용
최종 변환 값을 직접 지정하는 대신 CSS 변수를 활용하여 특수성 충돌을 방지합니다.
```css
/* CSS */
.particle {
  transform: translate(var(--x), var(--y));
  transition: transform 500ms;
  @starting-style {
    transform: translate(0px, 0px);
  }
}
```
```javascript
// JS
particle.style.setProperty('--x', `${distance}px`);
```
* **장점**: 우아하고 깔끔하게 특수성 문제를 우회할 수 있습니다.
* **단점**: 코드가 다소 복잡해질 수 있습니다.

#### ③ 전통적인 `@keyframes` 사용 (추천)
저자는 특수성 문제와 브라우저 호환성 측면에서 검증된 **`@keyframes` 애니메이션**을 사용하는 것이 가장 간단하고 강력한 대안이라고 조언합니다.
```css
@keyframes fromRestingPosition {
  from {
    transform: translate(0px, 0px);
  }
}

.particle {
  animation: fromRestingPosition 300ms;
}
```

---

### 3. 결론
**`@starting-style`**은 기존 키프레임 애니메이션에 비해 엄청나게 새로운 기능을 제공한다기보다는 문법적 편의(Syntactic Sugar)에 가깝습니다. 특수성 문제로 인한 예상치 못한 버그를 마주할 수 있으므로, 상황에 따라 익숙하고 강력한 **`@keyframes`**를 대안으로 사용하는 것이 현명할 수 있습니다.
    