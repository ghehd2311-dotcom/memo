
    # Animating the Unanimatable

    링크:
    https://www.joshwcomeau.com/react/animating-the-unanimatable/

    ## AI 요약

    ## 웹에서 리스트 재정렬 애니메이션 구현하기 (FLIP 기법과 React)

웹 개발에서 CSS3 전환(Transitions)이나 `@keyframe` 애니메이션을 사용해 다양한 효과를 만들 수 있지만, **목록 재정렬(List Reordering)** 애니메이션은 기본 기능만으로 구현하기 까다롭습니다. 데이터 변경으로 인해 리스트의 순서가 바뀌면 DOM 요소가 즉시 이동해 버리기 때문에 일반적인 CSS 전환 효과가 적용되지 않기 때문입니다.

이 글에서는 **React**와 **FLIP 기법**을 활용하여 애니메이션이 불가능해 보이는 리스트 재정렬에 애니메이션을 적용하는 방법을 다룹니다.

---

## 1. 문제 정의 (The Problem)

`ArticleList` 컴포넌트에서 데이터 순서가 바뀌면 React는 DOM을 업데이트합니다. 이 과정에서 요소가 새로운 위치로 이동하지만, CSS 속성 자체가 변한 것이 아니기 때문에 브라우저는 시각적인 이동 경로를 인식하지 못하고 곧바로 새로운 위치에 요소를 렌더링합니다.

---

## 2. 해결책: FLIP 기법과 브라우저 렌더링 흐름

구글의 Paul Lewis가 고안한 **FLIP 기법**(**First, Last, Inverse, Play**)을 사용하면 이 문제를 해결할 수 있습니다. 브라우저가 화면에 픽셀을 그리기(Paint) 직전의 순간을 가로채어 애니메이션을 만드는 원리입니다.

1. **First**: 요소의 **시작 위치**를 계산합니다.
2. **Last**: 요소가 이동한 **최종 위치**를 계산합니다.
3. **Inverse**: 변화를 상쇄(Invert)하는 CSS를 적용하여 사용자의 눈에는 요소를 원래 자리에 있는 것처럼 속입니다.
4. **Play**: 전환(Transition) 효과를 활성화하고 상쇄했던 CSS를 제거하여 자연스럽게 애니메이션을 재생합니다.

---

## 3. 주요 도구

- **`getBoundingClientRect()`**: 요소의 크기와 뷰포트 상대 위치(좌표)를 파악하는 네이티브 DOM 메서드입니다.
- **`requestAnimationFrame()`**: 브라우저가 화면을 그리기 직전에 실행할 코드를 예약하여, DOM 변경 사항을 눈에 띄지 않게 조작할 수 있게 해줍니다.
- **GPU 가속 (`transform`)**: `top`이나 `left` 대신 `transform` 속성(`translateY` 등)을 사용하여 CPU 대신 GPU가 처리를 담당하게 함으로써 60+fps의 부드러운 애니메이션 성능을 확보합니다.

---

## 4. React에서의 구현 방법

React 컴포넌트에서 이 기법을 구현하려면 각 자식 요소에 고유한 **`key`**와 **`ref`**가 필요합니다.

### 첫 번째 위치(First) 계산
컴포넌트가 새로운 prop을 받기 전, **`componentWillReceiveProps`** 라이프사이클 메서드에서 각 자식 DOM 노드의 초기 위치를 `getBoundingClientRect()`로 측정하여 상태(State)에 저장합니다.

### 마지막 위치(Last)와 반전(Inverse), 재생(Play)
React가 DOM을 업데이트한 직후이자 브라우저가 페인팅을 하기 전인 **`componentDidUpdate`** 시점에서 최종 위치를 측정합니다. 이후 **`requestAnimationFrame`**을 두 번 중첩하여 사용합니다.

```javascript
componentDidUpdate(previousProps) {
  previousProps.children.forEach(child => {
    let domNode = ReactDOM.findDOMNode(this.refs[child.key]);
    const newBox = domNode.getBoundingClientRect();
    const oldBox = this.state[child.key];
    
    const deltaX = oldBox.left - newBox.left;
    const deltaY = oldBox.top  - newBox.top;

    requestAnimationFrame(() => {
      // 1. 역변환(Inverse): 원래 위치로 즉시 이동시킴 (트랜지션 없음)
      domNode.style.transform = `translate(${deltaX}px, ${deltaY}px)`;
      domNode.style.transition = 'transform 0s';

      requestAnimationFrame(() => {
        // 2. 재생(Play): 트랜지션을 적용하고 transform을 제거하여 부드럽게 이동
        domNode.style.transform = '';
        domNode.style.transition = 'transform 500ms';
      });
    });
  });
}
```

---

## 5. 결론

이처럼 **FLIP 기법**과 **React 라이프사이클**, 그리고 **`requestAnimationFrame`**을 조합하면 브라우저의 렌더링 주기를 정밀하게 제어할 수 있습니다. 이를 통해 기본적으로는 불가능해 보였던 **동적 리스트 재정렬 애니메이션**을 부드럽고 성능 친화적으로 구현할 수 있습니다.
    