
    # Color Shifting in CSS

    링크:
    https://www.joshwcomeau.com/animation/color-shifting/

    ## AI 요약

    ## CSS 파티클 애니메이션과 색상 전환(Color Shifting) 구현 가이드

이 글은 웹사이트에서 시각적으로 매력적인 **파티클 효과(Particle Effect)**를 구현할 때 발생하는 **CSS 색상 전환의 한계점**과 그 **해결 방법**을 다룹니다.

---

### 1. 색상 생성 방식: RGB에서 HSL로

파티클에 동적인 색상을 부여할 때, 단순한 **RGB** 방식보다 **HSL** 방식을 사용하는 것이 훨씬 일관된 느낌(파스텔톤, 네온톤 등)을 주는 데 유리합니다.

*   **RGB 방식 (무작위):**
    ```javascript
    const red = Math.round(Math.random() * 255);
    const green = Math.round(Math.random() * 255);
    const blue = Math.round(Math.random() * 255);
    particle.style.backgroundColor = `rgb(${red} ${green} ${blue})`;
    ```

*   **HSL 방식 (채도와 명도를 고정하여 조화로운 색상 생성):**
    ```javascript
    const randomHue = Math.round(Math.random() * 359);
    particle.style.backgroundColor = `hsl(${randomHue}deg 100% 80%)`;
    ```

---

### 2. CSS 색상 전환(Color Shift)의 문제점

파티클이 사라지면서 색상이 변하도록 `hsl()` 값을 사용해 애니메이션을 적용하면 다음과 같은 두 가지 문제점이 발생합니다.

1.  **중간 색상이 회색(Grey-ish)으로 변하는 현상**
    *   브라우저는 **HSL**로 색상을 지정하더라도 **항상 RGB 색상 공간을 기준으로 계산(Interpolation)**합니다. 
    *   이로 인해 빨간색과 청록색(Teal) 사이의 중간 지점에서 RGB 채널 값들이 섞이면서 의도치 않은 탁한 회색이 나타납니다.
2.  **360도 색상 회전(Loop)의 무력화**
    *   `hsl(0deg ...)`과 `hsl(360deg ...)`은 결과적으로 동일한 RGB 값을 가지기 때문에, 브라우저는 변화가 없다고 판단하여 색상 전환 애니메이션이 아예 실행되지 않습니다.

---

### 3. 해결책: CSS 필터(`hue-rotate`) 활용

브라우저의 RGB 보간 문제를 우회하고 완벽한 색상 전환을 구현하기 위해 **CSS 필터**를 사용할 수 있습니다. JavaScript로는 기본 HSL 색상을 지정하고, CSS 애니메이션에서 `hue-rotate()`를 적용합니다.

*   **JavaScript (기본 색상 설정):**
    ```javascript
    const randomHue = Math.round(Math.random() * 359);
    particle.style.backgroundColor = `hsl(${randomHue}deg 100% 80%)`;
    ```

*   **CSS (Hue-rotate 애니메이션 적용):**
    ```css
    @keyframes hueRotate {
      to {
        filter: hue-rotate(720deg); /* 색상환을 두 바퀴 회전 */
      }
    }

    .particle {
      animation: hueRotate 1000ms;
    }
    ```
    *   *팁:* `hue-rotate` 필터는 약간 더 어두운 색상을 만드는 경향이 있으므로, 초기 HSL 색상을 조금 더 밝고 채도가 낮게 설정하는 것이 좋습니다.

---

### 4. 트윙클(Twinkling) 효과 추가

파티클이 사라질 때 단순한 투명도 변화 대신 미세한 깜빡임(**Twinkle**) 효과를 주면 훨씬 자연스럽습니다. 각 파티클마다 애니메이션 지속 시간과 깜빡임 정도를 무작위로 다르게 설정하여 규칙적인 느낌을 없애는 것이 핵심입니다.

```css
@keyframes fadeToTransparent {
  to {
    opacity: 0;
  }
}

@keyframes twinkle {
  from {
    opacity: var(--twinkle-amount);
  }
  to {
    opacity: 1;
  }
}

.particle {
  animation: 
    twinkle var(--twinkle-duration) infinite alternate ease-in-out,
    fadeToTransparent var(--fade-duration) 500ms;
}
```
    