
    # Modernizing Old React Patterns With React Hooks

    링크:
    https://codefrontend.com/react-hooks-patterns/

    ## AI 요약

    ## React Hooks로 오래된 React 패턴 현대화하기

React 16.8에서 **React Hooks**가 도입된 이후 프론트엔드를 구축하는 방식이 크게 변화했습니다. 함수형 컴포넌트와 결합된 훅은 보일러플레이트 코드를 줄이고 재사용 가능한 로직을 저장할 수 있는 공간을 제공했습니다. 

과거에는 컴포넌트 간 로직 공유를 위해 여러 패턴이 사용되었으나, 현재는 대부분 **React Hooks**에 의해 대체되었습니다. 이 글에서는 오래된 3가지 주요 패턴과 이를 훅으로 대체하는 방법을 설명합니다.

---

## 1. 컨테이너-프레젠테이셔널 컴포넌트 (Container-Presentational Components)

이 패턴은 상태가 없는 단순한 UI 컴포넌트(프레젠테이셔널)와 생명주기 메서드나 부수 효과를 다루는 컴포넌트(컨테이너)를 분리하기 위해 도입되었습니다.

* **프레젠테이셔널 컴포넌트**: 주로 JSX를 포함하며 필요한 데이터를 `props`로 받아 표시합니다.
* **컨테이너 컴포넌트**: API 호출이나 전역 상태 바인딩 같은 부수 효과와 로직을 담당합니다.

### 훅으로 컨테이너 대체하기
상태 관리와 이벤트 핸들러 등록 등의 로직을 **커스텀 훅(Custom Hook)**인 **`useFiles`**로 이동시키면 코드가 훨씬 단순하고 유연해집니다.

```javascript
function FileUploadApp() {
  const { files, upload } = useFiles();
  return (
    <div>
      <h1>Cloud Drive</h1>
      {files ? <Files files={files} onUploadClick={upload} /> : <div>Loading...</div>}
    </div>
  );
}
```

---

## 2. 고차 컴포넌트 (Higher-Order Components, HOCs)

**HOC**는 컴포넌트 함수를 인자로 받아 추가적인 `props`나 기능을 더한 새로운 컴포넌트를 반환하는 함수입니다. (예: Redux의 `connect()` 함수)

* 훅이 더 간편하지만, HOC는 자체 스코프를 가지므로 로직뿐만 아니라 추가적인 JSX로 컴포넌트를 감쌀 수 있는 장점이 있어 여전히 유용할 때가 있습니다.
* 하지만 대부분의 경우 **커스텀 훅**으로 쉽게 리팩토링할 수 있습니다.

```javascript
// HOC 기본 구조 예시
function withSomething(Component) {
  return function WrappedComponent(props) {
    // 추가 로직
    return <Component {...props} />;
  };
}
```

---

## 3. 렌더 롭스 (Render Props)

**렌더 롭**은 React 엘리먼트를 반환하는 함수 `prop`을 사용하는 기법입니다. 컴포넌트 내부의 상태에 접근하여 렌더링 로직을 부모 컴포넌트에 위임할 때 사용됩니다.

```jsx
<Component render={(props) => <div>some content</div>} />
```

### 훅으로 렌더 롭 대체하기
내부 상태를 **커스텀 훅**으로 추출하고 부모 컴포넌트로 끌어올리면, 렌더 롭 함수를 사용할 필요 없이 JSX를 직접 `props`로 전달하여 처리할 수 있습니다.

---

## 결론

이 세 가지 패턴(컨테이너-프레젠테이셔널, HOC, 렌더 롭)은 모두 형태가 달라 보이지만, **커스텀 훅** 하나로 모두 대체될 수 있습니다. 

로직 공유를 위해 **React Hooks**를 사용하면 컨테이너 컴포넌트, HOC, 렌더 롭 없이도 깔끔하고 단순한 프론트엔드 코드를 작성할 수 있습니다. 오래된 코드 레퍼런스를 마주했을 때 훅 기반으로 코드를 재작성하여 더 나은 구조를 만들어 보세요.
    