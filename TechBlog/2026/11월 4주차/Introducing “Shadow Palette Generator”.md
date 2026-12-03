
    # Introducing “Shadow Palette Generator”

    링크:
    https://www.joshwcomeau.com/css/introducing-shadow-palette-generator/

    ## AI 요약

    ## 섀도우 팔레트 생성기(Shadow Palette Generator) 소개

이 글은 사실적이고 부드러운 그림자를 웹 개발에 쉽게 적용할 수 있도록 도와주는 **새로운 도구**인 **Shadow Palette Generator**의 출시 배경과 사용법을 다루고 있습니다. 현실적인 그림자를 만들기 위해서는 단일 그림자가 아닌 5~6개의 개별 레이어를 겹치는 **레이어링(Layering)** 기법이 필수적이지만, 수치 값을 일일이 조정하기는 매우 어렵습니다. 이 도구는 그러한 복잡함을 해결해 줍니다.

## 주요 특징

기존의 훌륭한 그림자 생성기와 차별화되는 이 도구의 고유한 특징은 다음과 같습니다.

* **팔레트 형태로 제공**: 하나의 그림자가 아니라, 애플리케이션 전체에서 일관성 있게 사용할 수 있도록 높낮이에 따른 **3가지 그림자 세트(낮음, 중간, 높음)**를 동시에 출력합니다.
* **고차원적 추상화**: 복잡하고 로우레벨인 **box-shadow API**의 수치 대신, 그림자의 '느낌(vibe)'이나 강조도(**Oomph**) 같은 직관적인 컨트롤을 제공합니다.

## 프로젝트에서 사용하기

생성된 그림자는 **CSS Custom Properties(CSS 변수)** 형태로 제공되어 전역 CSS 파일에 쉽게 복사하여 재사용할 수 있습니다.

```css
:root {
  --shadow-color: 123deg 45% 67%;
  --shadow-elevation-low: /* 그림자 CSS */;
  --shadow-elevation-medium: /* 그림자 CSS */;
  --shadow-elevation-high: /* 그림자 CSS */;
}

.subtle-box {
  box-shadow: var(--shadow-elevation-medium);
}
```

이 그림자는 크롬, 파이어폭스, 사파리, 엣지 등 모든 최신 브라우저에서 렌더링됩니다. (IE는 CSS 변수를 지원하지 않으나, 그림자는 점진적 향상(Progressive Enhancement) 요소이므로 문제없이 사용할 수 있습니다.)

## 동적 틴트 색상과 CSS 활용

배경색에 맞추어 자연스럽게 어우러지는 그림자 색상을 생성할 수 있지만, 배경이 바뀔 때는 그림자 색상도 변경되어야 합니다. 바닐라 CSS에서는 중복 코드가 발생할 수 있으므로, **CSS-in-JS(예: styled-components)**나 전처리기(Preprocessor)를 활용하여 효율적으로 관리할 수 있습니다.

```javascript
const ELEVATIONS = {
  medium: '2px 4px 8px hsl(var(--shadow-color) / 0.5)',
};

const InnerBox = styled.div`
  --shadow-color: 0deg 0% 58%;
  --shadow-elevation-medium: ${ELEVATIONS.medium};
  background: white;
  box-shadow: var(--shadow-elevation-medium);
`;
```

## 결론 및 참고

이러한 생성 도구를 사용할 때조차도 **CSS에 대한 탄탄한 이해**가 매우 중요합니다. 많은 자바스크립트 개발자들이 CSS의 기초-중급 단계에 머물러 좌절하곤 하는데, 저자는 이러한 문제를 해결하기 위해 **CSS for JavaScript Developers**라는 강의를 제공하고 있습니다. 

참고로 이 도구는 필립 브룸(Philipp Brumm)의 *Smooth Shadow*와 토비아스 아흘린(Tobias Ahlin)의 **레이어링 그림자** 블로그 포스트에서 큰 영감을 받아 제작되었습니다.
    