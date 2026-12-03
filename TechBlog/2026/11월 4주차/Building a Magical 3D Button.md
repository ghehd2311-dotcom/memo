
    # Building a Magical 3D Button

    링크:
    https://www.joshwcomeau.com/animation/3d-button/

    ## AI 요약

    ## 3D 입체 버튼 만들기 튜토리얼 요약

웹사이트에서 **버튼(Buttons)**은 사용자와 상호작용하는 핵심 요소입니다. 이 글에서는 성능 저하가 심한 `box-shadow` 대신 레이어를 활용하여 부드럽고 매력적인 **3D 입체 버튼**을 구현하는 방법을 설명합니다.

---

### 1. 핵심 전략 및 레이어 구조
성능이 뛰어난 하드웨어 가속(`transform: translate`)을 활용해 버튼의 입체감을 살립니다. 버튼은 총 3개의 레이어 구조로 이루어집니다.

- **`shadow` 레이어**: 버튼 아래에서 그림자 역할을 하며, 전면 레이어와 반대 방향으로 움직임
- **`edge` 레이어**: 버튼의 입체적인 측면(두께)을 표현
- **`front` 레이어**: 텍스트와 배경색이 포함된 전면 레이어로, 마우스 상호작용에 따라 움직임

```html
<button class="pushable">
  <span class="shadow"></span>
  <span class="edge"></span>
  <span class="front">Push me</span>
</button>
```

---

### 2. 주요 기능 및 스타일링 구현

#### **포커스 아웃라인 개선 (`:focus-visible`)**
키보드 내비게이션 사용자를 위한 접근성은 유지하면서, 마우스나 터치패드로 클릭할 때는 거슬리는 기본 아웃라인을 숨깁니다.

```css
.pushable:focus:not(:focus-visible) {
  outline: none;
}
```

#### **애니메이션과 성격 부여 (Timing & Easing)**
각 상태(`hover`, `active`, 기본 복귀)마다 속도와 **`cubic-bezier`** 곡선을 다르게 설정하여 버튼의 반응성을 극대화합니다.
- **클릭(`:active`)**: 실제 누르는 느낌을 주기 위해 아주 빠른 `34ms` 속도로 즉시 반응
- **호버 및 복귀**: 스프링 같은 느낌의 커스텀 베지에 곡선 적용

#### **시각적 디테일 (그라데이션과 필터)**
- **입체감 강화**: `edge` 요소에 선형 그라데이션(`linear-gradient`)을 적용해 빛 반사 표현
- **밝기 조절**: 마우스 호버 시 `filter: brightness(110%)`를 사용하여 전체 버튼이 자연스럽게 밝아지도록 구현

#### **모바일 최적화**
모바일 기기에서 터치 시 발생하는 회색 박스(`-webkit-tap-highlight-color`)를 제거하고, 꾹 누를 때 텍스트가 선택되는 현상(`user-select: none`)을 방지하여 사용자 경험을 향상시킵니다.

---

### 3. 최종 소스 코드

```css
.pushable {
  position: relative;
  border: none;
  background: transparent;
  padding: 0;
  cursor: pointer;
  outline-offset: 4px;
  transition: filter 250ms;
  -webkit-tap-highlight-color: transparent;
  user-select: none;
}
.shadow {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  border-radius: 12px;
  background: hsl(0deg 0% 0% / 0.25);
  will-change: transform;
  transform: translateY(2px);
  transition: transform 600ms cubic-bezier(0.3, 0.7, 0.4, 1);
  filter: blur(4px);
}
.edge {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  border-radius: 12px;
  background: linear-gradient(
    to left,
    hsl(340deg 100% 16%) 0%,
    hsl(340deg 100% 32%) 8%,
    hsl(340deg 100% 32%) 92%,
    hsl(340deg 100% 16%) 100%
  );
}
.front {
  display: block;
  position: relative;
  padding: 12px 42px;
  border-radius: 12px;
  font-size: 1.25rem;
  color: white;
  background: hsl(345deg 100% 47%);
  will-change: transform;
  transform: translateY(-4px);
  transition: transform 600ms cubic-bezier(0.3, 0.7, 0.4, 1);
}
.pushable:hover {
  filter: brightness(110%);
}
.pushable:hover .front {
  transform: translateY(-6px);
  transition: transform 250ms cubic-bezier(0.3, 0.7, 0.4, 1.5);
}
.pushable:active .front {
  transform: translateY(-2px);
  transition: transform 34ms;
}
.pushable:hover .shadow {
  transform: translateY(4px);
  transition: transform 250ms cubic-bezier(0.3, 0.7, 0.4, 1.5);
}
.pushable:active .shadow {
  transform: translateY(1px);
  transition: transform 34ms;
}
.pushable:focus:not(:focus-visible) {
  outline: none;
}
```
    