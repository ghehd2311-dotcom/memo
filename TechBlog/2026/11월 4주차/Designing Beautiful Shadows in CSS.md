
    # Designing Beautiful Shadows in CSS

    링크:
    https://www.joshwcomeau.com/css/designing-shadows/

    ## AI 요약

    ## 웹디자인에서 현실적이고 아름다운 그림자 구현하기

웹사이트와 웹 애플리케이션의 완성도를 높이는 핵심 요소 중 하나는 **그림자(shadow)**입니다. 대다수의 웹사이트는 흐릿한 회색 박스 형태의 단순한 그림자를 사용하고 있지만, 몇 가지 핵심 기법을 적용하면 훨씬 자연스럽고 생동감 있는 그림자를 만들 수 있습니다.

### 1. 그림자를 사용하는 이유
그림자는 페이지 내 요소들의 **깊이감(depth)**과 **입체감(elevation)**을 부여하여 브라우저 화면을 물리적인 공간처럼 느끼게 만듭니다. 
* **시각적 계층 구조:** 더 높은 곳에 있는 요소(가까운 요소)에 더 큰 그림자를 적용하여 사용자의 **주의(attention)**를 자연스럽게 유도할 수 있습니다.
* **촉각적 완성도:** 평면적인 UI에서 벗어나 실제 존재하는 사물처럼 탕치블(tactile)한 느낌을 줍니다.

### 2. 일관된 그림자 환경 구축하기
자연스러운 그림자를 만들기 위해서는 모든 요소가 **동일한 광원(light source)**을 공유해야 합니다.
* **오프셋 비율 유지:** CSS의 **`box-shadow`** 속성을 사용할 때 수평(horizontal) 및 수직(vertical) 오프셋의 비율을 일정하게 유지합니다.
* **고도(Elevation)에 따른 변화:** 요소가 사용자에게 가까워질수록 오프셋, 블러 반경(blur radius)은 커지고, **불투명도(opacity)**는 낮아집니다. 실제 사물을 들어 올릴 때 생기는 그림자의 변화를 직관적으로 적용합니다.

### 3. 고급 그림자 기법

#### 레이어링 (Layering)
단일 **`box-shadow`** 대신 여러 개의 그림자를 겹쳐서(stacking) 현실 세계의 미묘한 그림자 효과를 모방할 수 있습니다.

```css
/* 레이어링된 그림자 예시 */
.medium-elevation {
  box-shadow: 
    1px 2px 2px hsl(var(--shadow-color) / 0.333),
    2px 4px 4px hsl(var(--shadow-color) / 0.333),
    3px 6px 6px hsl(var(--shadow-color) / 0.333);
}
```

#### 색상 맞춤 그림자 (Color-matched Shadows)
투명한 검은색(`hsl(0deg 0% 0% / 0.4)`)을 사용하면 배경이 탁해지거나 채도가 떨어집니다. 배경색의 **색상(hue)과 채도(saturation)**를 맞추고 명도(lightness)만 낮춘 그림자 색상을 사용하면 훨씬 생동감 있는 결과물을 얻을 수 있습니다.

#### 디자인 시스템 적용 (CSS 변수 활용)
React와 **`styled-components`**, **CSS 변수**를 활용하면 고도(Elevation)별 그림자를 디자인 토큰화하여 재사용할 수 있습니다.

```javascript
const ELEVATIONS = {
  small: `0.5px 1px 1px hsl(var(--shadow-color) / 0.7)`,
  large: `
    1px 2px 2px hsl(var(--shadow-color) / 0.2),
    4px 8px 8px hsl(var(--shadow-color) / 0.2)
  `
};
```

### 4. 보너스: `filter: drop-shadow` 활용
**`box-shadow`** 외에도 **`filter: drop-shadow`**를 사용하면 사각형 박스가 아닌 **요소의 실제 외곽선(contour)**을 따라 그림자가 생성됩니다. 투명한 영역을 제외하고 불투명한 픽셀에만 적용되므로 말풍선 등의 UI에 매우 유용하며, GPU 가속을 통해 더 나은 **성능(performance)**을 보여줍니다.
    