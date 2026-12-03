
    # Easiest Way to Truncate Text With Ellipsis in CSS

    링크:
    https://codefrontend.com/css-ellipsis/

    ## AI 요약

    ## CSS를 사용하여 텍스트 말줄임표(Ellipsis) 처리하는 가장 쉬운 방법

이 문서는 **CSS**를 활용하여 영역을 벗어나는 텍스트를 자르고 끝에 **말줄임표(...)**를 추가하는 방법을 설명합니다. **단일 행(Single-line)**과 **다중 행(Multi-line)** 텍스트 모두에 적용할 수 있습니다.

---

### 1. 단일 행 텍스트 말줄임표 (Single-line ellipsis)

컨테이너를 벗어나는 텍스트를 자동으로 자르고 끝에 세 개의 점을 추가하려면 **`text-overflow: ellipsis`** 속성을 사용합니다. 

말줄임표가 정상적으로 표시되려면 요소의 크기가 제한되어야 하고, 텍스트가 줄 바꿈 없이 한 줄로 유지되어야 합니다. 이를 위해 필요한 **3가지 핵심 CSS 코드**는 다음과 같습니다.

```css
.single-line {
  white-space: nowrap;      /* 텍스트가 줄바꿈되지 않고 한 줄로 유지 */
  overflow: hidden;         /* 부모 컨테이너를 넘어가는 텍스트 숨김 */
  text-overflow: ellipsis;  /* 넘치는 텍스트를 말줄임표(...)로 표시 */
}
```

---

### 2. 다중 행 텍스트 말줄임표 (Multi-line ellipsis)

기본 **`text-overflow: ellipsis`** 속성은 텍스트가 여러 줄로 감싸질(wrap) 때는 작동하지 않습니다. 이 경우, 모든 주요 브라우저에서 지원하는 실험적 **`-webkit-box`** 박스 모델을 사용해야 합니다.

다중 행 처리를 위한 핵심 설정은 다음과 같습니다.

* **`-webkit-line-clamp`**: 표시할 최대 줄 수를 제어합니다.
* **`white-space`**: 텍스트가 줄 바꿈될 수 있도록 `pre-wrap` 또는 `normal`로 설정합니다.
* **`overflow: hidden`**: 부모 요소에 적용하여 넘치는 텍스트를 숨깁니다.

```css
.multi-line {
  display: -webkit-box;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 3; /* 표시할 최대 줄 수 (예: 3줄) */
  overflow: hidden;
  white-space: normal;
}
```

---

### 결론

* **단일 행** 텍스트의 말줄임표 처리는 **`text-overflow: ellipsis`** 등을 이용해 간단하게 구현할 수 있습니다.
* **다중 행** 텍스트의 경우 조금 더 까다롭지만, **`-webkit-box`** 모델과 **`-webkit-line-clamp`**를 활용하여 해결할 수 있습니다.
    