
    # Demystifying styled-components

    링크:
    https://www.joshwcomeau.com/react/demystifying-styled-components/

    ## AI 요약

    ## 💅 styled-components 동작 원리 요약

이 글은 자바스크립트 생태계에서 널리 쓰이는 **styled-components**의 내부 동작 방식을 직접 미니 클론을 구현하며 파헤치는 내용을 담고 있습니다. 도구의 내부를 이해함으로써 CSS 디버깅의 어려움을 줄이고 원리를 파악하는 것을 목표로 합니다.

---

### 1.핵심 아이디어와 컴포넌트 팩토리

`styled-components`는 **Tagged Template Literals** 문법을 사용하여 CSS를 작성합니다. `styled.h1`과 같은 헬퍼 메서드는 호출될 때마다 새로운 **React 컴포넌트**를 생성하는 팩토리 역할을 합니다.

```javascript
function h1(styles) {
  return function NewComponent(props) {
    return <h1 {...props} />
  }
}
```

렌더링 시점에 다음 과정이 내부적으로 실행됩니다:
1. CSS 스타일을 해싱하여 **고유한 클래스 이름**(Unique Class Name)을 생성합니다.
2. CSS 전처리기인 **Stylis**를 통해 벤더 프리픽스 등을 처리합니다.
3. 생성된 CSS를 `<style>` 태그나 **CSSOM**(`insertRule`)을 이용해 페이지에 주입합니다.
4. 생성된 클래스 이름을 컴포넌트의 HTML 엘리먼트에 적용합니다.

---

### 2.Lazy CSS Injection (지연 CSS 주입)

- `styled-components`는 컴포넌트가 정의될 때가 아니라, **실제로 렌더링될 때** CSS를 DOM에 주입합니다.
- 자바스크립트의 **클로저(Closure)** 덕분에 각 컴포넌트는 자신이 가진 CSS 문자열 스코프를 유지할 수 있습니다.
- 이를 통해 사용되지 않는 CSS가 브라우저로 전송되는 것을 방지하고, 렌더링되는 CSS 비용만 지불할 수 있습니다.

---

### 3.함수형 프로그래밍과 커링(Currying)

다양한 HTML 태그(`button`, `a`, `footer` 등)를 지원하고 `styled('h1')`` 형태의 대체 문법을 지원하기 위해 **커링(Currying)** 기법을 활용합니다.

```javascript
const styled = (Tag) => (styles) => {
  return function NewComponent(props) {
    const uniqueClassName = comeUpWithUniqueName(styles);
    createAndInjectCSSClass(uniqueClassName, styles);
    return <Tag className={uniqueClassName} {...props} />
  }
}

styled.h1 = styled('h1');
styled.button = styled('button');
```

---

### 4.커스텀 컴포넌트 래핑 및 컴포지션

- **Prop Delegation**: 커스텀 컴포넌트에 스타일을 적용할 때는 `className` 등의 props를 내부 HTML 노드로 잘 전달(Delegation)해야 합니다.
- **스타일 확장(Composing)**: `styled(Button)`과 같이 기존 styled-components를 감쌀 경우, 라이브러리는 스타일을 하나로 병합하는 대신 **두 개의 서로 다른 클래스**를 생성하여 모두 적용합니다. 이때 CSS 규칙의 정의 순서가 충돌 해결의 기준이 됩니다.

---

### 5.Props에 따른 동적 스타일 (Interpolation)

- React props에 따라 CSS가 달라지는 경우(`maxWidth=${p => p.maxWidth}`), 미리 클래스를 생성할 수 없습니다.
- 컴포넌트가 렌더링될 때 **인간화(Reconcile)** 과정을 거쳐 props와 템플릿 리터럴의 보간(Interpolation) 값을 결합한 뒤 고유 클래스를 생성합니다.
- 대안으로 **CSS 변수(CSS Variables)**(`style={{ '--max-width': '200px' }}`)를 활용하면 동적인 데이터가 변해도 새로운 클래스를 계속 생성할 필요 없어 성능상 이점을 얻을 수 있습니다.
    