
    # Scroll-Driven Animations

    링크:
    https://www.joshwcomeau.com/animation/scroll-driven-animations/

    ## AI 요약

    ## CSS 네이티브 **Animation Timeline API** 개요

과거에는 스크롤에 따른 애니메이션 효과를 구현하기 위해 주로 자바스크립트(JavaScript)가 필요했습니다. 하지만 이제는 새로운 **Animation Timeline API**를 통해 네이티브 **CSS**만으로도 부드러운 스크롤 연동 애니메이션을 구현할 수 있습니다. 이는 기존의 CSS 키프레임(Keyframe) 애니메이션 구조를 기반으로 확장되었기 때문에, 기존 지식을 그대로 활용할 수 있다는 큰 장점이 있습니다.

---

## 핵심 개념: `animation-timeline`

기존의 CSS 애니메이션이 '시간(Duration)'을 기준으로 키프레임을 보간(Interpolation)했다면, 스크롤 기반 애니메이션은 **요소의 뷰포트(Viewport) 내 위치**를 입력값으로 사용합니다.

```css
@keyframes fadeIn {
  0% { opacity: 0; }
  100% { opacity: 1; }
}

.elem {
  animation: fadeIn;
  animation-timeline: view();
}
```

위 코드에서 `animation-timeline: view();`를 설정하면, 시간이 흐르는 대신 사용자가 스크롤을 내릴 때 요소가 뷰포트를 통과하는 진행률(0%~100%)에 따라 애니메이션이 진행됩니다.

---

## 주요 기능 및 활용법

### 1. 타이밍 함수 (Timing Functions)
`cubic-bezier()`나 `linear()` 같은 타이밍 함수를 활용하여 애니메이션의 가속도를 커스텀할 수 있습니다. 예를 들어 `cubic-bezier`를 사용해 처음에 빠르게 회전하다가 점점 느려지는 효과를 줄 수 있습니다.

### 2. 애니메이션 범위 (`animation-range`)
애니메이션이 시작되고 끝나는 시점을 세밀하게 제어할 수 있습니다.
- **`cover`**: 요소가 뷰포트에 들어오는 순간부터 완전히 나갈 때까지 (기본값)
- **`contain`**: 요소가 뷰포트 내에 완전히 들어온 상태에서만 작동
- **`entry` / `exit`**: 요소가 뷰포트에 진입할 때 혹은 나갈 때만 작동

정밀한 제어를 위해 `animation-range-start`와 `animation-range-end` 속성을 사용할 수도 있습니다.

```css
.shape {
  animation: slideIn backwards;
  animation-timeline: view();
  animation-range-start: cover 0%;
  animation-range-end: cover 50%;
}
```

### 3. 스크롤 진행 타임라인 (`scroll()`)
개별 요소의 뷰포트 진입 대신, 전체 문서의 **전체 스크롤 진행도**를 추적할 수도 있습니다. 주로 웹사이트 상단에 위치하는 **읽기 진행 표시기(Reading Indicator)**를 구현할 때 유용합니다.

```css
.readingIndicator {
  animation: expand linear;
  animation-timeline: scroll();
}
```

### 4. 연결된 타임라인과 범위 지정 (`timeline-scope`)
측정하는 요소와 애니메이션을 적용하는 요소를 서로 다르게 분리할 수도 있습니다. 이때 변수명(예: `--tracked-elem`)이 전역이 아니라는 제약이 있으므로, 공통 조상 요소에 **`timeline-scope`**를 선언하여 해결합니다.

```css
main {
  timeline-scope: --tracked-elem;
}

.content {
  view-timeline: --tracked-elem;
}

.square {
  animation: fadeIn backwards, fadeOut forwards;
  animation-timeline: --tracked-elem, --tracked-elem;
  animation-range: entry, exit;
}
```

이 방식을 사용하면 특정 요소를 스크롤하면서 다른 고정된 요소(예: 스티키 요소)에 애니메이션을 트리거할 수 있습니다.
    