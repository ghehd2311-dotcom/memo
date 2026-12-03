
    # Squash and Stretch

    링크:
    https://www.joshwcomeau.com/animation/squash-and-stretch/

    ## AI 요약

    ## 애니메이션의 기본 원칙: **Squash and Stretch (찌그러짐과 늘어남)**

디즈니의 애니메이션 12가지 기본 원칙 중 첫 번째인 **Squash and Stretch** 원칙은 웹 개발 및 UI 인터랙션에서도 매우 유용하게 활용될 수 있습니다. 객체가 움직일 때 찌그러지고 늘어나는 시각적 효과는 자연스럽고 생동감 있는 사용자 경험을 제공합니다.

---

## SVG 아이콘에 적용하는 **Stretchy Arrows**

웹사이트의 마이크로 인터랙션(Micro-interaction) 예시로 호버(Hover) 시 늘어나는 **SVG 아이콘(화살표)**을 들 수 있습니다. 화살표가 길어질 뿐만 아니라 팁(끝부분)이 살짝 모이면서 더욱 탄력 있는 효과를 줍니다.

### 1. 기본 CSS를 활용한 구현

가장 간단한 방법은 CSS 전환(Transition)과 `path()` 함수를 사용하는 것입니다. 단, Safari 브라우저 등 일부 환경에서는 `<path>` 요소 전환을 지원하지 않을 수 있습니다.

```css
@media (prefers-reduced-motion: no-preference) {
  .shaft, .tip {
    transition: d 300ms;
  }
  .btn:hover .shaft,
  .btn:focus-visible .shaft {
    d: path("M 5,12 h 17");
  }
  .btn:hover .tip,
  .btn:focus-visible .tip {
    d: path("M 15,7 l 7,5 l -7,5");
  }
}
```

### 2. JavaScript 애니메이션 라이브러리 (**Motion**) 활용

브라우저 호환성을 높이고 더 매끄러운 제어를 원한다면 **Motion** 라이브러리를 사용할 수 있습니다. Web Animations API 기반으로 최적화되어 있어 성능 저하 없이 부드러운 애니메이션을 보장합니다.

```javascript
import { animate } from 'motion';

const btn = document.querySelector('.btn');
const shaft = btn.querySelector('.shaft');
const tip = btn.querySelector('.tip');

btn.addEventListener('pointerenter', () => {
  animate(shaft, { d: "M 5,12 h 17" });
  animate(tip, { d: "M 15,7 l 7,5 l -7,5" });
});
```

---

## 디테일 추가하기: 스프링 물리학과 이벤트 기반 트리거

1. **스프링 물리(Spring Physics)**: 기본 베지어 곡선(Bézier easing) 대신 실제 스프링을 모델링한 물리 효과를 적용하면 훨씬 탄력 있고 자연스러운 움직임을 만들 수 있습니다.
2. **이벤트 기반 트리거(Event-based)**: 마우스가 올라와 있는 동안 유지되는 상태 기반(State-based) 대신, 호버가 시작되는 순간 잠시 늘어났다 원래대로 돌아오는 방식을 사용하면 더욱 차별화된 인터랙션을 구현할 수 있습니다.

```javascript
const SPRING_CONFIG = {
  type: 'spring',
  stiffness: 300,
  damping: 12,
};

btn.addEventListener('pointerenter', () => {
  animate(shaft, { d: "M 5,12 h 17" }, SPRING_CONFIG);
  animate(tip, { d: "M 15,7 l 7,5 l -7,5" }, SPRING_CONFIG);

  // 150ms 후 원래 형태(Default)로 복구
  window.setTimeout(() => {
    animate(shaft, { d: "M 5,12 h 14" }, SPRING_CONFIG);
    animate(tip, { d: "M 12,5 l 7,7 l -7,7" }, SPRING_CONFIG);
  }, 150);
});
```

---

## 결론

웹 개발에서 **애니메이션(Animation)**과 **마이크로 인터랙션**은 단순한 시각적 요소를 넘어 사용자 경험을 극대화하는 강력한 도구입니다. CSS 전환의 기본을 넘어 SVG와 JavaScript, 그리고 디자인 원칙을 결합하면 웹사이트에 생동감을 불어넣을 수 있습니다.
    