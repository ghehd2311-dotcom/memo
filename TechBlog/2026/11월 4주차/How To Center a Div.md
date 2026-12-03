
    # How To Center a Div

    링크:
    https://www.joshwcomeau.com/css/center-a-div/

    ## AI 요약

    ## CSS 요소를 중앙 정렬하는 다양한 전략과 방법

이 문서는 **CSS**를 사용하여 다양한 시나리오에서 요소를 **중앙 정렬(Centering)**하는 여러 가지 방법과 그에 따른 장단점을 설명합니다. 단순한 암기보다는 CSS의 레이아웃 알고리즘에 대한 깊은 이해를 바탕으로 상황에 맞는 최적의 전략을 선택하는 방법을 다룹니다.

---

## 1. Flow 레이아웃과 Auto Margin을 이용한 중앙 정렬

가장 오래된 방법 중 하나로, 형제 요소에 영향을 주지 않고 단일 요소를 수평으로 중앙 정렬할 때 유용합니다.

* **핵심 포인트**: 요소를 수평으로 정렬하려면 먼저 너비를 제한해야 합니다. 이때 **`fit-content`**를 사용하면 콘텐츠 크기에 맞게 크기가 줄어듭니다.
* **사용 코드**:
```css
.element {
  max-width: fit-content;
  margin-inline: auto;
}
```

---

## 2. Flexbox를 활용한 중앙 정렬

**Flexbox**는 주축을 따라 아이템을 배치하는 데 강력하며, 가장 다목적으로 자주 쓰이는 **기본 옵션**입니다.

* **특징**: 단일 요소뿐만 아니라 여러 개의 자식 요소도 수평/수직 중앙 정렬이 가능하며, 컨테이너를 벗어나는 오버플로우 상황에서도 유연하게 작동합니다.
* **사용 코드**:
```css
.container {
  display: flex;
  justify-content: center;
  align-items: center;
}
```

---

## 3. Positioned 레이아웃을 활용한 정렬 (모달 및 배너)

대화 상자(dialog), 팝업, 배너처럼 일반적인 흐름(Flow)에서 벗어나 화면 위에 떠 있는 플로팅 UI 요소를 정렬할 때 사용합니다.

* **핵심 요소**: **`position: fixed`**, **`inset: 0px`**, 제한된 크기(width/height), 그리고 **`margin: auto`**의 조합으로 수평 및 수직 모두 중앙 정렬이 가능합니다.
* **사용 코드**:
```css
.element {
  position: fixed;
  inset: 0px;
  width: 12rem;
  height: 5rem;
  max-width: 100vw;
  max-height: 100dvh;
  margin: auto;
}
```

---

## 4. CSS Grid를 활용한 중앙 정렬과 요소 스택

**CSS Grid**는 1x1 그리드를 만들어 가장 간결하게 요소를 수평/수직 중앙에 배치할 수 있습니다.

* **특징**: 여러 개의 요소를 동일한 셀에 겹쳐서 배치(Stack)할 때 매우 유용합니다.
* **사용 코드**:
```css
.container {
  display: grid;
  place-content: center;
  place-items: center;
}
.element {
  grid-row: 1;
  grid-column: 1;
}
```

---

## 5. 텍스트 중앙 정렬 (`text-align`)

블록 요소 자체를 정렬하는 Flexbox나 Grid와 달리, **텍스트 내부의 개별 문자**를 정렬하려면 별도의 속성이 필요합니다.
* **사용 코드**:
```css
.container {
  display: flex;
  justify-content: center;
  align-items: center;
  text-align: center;
}
```

---

## 6. 상황별 중앙 정렬 방법 요약 (Decision Tree)

* **형제 요소에 영향을 주지 않고 단일 요소를 수평 정렬**: Flow 레이아웃의 **`margin-inline: auto`** 사용
* **모달이나 배너 같은 플로팅 UI 정렬**: **Positioned 레이아웃**과 **`margin: auto`** 조합 사용
* **여러 요소를 겹쳐서(Stack) 정렬**: **CSS Grid** 사용
* **텍스트 정렬**: **`text-align`** 사용
* **그 외 대부분의 상황**: 가장 다재다능한 **Flexbox** 사용
    