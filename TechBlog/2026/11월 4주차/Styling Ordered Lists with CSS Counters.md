
    # Styling Ordered Lists with CSS Counters

    링크:
    https://www.joshwcomeau.com/css/styling-ordered-lists-with-css-counters/

    ## AI 요약

    ## HTML `<ol>` 태그의 번호 스타일링 문제와 해결책

웹 개발에서 시맨틱한 HTML을 위해 **`<ol>`**(순서 있는 목록) 태그를 사용하고 싶지만, 기본 제공되는 **번호(bullets)**는 CSS 선택자의 사각지대에 있어 독립적으로 스타일링하기 어렵다는 문제가 있습니다. 이 글은 CSS를 활용해 순서 번호를 예쁘고 자유롭게 꾸미는 방법을 소개합니다.

---

## ## CSS 카운터(`CSS Counters`) 활용하기

이 문제를 해결하는 가장 멋진 방법은 CSS의 내장 카운터 메커니즘을 사용하는 것입니다. 기본 `<ol>` 스타일을 제거하고, `::before` 가상 요소와 카운터 속성을 결합하면 번호에 자유롭게 CSS를 적용할 수 있습니다.

```css
ol {
  list-style: none;
  counter-reset: muffins;
}

ol li {
  counter-increment: muffins;
}

ol li:before {
  content: counter(muffins) ". ";
}
```

- `counter-reset`: 카운터를 초기화합니다.
- `counter-increment`: 목록 항목(`<li>`)을 만날 때마다 카운터 숫자를 증가시킵니다.
- `content: counter(...)`: `ol li:before` 선택자를 통해 원하는 스타일(색상, 폰트 등)을 적용할 수 있는 번호 텍스트를 생성합니다.

---

## ## 브라우저 지원 및 중첩 목록(Nested Lists)

### 1. 뛰어난 브라우저 호환성
**CSS 카운터**는 최신 기술처럼 보이지만, 아주 오래전부터 존재해 왔으며 무려 **Internet Explorer 8**에서도 지원됩니다. 따라서 호환성 걱정 없이 안심하고 사용할 수 있습니다.

### 2. `counters()`를 이용한 중첩 목록 스타일링
단순 목록뿐만 아니라 중첩된 목록에서도 **`counters`** 함수를 사용하면 재귀적으로 번호가 쌓이도록 만들 수 있습니다.

```css
ol {
  counter-reset: cupcake;
  padding-left: 32px;
}

ol li {
  counter-increment: cupcake;
}

ol li:before {
  content: counters(cupcake, '.') ' ';
  color: hotpink;
  font-weight: bold;
}
```

중첩 목록에서는 `counter` 대신 **`counters`**를 사용하고, 계층을 구분할 구분자(예: 점(`.`) 등)를 인자로 전달하여 부모-자식 관계의 번호 체계(예: `1.1`, `1.2`)를 완성할 수 있습니다.
    