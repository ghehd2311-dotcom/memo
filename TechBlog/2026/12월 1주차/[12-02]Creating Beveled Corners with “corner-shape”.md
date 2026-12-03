
    # Creating Beveled Corners with “corner-shape”

    링크:
    https://www.joshwcomeau.com/css/bevel-corners/

    ## AI 요약

    # CSS 새로운 `corner-shape` 속성 활용 가이드

이 글은 새로운 CSS 속성인 **`corner-shape`**를 활용하여 레트로한 대각선 모서리(Beveled corners)를 가진 UI를 구현하는 방법을 설명합니다.

---

## 1. `corner-shape` 기본 개념

**`corner-shape: bevel;`** 속성을 사용하면 `border-radius`가 둥근 사분원이 아닌 **대각선 직선** 형태로 그려집니다.

```css
.box {
  width: 150px;
  height: 150px;
  border: 4px solid;
  border-radius: 32px;
  corner-shape: bevel;
}
```

이 속성의 큰 장점은 요소의 실제 테두리 상자(border box)를 변경하므로, **`outline`**이나 **`box-shadow`** 같은 속성들도 대각선 모서리를 그대로 반영한다는 점입니다.

---

## 2. 입체적인 플랫폼 효과 만들기

상단과 하단 테두리에 서로 다른 색상을 적용하여 입체적인 플랫폼 느낌을 줄 수 있습니다. 하지만 브라우저 버그로 인한 겹침 현상을 방지하기 위해 **`::before`와 `::after` 가상 요소**를 사용하는 것이 안전합니다.

### 가상 요소를 활용한 상/하단 테두리 분리

```css
.box {
  --r: 32px;
  position: relative;
  border-radius: var(--r);
  corner-shape: bevel;
  background: hsl(210deg 15% 15%);

  &::before, &::after {
    content: '';
    position: absolute;
    left: 0;
    right: 0;
    height: var(--r);
    border-radius: inherit;
    corner-shape: inherit;
    pointer-events: none;
  }

  &::before {
    top: 0;
    border-radius: var(--r) var(--r) 0 0;
    border: 6px solid white;
    border-bottom: none;
  }

  &::after {
    bottom: 0;
    border-radius: 0 0 var(--r) var(--r);
    border: 6px solid gray;
    border-top: none;
  }
}
```

---

## 3. 측면 테두리 연결과 `outline` 활용

가상 요소로 상하단을 만든 후, 측면 테두리를 추가할 때는 일반 `border` 대신 **`outline`**과 **`outline-offset`**을 조합하여 사용하는 것이 좋습니다. 이를 통해 테두리가 상하단 테두리 밑으로 자연스럽게 파고들도록 만들 수 있습니다.

```css
.box {
  --r: 32px;
  --border-width: 6px;
  position: relative;
  border-radius: var(--r);
  corner-shape: bevel;
  background: hsl(210deg 15% 15%);
  
  /* outline과 outline-offset 활용 */
  outline: var(--border-width) solid darkgray;
  outline-offset: calc(var(--border-width) * -1);

  &::before, &::after {
    content: '';
    position: absolute;
    left: 0;
    right: 0;
    height: var(--r);
    border-radius: inherit;
    corner-shape: inherit;
    pointer-events: none;
  }
  
  &::before {
    top: 0;
    border-radius: var(--r) var(--r) 0 0;
    border: var(--border-width) solid white;
    border-bottom: none;
  }
  
  &::after {
    bottom: 0;
    border-radius: 0 0 var(--r) var(--r);
    border: var(--border-width) solid gray;
    border-top: none;
  }
}
```

---

## 4. 각진 대각선(`Angled bevels`)과 기타 형태

`border-radius`의 슬래시(`/`) 기호를 활용하면 수평 및 수직 반경을 다르게 설정하여 **비대칭 모서리**나 **각진 대각선**을 만들 수 있습니다.

```css
.box {
  border: 4px solid;
  border-radius: 48px / 48px;
  corner-shape: bevel;
}
```

또한 `corner-shape`는 `bevel` 외에도 **`squircle`** 같은 값을 지원하여, 비대칭/타원형 값과 결합할 때 훨씬 부드럽고 만족스러운 둥근 모서리를 만들어 줍니다.
    