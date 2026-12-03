
    # Springs and Bounces in Native CSS

    링크:
    https://www.joshwcomeau.com/animation/linear-timing-function/

    ## AI 요약

    # 네이티브 CSS의 새로운 애니메이션 도구: `linear()` 타이밍 함수 요약

웹 애니메이션을 구현할 때 기존에는 **베지어 곡선(Bézier curves)**(`ease`, `ease-in` 등)을 주로 사용했습니다. 하지만 베지어 곡선만으로는 스프링이나 바운스 같은 물리 기반 애니메이션을 구현하기 어려워, 과거에는 주로 메인 스레드에서 실행되는 자바스크립트 라이브러리에 의존해야 했습니다. 

최근 모던 CSS는 네이티브 환경에서 스프링과 바운스 효과를 구현할 수 있는 **`linear()` 타이밍 함수**를 제공합니다.

---

## ## 1. `linear()` 함수란?

`linear()` 함수는 수학적 곡선 대신 카테시안 평면의 **개별 점(point)들을 지정하여 이징 곡선을 직접 그리는 방식**입니다. 점과 점 사이를 직선으로 연결하기 때문에 `linear()`라는 이름이 붙었습니다.

```css
.block {
  transition: transform 500ms linear(0, 0.1, 0.25, 0.5, 0.68, 0.8, 0.88, 0.94, 0.98, 0.995, 1);
}
```

* 0은 시작 값, 1은 최종 값을 나타냅니다.
* 베지어 곡선처럼 0과 1 범위를 벗어난 값(예: `1.25`)을 지정하여 스프링처럼 목표치를 초과하는(**overshoot**) 효과를 낼 수 있습니다.
* 부드러운 스프링 움직임을 재현하려면 11개 정도의 점으로는 부족하며, **50개 이상의 데이터 포인트**가 필요합니다.

---

## ## 2. 동적 생성 도구 활용

수많은 데이터 포인트를 수동으로 작성하는 것은 비효율적이므로, 다음과 같은 전용 도구를 사용해 동적으로 생성해야 합니다.

* **Linear() Easing Generator**: 스프링 물리 파라미터를 최적화된 `linear()` 문자열로 변환해 줍니다.
* **Easing Wizard**: 스프링, 바운스, 위글 등 다양한 효과를 모델링하고 테스트할 수 있는 종합 도구입니다.

이 도구들은 진행 비율뿐만 아니라 **시간 퍼센트(time percentage)**를 함께 사용하는 고급 문법을 지원합니다. 이를 통해 더 적은 수의 포인트로도 정교한 곡선을 만들 수 있습니다.

```css
.thing {
  transition: transform 1500ms linear(
    0,
    0.013 0.6%,
    0.05 1.2%,
    0.2 2.5%,
    0.971 47.2%,
    1.012 59.1%,
    0.995 70.8%,
    1
  );
}
```

---

## ## 3. `linear()`의 한계와 트레이드오프

`linear()`는 강력하지만 몇 가지 고려해야 할 한계가 있습니다.

1. **시간 기반(Time-based)의 한계**: 자바스크립트 물리 애니메이션은 강성(stiffness), 감쇠(damping) 등의 물리 속성을 기반으로 하므로 지속 시간이 고정되지 않습니다. 반면 CSS 전환은 **반드시 지속 시간(duration)**이 필요하므로 제로 마찰(무한 진동) 같은 물리 법칙을 완벽히 구현하기 어렵습니다.
2. **인터럽트(Interrupts) 처리 문제**: 애니메이션이 완료되기 전에 중간에 중단(재트리거)될 경우, CSS는 사양상의 단축 요인(reversing shortening factor) 로직 때문에 즉각적으로 방향을 틀어 부자연스럽게 느껴질 수 있습니다(JS 스프링은 관성을 유지함).
3. **성능 (Performance)**: 
   * 복잡한 `linear()` 값(100개 이상의 포인트)을 사용해도 저사양 기기에서 **프레임레이트에 영향이 거의 없습니다.**
   * CSS 번들 크기 역시 커다란 스프링 데이터 3개를 추가했을 때 약 **1.3kB(gzip 압축 시 미미한 수준)**만 증가하므로 성능 부담은 거의 없습니다.

---

## ## 4. `linear()`를 효과적으로 사용하는 방법

`linear()` 문자열은 길고 복잡하므로 코드 전반에 직접 쓰기보다 **전역 CSS 변수**로 관리하는 것이 좋습니다. 또한, `linear()`를 지원하지 않는 구형 브라우저를 위해 베지어 곡선을 **폴백(fallback)**으로 제공해야 합니다.

```html
html {
  --spring-smooth: cubic-bezier(...);
  --spring-smooth-time: 1000ms;
  
  @supports (animation-timing-function: linear(0, 1)) {
    /* stiffness: 235, damping: 10 */
    /* prettier-ignore */
    --spring-smooth: linear(...);
  }
}

@media (prefers-reduced-motion: no-preference) {
  .thing {
    transition: transform var(--spring-smooth) var(--spring-smooth-time);
  }
}
```

* `@supports` 규칙을 사용해 지원 브라우저에서는 `linear()` 값으로 덮어씁니다.
* 주석을 활용해 스프링 설정값(stiffness, damping)을 기록해 두고, `/* prettier-ignore */`를 붙여 포매터가 긴 숫자 목록을 여러 줄로 나누는 것을 방지합니다.
* 사용자의 모션 선호도(`prefers-reduced-motion`)를 항상 존중하여 애니메이션을 적용해야 합니다.
    