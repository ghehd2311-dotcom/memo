
    # A Modern CSS Reset

    링크:
    https://www.joshwcomeau.com/css/custom-css-reset/

    ## AI 요약

    ## 조시(Josh W. Comeau)의 커스텀 CSS 리셋 요약

이 문서는 개발자 조시가 현대적인 웹 개발 환경에 맞춰 직접 작성하고 개선해 온 **커스텀 CSS 리셋(CSS Reset)**의 10가지 규칙과 그 이유를 설명합니다. 이 리셋은 특정 디자인이나 스타일에 구애받지 않고 사용자 경험과 CSS 작성 경험을 모두 향상시키는 것을 목표로 합니다.

---

## 1. 주요 CSS 리셋 규칙 10가지

### 1) 직관적인 박스 크기 모델 설정 (`box-sizing`)
* 기본적으로 CSS는 콘텐츠 영역을 기준으로 너비를 계산하여 패딩과 보더가 더해지면 요소가 의도보다 커지는 오버플로우가 발생합니다.
* 모든 요소와 가상 요소에 `border-box`를 적용하여 레이아웃 계산을 직관적으로 만듭니다.
```css
*, *::before, *::after {
  box-sizing: border-box;
}
```

### 2) 기본 마진 제거 (`margin`)
* `dialog` 요소를 제외한 모든 태그의 기본 마진을 제거(`0`)합니다. 마진은 브라우저 기본값이 아닌 개발자가 디자인 목적에 맞게 직접 제어해야 합니다.
```css
*:not(dialog) {
  margin: 0;
}
```

### 3) 키워드 애니메이션 활성화 (`interpolate-size`)
* `height: auto`와 같은 크기 키워드 간의 전환 애니메이션을 표준 CSS 트랜지션으로 구현할 수 있게 해줍니다. 사용자의 모션 설정 선호도를 존중하기 위해 미디어 쿼리와 함께 사용합니다.
```css
@media (prefers-reduced-motion: no-preference) {
  html {
    interpolate-size: allow-keywords;
  }
}
```

### 4) 줄 간격(`line-height`) 증가
* 가독성을 높이기 위해 본문 텍스트의 기본 `line-height`를 `1.5`로 설정합니다.

### 5) 텍스트 렌더링 개선 (`font-smoothing`)
* macOS 브라우저에서 기본적으로 활성화되어 현대적인 고해상도(Retina) 디스플레이에서 오히려 가독성을 해칠 수 있는 서브픽셀 앤티앨리어싱을 끕니다.
```css
body {
  -webkit-font-smoothing: antialiased;
}
```

### 6) 미디어 요소 기본값 개선 (`img`, `video` 등)
* 이미지 등을 인라인 요소가 아닌 블록 요소로 취급하여 브라우저가 임의로 추가하는 불필요한 공백을 없애고, `max-width: 100%`를 통해 부모 요소를 벗어나지 않도록 합니다.
```css
img, picture, video, canvas, svg {
  display: block;
  max-width: 100%;
}
```

### 7) 폼 컨트롤 폰트 상속 (`font: inherit`)
* 버튼, 입력창(`input`, `textarea`, `select`) 등이 부모의 폰트 스타일을 상속받지 않고 자체적인 이상한 크기와 폰트를 가지는 문제를 해결합니다. 모바일 기기에서 폰트 크기가 작아 브라우저가 자동 확대되는 현상을 방지합니다.
```css
input, button, textarea, select {
  font: inherit;
}
```

### 8) 텍스트 오버플로우 방지 (`overflow-wrap`)
* 긴 단어나 공백 없는 텍스트가 컨테이너를 뚫고 나가는(가로 스크롤 발생 등) 현상을 막기 위해 강제 줄바꿈을 허용합니다.
```css
p, h1, h2, h3, h4, h5, h6 {
  overflow-wrap: break-word;
}
```

### 9) 줄바꿈 품질 개선 (`text-wrap`)
* 문단 끝에 어색한 단어나 이모지만 남는 현상을 방지하기 위해 단락에는 `pretty`, 제목에는 균형 있는 길이를 맞추는 `balance` 옵션을 적용합니다.
```css
p {
  text-wrap: pretty;
}
h1, h2, h3, h4, h5, h6 {
  text-wrap: balance;
}
```

### 10) 루트 스택 컨텍스트 생성 (`isolation`)
* React 등의 프레임워크 최상위 루트에 `isolation: isolate`를 적용하여, 모달이나 툴팁 같은 고우선순위 요소가 `z-index` 충돌 없이 항상 위쪽에 표시되도록 보장합니다.
```css
#root, #__next {
  isolation: isolate;
}
```

---

## 2. 완성된 최종 CSS 리셋 코드

프로젝트에 바로 복사하여 사용할 수 있는 전체 **CSS 리셋** 코드입니다:

```css
/*
  Josh's Custom CSS Reset
  https://www.joshwcomeau.com/css/custom-css-reset/
*/
*, *::before, *::after {
  box-sizing: border-box;
}

*:not(dialog) {
  margin: 0;
}

@media (prefers-reduced-motion: no-preference) {
  html {
    interpolate-size: allow-keywords;
  }
}

body {
  line-height: 1.5;
  -webkit-font-smoothing: antialiased;
}

img, picture, video, canvas, svg {
  display: block;
  max-width: 100%;
}

input, button, textarea, select {
  font: inherit;
}

p, h1, h2, h3, h4, h5, h6 {
  overflow-wrap: break-word;
}

p {
  text-wrap: pretty;
}

h1, h2, h3, h4, h5, h6 {
  text-wrap: balance;
}

#root, #__next {
  isolation: isolate;
}
```

---

## 3. 핵심 요약 및 철학
* 이 **CSS 리셋**은 NPM 패키지로 배포되지 않으며, 개발자가 코드를 직접 소유하고 프로젝트를 진행하면서 자신만의 노하우를 담아 발전시켜 나가는 것을 권장합니다.
* CSS는 언뜻 복잡해 보이지만, 그 작동 원리를 깊이 이해하면 매우 직관적이고 예측 가능한 언어임을 강조하고 있습니다.
    