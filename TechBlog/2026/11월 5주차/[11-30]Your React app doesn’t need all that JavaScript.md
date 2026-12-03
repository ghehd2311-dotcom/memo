
    # Your React app doesn’t need all that JavaScript

    링크:
    https://blog.logrocket.com/your-react-app-doesnt-need-javascript/

    ## AI 요약

    ## React와 브라우저 기본 기능: 과도한 엔지니어링 줄이기

이 문서는 **React**로 개발할 때 브라우저가 이미 기본적으로 처리할 수 있는 기능들을 불필요하게 복잡한 **JavaScript**나 상태 관리(State)로 구현하는 **과도한 엔지니어링(Overengineering)** 문제를 지적합니다. 핵심은 브라우저가 제공하는 네이티브 HTML과 CSS 기능을 활용하여 코드의 양을 줄이고 유지보수성을 높이는 것입니다.

---

## 6가지 UI 패턴과 브라우저 내장 대안

React 컴포넌트와 상태 관리를 대신할 수 있는 6가지 대표적인 패턴입니다.

1. **다크 모드 (Dark Mode)**
   - **대안**: `:has()` + 체크박스 (`<input type="checkbox">`)
   - `:has(#theme-switcher:checked)`를 사용하여 부모 요소의 스타일을 제어하고, `color-scheme`을 통해 네이티브 UI의 색상표를 자동으로 전환합니다. 사용자의 설정 유지나 시스템 선호도 감지를 위해 최소한의 **JavaScript**(`localStorage`, `matchMedia`)만 보조적으로 사용합니다.

2. **아코디언 (Accordion)**
   - **대안**: `<details>` / `<summary>` 태그
   - 복잡한 `useState`나 이벤트 핸들러 없이, 브라우저가 자체적으로 열고 닫히는 동작을 처리합니다.

3. **모달 및 팝오버 (Modal)**
   - **대안**: `<dialog>` 요소 / Popover API
   - **`<dialog>`**: 화면을 차단하는 진정한 모달을 만들 때 사용하며, `showModal()`과 `::backdrop`, 포커스 관리 등을 자동으로 제공합니다.
   - **Popover API**: 페이지를 차단하지 않는 가벼운 팝업이나 메뉴에 적합하며, `popover="auto"`와 `popoverTarget` 속성으로 제어합니다.

4. **캐러셀 (Carousel)**
   - **대안**: `scroll-snap` + `::scroll-button()` + `::scroll-marker`
   - 최신 CSS 속성과 가상 요소를 활용하여 복잡한 라이브러리 없이 스크롤 기반의 캐러셀 동작과 내비게이션을 구현합니다.

5. **커스텀 셀렉트 (Custom Select)**
   - **대안**: `appearance: base-select`
   - 기본 `<select>` 요소를 커스터마이징하여 내부 옵션에 이미지 등 풍부한 콘텐츠를 포함할 수 있게 합니다.

6. **스크롤 애니메이션 (Animate on Scroll)**
   - **대안**: `animation-timeline: view()`
   - `IntersectionObserver`나 스크롤 이벤트 리스너 없이, 뷰포트에 요소가 진입할 때 CSS만으로 애니메이션을 실행합니다.

---

## 핵심 결론

- **브라우저를 활용하라**: UI 기능 구현 시 **HTML**과 **CSS** 등 가장 복잡하지 않은 브라우저 기본 프리미티브(Primitive)에서 시작하고, 상호작용에 반드시 필요한 경우에만 **JavaScript**를 추가해야 합니다.
- **AI 시대의 코드 유지보수**: AI 도구는 복잡한 **React** 추상화 코드를 빠르게 생성할 수 있지만, 이는 결국 높은 유지보수 비용으로 이어집니다. 브라우저가 기본 지원하는 기능을 사용하면 관리해야 할 코드가 줄어들고 일관성이 유지됩니다.
    