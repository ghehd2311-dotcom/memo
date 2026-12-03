
    # An Interactive Guide to CSS Transitions

    링크:
    https://www.joshwcomeau.com/animation/css-transitions/

    ## AI 요약

    # CSS 트랜지션(Transitions) 마스터하기 요약

웹 애니메이션의 세계에는 다양한 라이브러리가 존재하지만, 가장 기본적이고 핵심적인 도구는 바로 **CSS 트랜지션**입니다. 이 글은 CSS 트랜지션을 활용해 완성도 높은 애니메이션을 만드는 방법과 성능 최적화, 사용자 경험(UX) 향상 기법을 다룹니다.

## ## 1. CSS 트랜지션의 기초 (The Fundamentals)
애니메이션의 기본은 변화하는 CSS입니다. 기본적으로 CSS 속성 변경은 즉발적으로 일어나지만, **transition** 속성을 사용하면 브라우저가 상태 변화를 부드럽게 보간(interpolate)하도록 지시할 수 있습니다.

```css
.btn {
  transition: transform 250ms, opacity 400ms;
}
.btn:hover {
  transform: scale(1.2);
  opacity: 0;
}
```
* **필수 값**: 애니메이션을 적용할 속성 이름과 지속 시간(duration).

## ## 2. 타이밍 함수 (Timing Functions)
브라우저는 시작과 끝 사이의 중간 프레임(60fps 기준)을 계산해야 합니다. 이때 움직임의 속도 곡선을 정의하는 것이 **transition-timing-function**입니다.

* **linear**: 일정한 속도 (자연계에는 거의 존재하지 않음).
* **ease-out**: 빠르게 시작해 끝에는 느려짐 (화면에 요소가 나타날 때 유용).
* **ease-in**: 느리게 시작해 끝에 빨라짐 (화면 밖으로 사라질 때 유용).
* **ease-in-out**: 가속과 감속이 대칭적으로 이루어짐 (반복되는 애니메이션에 적합).
* **ease**: 기본값이며, 짧은 가속과 긴 감속으로 대부분의 상황에 어울림.
* **cubic-bezier()**: 커스텀 곡선을 직접 정의하여 사용 가능.

## ## 3. 애니메이션 성능과 하드웨어 가속 (Performance & Hardware Acceleration)
애니메이션이 부드럽게(60fps, 프레임당 16.6ms 이하) 실행되려면 성능 관리가 필수적입니다.

* **비싼 속성**: `height` (레이아웃 변경 유발), `background-color` (매 프레임 재렌더링 필요).
* **저렴한 속성**: **`transform`**과 **`opacity`**는 GPU를 활용하여 애니메이션 처리가 매우 저렴함.
* **하드웨어 가속과 will-change**: CPU와 GPU 간의 전환으로 인한 미세한 끊김(glitch) 현상을 막고 서브픽셀 렌더링을 활용하려면 아래와 같이 작성합니다.

```css
.btn {
  will-change: transform;
}
```

## ## 4. UX를 향상시키는 세부 기법
* **액션 기반 모션 (Action-driven motion)**: 진입(enter) 애니메이션과 퇴장(exit) 애니메이션의 속도를 다르게 설정하여 상태(state)가 아닌 사용자의 행동(event) 관점에서 접근합니다.
* **트랜지션 지연 (Transition Delay)**: **`transition-delay`**를 활용하면 마우스가 영역을시 벗어나도 메뉴가 바로 닫히지 않고 일정 시간(예: 300ms) 유지되도록 만들어 사용성를 높일 수 있습니다.
* **둠 플리커(Doom Flicker) 방지**: 마우스 호버 시 요소가 커서 아래에서 벗어나며 발생하는 무한 깜빡임 현상은 트리거(버튼)와 이펙트(.background 자식 요소)를 분리하여 해결합니다.
* **모션 선호도 존중 (Respecting motion preferences)**: 전정기관 질환 등으로 어지러움을 느끼는 사용자를 위해 OS 설정에 반응하도록 처리합니다.

```css
@media (prefers-reduced-motion: reduce) {
  .btn {
    transition: none;
  }
}
```

## ## 5. 결론
잘 만들어진 **CSS 트랜지션**은 앱을 살아있게 만들고 피드백을 제공하며 사용자에게 즐거움을 줍니다. 기초적이지만 깊이 있는 트랜지션을 올바르게 활용하여 뛰어난 웹 인터페이스를 구축할 수 있습니다.
    