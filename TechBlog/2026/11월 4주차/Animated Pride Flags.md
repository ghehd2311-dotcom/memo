
    # Animated Pride Flags

    링크:
    https://www.joshwcomeau.com/animation/pride-flags/

    ## AI 요약

    # 프라이드 월드(Pride Month) 기념: CSS와 React로 물결치는 픽셀 프라이드 국기 만들기

이 글은 **프라이드 월드(Pride Month)**를 기념하여 **React**와 **CSS**를 활용해 물결치는 픽셀 형태의 프라이드 국기 애니메이션을 만드는 방법을 설명합니다.

---

## 1. 기본 구현 전략 (The Fundamental Strategy)

국기 애니메이션은 여러 개의 동일한 너비를 가진 열(column)들로 구성됩니다. 각 열은 **CSS 키프레임 애니메이션(Keyframe Animation)**을 통해 위아래로 움직입니다.

```css
@keyframes oscillate {
  from {
    transform: translateY(8px);
  }
  to {
    transform: translateY(-8px);
  }
}

.column {
  animation: oscillate 500ms infinite;
  animation-direction: alternate;
  animation-timing-function: ease-in-out;
  animation-fill-mode: backwards;
}
```

여기에 각 열마다 **`animation-delay`** 값을 점진적으로 다르게 부여하면(Staggered Animation), 국기가 바람에 흩날리는 듯한 환상적인 효과를 만들 수 있습니다.

---

## 2. DOM 노드 절약을 위한 선형 그라데이션 (Linear Gradients)

색상 바를 만들기 위해 각 색상마다 `div`를 생성하면 DOM 노드가 불필요하게 늘어나 성능에 악영향을 줍니다. 이를 해결하기 위해 **`linear-gradient`**를 활용합니다.

색상을 이중으로 배치하고 색상 정지점(Color Stops)을 동일한 위치에 연속으로 두면, 부드러운 전환(Fade) 대신 **단색의 선명한 줄무늬**를 만들 수 있습니다.

```css
.flag {
  background: linear-gradient(
    to bottom,
    hsl(331deg 100% 55%) 0%,      /* 핑크 시작 */
    hsl(331deg 100% 55%) 33.3%,   /* 핑크 끝 */
    hsl(50deg 100% 50%)  33.3%,   /* 노랑 시작 */
    hsl(50deg 100% 50%)  66.7%,   /* 노랑 끝 */
    hsl(200deg 100% 55%) 66.7%,   /* 파랑 시작 */
    hsl(200deg 100% 55%) 100%     /* 파랑 끝 */
  );
}
```

---

## 3. 고급 애니메이션 팁과 기교 (Nice-to-Haves)

### 1) CSS 변수를 활용한 동적 물결 효과 (Billow)
하드코딩된 변위 값 대신 **CSS 변수(`--billow`)**를 사용하여 각 열마다 흔들리는 폭을 다르게 설정할 수 있습니다. 자바스크립트에서 CSS로 데이터를 전달하는 훌륭한 방법입니다.

```css
@keyframes oscillate {
  from {
    transform: translateY(var(--billow));
  }
  to {
    transform: translateY(calc(var(--billow) * -1));
  }
}
```

### 2) 초기 깜빡임 방지 (Negative Animation Delay)
페이지가 로드될 때 모든 열이 멈춰 있다가 시작되는 어색함을 없애기 위해, **음수 값의 `animation-delay`**를 사용하여 애니메이션이 이미 실행 중인 것처럼 시작하게 만듭니다.

```javascript
const firstColumnDelay = numOfColumns * staggeredDelay * -1;
```

### 3) 픽셀 반올림 문제 해결 (Pixel-Rounding Quirk)
브라우저(Firefox, Safari 등)에 따라 열 너비 계산 시 소수점이 발생해 미세한 틈(Gap)이 생길 수 있습니다. 이를 방지하기 위해 전체 너비를 열 개수로 나누어 떨어지도록 조정합니다.

```javascript
const friendlyWidth = Math.round(desiredWidth / numOfColumns) * numOfColumns;
```

---

## 4. 최종 React 컴포넌트 코드

```jsx
import React from 'react';
import range from 'lodash.range';
import styles from './PrideFlag.module.css';
import { COLORS } from './constants';

function PrideFlag({
  variant = 'rainbow',
  width = 200,
  numOfColumns = 10,
  staggeredDelay = 100,
  billow = 2,
}) {
  const colors = COLORS[variant];
  const friendlyWidth = Math.round(width / numOfColumns) * numOfColumns;
  const firstColumnDelay = numOfColumns * staggeredDelay * -1;

  return (
    <div className={styles.flag} style={{ width: friendlyWidth }}>
      {range(numOfColumns).map((index) => (
        <div
          key={index}
          className={styles.column}
          style={{
            '--billow': index * billow + 'px',
            background: generateGradientString(colors),
            animationDelay: firstColumnDelay + index * staggeredDelay + 'ms',
          }}
        />
      ))}
    </div>
  );
}

function generateGradientString(colors) {
  const numOfColors = colors.length;
  const segmentHeight = 100 / numOfColors;
  const gradientStops = colors.map((color, index) => {
    const from = index * segmentHeight;
    const to = (index + 1) * segmentHeight;
    return `${color} ${from}% ${to}%`;
  });
  return `linear-gradient(to bottom, ${gradientStops.join(', ')})`;
}

export default PrideFlag;
```

---

## 5. 결론 및 프라이드 월드 메시지

성소수자 인권은 많은 국가에서 발전해 왔지만, 여전히 **트랜스젠더(Trans folks)**를 향한 혐오와 차별은 존재합니다. 주변의 트랜스 친구들이나 가족에게 조건 없는 지지를 보내고, 성소수자 자선 단체(**The Trevor Project** 등)에 기부하는 것을 고려해 보세요. 

즐겁고 의미 있는 **Pride Month**가 되시길 바랍니다! 🏳️‍🌈🏳️‍⚧️
    