
    # What The Heck, z-index??

    링크:
    https://www.joshwcomeau.com/css/stacking-contexts/

    ## AI 요약

    ## CSS의 `z-index`와 **쌓임 맥락(Stacking Context)** 이해하기

CSS에서 HTML 요소의 쌓임 순서를 제어할 때 흔히 **`z-index`**를 사용합니다. 하지만 값이 더 큰 요소가 항상 위에 오지 않는 의외의 상황을 마주하게 되는데, 이는 **쌓임 맥락(Stacking Context)**이라는 근본적인 메커니즘 때문입니다.

---

## 1. 쌓임 맥락(Stacking Context)의 개념
포토샵이나 피그마의 '레이어와 그룹' 개념과 유사하게, CSS의 **쌓임 맥락**은 요소들을 그룹화합니다.
- `z-index` 값은 전역(global)으로 비교되지 않으며, **오직 동일한 쌓임 맥락 내에 있는 요소들끼리만 비교**됩니다.
- 하나의 요소에 `z-index`를 부여하면, 그 요소와 하위 자식들을 포함하는 새로운 쌓임 맥락(그룹)이 생성됩니다. 자식 요소들은 그 맥락 안에서만 순서가 결정되고, 부모 맥락 기준으로는 하나의 덩어리(flatten)로 취급됩니다.

### 쌓임 맥락이 생성되는 대표적인 조건
* `position: relative` 또는 `position: absolute` + `z-index` 지정
* `opacity` 값이 1보다 작을 때
* `position: fixed` 또는 `sticky` 사용
* `mix-blend-mode` 적용 (`normal` 제외)
* `display: flex` 또는 `grid` 컨테이너 내부의 자식에 `z-index` 지정
* `transform`, `filter`, `clip-path`, `perspective` 사용
* `will-change` 속성 사용
* `isolation: isolate` 속성 사용

---

## 2. `z-index`에 대한 오해와 진실
* **`position`과의 관계:** 과거에는 `z-index`를 사용하려면 반드시 `position: relative`나 `absolute`가 필수라고 생각하기 쉽지만, 이는 사실이 아닙니다. CSS는 레이아웃 알고리즘의 집합(Flexbox, Grid 등)이며, 포지셔닝 레이아웃 외에도 `z-index`를 구현하는 알고리즘이 존재합니다.
* **그룹화 기능:** `z-index`는 단순히 순서를 바꾸는 도구가 아니라, **자식 요소들을 감싸는 그룹을 형성하는 도구**로 이해해야 합니다.

---

## 3. `isolation: isolate`를 통한 완벽한 격리
컴포넌트 재사용성을 높이고 불필요한 `z-index` 충돌을 방지하기 위해 **`isolation`** 속성을 사용할 수 있습니다.

```css
.wrapper {
  isolation: isolate;
}
```

- `isolation: isolate`는 다른 속성(예: `position`이나 `z-index`)을 건드릴 필요 없이, **가장 순수한 방식으로 새로운 쌓임 맥락을 생성**합니다.
- React 등의 컴포넌트 내부에서 레이어들이 외부 요소와 엉키는 현상을 방지하고 안전하게 '격리(seal off)'할 수 있습니다.

---

## 4. 쌓임 맥락 디버깅 도구
`z-index` 버그를 추적하고 해결하기 위해 다음과 같은 유용한 도구들을 활용할 수 있습니다.
- Microsoft Edge 브라우저의 **3D View**
- VSCode 확장 프로그램 (잠재적인 쌓임 맥락 문제 하이라이트)
- Chrome 및 Firefox용 브라우저 확장 프로그램 (개발자 도구에 `z-index` 전용 패널 추가)

CSS의 숨겨진 메커니즘인 쌓임 맥락을 깊이 이해한다면, `z-index` 관련 버그를 쉽게 진단하고 즐겁게 프론트엔드 개발을 할 수 있습니다.
    