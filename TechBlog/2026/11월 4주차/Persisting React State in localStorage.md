
    # Persisting React State in localStorage

    링크:
    https://www.joshwcomeau.com/react/persisting-react-state-in-localstorage/

    ## AI 요약

    ## React에서 새로고침 후에도 상태를 유지하는 **`useStickyState`** 커스텀 훅 만들기

이 튜토리얼은 웹 애플리케이션에서 사용자의 입력값이나 설정(예: 캘린더 보기 방식, 폼 컨트롤 등)을 새로고침 후에도 유지(`sticky`)할 수 있도록 도와주는 **커스텀 React 훅(Custom Hook)**의 구현 방법을 다룹니다.

### 1. **`useStickyState`** 훅의 개념
일반적인 `useState`는 페이지를 새로고침하면 상태가 초기화됩니다. 사용자가 선호하는 설정(예: 달력의 주간/월간 뷰 선택 등)을 기억하기 위해 **`localStorage`**를 활용하여 상태를 유지하는 **`useStickyState`** 훅을 만들 수 있습니다.

### 2. 커스텀 훅 코드 구현
아래는 `localStorage`와 연동하여 상태를 유지하는 **`useStickyState`** 훅의 전체 코드입니다.

```javascript
import React from 'react';

function useStickyState(defaultValue, name) {
  const [value, setValue] = React.useState(() => {
    // SSR 환경(Next.js 등) 및 localStorage 지원 여부 확인
    if (typeof window === 'undefined' || !window.localStorage) {
      return defaultValue;
    }
    const persistedValue = window.localStorage.getItem(name);
    return persistedValue !== null
      ? JSON.parse(persistedValue)
      : defaultValue;
  });

  React.useEffect(() => {
    window.localStorage.setItem(name, JSON.stringify(value));
  }, [name, value]);

  return [value, setValue];
}
```

### 3. 실전 적용 예시
기존에 일반 `useState`를 사용하던 컴포넌트에서 훅 이름만 교체하여 간단하게 적용할 수 있습니다.

**기존 방식 (`useState`):**
```javascript
const CalendarView = () => {
  const [mode, setMode] = React.useState('day');
  return (
    <select onChange={ev => setMode(ev.target.value)}>
      <option value="day">Day</option>
      <option value="week">Week</option>
      <option value="month">Month</option>
    </select>
  );
};
```

**적용 방식 (`useStickyState`):**
```javascript
const CalendarView = () => {
  // 두 번째 인자로 localStorage에 저장될 고유한 key(name)를 전달합니다.
  const [mode, setMode] = useStickyState('day', 'calendar-view');
  
  return (
    <select value={mode} onChange={ev => setMode(ev.target.value)}>
      <option value="day">Day</option>
      <option value="week">Week</option>
      <option value="month">Month</option>
    </select>
  );
};
```

### 4. 동작 원리

* **지연 초기화 (Lazy Initialization):**  
  `useState`에 값을 직접 전달하는 대신 **함수**를 전달하여, 컴포넌트가 처음 렌더링될 때 단 한 번만 `localStorage`에서 값을 읽어오도록 최적화했습니다. 저장된 값이 없다면 기본값(`defaultValue`)을 사용합니다.
* **`localStorage` 동기화:**  
  `useEffect` 훅을 사용하여 상태(`value`)가 변경될 때마다 자동으로 `localStorage`의 값을 최신 상태로 업데이트(`setItem`)합니다.

### 요약
이처럼 커스텀 훅을 활용하면 반복되는 로직을 추상화하여 코드의 재사용성을 높이고, 사용자에게 일관되고 편리한 경험을 제공할 수 있습니다.
    