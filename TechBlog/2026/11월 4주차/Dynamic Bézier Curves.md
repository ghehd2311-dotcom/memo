
    # Dynamic Bézier Curves

    링크:
    https://www.joshwcomeau.com/animation/dynamic-bezier-curves/

    ## AI 요약

    ## SVG와 **베지에 곡선(Bézier Curves)** 개요

이 문서는 블로그 상단 디자인에 사용된 **동적 SVG 베지에 곡선**을 구현하는 방법을 다룹니다.

* **SVG 활용 이유**: HTML Canvas보다 API가 **React** 친화적이고, 설정이 간단하며, 접근성(a11y)이 좋습니다.
* **Path(`<path>`) 요소**: 단순한 도형(`<rect>`, `<ellipse>`)을 넘어 정교한 곡선을 그리려면 `<path>`가 필수적입니다.
  * `M`(Move): 특정 좌표로 이동
  * `L`(Line): 직선 그리기
  * `Q`(Quadratic Bézier): 2차 베지에 곡선 (제어점 1개)
  * `C`(Cubic Bézier): 3차 베지에 곡선 (제어점 2개)

```xml
<!-- 예시: 2차 베지에 곡선을 그리는 JSX 코드 -->
<path d={`M ${startPoint.x} ${startPoint.y} Q ${controlPoint.x} ${controlPoint.y} ${endPoint.x} ${endPoint.y}`} />
```

---

## React에서 **베지에 곡선** 동적으로 다루기

**React**의 상태(State)를 활용하여 사용자의 인터랙션에 따라 곡선이 실시간으로 변하도록 만들 수 있습니다.

1. **상태 관리**: `startPoint`, `controlPoint`, `endPoint`를 **React** 컴포넌트의 `state`로 관리합니다.
2. **이벤트 처리**: 사용자가 마우스나 터치로 제어점을 드래그하면 화면 좌표를 **SVG**의 `viewBox` 내부 좌표계로 변환합니다.
3. **재렌더링**: `setState`를 통해 새로운 좌표를 반영하고, 컴포넌트를 다시 렌더링하여 패스를 재계산합니다.

---

## 스크롤에 따른 **곡선 보간법(Interpolation)**

원래의 목표였던 **"스크롤할 때 평평해지는 곡선"**을 만들기 위해 선형 방정식($y = ax + b$)을 활용합니다.

* 제어점이 시작점과 끝점 사이에 위치하면 직선이 됩니다.
* 스크롤 진행도를 0(완전한 곡선)에서 1(완전한 평면) 사이의 값으로 설정합니다.
* 중학교 수학에서 배운 기울기와 일차 함수 공식을 적용합니다.

```javascript
// 스크롤 비율(x)에 따른 제어점의 y값 계산 함수
function interpolate(scrollRatio) {
  const slope = -200; // (y2 - y1) / (x2 - x1)
  const b = 200;      // y절편
  return slope * scrollRatio + b;
}
```

---

## 성능 최적화 및 결론

* **성능**: **React**의 재조정(Reconciliation) 과정은 소규모 트리의 경우 매우 빠르기 때문에(밀리초 단위 이하), 일반적인 기기에서 무리 없이 60fps를 유지합니다.
* **최적화 팁**: 
  * `scroll` 이벤트에 **Throttle**을 적용하여 발생 빈도를 조절합니다.
  * DOM 직접 조작(`setAttribute`)을 통해 성능을 극대화할 수도 있으나, 복잡도가 증가합니다.

이 기술을 응용하여 여러 겹의 **베지에 곡선**을 레이어링하거나, 스프링 물리(Spring physics) 효과를 더해 더욱 입체적이고 역동적인 웹 인터페이스를 구현할 수 있습니다.
    