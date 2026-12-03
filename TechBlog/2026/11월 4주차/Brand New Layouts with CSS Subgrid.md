
    # Brand New Layouts with CSS Subgrid

    링크:
    https://www.joshwcomeau.com/css/subgrid/

    ## AI 요약

    # CSS 서브그리드(Subgrid) 완벽 가이드 요약

이 글은 CSS 그리드의 강력한 최신 기능인 **서브그리드(Subgrid)**의 개념과 활용법, 그리고 주의할 점을 다루고 있습니다.

## ## 서브그리드란 무엇인가?

CSS 그리드 초기에는 오직 **직계 자식(direct children)**만 그리드 레이아웃에 참여할 수 있었습니다. 하지만 **서브그리드**가 도입되면서 DOM 트리 아래로 그리드 레이아웃을 확장할 수 있게 되었습니다. 이를 통해 중첩된 HTML 구조에서도 부모 그리드의 열(column)과 행(row) 정의를 그대로 공유하여 정교한 UI를 구현할 수 있습니다.

예를 들어, 리스트 태그(`<ul>`, `<li>`)나 아티클(`article`) 내부의 요소들을 부모 그리드와 정렬할 때 유용하게 쓰입니다.

```css
.grid ul {
  grid-row: span 2;
  grid-column: span 3;
  display: grid;
  grid-template-rows: subgrid;
  grid-template-columns: subgrid;
}
```

## ## 새로운 레이아웃 가능성

서브그리드는 단순히 편의 기능을 넘어, 기존에 해결하기 어려웠던 **형제 요소 간의 상호작용** 문제를 해결해 줍니다. 

예술가 포트폴리오 카드 레이아웃에서 각 카드의 텍스트 길이에 따라 내부 그리드가 동적으로 반응하도록 만들 수 있습니다. 

```css
.grid article {
  grid-column: span 2;
  display: grid;
  grid-template-columns: subgrid;
}
```
이를 통해 텍스트 공간이 부족해 오버플로우가 발생하는 등의 문제를 방지하고, 콘텐츠 변화에 유연하게 대응하는 최적의 UI를 구축할 수 있습니다.

## ## 서브그리드 사용 시 주의사항 (Gotchas)

서브그리드를 사용할 때 겪기 쉬운 대표적인 문제점들은 다음과 같습니다.

### 1. 행/열 공간 명시적 예약 필요
서브그리드는 기본적으로 단일 셀만 차지합니다. 여러 행이나 열에 걸쳐 아이템을 배치하려면 `grid-row: span N`과 같이 명시적으로 공간을 지정해야 합니다.

```css
.card {
  grid-row: span 6;
  display: grid;
  grid-template-rows: subgrid;
}
```

### 2. 중첩된 그리드 라인 번호 재설정
서브그리드가 부모의 템플릿을 상속받더라도, 내부의 **라인 인덱스는 1부터 다시 시작**합니다. 부모 그리드의 절대적인 라인 번호가 유지되는 것이 아님을 주의해야 합니다.

### 3. 유동적 그리드(`auto-fill`, `auto-fit`)와의 비호환성
`repeat(auto-fill, minmax(...))`와 같은 유동적 그리드 패턴은 명시적인 열 개수가 필요한 서브그리드 패턴과 함께 사용하기 어렵습니다.

## ## 구형 브라우저 지원 (Fallbacks)

2023년부터 주요 브라우저에서 **서브그리드**를 지원하고 있지만, 아직 100% 완벽하지는 않습니다. 구형 브라우저 사용자에게는 `@supports` 쿼리를 활용해 대체 레이아웃(예: 수직 스택 구조)을 제공하는 것이 좋습니다.

```css
@supports not (grid-template-columns: subgrid) {
  .grid article {
    grid-template-columns: 1fr;
    grid-template-rows: 140px 1fr;
  }
}
```

## ## 결론

**서브그리드**는 처음에는 복잡하고 압도적으로 느껴질 수 있지만, 프로젝트 전체를 들어내지 않고도 **점진적으로 도입(incrementally adopted)**할 수 있는 매우 다재다능한 도구입니다. 복잡한 중첩 레이아웃과 정교한 정렬이 필요한 곳에 적극적으로 활용해 보시기 바랍니다.
    