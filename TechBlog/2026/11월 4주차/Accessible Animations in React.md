
    # Accessible Animations in React

    링크:
    https://www.joshwcomeau.com/react/prefers-reduced-motion/

    ## AI 요약

    ## 웹 애니메이션과 접근성: 움직임 줄이기 설정 적용하기

이 문서는 웹사이트의 **애니메이션**이 일부 사용자에게 미칠 수 있는 신체적 불편함을 이해하고, 이를 방지하기 위해 **React**와 **CSS**에서 **`prefers-reduced-motion`** 미디어 쿼리를 활용하는 방법을 설명합니다.

---

## 왜 애니메이션 접근성이 필요한가?

- **전정기관(Vestibular System)의 문제**: 인간의 내耳와 뇌는 균형을 담당합니다. 눈이 보는 정보와 내耳의 유체 흐름이 일치하지 않을 때 **멀미, 현기증, 두통, 메스꺼움** 같은 신체적 증상이 발생할 수 있습니다.
- **통계**: 미국 내 40세 이상 성인의 최대 35%가 전정 기능 장애를 겪은 적이 있으며, 5%는 만성적인 문제를 겪고 있습니다.
- 운영체제(OS)에서는 이를 위해 **애니메이션 끄기(Reduce Motion)** 설정을 제공하며, 개발자는 웹에서 이를 감지하고 대응해야 합니다.

---

## CSS에서 미디어 쿼리 활용하기

기본적으로 애니메이션을 활성화된 상태로 두고 미디어 쿼리로 끄는 것보다, **애니메이션을 기본적으로 끄고** 사용자가 원할 때(`no-preference`)만 켜는 방식을 권장합니다.

```css
.fancy-box {
  width: 100px;
  height: 100px;
  transform: scale(1);
}

.fancy-box:hover {
  transform: scale(1.2);
}

@media (prefers-reduced-motion: no-preference) {
  .fancy-box {
    transition: transform 300ms;
  }
}
```

---

## React에서 커스텀 훅(`usePrefersReducedMotion`) 만들기

자바스크립트 기반 애니메이션(예: 스프링 물리, 캔버스 등)에서는 **`window.matchMedia`**를 사용하여 사용자의 선호도를 감지할 수 있습니다.

### 1. 기본 훅 구현
```javascript
const QUERY = '(prefers-reduced-motion: no-preference)';

function usePrefersReducedMotion() {
  const [prefersReducedMotion, setPrefersReducedMotion] = React.useState(
    () => !window.matchMedia(QUERY).matches
  );

  React.useEffect(() => {
    const mediaQueryList = window.matchMedia(QUERY);
    const listener = (event) => {
      setPrefersReducedMotion(!event.matches);
    };
    
    mediaQueryList.addEventListener('change', listener);
    return () => {
      mediaQueryList.removeEventListener('change', listener);
    };
  }, []);

  return prefersReducedMotion;
}
```

### 2. 서버 사이드 랜더링(SSR) 안전성 확보
Gatsby나 Next.js 같은 **SSR** 환경에서는 초기 렌더링 시 `window` 객체에 접근할 수 없어 에러가 발생합니다. 이를 방지하기 위해 초기값을 `true`(애니메이션 없음)로 설정합니다.

```javascript
function usePrefersReducedMotion() {
  const [prefersReducedMotion, setPrefersReducedMotion] = React.useState(true);

  React.useEffect(() => {
    const mediaQueryList = window.matchMedia(QUERY);
    setPrefersReducedMotion(!window.matchMedia(QUERY).matches);

    const listener = (event) => {
      setPrefersReducedMotion(!event.matches);
    };
    
    mediaQueryList.addEventListener('change', listener);
    return () => {
      mediaQueryList.removeEventListener('change', listener);
    };
  }, []);

  return prefersReducedMotion;
}
```

---

## 애니메이션 라이브러리(React Spring)와 연동

생성한 훅을 **React Spring** 같은 라이브러리에 바로 적용할 수 있습니다. `immediate` 속성에 부울 값을 전달하여 애니메이션을 즉시 실행하거나 건너뛸 수 있습니다.

```javascript
import { useSpring, animated } from 'react-spring';

function Box({ isBig }) {
  const prefersReducedMotion = usePrefersReducedMotion();
  
  const styles = useSpring({
    width: 100,
    height: 100,
    background: 'rebeccapurple',
    transform: isBig ? 'scale(2)' : 'scale(1)',
    immediate: prefersReducedMotion,
  });

  return (
    <animated.div style={styles}>
      Box!
    </animated.div>
  );
}
```

---

## 브라우저에서 '움직임 줄이기' 테스트하기

개발자 도구를 통해 운영체제 설정을 직접 바꾸지 않고도 테스트가 가능합니다.
1. **Chrome** 개발자 도구 열기
2. 명령 팔레트 실행 (`Ctrl + Shift + P` 또는 `Cmd + Shift + P`)
3. **“reduce”**를 입력하고 **`prefers-reduced-motion: reduce` 에뮬레이션** 선택

---

## 결론

모든 사용자가 나와 같은 환경과 신체 조건을 가지고 웹을 이용하지 않습니다. 브라우저와 운영체제가 제공하는 **`prefers-reduced-motion`** 도구를 적극 활용하여, 모든 사용자에게 편안하고 안전한 웹 경험을 제공하는 것이 개발자의 책임입니다.
    