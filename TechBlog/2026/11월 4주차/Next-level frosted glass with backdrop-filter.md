
    # Next-level frosted glass with backdrop-filter

    링크:
    https://www.joshwcomeau.com/css/backdrop-filter/

    ## AI 요약

    ## CSS `backdrop-filter`를 활용한 완벽한 서리(Frosted Glass) 효과 구현 요약

이 글은 CSS의 **`backdrop-filter`** 속성을 사용하여 웹사이트에 깊이감과 현실감을 더해주는 **프로스트 글래스(서리낀 유리, Frosted Glass)** 효과를 더욱 매끄럽고 현실감 있게 최적화하는 방법을 다룹니다.

### 1. 기본 개념과 한계점
* **`backdrop-filter: blur()`**: 요소의 뒤에 있는 콘텐츠를 흐리게 만들어 감성적인 UI를 연출합니다.
* 기본 알고리즘의 문제점: **`backdrop-filter`**는 오직 요소 **바로 뒤에 있는 픽셀**만 계산하기 때문에, 주변에 있는 밝거나 컬러풀한 요소의 색감이 흐림 효과에 반영되지 않는 한계가 있습니다.

### 2. 주변 콘텐츠를 포함한 최적화 기법
현실의 유리처럼 주변 빛과 색감을 반영하기 위해, 요소를 확장하고 넘치는 부분을 잘라내는 방식을 사용합니다.

* **요소 확장**: 자식 요소(`.backdrop`)의 높이를 부모(`<header>`)보다 2배 크게 설정(`height: 200%`)하여 주변 요소를 미리 블러 알고리즘에 포함시킵니다.
* **영역 자습(Trim)**: `overflow: hidden` 또는 **`mask-image`**를 사용하여 불필요하게 확장된 영역을 가려줍니다.

```css
.backdrop {
  position: absolute;
  inset: 0;
  height: 200%;
  backdrop-filter: blur(16px);
  mask-image: linear-gradient(
    to bottom,
    black 0,
    black 50%,
    transparent 50%
  );
}
```

### 3. 뷰포트 상단 깜빡임(Flickering) 해결
스크롤 시 뷰포트 상단에서 콘텐츠가 사라질 때 발생하는 부자연스러운 색상 깜빡임 현상은 **그라데이션(Gradient)**을 추가하여 해결할 수 있습니다.
* 배경색에서 투명도로 이어지는 `linear-gradient`를 적용해 상단 깜빡임을 가리고 자연스러운 서리 효과를 유지합니다.

### 4. 가독성 개선 및 3D 입체감 추가
* **가독성 향상**: 너무 산만해질 경우 `blur` 반경을 조절하거나 부모 `<header>`에 반투명한 **`background-color`**를 추가합니다.
* **3D 입체 효과**: 서로 다른 블러 값과 밝기(`brightness`)를 가진 두 번째 DOM 노드(`.backdrop-edge`)를 아래쪽에 겹쳐 유리의 두께감과 입체감을 극대화합니다.

```html
<style>
.backdrop {
  position: absolute;
  inset: 0;
  height: 200%;
  background: hsl(0deg 0% 100% / 0.1);
  backdrop-filter: blur(16px);
  mask-image: linear-gradient(to bottom, black 0, black 50%, transparent 50%);
}
.backdrop-edge {
  --thickness: 6px;
  position: absolute;
  inset: 0;
  height: 100%;
  transform: translateY(100%);
  background: hsl(0deg 0% 100% / 0.1);
  backdrop-filter: blur(8px) brightness(120%);
  mask-image: linear-gradient(to bottom, black 0, black var(--thickness), transparent var(--thickness));
}
</style>
<header>
  <div class="backdrop"></div>
  <div class="backdrop-edge"></div>
</header>
```

구형 브라우저를 지원하기 위해서는 **Feature Queries**를 활용하여 기본 경험(가독성과 사용성)을 보장하면서 모던 브라우저에서만 **`backdrop-filter`** 효과가 동작하도록 구성하는 것이 좋습니다.
    