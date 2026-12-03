
    # Getting Started with Anchor Positioning

    링크:
    https://www.joshwcomeau.com/css/anchor-positioning/

    ## AI 요약

    ## 웹 개발을 위한 새로운 CSS **Anchor Positioning API** 요약

웹 개발에서 툴팁(Tooltip)이나 드롭다운 메뉴처럼 하나의 요소를 다른 요소에 고정(Sticky)시키는 UI 패턴은 매우 흔하지만, 화면 경계를 벗어나는(Overflow) 등의 디테일을 처리하기가 까다로웠습니다. 기존에는 복잡한 JavaScript 코드가 필요했지만, 이제 브라우저의 기본 기능인 **Anchor Positioning API**를 통해 쉽게 해결할 수 있습니다.

---

### 1. 앵커(Anchor)와 타겟(Target) 설정하기

**Anchor Positioning API**를 사용하려면 기준이 되는 요소와 띄울 요소가 필요합니다.

- **Anchor element**: 기준이 되는 기본 요소.
- **Target element**: 앵커에 부착되어 떠 있는 요소 (`position: absolute` 또는 `position: fixed` 필수).

사용 방법은 다음과 같습니다:
1. 앵커 요소에 `anchor-name` 속성으로 고유한 이름을 지정합니다. (예: `--some-anchor`)
2. 타겟 요소에 `position-anchor` 속성으로 해당 앵커를 지정합니다.
3. `position-area` 속성을 사용하여 상대적인 위치를 설정합니다. (예: `top`, `bottom`, `top center` 등)

```css
.target {
  position: absolute;
  position-anchor: --some-anchor;
  position-area: top center;
}
```

---

### 2. 오버플로우(Overflow) 처리와 동적 위치 전환

이 API의 가장 강력한 장점은 **동적(Dynamic)**이라는 점입니다. 뷰포트 크기가 줄어들면 타겟 요소가 자동으로 크기를 조절하며, 공간이 부족할 경우 위치를 자동으로 바꿀 수 있습니다.

- 화면 상단에 앵커가 있어 툴팁이 잘릴 경우, `position-try-fallbacks` 속성을 사용하여 대체 위치를 지정할 수 있습니다.
- 특수 키워드인 `flip-block`을 사용하면 반대 방향(예: 상단에서 하단)으로 쉽게 뒤집을 수 있습니다.

```css
.target {
  position: fixed;
  position-anchor: --example-anchor;
  position-area: top;
  position-try-fallbacks: flip-block;
  margin-bottom: 8px;
}
```

---

### 3. 앵커 컨테이너 쿼리(Anchored Container Queries)를 이용한 화살표(Caret) 처리

위치가 아래로 뒤집히더라도 툴팁의 말풍선 화살표(Caret) 방향은 여전히 위를 향해 있는 문제가 발생할 수 있습니다. 이를 해결하기 위해 **Anchor Positioning API Level 2**에서는 **컨테이너 쿼리(`@container`)**를 지원합니다.

- 부모 `.target` 요소를 앵커 컨테이너로 지정합니다.
- 자식 `.tooltip` 요소에서 `@container`를 사용하여 대체 위치(fallback)가 사용될 때 디자인(화살표 모양 등)을 동적으로 변경할 수 있습니다.

```css
@supports (container-type: anchored) {
  .target {
    container-type: anchored;
  }
  .tooltip {
    border-shape: var(--downwards-caret);
    @container anchored(fallback: bottom) {
      border-shape: var(--upwards-caret);
    }
  }
}
```
*(참고: Level 2 기능은 현재 Chromium 브라우저 위주로 지원됩니다.)*

---

### 4. 구형 브라우저 지원 및 결론

모든 사용자가 최신 브라우저를 사용하는 것은 아니므로, 폴리필(Polyfill)을 사용하거나 `@supports` 규칙을 활용해 점진적 향상(Progressive Enhancement)을 적용하는 것이 안전합니다.

```css
@supports (position-area: top) {
  .target {
    position-anchor: --example-anchor;
    position-area: top;
    position-try-fallbacks: flip-block;
  }
}
```

**Anchor Positioning API**는 복잡한 JavaScript 로직 없이도 웹 UI의 요소를 유연하게 배치할 수 있는 강력한 차세대 표준 기술입니다. 현재 브라우저 지원 범위를 확인하며 점진적으로 도입하기 좋은 기능입니다.
    