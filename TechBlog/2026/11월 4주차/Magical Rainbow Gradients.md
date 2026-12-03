
    # Magical Rainbow Gradients

    링크:
    https://www.joshwcomeau.com/react/rainbow-button/

    ## AI 요약

    ## 무지개 그라데이션 버튼 애니메이션 구현하기

이 문서는 웹사이트에 **애니메이션 무지개 그라데이션(Animated Rainbow Gradient)** 효과를 적용하는 과정을 다룹니다. 기존 CSS 그라데이션 애니메이션의 한계를 극복하고, 최신 기술인 **CSS Houdini**와 **Custom Properties(CSS 변수)**를 활용해 부드럽고 자연스러운 효과를 구현하는 방법을 설명합니다.

---

## 1. 기존 방식의 한계와 해결책

초기에는 커다란 그라데이션을 만들고 `overflow: hidden`과 `translate`를 사용해 위로 이동시키는 방식을 사용했습니다. 하지만 이 방식은 루프가 매끄럽지 않고 생동감이 부족하다는 단점이 있었습니다. 

이를 해결하기 위해 **Radial gradients(방사형 그라데이션)**와 색상 팔레트를 활용하여 실제 위치 이동 없이 색상 값이 서서히 바뀌는 환상을 주는 새로운 방식을 도입했습니다.

---

## 2. CSS Houdini와 Custom Properties 활용

배경 그라데이션(`background`) 자체에는 직접 `transition`을 적용할 수 없습니다. 대신 **Custom Properties(CSS 변수)**에 애니메이션을 적용하면 브라우저가 반응하여 실시간으로 리페인트(repaint)를 수행합니다.

### 🎨 CSS 변수 및 트랜지션 적용 예시

```css
.gradient {
  --magic-rainbow-color-0: hsl(0deg, 96%, 55%);
  --magic-rainbow-color-1: hsl(25deg, 100%, 50%);
  --magic-rainbow-color-2: hsl(40deg, 100%, 50%);
  
  background: radial-gradient(
    circle at top left,
    var(--magic-rainbow-color-2),
    var(--magic-rainbow-color-1),
    var(--magic-rainbow-color-0)
  );
  
  transition:
    --magic-rainbow-color-0 1000ms linear,
    --magic-rainbow-color-1 1000ms linear,
    --magic-rainbow-color-2 1000ms linear;
}
```

이때, 브라우저가 변경 사항을 보간(interpolate)할 수 있도록 **CSS Houdini**의 `CSS.registerProperty()` 메서드를 사용하여 커스텀 속성의 타입을 명시해야 합니다.

```javascript
CSS.registerProperty({
  name: '--magic-rainbow-color-0',
  syntax: '<color>',
  inherits: false,
  initialValue: 'hsl(0deg, 96%, 55%)',
});
```

---

## 3. React에서의 구현 및 프로덕션 고려사항

React 환경에서는 커스텀 훅(`use` 커스텀 훅)을 만들어 로직을 분리하고 재사용할 수 있습니다. 프로덕션 환경에서 고려해야 할 핵심 사항은 다음과 같습니다.

* **전역 속성 충돌 방지:** `CSS.registerProperty`는 전역 네임스페이스를 공유하므로, 컴포넌트를 여러 개 렌더링하면 충돌이 발생할 수 있습니다. 이를 해결하기 위해 **`useId` 훅**을 사용하여 고유한 ID를 생성해야 합니다.
* **브라우저 호환성:** `window.CSS.registerProperty`를 지원하지 않는 구형 브라우저에서는 애니메이션 대신 정적 그라데이션이 폴백(fallback)으로 표시되도록 예외 처리를 추가합니다.
* **성능(Performance):** 프레임마다 리페인트가 발생하지만, 레이아웃 단계가 없고 페인트 단계가 매우 빠르기 때문에(약 0.3ms 소요) 60fps 유리에 무리를 주지 않습니다.
* **접근성(Accessibility):** 전정 기관 장애가 있는 사용자를 위해 `@media (prefers-reduced-motion)` 미디어 쿼리를 활용하여 움직임을 줄이거나 정적인 그라데이션을 기본값으로 제공해야 안전합니다.
    