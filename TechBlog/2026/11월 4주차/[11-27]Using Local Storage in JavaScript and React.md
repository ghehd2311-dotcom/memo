
    # Using Local Storage in JavaScript and React

    링크:
    https://codefrontend.com/local-storage-javascript-react/

    ## AI 요약

    # JavaScript와 React에서의 **Local Storage** 사용법 요약

브라우저에서 데이터를 영구적으로 저장(`persist`)하는 가장 간단한 방법인 **Local Storage API**에 대한 핵심 내용입니다.

## 1. 자바스크립트의 **Local Storage**
브라우저에서 **`localStorage`** 객체를 통해 접근할 수 있는 간단한 **키-값(key-value)** 데이터 저장소입니다. 모든 모던 브라우저에서 동기식 API로 제공되며, 출처(Origin: 호스트명과 포트)별로 데이터가 격리됩니다.

제공하는 4가지 핵심 함수:
- **`setItem(key, value)`**: 키에 문자열 값을 할당합니다.
- **`getItem(key)`**: 키에 할당된 값을 가져옵니다.
- **`removeItem(key)`**: 특정 키의 값을 삭제합니다.
- **`clear()`**: 저장소의 모든 값을 삭제합니다.

> 💡 **팁**: 브라우저의 개발자 도구(`Application` 탭)를 통해 저장된 값을 쉽게 확인할 수 있습니다.

---

## 2. React에서의 **Local Storage** 활용
React에서는 바닐라 자바스크립트를 그대로 사용할 수도 있지만, 컴포넌트의 상태를 유지하기 위해 **커스텀 훅(Custom Hook)**을 만들어 동기화하는 것이 유용합니다.

아래는 컴포넌트 상태를 **Local Storage**와 동기화하는 `useStoredState` 훅의 사용 예시입니다:

```tsx
import * as React from 'react';
import useStoredState from './useStoredState';

export default function App() {
  // Local Storage에 저장되며 일반 상태처럼 사용
  const [items, setItems] = useStoredState('items', ['item1', 'item2']);

  const handleAddClick = () => {
    setItems((items) => [...items, `item${items.length + 1}`]);
  };

  return (
    <div>
      <ul>
        {items.map((item) => (
          <li key={item}>{item}</li>
        ))}
      </ul>
      <button onClick={handleAddClick}>Add</button>
    </div>
  );
}
```

---

## 3. TypeScript에서의 **Local Storage**
기본 `localStorage` 프로퍼티는 타입 지원이 완벽하지 않습니다. 따라서 값의 자동 직렬화(Serialization)와 파싱(Parsing)을 처리하는 **커스텀 래퍼(Wrapper)** 유틸리티를 만들어 사용하는 것이 좋습니다.

```typescript
// 래퍼를 통해 파싱 과정 없이 타입과 함께 안전하게 사용 가능
const value = storage.get<{ name: string, surname: string }>('userInfo');
```

---

## 결론
**Local Storage**는 프론트엔드 전용 앱에서 백엔드 서버의 필요성을 종종 없애줄 정도로 브라우저에 데이터를 저장하는 가장 쉬운 방법입니다. 자바스크립트에서는 기본 API를 사용하고, React와 TypeScript 환경에서는 **커스텀 훅**과 **타입 래퍼 유틸리티**를 구축하여 선언적이고 안전하게 활용할 수 있습니다.
    