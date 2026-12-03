
    # Boop!

    링크:
    https://www.joshwcomeau.com/react/boop/

    ## AI 요약

    # React로 유쾌하고 역동적인 **"Boop" 애니메이션** 만들기

웹 애플리케이션에 활력을 불어넣는 미세한 인터랙션 중 하나로, 마우스 오버 시 아이콘이나 요소가 짧고 장난스럽게 튀어 올랐다가 원래 상태로 돌아가는 효과를 **"Boop" 애니메이션**이라고 합니다. 이 튜토리얼에서는 **React**와 **React Spring**을 활용해 이 효과를 구현하는 방법을 알아봅니다.

---

## 1. Boop 애니메이션의 핵심 개념

일반적인 호버(Hover) 상태 변화와 달리, **Boop** 효과는 마우스 진입(`onMouseEnter`)과 동시에 타이머가 작동하여 마우스 위치와 상관없이 일정 시간(`timing`)이 지나면 자연스럽게 원래 상태로 복귀합니다.

초기에는 CSS 전환(Transition)을 사용해 구현할 수 있으나, 더 유기적이고 부드러운 움직임을 위해 **스프링 물리학(Spring Physics)** 기반의 애니메이션 라이브러리인 **React Spring**을 사용합니다.

---

## 2. 커스텀 훅(`useBoop`)으로 발전시키기

애니메이션과 이벤트 핸들러가 동일한 요소에 묶여 있으면, 특정 영역에 마우스를 올렸을 때 다른 요소를 움직이는(예: "Show" 글자에 마우스를 올리면 아래쪽 화살표가 튀어 오르는) **연결 해제된(Disconnected) Boop** 구현이 어려워집니다. 

이를 해결하기 위해 컴포넌트 대신 **커스텀 훅(`useBoop`)** 형태로 로직을 분리합니다.

### `useBoop` 훅 구현 코드

```javascript
import React from 'react';
import { useSpring } from 'react-spring';
import usePrefersReducedMotion from '@/hooks/use-prefers-reduced-motion.hook';

function useBoop({
  x = 0,
  y = 0,
  rotation = 0,
  scale = 1,
  timing = 150,
  springConfig = {
    tension: 300,
    friction: 10,
  },
}) {
  const prefersReducedMotion = usePrefersReducedMotion();
  const [isBooped, setIsBooped] = React.useState(false);

  const style = useSpring({
    transform: isBooped
      ? `translate(${x}px, ${y}px) rotate(${rotation}deg) scale(${scale})`
      : `translate(0px, 0px) rotate(0deg) scale(1)`,
    config: springConfig,
  });

  React.useEffect(() => {
    if (!isBooped) {
      return;
    }
    const timeoutId = window.setTimeout(() => {
      setIsBooped(false);
    }, timing);
    return () => {
      window.clearTimeout(timeoutId);
    };
  }, [isBooped, timing]);

  const trigger = React.useCallback(() => {
    setIsBooped(true);
  }, []);

  // 접근성 고려: 움직임을 선호하지 않는 사용자를 위한 처리
  let appliedStyle = prefersReducedMotion ? {} : style;

  return [appliedStyle, trigger];
}

export default useBoop;
```

---

## 3. 주요 특징 및 주의사항

- **유연성**: `useBoop` 훅은 `style` 객체와 `trigger` 함수를 반환하므로, 마우스 오버뿐만 아니라 모바일 터치(`onTap`)나 타이머 인터벌 등 다양한 상황에 활용할 수 있습니다.
- **웹 접근성 (Accessibility)**: `usePrefersReducedMotion` 훅을 결합하여, 사용자가 기기 설정에서 애니메이션 줄이기를 선호할 경우 빈 스타일 객체를 반환하여 움직임을 제어합니다.
- **주의사항 (`animated` 사용)**: **React Spring**의 스타일을 적용할 때는 일반 HTML 태그 대신 반드시 **`animated.span`** 또는 **`animated.button`** 같은 **`animated`** 컴포넌트를 사용해야 오류 없이 정상적으로 렌더링됩니다.
    