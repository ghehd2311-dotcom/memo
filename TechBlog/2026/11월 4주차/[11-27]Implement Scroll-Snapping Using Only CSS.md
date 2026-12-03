
    # Implement Scroll-Snapping Using Only CSS

    링크:
    https://codefrontend.com/scroll-snap-using-css/

    ## AI 요약

    # 순수 CSS를 이용한 스크롤 스냅(Scroll-Snapping) 구현 요약

자바스크립트 없이 **오직 CSS만으로** 스크롤 스냅 기능을 구현하는 방법에 대한 내용입니다.

## 🛠️ 구현 단계
CSS를 통한 스크롤 스냅은 다음 세 가지 단계로 이루어집니다:
1. 부모 요소에 **`overflow: auto`**를 설정하여 스크롤을 활성화합니다.
2. 부모 요소에 **`scroll-snap-type`** 속성을 지정합니다.
3. 자식 요소에 **`scroll-snap-align`** 속성을 지정하여 스냅 위치를 맞춥니다.

## 💻 코드 예시
가로 방향(`x-axis`)으로 스크롤 스냅을 활성화하는 CSS 예제입니다:

```css
.parent {
  /* 1️⃣ 스크롤 활성화 */
  overflow: auto;
  /* 2️⃣ 수평 축에 스크롤 스냅 활성화 */
  scroll-snap-type: x mandatory;
}

.child {
  /* 3️⃣ 요소의 시작점에 스냅 */
  scroll-snap-align: start;
}
```

## 📐 주요 CSS 속성 설명

### 1. `scroll-snap-type` (부모 요소)
이 속성은 **축(axis)**과 **엄격도(strictness)** 두 가지 값을 받습니다.
- **축 설정 (`axis`)**:
  - **`x`**: 수평 방향
  - **`y`**: 수직 방향
  - **`both`**: 양방향 모두 적용
- **엄격도 설정 (`strictness`)**:
  - **`mandatory`**: 항상 요소에 스냅되거나, 정렬 지점에 가까이 있지 않으면 스크롤 시도가 초기화됩니다.
  - **`proximity`**: 정렬 지점에 가까울 때만 스냅되고, 그 외에는 스크롤 위치가 유지됩니다.

### 2. `scroll-snap-align` (자식 요소)
정렬 기준점(alignment point)을 설정하는 단일 값을 받습니다.
- **`center`**: 요소의 중앙
- **`start`**: 스크롤 스냅 축을 기준으로 요소의 시작점
- **`end`**: 요소의 끝점

## 📌 결론
자바스크립트 없이 **`scroll-snap-type`**과 **`scroll-snap-align`**이라는 **CSS 속성**만으로 기본적인 스크롤 스냅 기능을 쉽고 효율적으로 구현할 수 있습니다.
    