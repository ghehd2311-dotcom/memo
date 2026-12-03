
    # Introducing react.dev

    링크:
    https://react.dev/blog/2023/03/16/introducing-react-dev

    ## AI 요약

    # 새로운 React 공식 문서 사이트 **react.dev** 출시 요약

Dan Abramov와 Rachel Nabors가 작성한 공식 발표 글을 바탕으로, 새롭게 개편된 **react.dev**에 대한 핵심 내용을 요약합니다.

## 🌐 새로운 도메인과 홈페이지
* **react.dev** 도메인으로 새롭게 공식 사이트가 오픈되었으며, 기존의 `reactjs.org`는 자동으로 리다이렉트됩니다.
* 기존의 오래된 문서들은 **`legacy.reactjs.org`**에 아카이브되어 보존됩니다.
* 10주년을 맞이하는 React의 트렌드에 맞춰 홈페이지와 시작하기 가이드가 현대적인 **React 기반 프레임워크** 중심로 개편되었습니다.

## ⚛️ 함수형 컴포넌트와 Hooks 중심의 학습
* 기존 문서는 클래스 컴포넌트(Class Component) 기반이었으나, 새로운 문서는 처음부터 끝까지 **Hooks**와 **함수형 컴포넌트**를 기준으로 작성되었습니다.
* **Learn React** 섹션과 **API Reference**라는 두 가지 주요 핵심 섹션으로 나누어져 있습니다.

### 1. Learn React (단계별 학습 과정)
* 기초부터 고급 내용까지 스스로 학습할 수 있도록 챕터별로 구성되어 있습니다.
* **Describing the UI**, **Adding Interactivity**, **Managing State**, **Escape Hatches** 등의 주제를 다룹니다.
* 이해도를 높이기 위해 600개 이상의 인터랙티브 예제, 도전 과제(Challenges), 그리고 직관적인 다이어그램과 일러스트가 추가되었습니다.

### 2. API Reference (상세한 API 참조)
* `useState`, `<Suspense>`, `<input>` 등 모든 React API에 대한 전용 페이지가 제공됩니다.
* 각 API 페이지는 공식 규격을 설명하는 **Reference**와 실제 사용법을 보여주는 **Usage**로 나뉩니다.
* 아래는 API 참조 예시 중 하나인 카운터 컴포넌트 코드입니다.

```javascript
import { useState } from 'react';

export default function Counter() {
  const [count, setCount] = useState(0);

  function handleClick() {
    setCount(count + 1);
  }

  return (
    <button onClick={handleClick}>
      You pressed me {count} times
    </button>
  );
}
```

## 🚀 향후 계획 및 기대 효과
* 새로운 문서 출시를 통해 개발 과정에서 발견한 React의 버그나 설계상의 공백을 메울 수 있었습니다.
* 앞으로의 주요 개선 계획은 다음과 같습니다:
  * 모든 예제에 대한 **TypeScript** 버전 제공
  * 성능, 테스트, 접근성 가이드 업데이트
  * **React Server Components** 독립 문서화
  * 글로벌 커뮤니티와의 협력을 통한 번역 작업 진행
    