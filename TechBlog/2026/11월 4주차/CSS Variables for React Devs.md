
    # CSS Variables for React Devs

    링크:
    https://www.joshwcomeau.com/css/css-variables-for-react-devs/

    ## AI 요약

    ## React 앱에서 CSS 커스텀 속성(CSS Variables) 활용하기

이 문서는 **React** 앱과 **CSS-in-JS**(예: styled-components) 환경에서 **CSS 커스텀 속성(CSS Custom Properties)**을 활용하여 워크플로우를 개선하고 고급 기능을 구현하는 방법을 다룹니다.

---

### 1. CSS 변수를 사용하는 이유

React 개발자라면 JavaScript 엔진을 사용할 수 있는데 왜 굳이 CSS 변수를 써야 하는지 의문이 들 수 있습니다. 하지만 **CSS 변수**를 사용하면 다음과 같은 강력한 이점이 있습니다.

- **인체공학적 편리함**: 컴포넌트마다 값이나 테마를 직접 임포트하거나 인라인 함수로 전달할 필요 없이 깔끔하게 접근할 수 있습니다.
- **새로운 가능성 창출**: JavaScript만으로는 구현하기 어렵거나 불가능한 작업들을 CSS 변수를 통해 해결할 수 있습니다.

---

### 2. React 앱에서의 기본 적용 방법

일반적인 테마 객체 대신 전역 스타일(`createGlobalStyle`)을 활용해 루트(`<html>`) 요소에 **CSS 변수**를 정의하고 컴포넌트에서 활용할 수 있습니다.

```javascript
import { createGlobalStyle } from 'styled-components';

const GlobalStyles = createGlobalStyle`
  html {
    --color-text: black;
    --color-background: white;
    --color-primary: rebeccapurple;
  }
`;

const Button = styled.button`
  background: var(--color-primary);
`;
```

---

### 3. 값의 변경(Changing values, not variables)을 통한 반응형 디자인

미디어 쿼리에 따라 컴포넌트의 스타일 속성 자체를 바꾸는 대신, **동적 값(Variable value)**을 변경하는 방식으로 코드를 훨씬 간결하게 만들 수 있습니다.

예를 들어, 터치 타겟 크기를 화면 종류에 따라 다르게 지정할 때 유용합니다.

```javascript
const GlobalStyles = createGlobalStyle`
  html {
    --min-tap-target-height: 32px;
    
    @media (pointer: coarse) {
      --min-tap-target-height: 48px;
    }
  }
`;

const Button = styled.button`
  min-height: var(--min-tap-target-height);
`;

const TextInput = styled.input`
  min-height: var(--min-tap-target-height);
`;
```
이러한 방식을 사용하면 단일 진입점(Single Source of Truth)을 유지하면서 선언적이고 일관된 UI를 구축할 수 있습니다.

---

### 4. CSS 변수가 가져오는 고유한 장점

- **애니메이션 지원**: 그라데이션(linear/radial gradient)과 같이 원래는 애니메이션을 적용할 수 없는 속성도, 속성 자체가 아닌 **값(CSS 변수)**에 트랜지션을 적용하면 애니메이션을 구현할 수 있습니다.
- **다크 모드 깜빡임(Flash) 현상 해결**: 서버 사이드 렌더링(SSR) 환경에서 발생할 수 있는 테마 깜빡임 문제를 CSS 변수를 활용해 효과적으로 해결할 수 있습니다.
- **JavaScript와의 상호작용**: 필요에 따라 JavaScript를 통해 CSS 변수 값을 읽거나(`getPropertyValue`) 설정(`setProperty`)할 수도 있습니다.

---

### 5. 단점 및 고려사항

- **정적 타입 지원 부재**: TypeScript나 Flow를 통한 정적 타이핑을 지원하지 않지만, 시각적 회귀 테스트 도구(Chromatic 등)나 커스텀 함수로 보완할 수 있습니다.
- **미디어 쿼리 제약**: styled-components 등에서 미디어 쿼리 내부의 변수 참조(`bp.desktop` 등)는 가능하지만, CSS 변수 자체를 미디어 쿼리 조건문 내부에 직접 사용하는 것은 아직 지원되지 않습니다.

---

### 요약 및 결론

웹 개발의 핵심인 **HTML, CSS, JS** 중 **CSS**는 겉보기보다 훨씬 복잡하고 깊이 있는 언어입니다. 

**CSS 변수**는 단순히 스타일을 정리하는 도구를 넘어, 프론트엔드 개발의 효율성과 사용자 경험을 극대화해주는 강력한 무기입니다. CSS에 대한 깊은 이해를 바탕으로 웹 개발의 '삼위일체'를 완성하면 애플리케이션 개발을 더욱 즐겁게 이어갈 수 있습니다.
    