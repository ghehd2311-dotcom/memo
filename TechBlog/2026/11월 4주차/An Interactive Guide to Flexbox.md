
    # An Interactive Guide to Flexbox

    링크:
    https://www.joshwcomeau.com/css/interactive-guide-to-flexbox/

    ## AI 요약

    ## # Flexbox 핵심 개념 및 알고리즘 요약

이 글은 CSS **Flexbox** 레이아웃 모드의 동작 원리와 멘탈 모델을 깊이 있게 다루고 있습니다. 주요 속성과 알고리즘의 핵심 내용을 요약합니다.

### 1. Flexbox 소개와 주축(Primary Axis)
* **Flexbox**는 행(row) 또는 열(column) 형태로 요소를 배치하고, 정렬 및 공간 분배를 유연하게 제어하기 위한 레이아웃 모드입니다.
* 부모 요소에 `display: flex`를 적용하면 **flex formatting context**가 생성됩니다.
* **주축(Primary Axis)**과 그에 수직인 **교차축(Cross Axis)**을 중심으로 모든 규칙이 작동하며, 방향(`flex-direction`)을 전환해도 규칙이 유연하게 적응합니다.

### 2. 정렬 속성과 개념 (Content vs Items)
Flexbox의 정렬 속성은 **컨텐츠(그룹)**와 **아이템(개별 요소)**의 개념 차이에서 기인합니다.
* **주축(Primary Axis)**: 그룹 단위의 정렬을 다루므로 `justify-content`를 사용합니다. (개별 요소를 지정하는 `justify-self`는 존재하지 않음)
* **교차축(Cross Axis)**: 개별 요소를 독립적으로 정렬할 수 있어 `align-items`(컨테이너 단위)와 `align-self`(개별 아이템 단위)를 모두 사용할 수 있습니다.

### 3. 유연성과 크기 조절 (Growth, Shrinking, Basis)
* **가상 크기(Hypothetical Size)**: Flexbox에서 `width`나 `height`는 절대적인 제약이 아니라, 이상적인 환경에서의 '제안' 값으로 작동합니다.
* **`flex-basis`**: 주축 방향의 기본 크기를 설정하는 속성으로, 행에서는 너비, 열에서는 높이 역할을 수행합니다.
* **`flex-grow`**: 컨테이너에 남는 공간이 있을 때, 아이템이 비례해서 공간을 채우는 방식을 제어합니다. (기본값 `0`)
* **`flex-shrink`**: 컨테이너 공간이 부족할 때 아이템이 줄어드는 비율을 제어합니다. `0`으로 설정하면 축소를 방지할 수 있습니다.

```css
/* 예시: Flexbox 폼 레이아웃 */
form {
  display: flex;
  align-items: flex-end;
  flex-wrap: wrap;
  gap: 16px;
}
.name {
  flex-grow: 1;
  flex-basis: 160px;
}
```

### 4. 주의사항 및 기타 유용한 팁
* **최소 크기 함정(Minimum Size Gotcha)**: 텍스트 입력창 등은 기본 최소 크기(예: 170px~200px)가 있어 `flex-shrink`를 높여도 줄어들지 않을 수 있습니다. 이때 ``` min-width: 0px ```을 설정해 강제 최소 크기를 재정의할 수 있습니다.
* **`gap`**: Flexbox 아이템 사이에 간격을 쉽게 생성할 수 있습니다.
* **자동 마진(Auto Margins)**: `margin-right: auto` 등을 활용해 남는 공간을 특정 마진으로 흡수시킴으로써 정밀한 레이아웃(예: 로고와 네비게이션 분리)을 만들 수 있습니다.
* **줄바꿈(`flex-wrap`)**: `flex-wrap: wrap`을 사용하면 여러 행으로 아이템을 배치할 수 있으며, 이 경우 행 자체의 정렬은 `align-content`를 통해 제어할 수 있습니다.
    