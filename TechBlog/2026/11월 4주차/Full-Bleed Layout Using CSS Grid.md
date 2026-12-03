
    # Full-Bleed Layout Using CSS Grid

    링크:
    https://www.joshwcomeau.com/css/full-bleed/

    ## AI 요약

    ## 📌 웹 레이아웃의 새로운 과제와 **CSS Grid** 해결책

블로그나 뉴스, 문서 같은 긴 텍스트 콘텐츠를 읽을 때 화면 전체를 채우는 너비는 가독성을 떨어뜨립니다. 연구에 따르면 한 줄에 **약 65자(45~85자 범위)**가 가장 이상적입니다. 

하지만 본문은 중앙에 고정하면서 이미지나 비디오 같은 요소는 화면 전체를 채우는 **풀 블리드(Full-bleed)** 레이아웃을 구현하는 것은 기존 기술(테이블, 플로트 등)로는 매우 까다로웠습니다. 이 글에서는 **CSS Grid**를 활용해 이 문제를 우아하게 해결하는 방법을 다룹니다.

---

## 🛠️ **CSS Grid**를 이용한 솔루션

핵심 레이아웃 코드는 다음과 같습니다. **3열 그리드(3-column grid)**를 생성하여 양쪽 여백과 중앙 본문 영역을 분리합니다.

```css
.wrapper {
  display: grid;
  grid-template-columns: 1fr min(42rem, 100%) 1fr;
}

.wrapper > * {
  grid-column: 2;
}

.full-bleed {
  width: 100%;
  grid-column: 1 / 4;
}
```

### 1. 그리드 구조 설정 (`grid-template-columns`)
* 첫 번째와 세 번째 열은 유연한 `1fr` 단위를 사용하여 남은 공간을 채웁니다.
* 중앙 열은 **`min(42rem, 100%)`**을 사용하여 최대 42rem(이상적인 글자 수에 맞춘 너비)을 유지하되, 화면이 좁아지면 100%로 줄어듭니다.

### 2. 기본 자식 요소 중앙 배치
* 와일드카드(`*`)를 사용하여 모든 자식 요소가 기본적으로 **2번째 열(중앙)**에 위치하도록 설정합니다. 각 자식 요소는 새로운 행(row)을 생성합니다.

### 3. 전체 화면 확장 (`.full-bleed`)
* 이미나 동영상처럼 화면 전체를 채워야 하는 요소는 `grid-column: 1 / 4;`를 적용하여 1열부터 4열(전체 영역)에 걸쳐 표시되도록 만듭니다.

---

## 📱 여백(Padding) 처리 방법

작은 화면에서 텍스트가 화면 끝에 붙지 않도록 여백을 주는 두 가지 접근 방식이 있습니다.

1. **Gap 속성 활용**: `gap`을 사용하고 본문 너비를 줄이기
2. **패딩과 마이너스 마진 활용**: 컨테이너에 `padding-inline`을 주고, 전체 화면 요소에 음수 마진(`margin-inline`)을 적용하여 상쇄시키기

```css
.wrapper {
  --viewport-padding: 16px;
  display: grid;
  grid-template-columns: 1fr min(42rem, 100%) 1fr;
  padding-inline: var(--viewport-padding);
}

.full-bleed {
  grid-column: 1 / -1;
  margin-inline: calc(var(--viewport-padding) * -1);
}
```

---

## 💡 결론

과거의 복잡한 해킹이나 꼼수 없이, 이제 **CSS Grid**를 사용하면 가독성이 좋은 중앙 정렬 본문과 유연한 전체 화면 요소를 동시에 갖춘 모던 웹 레이아웃을 아주 깔끔하게 구현할 수 있습니다.
    