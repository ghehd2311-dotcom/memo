
    # Why React Re-Renders

    링크:
    https://www.joshwcomeau.com/react/why-react-re-renders/

    ## AI 요약

    ## React의 리렌더링 작동 원리 요약

이 글은 많은 리액트(React) 개발자들이 헷갈려하는 **리렌더링(re-render)**의 핵심 메커니즘을 다루고 있습니다. 리액트가 언제, 왜 리렌더링을 수행하는지 명확한 멘탈 모델(Mental Model)을 구축하는 것을 목표로 합니다.

---

### 1. 리액트 리렌더링의 핵심 루프 (Core React Loop)

* **상태 변경이 유일한 트리거:** 리액트에서 모든 리렌더링은 **상태(state) 변경**에서 시작됩니다. 과거의 `forceUpdate()` 같은 메서드는 사라졌으며, 오직 `useState` 등으로 생성된 상태가 바뀔 때만 리렌더링이 트리거됩니다.
* **전체 앱이 아닌 자식 컴포넌트의 렌더링:** 
  * 상태를 소유한 컴포넌트가 리렌더링되면, **해당 컴포넌트와 그 하위의 모든 자식(descendant) 컴포넌트들**이 함께 리렌더링됩니다.
  * 앱 전체가 리렌더링되는 것은 아니며, 데이터는 위에서 아래로만 흐르기 때문에 부모 컴포넌트까지 영향을 주지는 않습니다.
* **스냅샷과 비교:** 리액트는 상태 변경에 맞춰 UI가 어떻게 보여야 하는지 새로운 DOM 스케치(스냅샷)를 그린 뒤, 이전 스냅샷과 비교(`find the differences`)하여 변경된 부분만 DOM에 반영합니다.

---

### 2. 주요 오해와 진실

* **오해 1: "props가 바뀌면 리렌더링된다?"**
  * **진실:** props 변경 여부와 상관없이, 부모가 리렌더링되면 자식 컴포넌트는 기본적으로 함께 리렌더링됩니다. 리액트는 컴포넌트가 순수(pure)한지 100% 확신할 수 없기 때문에(예: `new Date()`나 `ref` 사용 등), 오래된 UI를 보여주는 위험을 방지하고자 렌더링을 연쇄적으로(cascade) 발생시킵니다.
* **오해 2: "모든 컴포넌트를 최적화해야 한다?"**
  * **진실:** 리액트는 기본적으로 렌더링 속도가 매우 빠릅니다. 오히려 모든 컴포넌트에 최적화를 적용하면 props 변경을 비교하는 비용이 리렌더링 비용보다 더 클 수 있으므로 무분별한 최적화는 지양해야 합니다.

---

### 3. 순수 컴포넌트와 최적화 (`React.memo`)

* **`React.memo` 활용:** 
  ```javascript
  const Decoration = () => {
    return <div className="decoration">⛵️</div>;
  };
  export default React.memo(Decoration);
  ```
  * 컴포넌트를 `React.memo`로 감싸면, props가 변경되지 않는 한 기존 스냅샷(메모이제이션된 결과)을 재사용하여 불필요한 리렌더링을 건너뜁니다.
* **Context와의 관계:** 
  * `React.memo`로 감싼 컴포넌트라 하더라도 `React.useContext`를 통해 내부에서 컨텍스트를 소비하고 있다면, 컨텍스트 값이 바뀔 때 정상적으로 리렌더링(새로운 스냅샷 생성)됩니다.

---

### 4. React Devtools를 활용한 디버깅 및 프로파일링

* **렌더링 원인 파악:** 
  * 크롬 브라우저 확장 프로그램인 **React Devtools**의 `Profiler` 탭을 사용합니다.
  * 톱니바퀴 설정에서 **"Record why each component rendered while profiling"** 옵션을 켜면 특정 컴포넌트가 왜 리렌더링되었는지(어떤 prop 때문인지 등) 사이드바에서 정확히 확인할 수 있습니다.
* **리렌더링 하이라이팅:** 
  * 리렌더링되는 컴포넌트 주변에 초록색 사각형 플래시를 띄우는 옵션을 켜서 업데이트 범위가 어디까지 미치는지 시각적으로 테스트할 수 있습니다.

---

### 5. 추가 주의사항 및 성능 팁

* **참조(Reference) 재생성 문제:**
  * 컴포넌트는 자바스크립트 함수이므로 렌더링될 때마다 내부의 객체나 함수가 새로 생성됩니다. 예를 들어 아래와 같은 코드는 매번 새로운 객체를 만들어 자식에게 전달하므로 `React.memo`를 무력화할 수 있습니다.
  ```javascript
  function App() {
    const dog = { name: 'Spot', breed: 'Jack Russell Terrier' };
    return <DogProfile dog={dog} />;
  }
  ```
* **성능 측정 시 주의점:** 
  * 개발 모드(Development mode)에서의 밀리초(ms) 측정 결과는 정확하지 않습니다. 실제 프로덕션 환경(Production mode)과 저사양 하드웨어에서 테스트하는 것이 중요합니다.
  * Lighthouse 점수보다는 사용자가 체감하는 **정성적 경험(qualitative experience)**을 신뢰해야 합니다.
    