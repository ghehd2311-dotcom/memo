
    # Color Formats in CSS

    링크:
    https://www.joshwcomeau.com/css/color-formats/

    ## AI 요약

    ## CSS 색상 포맷의 종류와 활용 가이드

이 글은 CSS에서 사용 가능한 다양한 **색상 포맷**들의 특징과 차이점을 살펴보고, 현대 CSS 기능을 활용해 효율적으로 색상을 제어하는 방법을 다룹니다.

### 1. 주요 CSS 색상 포맷

* **이름으로 지정하는 색상 (Named Colors)**
  * `dodgerblue`, `hotpink` 같은 140개의 키워드 값입니다.
  * 프로토타입 제작이나 임시 값, 교육용 콘텐츠로는 좋지만, 수가 너무 적어 실제 운영(Production) 환경에서는 거의 사용하지 않습니다.

* **RGB (`rgb()`)**
  * 컴퓨터 디스플레이의 기본 단위인 **Red, Green, Blue** 채널의 빛의 밝기(0~255)를 직접 조절합니다.
  * 4번째 값으로 투명도를 조절하는 **알파 채널(Alpha channel)**을 추가할 수 있습니다.

* **1진수 코드 (Hex Codes)**
  * 웹에서 가장 흔하게 쓰이는 형식으로, 기본적으로 RGB와 원리가 같습니다.
  * 6자리(채널당 2자리) 또는 투명도를 포함한 8자리 코드로 사용됩니다. (`#0F52B7` 등)

* **HSL (`hsl()`)**
  * **Hue(색상), Saturation(채널 채도), Lightness(명도)**를 기반으로 합니다.
  *인간이 색상을 인지하는 방식과 유사하여 직관적이며, 코드를 보고 색상을 상상하거나 즉석에서 수정하기(Darker, More vivid 등) 매우 편리합니다.

---

### 2. 최신 CSS 색상 포맷

* **Display P3 (Wide-gamut)**
  * 기존 sRGB 색상 공간을 넘어 더 밝고 선명한 색상을 표현할 수 있는 최신 색상 공간입니다.
  * `color()` 함수를 사용하여 지정할 수 있습니다.
  ```css
  .box {
    /* 구형 브라우저를 위한 Fallback */
    background: rgb(255 0 0);
    /* 최신 P3 색상 */
    background: color(display-p3 1 0 0);
  }
  ```

* **LCH (Lightness, Chroma, Hue)**
  * 인간의 **시각적 인지**를 기준으로 균일하게 설계된 색상 포맷입니다.
  * 동일한 '명도(Lightness)' 값을 가진 두 색상이 시각적으로도 동일한 밝기로 느껴지도록 보정해 줍니다.
  * 특정 색상 공간(sRGB 등)에 묶여 있지 않아, 미래의 더 넓은 디스플레이 색상 영역까지 자동으로 지원할 수 있는 확장성을 가집니다.

---

### 3. CSS 변수와 `calc()`를 활용한 동적 색상 조작

과거 Sass 프리프로세서에서만 가능했던 색상 조작(어둡게, 투명하게 등)을 이제 **바닐라 CSS(Vanilla CSS)**와 **CSS 변수**, 그리고 `calc()` 함수를 조합해 구현할 수 있습니다.

```css
html {
  --red-hue: 0deg;
  --red-sat: 100%;
  --red-lit: 50%;
  
  /* 채널을 LEGO 블록처럼 조합하여 동적으로 변형 */
  --dark-red: hsl(
    var(--red-hue)
    var(--red-sat)
    calc(var(--red-lit) - 20%)
  );
}
```

* CSS 변수는 Sass와 달리 **동적(Dynamic)**이기 때문에, **JavaScript**를 통해 값을 실시간으로 변경하면 관련 색상들이 자동으로 업데이트됩니다. 이를 통해 다크 모드 전환이나 사용자 정의 테마를 손쉽게 구현할 수 있습니다.
    