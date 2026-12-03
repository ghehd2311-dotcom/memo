
    # Container Queries Unleashed

    링크:
    https://www.joshwcomeau.com/css/container-queries-unleashed/

    ## AI 요약

    ## 컨테이너 쿼리(Container Queries)와 웹 UI 디자인의 혁신

**컨테이너 쿼리**는 기존의 전통적인 **미디어 쿼리(Media Queries)** 한계를 극복하고, 사용자 인터페이스(UI) 디자인의 가능성을 확장하는 강력한 최신 웹 기술입니다. 뷰포트의 크기가 아닌 **정의된 컨테이너 요소의 크기**를 기준으로 반응형 디자인을 구현할 수 있게 해줍니다.

---

## 킬러 패턴: 뷰포트 대신 컨테이너 기준 레이아웃

데스크톱에서는 2단 레이아웃이지만 모바일에서는 1단으로 줄어드는 뉴스레터 레이아웃을 예로 들 수 있습니다. 뷰포트가 줄어들면서 1단으로 바뀐 메타데이터 컬럼은 오히려 너비가 넓어지게 됩니다. 

이때 내부 요소(메타데이터)의 배치를 유연하게 바꾸기 위해 미디어 쿼리를 사용하면 복잡하고 취약한 코드가 됩니다. 다음과 같이 임의의 매직 넘버(magic numbers)를 조합해야 하는 문제가 생깁니다:

```css
.metadata-column {
  /* Condensed styles here */
  @media (min-width: 35rem) and (max-width: 42rem), (min-width: 60rem) {
    /* Sparse styles here */
  }
}
```

이 방식은 패딩이나 간격 등 작은 수정에도 쉽게 깨지는 매우 **취약한 구조**를 만듭니다. 반면 **컨테이너 쿼리**를 사용하면 훨씬 직관적이고 깔끔하게 해결할 수 있습니다.

```css
.metadata-column {
  container-type: inline-size;
}

.metadata {
  /* Condensed styles here */
  @container (min-width: 19rem) {
    /* Sparse styles here */
  }
}
```

복잡한 여러 개의 미디어 조건 대신, 의도를 가진 단 하나의 기준값(`19rem`)을 사용하여 컨테이너 크기 변화에 대응할 수 있습니다.

---

## 명명된 컨테이너 (Named Containers)

기본적으로 컨테이너 쿼리는 가장 가까운 조상 요소를 컨테이너로 참조합니다. 하지만 여러 겹의 컨테이너 구조 속에서 특정 조상 요소를 지정하고 싶다면 **`container-name`**을 사용할 수 있습니다.

```css
main {
  container: outer / inline-size;
  /* Equivalent to:
     container-name: outer;
     container-type: inline-size; */
}
```

이처럼 슬래시(`/`) 구문을 활용한 단축 속성(`container`)을 사용하면 코드를 더욱 간결하게 만들 수 있으며, 이를 통해 다중 레이아웃 및 다층 구조의 UI를 효과적으로 제어할 수 있습니다.

---

## 결론

**컨테이너 쿼리**는 단순히 화면 크기에 의존하던 반응형 디자인에서 벗어나, 컴포넌트 단위의 유연하고 독립적인 레이아웃 구성을 가능하게 하는 새로운 시대의 핵심 기술입니다. 웹 개발자들은 이를 통해 더욱 견고하고 확장 가능한 웹 UI를 구축할 수 있습니다.
    