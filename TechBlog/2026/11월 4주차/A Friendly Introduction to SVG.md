
    # A Friendly Introduction to SVG

    링크:
    https://www.joshwcomeau.com/svg/friendly-introduction-to-svg/

    ## AI 요약

    제공된 문서는 웹에서 **SVG(Scalable Vector Graphics)**를 활용하는 핵심 기초와 다양한 활용법을 다룬 가이드입니다. 문서의 주요 내용을 요약합니다.

## # SVG란 무엇인가?

**SVG**는 `.jpg`나 `.gif` 같은 이미지 포맷이지만, 픽셀 정보를 저장하는 바이너리 형식 대신 **XML 문법**을 사용하여 일러스트레이션을 렌더링하는 **드로잉 명령어**를 담고 있습니다.

- **인라인(Inline) SVG**: HTML 문서 내에 직접 SVG 코드를 삽입할 수 있습니다.
- **DOM과의 통합**: SVG는 DOM의 **일급 시민(First-class citizen)**으로, HTML 요소처럼 **CSS**와 **JavaScript**를 통해 선택하고 수정할 수 있습니다.

```html
<svg width="100" height="100">
  <circle fill="hotpink" r="30" cx="50" cy="50" />
</svg>
```

---

## ## SVG의 기본 도형(Basic Shapes)

SVG는 일러스트레이션을 위한 다양한 UI 기본 요소를 제공합니다.

- **`<line>`**: 시작점(`x1`, `y1`)과 끝점(`x2`, `y2`)을 지정해 대각선 등을 쉽게 그릴 수 있습니다.
- **`<rect>`**: 사각형을 그리며, `rx`와 `ry` 속성으로 모서리를 둥글게 만들 수 있습니다. 크기가 0이 되면 렌더링되지 않는 특징(**degenerate**)이 있습니다.
- **`<circle>`과 `<ellipse>`**: 반지름(`r`, 또는 가로/세로 반지름)과 중심점(`cx`, `cy`)으로 원과 타원을 그립니다.
- **`<polygon>`**: `points` 속성에 X/Y 좌표 리스트를 전달하여 다각형을 생성합니다. 정다각형을 그리려면 삼각함수가 필요합니다.

---

## ## 반응형 SVG와 viewBox 속성

절대 좌표만 사용하면 크기가 고정되어 화면이 줄어들 때 잘리는 문제가 발생합니다. 이때 **`viewBox`** 속성을 사용하면 내부 좌표계를 지정하여 이 문제를 해결할 수 있습니다.

- **좌표 이동 및 줌인/줌아웃**: `viewBox`의 첫 번째 쌍은 뷰의 위치를 이동시키고, 두 번째 쌍은 뷰의 너비와 높이를 조절하여 줌인/줌아웃 효과를 냅니다.
- **실무적 사용**: 보통은 크기가 변해도 항상 같은 이미지가 보이도록 `viewBox` 값을 고정(static)하여 다양한 맥락에서 재사용합니다.

---

## ## 프레젠테이션 속성과 애니메이션

SVG의 선(stroke)과 채우기(fill) 속성은 CSS로 제어할 수 있어 강력한 **애니메이션** 효과를 만들 수 있습니다.

- **주요 스트로크 속성**:
  - `stroke`: 선의 색상
  - `stroke-width`: 선의 두께
  - `stroke-dasharray`: 점선 패턴 및 간격 지정
  - `stroke-linecap`: 선의 끝단 모양

- **`stroke-dashoffset` 활용**: 
  선의 오프셋을 조절하여 마라톤 주자처럼 선을 움직이거나, 로딩 **스피너(spinner)**를 만들 수 있습니다.
  
- **SVG 드로잉 애니메이션**: 
  도형의 전체 둘레(`pathLength`)만큼의 대시(dash)와 큰 간격을 준 뒤, `stroke-dashoffset`을 애니메이션 시키면 **SVG가 스스로 그려지는 듯한 환상**을 만들 수 있습니다.

```javascript
const element = document.querySelector('polygon');
const pathLength = element.getTotalLength();
element.style.strokeDasharray = `${pathLength}, 1000`;
```
    