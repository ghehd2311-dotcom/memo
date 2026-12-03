
    # The Future of CSS ✨

    링크:
    https://www.joshwcomeau.com/css/interop-2027/

    ## AI 요약

    ## Interop 2027과 다가오는 10가지 핵심 **CSS** 기능

이 글은 주요 브라우저 공급업체들이 웹 기술 표준화를 위해 협력하는 **Interop** 프로젝트와, **Interop 2027** 후보로 주목받고 있는 **CSS**의 상위 10가지 신규 기능 제안을 다룹니다.

---

### ## 1. **CSS** 커스텀 함수 (`@function`)
자바스크립트처럼 **CSS**에서도 직접 함수를 정의하고 재사용할 수 있는 기능입니다. `@function`을 통해 값을 반환(`result`)받을 수 있으며, 극좌표계를 직교좌표계로 변환하는 등의 복잡한 연산을 간단히 처리할 수 있습니다.

```css
@function --translate-polar(--angle, --distance) {
  result: translate(
    calc(cos(var(--angle)) * var(--distance)),
    calc(sin(var(--angle)) * var(--distance))
  );
}

.particle {
  transform: --translate-polar(45deg, 100px);
}
```

### ## 2. `corner-shape`을 이용한 베벨 및 스쿼클(Squircle)
기존의 `border-radius`를 대체하여 모서리를 부드러운 슈퍼엘립세(스쿼클)나 각진 형태(베벨)로 만들 수 있는 속성입니다. `clip-path`와 달리 실제 **border-box**의 형태를 변경하므로 테두리나 그림자도 올바르게 적용됩니다.

### ## 3. `border-shape`을 통한 자유로운 테두리 디자인
직선, 호, 베지에 곡선을 활용해 원하는 형태의 테두리를 직접 그릴 수 있는 저수준 API입니다. 테두리 형태 간의 애니메이션 효과도 구현할 수 있습니다.

### ## 4. 앵커드 컨테이너 쿼리 (Anchored Container Queries)
**Anchor Positioning API**의 확장으로, 대상 요소가 뷰포트 공간 부족으로 인해 기본 위치에서 대체(fallback) 위치로 전환되었는지 여부를 **CSS**에서 직접 감지할 수 있게 해줍니다.

### ## 5. `inherit()` 함수
상위 요소의 속성값을 단순히 상속받는 것을 넘어, `calc()`와 결합하여 변형(transform)할 수 있게 해주는 기능입니다. 중첩된 테두리 둥글기(border-radius) 값을 동적으로 계산할 때 유용합니다.

### ## 6. 스크롤 트리거 애니메이션 (Scroll-triggered animations)
사용자가 특정 스크롤 지점에 도달했을 때 키프레임 애니메이션이 자동으로 트리거되어 지정된 시간 동안 실행되도록 만듭니다. 기존 자바스크립트(`IntersectionObserver`) 없이 **CSS**만으로 구현이 가능해집니다.

### ## 7. `reading-flow`와 `reading-order`
반응형 레이아웃에서 시각적 순서와 DOM 구조의 순서가 달라 발생하는 접근성 문제를 해결합니다. `reading-flow`를 사용해 그리드나 플렉스박스 내에서 스크린 리더 등의 탭 탐색 순서가 시각적 흐름을 따르도록 지정할 수 있습니다.

```css
.grid {
  display: grid;
  reading-flow: grid-rows;
}
```

### ## 8. `interpolate-size`와 `calc-size()`를 활용한 키워드 크기 애니메이션
`height: 0`에서 `height: auto`로 전환하는 것과 같이 `auto` 같은 키워드 값 사이의 애니메이션을 지원하지 않던 오랜 한계를 해결합니다.

```css
.accordion {
  interpolate-size: allow-keywords;
  height: 0;
  transition: height 0.3s;
}
.accordion.open {
  height: auto;
}
```

### ## 9. **CSS** 갭 데코레이션 (Gap Decorations)
**CSS Grid** 레이아웃에서 셀과 셀 사이의 간격(gap)에 `border`와 유사한 문법(`rule`, `row-rule`, `column-rule`)을 사용하여 선을 쉽게 그릴 수 있게 해줍니다.

### ## 10. 스크롤 상태 컨테이너 쿼리 (Scroll State Container Queries)
`position: sticky` 요소가 실제로 '고정(stuck)' 상태인지 여부나, 스크롤 컨테이너가 맨 위/아래에 도달했는지 등의 스크롤 관련 상태를 감지하여 스타일을 변경할 수 있습니다.

---

### ## 결론
**Interop** 프로젝트는 웹 개발 환경을 개선하는 데 엄청난 성공을 거두었습니다. AI(LLM)가 대중화된 시대라 할지라도, 최신 **CSS** 기능을 파악하고 활용하는 **깊은 기술적 전문성**은 최고의 사용자 경험을 구축하기 위해 여전히 매우 중요합니다.
    