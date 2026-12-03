
    # Practical CSS Guide for Busy Developers

    링크:
    https://codefrontend.com/css-guide/

    ## AI 요약

    ## 바쁜 개발자를 위한 실용적인 **CSS** 가이드 요약

이 문서는 웹 페이지 스타일링을 빠르게 시작하고자 하는 개발자들을 위한 핵심 **CSS** 가이드입니다. 500개가 넘는 방대한 **CSS** 속성 중 실제로 자주 사용되는 필수적인 내용만 골라 담았습니다.

---

## 1. **CSS**란 무엇인가?
**CSS**(Cascading Style Sheets)는 웹 페이지의 요소들이 어떻게 화면에 표시될지를 지정하는 스타일 시트 언어입니다. **선택자(Selectors)**를 이용해 요소를 선택하고, **속성(Properties)** 값을 지정하여 스타일을 적용합니다.

---

## 2. **CSS 선택자(Selectors)**의 종류와 결합
요소를 선택하는 3가지 주요 방법은 다음과 같습니다.
- **element**: HTML 태그 (`p`, `div`, `h1` 등)
- **class**: 마침표(.)로 시작하는 클래스 속성 (예: `.section`)
- **id**: 해시태그(#)로 시작하는 ID 속성 (예: `#nav-bar`)

> **팁**: 스타일 확장과 오버라이드가 쉽기 때문에 여러 요소를 지정할 수 있는 **클래스(Class)**를 주로 사용하는 것이 좋습니다.

선택자를 결합하는 방식:
- **콤마(,)**: 여러 선택자를 동시에 지정하여 동일한 스타일 적용
- **공백(space)**: 부모-자식 관계의 중첩 요소 선택 (예: `.section h1`)
- **붙여쓰기(nothing)**: 명시도를 높이기 위해 클래스 선택자를 추가 (예: `h1.title`)

---

## 3. 스타일을 추가하는 방법
HTML에 **CSS**를 적용하는 방법은 크게 두 가지입니다.
1. **인라인 스타일 (`style` attribute)**: HTML 요소에 직접 작성
   ```html
   <div style="color: white; background-color: black;"></div>
   ```
2. **스타일시트 (Stylesheets)**: `<head>` 태그 내 `<style>` 태그를 사용하거나, 별도의 `.css` 파일로 분리하여 `<link>` 태그 또는 **JavaScript**(React 등)에서 임포트하여 사용

---

## 4. 실무에서 가장 자주 쓰는 필수 **CSS** 규칙 (약 20가지)

수많은 속성을 다 외울 필요 없이, 실무에서 자주 쓰이는 핵심 속성들입니다.

### 색상 및 크기
- **`color`**: 텍스트 색상을 변경하며, `border-`나 `background-`를 접두사로 붙여 테두리나 배경색 지정 가능
- **`width` / `height`**: 요소의 너비와 높이 지정 (절대 픽셀값이나 백분율 사용)

### 여백과 테두리
- **`padding`**: 요소 내부의 여백
- **`margin`**: 요소 외부의 여백
- `-top`, `-left`, `-right`, `-bottom`을 붙여 특정 방향의 여백이나 **테두리(Border)**를 개별 제어 가능

### 레이아웃 및 디스플레이
- **`display`**: 요소를 화면에서 숨기거나(`none`), **Flexbox** 모델을 활성화(`flex`)하는 등 요소의 표시 형태 결정
- **Flexbox**: `display: flex;`를 통해 `flex`, `flex-direction`, `justify-content`, `align-items` 속성으로 정렬과 레이아웃을 손쉽게 제어

### 폰트와 위치
- **`font-size`**, **`font-family`**, **`line-height`**: 폰트 크기, 종류, 줄 간격 조절
- **`position`**: `relative`, `absolute`, `fixed` 값을 사용하여 요소를 배치 (`top`, `left`, `right`, `bottom` 함께 사용)
- **`z-index`**: 겹쳐 있는 요소들의 우선순위(레이어 순서) 제어
- **`overflow`**: 컨텐츠가 넘칠 때 스크롤(`auto`)을 생성하거나 잘라내기(`hidden`) 처리
- **`box-sizing`**: 직관적인 레이아웃 설계를 위해 모든 요소에 `border-box` 설정 권장

---

## 5. 결론
이 가이드에서 다룬 내용만으로도 첫 번째 웹 애플리케이션을 구축하기에 충분합니다. 완벽한 웹사이트 제작을 위해서는 추후 **미디어 쿼리(Media Queries)**나 **CSS Grid** 등을 추가로 학습하는 것을 추천합니다.
    