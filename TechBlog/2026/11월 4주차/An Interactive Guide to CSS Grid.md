
    # An Interactive Guide to CSS Grid

    링크:
    https://www.joshwcomeau.com/css/interactive-guide-to-grid/

    ## AI 요약

    # CSS Grid 핵심 가이드 요약

이 문서는 복잡하고 유연한 웹 레이아웃을 생성할 수 있는 강력한 도구인 **CSS Grid**의 핵심 개념과 사용법을 요약한 내용입니다.

---

## 1. CSS Grid 개요와 기본 개념 (Mental Model)
기존의 Flow 레이아웃(문서용)이나 Flexbox(단일 축 정렬)와 달리, **CSS Grid**는 2차원 레이아웃을 제어할 수 있는 가장 최신의 강력한 알고리즘입니다.
- 테이블 레이아웃과 달리 **DOM 구조를 추가하지 않고 오직 CSS만으로** 행(row)과 열(column)을 정의할 수 있습니다.
- `display` 속성을 통해 Grid 모드를 활성화합니다.

```css
.wrapper {
  display: grid;
}
```

---

## 2. Grid 구조화 및 단위 (Grid Construction)
- **`grid-template-columns`**: 열의 개수와 크기를 지정합니다.
- **`fr` (fraction) 단위**: 유연한 공간 분할을 위해 제공되는 단위로, Flexbox의 유연성과 유사하게 남은 공간을 비율대로 배분합니다.
- **`gap`**: 열과 행 사이에 일정한 간격을 쉽게 추가할 수 있습니다.
- **`repeat()` 함수**: 반복되는 열/행 정의를 간결하게 작성할 수 있습니다.

```css
.calendar {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
}
```

---

## 3. 아이템 배치 및 확장 (Assigning Children)
- **명시적 라인 번호**: `grid-column: 1 / 4;`와 같이 슬래시(`/`)를 사용하여 시작과 끝 **컬럼 라인(Column lines)**을 지정해 여러 칸을 차지할 수 있습니다.
- **`span` 키워드**: 구체적인 라인 번호를 몰라도 `grid-column: span 2;`처럼 특정 아이템이 여러 컬럼을 동적으로 차지하도록 설정할 수 있습니다.
- **Grid Areas**: 시각적인 템플릿 형태로 영역 이름을 지정하여 직관적인 레이아웃을 구성할 수 있습니다.

```css
.parent {
  grid-template-areas:
    'sidebar header'
    'sidebar main';
}
.sidebar {
  grid-area: sidebar;
}
```

---

## 4. 접근성 고려 (Accessibility)
- **탭 순서(Tab Order)**: CSS Grid를 사용해 시각적인 배치를 바꾸더라도, 키보드 내비게이션의 탭 순서는 **DOM 구조의 순서**를 따릅니다. 
- 따라서 시각적 순서와 DOM 구조가 일치하도록 마크업을 작성해야 웹 접근성을 해치지 않습니다.

---

## 5. 정렬과 배치 (Alignment)
CSS Grid는 Flexbox의 정렬 개념을 확장하여 열과 행을 유연하게 정렬할 수 있습니다.
- **`justify-*`**: **컬럼(가로)** 방향의 정렬을 담당합니다. (`justify-content`, `justify-items`, `justify-self`)
- **`align-*`**: **행(세로)** 방향의 정렬을 담당합니다. (`align-content`, `align-items`, `align-self`)

### 💡 2줄 중앙 정렬 팁 (Two-line centering trick)
단 두 줄의 CSS만으로 요소를 가로·세로 완벽하게 중앙 정렬할 수 있습니다.

```css
.parent {
  display: grid;
  place-content: center;
}
```
    