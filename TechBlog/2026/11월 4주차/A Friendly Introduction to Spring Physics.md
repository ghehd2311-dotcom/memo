
    # A Friendly Introduction to Spring Physics

    링크:
    https://www.joshwcomeau.com/animation/a-friendly-introduction-to-spring-physics/

    ## AI 요약

    제공된 데이터를 바탕으로 웹 애니메이션에서의 **스프링 물리(Spring Physics)** 개념을 요약한 내용입니다.

## 1. 웹 애니메이션과 스프링 물리
웹 애니메이션에서 **스프링 물리**를 활용하면 기존의 CSS 전환(Transition)보다 훨씬 유연하고 **유기적이며 자연스러운 모션**을 구현할 수 있습니다. 스프링 물리 모델은 인간의 뇌가 실제 물리적 움직임으로 인식하도록 속임수를 써서 더 생동감 넘치는 느낌을 줍니다.

## 2. CSS 전환(Transitions) vs 스프링 물리
* **CSS 전환:** **시간(Duration)**과 **가속도 곡선(Easing)**을 기반으로 작동합니다. 정해진 시간 동안 시작부터 끝까지의 움직임을 제어합니다.
* **스프링 물리:** 잠재 에너지가 방출되면서 균형을 찾아가는 수학적 모델을 기반으로 하며, 다음과 같은 **세 가지 핵심 변수**로 제어됩니다.

```css
/* 일반적인 CSS 전환 예시 */
.thing {
  transform: translateX(0px);
  transition: transform 400ms ease-out;
}
.thing:hover {
  transform: translateX(100px);
}
```

## 3. 스프링 물리(Spring Physics)의 3가지 변수
1. **질량 (Mass):** 움직이는 물체의 무게감을 의미합니다. **질량**이 클수록 더 느리게 움직이며 관성이 커집니다.
2. **장력 (Tension / Stiffness):** 스프링이 감겨 있는 정도를 뜻합니다. 장력이 높을수록 에너지가 많이 방출되어 빠르고 **통통 튀는(bouncy) 애니메이션**이 만들어집니다.
3. **마찰 (Friction / Damping):** 움직임을 억제하는 환경적 요인입니다. 마찰이 없으면 스프링은 영원히 진동하며, 마찰을 높이면 부드럽고 덜 튀는 모션을 만들 수 있습니다.

## 4. CSS 전환을 유지해야 하는 경우 (주의할 점)
스프링 애니메이션은 훌륭하지만 **CSS만으로는 사용할 수 없으며 자바스크립트(JavaScript)를 반드시 사용**해야 합니다. 
* 자바스크립트 기반 애니메이션은 메인 스레드가 바쁠 경우 끊김 현상(stutter)이 발생할 수 있습니다.
* 따라서 색상이나 투명도(opacity) 변화보다는 **위치 이동(Motion)과 같이 효과가 극대화되는 애니메이션에만 선별적으로 사용하는 것이 좋습니다.**
    