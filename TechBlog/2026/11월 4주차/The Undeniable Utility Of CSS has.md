
    # The Undeniable Utility Of CSS :has

    링크:
    https://www.joshwcomeau.com/css/has/

    ## AI 요약

    ## CSS **:has** 가상 클래스 소개와 활용법

최근 CSS 세계는 다양한 혁신적인 기능들이 추가되며 큰 변화를 맞이하고 있습니다. 그중에서도 **`:has`** 가상 클래스는 기존의 CSS 선택자 방식을 뒤집는 매우 강력한 도구로 주목받고 있습니다.

---

## 1. **:has**란 무엇인가? (기본 개념)

기존의 CSS 선택자는 부모를 기준으로 자식을 선택하는 **“하향식(top-down)”** 방식으로 작동했습니다. 반면, **`:has`**는 자식 요소를 기반으로 부모 요소를 스타일링할 수 있는 **“상향식(bottom-up)”** 방식을 제공합니다.

```css
/* 자식을 포함한 부모 요소를 선택하는 예시 */
.bento-card:has(button:focus-visible) {
  outline: 2px solid var(--color-primary);
}
```

---

## 2. 주요 실무 활용 사례

### 상태 기반 스타일링 (State-based Styling)
요소의 상태(`:focus-visible`, `:active` 등)에 따라 부모 컨테이너나 주변 요소를 동적으로 변경할 수 있습니다. 예를 들어, 사용자가 폼 컨트롤러의 핸들을 드래그하거나 포커스할 때 컨테이너의 색상을 바꿀 수 있습니다.

```css
.xy-pad:has(.handle:active),
.xy-pad:has(.handle:focus-visible) {
  --dot-color: var(--color-primary);
}
```

### 전역 이벤트 리스너 대체 (Global Detection)
모달 창이 열렸을 때 페이지 스크롤을 비활성화하는 등의 작업을 **JavaScript** 없이 **CSS**만으로 구현할 수 있습니다.

```css
html:has([data-disable-document-scroll="true"]) {
  overflow: hidden;
}
```

### JavaScript 없는 다크 모드 (JS-free Dark Mode)
체크박스의 `:checked` 상태를 감지하여 페이지 전체의 색상 변수를 교체하는 방식으로 별도의 스크립트 없이 다크 모드를 구현할 수 있습니다.

```css
body:has(#dark-mode-toggle:checked) {
  --color-text: white;
  --color-background: black;
}
```

---

## 3. 형제 요소 및 복잡한 관계 선택

**`:has`**를 사용하면 부모-자식 관계뿐만 아니라, 이전 형제 요소를 선택하거나 DOM 구조상 전혀 다른 위치에 있는 요소들도 서로 연동하여 스타일링할 수 있습니다. 이로 인해 **`:has`**는 오랫동안 CSS에 존재하지 않았던 **“누락된 선택자(missing selector)”** 역할을 훌륭히 수행합니다.

---

## 4. 브라우저 지원 및 대체(Fallback) 처리

- **브라우저 지원율**: 2024년 9월 기준 약 **92%**의 지원율을 보이며 주요 4대 브라우저에서 모두 지원됩니다.
- **기능 감지(`@supports`)**: 지원하지 않는 구형 브라우저를 위해 `@supports` 규칙을 활용하여 안전한 대체 스타일을 제공할 수 있습니다.

```css
@supports selector(:has(*)) {
  /* 모던 브라우저를 위한 :has 스타일 */
}
```

---

## 5. 결론: 적절한 도구 선택하기

**`:has`**는 매우 강력하여 기존에 JavaScript로만 해결하던 복잡한 UI 인터랙션을 CSS만으로 구현할 수 있게 해줍니다. 

하지만 지나치게 복잡한 조건문 형태의 CSS는 오히려 코드를 유지보수하기 어렵게 만들 수 있습니다. 따라서 모달 스크롤 방지나 포커스 아웃라인 같은 단순하고 직관적인 기능에는 **`:has`**를 적극 활용하고, 매우 복잡한 동적 UI의 경우 **JavaScript**를 함께 사용하는 것이 현명할 수 있습니다.
    