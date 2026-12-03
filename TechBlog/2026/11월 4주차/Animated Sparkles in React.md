
    # Animated Sparkles in React

    링크:
    https://www.joshwcomeau.com/react/animated-sparkles-in-react/

    ## AI 요약

    ## 🌟 React로 반짝이는 텍스트 효과(`Sparkles` 컴포넌트) 만들기 요약

웹 표준에서 강조(emphasis)를 나타내는 **`<strong>`**과 **`<em>`** 태그는 주로 경고나 심각한 상황을 표현하는 데 사용됩니다. 긍정적이거나 시각적으로 매력적인 요소를 표현하기 위해, 저자는 **React**와 **Styled-components**를 활용해 반짝이는 애니메이션 효과를 주는 **`Sparkles`** 컴포넌트를 직접 제작하는 과정을 소개합니다.

---

### ## 1. 컴포넌트 기획 및 에셋 준비
- **인터페이스 구조**: `<Sparkles>` 태그로 텍스트나 이미지 등의 자식 요소를 감싸는 형태입니다.
- **SVG 활용**: 크기, 색상, 위치를 동적으로 제어하기 위해 `PNG`/`JPG` 대신 **SVG** 에셋을 사용합니다.
- **개별 반짝이 데이터 생성**: 각 반짝이(`Sparkle`)는 고유한 **ID**, **생성 시간(createdAt)**, 무작위 **크기**, 무작위 **위치(top, left)** 값을 가집니다.

```javascript
const generateSparkle = (color = DEFAULT_COLOR) => {
  return {
    id: String(random(10000, 99999)),
    createdAt: Date.now(),
    color,
    size: random(10, 20),
    style: {
      top: random(0, 100) + '%',
      left: random(0, 100) + '%',
    },
  };
};
```

---

### ## 2. 애니메이션 구현 (크기 변화와 회전 분리)
자연스러운 반짝임(Twinkling) 효과를 위해 **크기 조절(Scaling)**과 **회전(Rotation)** 애니메이션을 적용합니다. 
- 단일 요소에 두 개의 `transform` 속성을 동시에 적용하면 충돌이 발생하므로, **부모 요소**와 **자식 SVG 요소**로 분리하여 각각 제어합니다.

```javascript
const comeInOut = keyframes`
  0% { transform: scale(0); }
  50% { transform: scale(1); }
  100% { transform: scale(0); }
`;

const spin = keyframes`
  0% { transform: rotate(0deg); }
  100% { transform: rotate(180deg); }
`;
```

---

### ## 3. 동적 생성 및 가비지 컬렉션 (Cleanup)
- 기계적인 느낌을 주는 `setInterval` 대신, 최소/최대 시간 범위 내에서 무작위 간격을 생성하는 커스텀 훅 **`useRandomInterval`**을 사용합니다.
- 애니메이션이 끝난(일정 시간이 지난) 오래된 반짝이 요소를 DOM에서 제거(`filter`)하여 성능 저하를 방지합니다.

---

### ## 4. 접근성(Accessibility) 고려
애니메이션이 포함된 UI는 모션에 민감한 사용자에게 불편을 줄 수 있습니다.
- **`prefers-reduced-motion`** 미디어 쿼리를 감지하는 **`usePrefersReducedMotion`** 훅을 사용하여 사용자가 애니메이션을 원치 않을 경우 효과를 비활성화합니다.
- 모션이 제한된 환경에서는 정적 상태의 반짝이 몇 개만 렌더링되도록 처리합니다.

---

### ## 5. 최종 구현 코드 예시

```javascript
const Sparkles = ({ color = DEFAULT_COLOR, children, ...delegated }) => {
  const [sparkles, setSparkles] = React.useState(() => {
    return range(3).map(() => generateSparkle(color));
  });
  
  const prefersReducedMotion = usePrefersReducedMotion();

  useRandomInterval(
    () => {
      const sparkle = generateSparkle(color);
      const now = Date.now();
      const nextSparkles = sparkles.filter(sp => {
        const delta = now - sp.createdAt;
        return delta < 750; // 가비지 컬렉션
      });
      nextSparkles.push(sparkle);
      setSparkles(nextSparkles);
    },
    prefersReducedMotion ? null : 50,
    prefersReducedMotion ? null : 450
  );

  return (
    <Wrapper {...delegated}>
      {sparkles.map(sparkle => (
        <Sparkle
          key={sparkle.id}
          color={sparkle.color}
          size={sparkle.size}
          style={sparkle.style}
        />
      ))}
      <ChildWrapper>{children}</ChildWrapper>
    </Wrapper>
  );
};
```

이 컴포넌트는 NPM 패키지를 설치하는 대신 바닥부터 직접 커스텀하는 재미를 제공하며, 클릭 이벤트 추가나 `IntersectionObserver`를 통한 렌더링 최적화 등 입맛에 맞춰 확장할 수 있습니다.
    