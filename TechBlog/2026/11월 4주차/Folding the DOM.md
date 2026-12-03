
    # Folding the DOM

    링크:
    https://www.joshwcomeau.com/react/folding-the-dom/

    ## AI 요약

    ## CSS 3D 엔진을 활용한 이미지 접기 효과 구현 요약

이 문서는 프론트엔드 개발에서 브라우저의 **3D CSS 엔진**을 활용하여 자연스럽게 이미지가 접히는(Folding) 애니메이션 효과를 구현하는 방법을 설명합니다.

### 1. 핵심 개념과 트릭
DOM 자체에는 노드를 직접 반으로 접을 수 있는 기능이 없습니다. 따라서 다음과 같은 시각적 트릭을 사용합니다:
- 이미지를 **상단과 하단 두 부분**으로 나눕니다.
- 각각 실제 높이의 50%를 차지하게 하고, 하단 이미지는 `background-position`을 조작하여 하나의 이미지처럼 보이게 만듭니다.
- **`transform`**, **`perspective`**, **`transform-origin`** 속성을 조합하여 3D 공간 회전 효과를 부여합니다.

### 2. 접근성(Accessibility) 개선
배경 이미지(`background-image`)를 사용하면 스크린 리더 사용자가 인식하는 **alt 태그**를 지정할 수 없는 문제가 발생합니다. 이를 해결하기 위해 상단 영역에는 실제 **`<img>` 태그**를 사용하고 `overflow: hidden`을 적용하여 접근성을 유지합니다.

```jsx
const FoldableImage = ({ width, height, src, alt }) => {
  const [foldAngle, setFoldAngle] = React.useState(0);
  const sharedStyles = { width, height: height / 2 };

  return (
    <div style={{ perspective: 500 }}>
      {/* 상단: 접근성을 위한 실제 img 태그 사용 */}
      <div style={{ ...sharedStyles, overflow: 'hidden' }}>
        <img src={src} alt={alt} style={{ width, height }} />
      </div>
      {/* 하단: 3D 회전이 적용될 영역 */}
      <div
        style={{
          ...sharedStyles,
          backgroundSize: `${width}px ${height}px`,
          backgroundImage: `url(${src})`,
          backgroundPosition: `0px -100%`,
          transform: `rotateX(${foldAngle}deg)`,
          transformOrigin: 'center top',
          transformStyle: 'preserve-3d',
        }}
      />
    </div>
  );
};
```

### 3. 디테일과 폴리싱 (Polishing)
완벽한 효과를 위해 몇 가지 요소를 추가할 수 있습니다:
- **백페이스(Backface):** **`backface-visibility`**와 **`transform-style: preserve-3d`**를 활용하여 카드가 뒤집혔을 때 뒷면(종이 질감의 반투명 흰색 배경)이 보이도록 처리합니다.
- **음영 및 두께:** 회전 각도에 따른 투명도 조절로 **음영(Shading)**을 주고, Z축 이동(`translateZ`) 값을 조절하여 카드의 **두께감(Thickness)**을 연출합니다.
- **물리 효과:** 전통적인 이징(Easing) 대신 **스프링 물리(Spring physics)**를 활용하면 훨씬 유기적이고 부드러운 애니메이션을 만들 수 있습니다.

### 4. 결론
이러한 3D 효과는 구현 과정이 다소 복잡하지만, **React 컴포넌트**로 재사용 가능하게 만들어두면 향후 다양한 프로젝트에서 독창적이고 매력적인 UI 요소로 활용할 수 있습니다.
    