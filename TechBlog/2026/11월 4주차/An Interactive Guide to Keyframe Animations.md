
    # An Interactive Guide to Keyframe Animations

    링크:
    https://www.joshwcomeau.com/animation/keyframe-animations/

    ## AI 요약

    ## CSS 키프레임 애니메이션 완벽 가이드 요약

이 문서는 강력하고 다재다능하지만 오해하기 쉬운 **CSS keyframe animations**의 핵심 개념과 활용법을 다룹니다.

### 1. 기본 구문 (Syntax)
CSS 키프레임 애니메이션은 여러 CSS 상태 간의 보간(interpolation)을 처리합니다. **@keyframes** 규칙을 사용하여 애니메이션을 정의하고, 고유한 이름을 부여해야 합니다.

```css
@keyframes slide-in {
  from {
    transform: translateX(-100%);
  }
  to {
    transform: translateX(0%);
  }
}
```

애니메이션을 특정 선택자에 적용할 때는 **animation** 속성과 함께 지속 시간(**duration**)을 지정해야 합니다.

### 2. 주요 애니메이션 속성
- **타이밍 함수 (Timing functions)**: 기본값은 `ease`이며, **animation-timing-function**을 통해 움직임의 가속도를 조절할 수 있습니다.
- **반복 (Looped animations)**: **animation-iteration-count** 속성(예: `infinite`)을 사용해 애니메이션을 무한 반복할 수 있습니다.
- **다단계 애니메이션 (Multi-step animations)**: `from`/`to`뿐만 아니라 **백분율(%)**을 사용하여 3단계 이상의 복잡한 애니메이션을 만들 수 있습니다.
- **방향 전환 (Alternating animations)**: **animation-direction** 속성을 `alternate`로 설정하면 애니메이션이 정방향과 역방향을 왕복합니다.

### 3. 단축 속성 (Shorthand values)
여러 속성을 하나로 묶어 작성할 수 있으며, **animation-delay**를 제외하고는 속성의 순서가 중요하지 않습니다.

```css
.box {
  animation: grow-and-shrink 2000ms ease-in-out infinite alternate;
  animation-delay: 500ms;
}
```

### 4. 채우기 모드 (Fill Modes)
애니메이션이 끝나거나 지연될 때 스타일이 원래대로 돌아가는 현상을 방지하기 위해 **animation-fill-mode**를 사용합니다.
- `forwards`: 애니메이션이 끝난 후 마지막 블록의 상태를 유지합니다.
- `backwards`: **animation-delay** 동안 첫 번째 블록의 상태를 미리 적용합니다.
- `both`: 앞뒤 방향 모두 스타일을 유지합니다.

### 5. CSS 변수와의 결합
**CSS variables**(커스텀 프로퍼티)를 키프레임 내부에 활용하면, 동일한 애니메이션 로직을 유지하면서도 요소마다 다른 값(예: 바운스 높이)을 동적으로 부여할 수 있습니다. 이는 마치 리액트 컴포넌트의 props처럼 재사용성을 크게 높여줍니다.

### 6. 모던 CSS에서의 확장
최신 웹 개발에서는 키프레임 애니메이션이 단순한 반복/진입 효과를 넘어, **View Transitions** API나 스크롤 기반 애니메이션(**animation-timeline**) 등 다양한 모던 기능의 핵심 요소로 활용되고 있습니다.
    