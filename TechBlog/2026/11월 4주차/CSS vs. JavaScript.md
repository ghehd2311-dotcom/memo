
    # CSS vs. JavaScript

    링크:
    https://www.joshwcomeau.com/animation/css-vs-javascript/

    ## AI 요약

    ## 애니메이션 성능: CSS vs JavaScript

웹 애니메이션을 구현할 때 **CSS 기반 애니메이션**이 **JavaScript 기반 애니메이션**보다 항상 더 빠를까? 이에 대한 성능 차이와 작동 원리를 정리했습니다.

---

## 1. CSS Keyframe vs JavaScript 루프

공을 튕기는 애니메이션을 구현할 때 두 가지 방식을 사용할 수 있습니다.

### CSS Keyframe 방식
```css
@keyframes bounce {
  to {
    transform: translateX(calc(var(--bounce-magnitude) * -1));
  }
}

.ball {
  --bounce-magnitude: 200px;
  animation: bounce 1000ms infinite alternate;
}
```

### 순수 JavaScript (`requestAnimationFrame`) 방식
```javascript
const startTime = performance.now();
const ball = document.querySelector('.ball');

function animate() {
  const elapsedTime = performance.now() - startTime;
  // ✂️ x값 계산 로직
  ball.style.transform = `translateX(${x}px)`;
  window.requestAnimationFrame(animate);
}

window.requestAnimationFrame(animate);
```

---

## 2. 성능 차이의 핵심: 메인 스레드(Main Thread)

많은 사람들이 JS 애니메이션이 느린 이유를 매 프레임마다 값을 계산하거나 DOM과 상호작용하는 오버헤드 때문이라고 생각합니다. 하지만 모던 브라우저 엔진은 이 작업을 매우 빠르게 처리하므로 이 자체는 프레임 레이트에 영향을 주지 않습니다.

진짜 핵심 차이는 **실행되는 스레드(Thread)**에 있습니다:

* **CSS 애니메이션**: 별도의 스레드에서 실행되므로 애플리케이션의 다른 작업에 영향을 받지 않고 부드럽게 작동합니다.
* **순수 JavaScript 애니메이션**: **메인 스레드**에서 실행됩니다. React 상태 업데이트, 네트워크 요청(fetch) 응답 처리 등 메인 스레드가 바쁠 경우 애니메이션이 버벅이거나 멈추는 현상이 발생합니다.

---

## 3. 자바스크립트 애니메이션 라이브러리 비교 (`Motion` vs `GSAP`)

모든 JS 라이브러리가 메인 스레드 제약을 받는 것은 아닙니다. 대표적인 두 라이브러리의 차이는 다음과 같습니다.

* **GSAP**: 강력한 기능을 제공하지만, 일반적인 JS 루프와 유사하게 메인 스레드 부하의 영향을 받을 수 있습니다. (다양한 기능 지원을 위한 트레이드오프)
* **Motion** (구 Framer Motion): 내부적으로 **WAAPI (Web Animations API)**를 사용하여 브라우저의 저수준 애니메이션 엔진과 연동됩니다. 따라서 CSS처럼 **별도의 스레드**에서 실행되어 메인 스레드가 바쁠 때도 부드러움을 유지합니다.

---

## 4. 결론: 적절한 도구 선택하기

1. 가능한 경우 **네이티브 CSS 애니메이션/트랜지션**을 사용하는 것이 가장 좋습니다. (`View Transitions`, `linear()`, `Animation Timeline` 등 모던 CSS API 덕분에 JS 없이도 많은 것을 구현할 수 있습니다.)
2. CSS만으로 해결할 수 없는 복잡한 상황에서는 **WAAPI 기반의 라이브러리(Motion 등)**를 사용하여 성능 저하를 방지합니다.
    