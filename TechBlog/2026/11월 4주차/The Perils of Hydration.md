
    # The Perils of Hydration

    링크:
    https://www.joshwcomeau.com/react/the-perils-of-rehydration/

    ## AI 요약

    ## 서버 사이드 렌더링(SSR) 환경에서의 React 하이드레이션 오류와 해결 방법

이 글은 **서버 사이드 렌더링(SSR)** 및 정적 사이트 생성(SSG) 프레임워크(예: Gatsby, Next.js)를 사용할 때 개발자가 겪는 **하이드레이션(Hydration)** 문제와 그 해결책을 다룹니다.

---

## 1. 문제의 원인: 잘못된 접근 방식
개발 환경에서는 정상적으로 동작하던 컴포넌트가 프로덕션(배포) 환경에서 깨지는 현상이 발생할 수 있습니다. 이는 보통 `window` 객체의 존재 여부를 확인하여 서버와 클라이언트의 렌더링 결과를 다르게 처리할 때 발생합니다.

```javascript
function Navigation() {
  if (typeof window === 'undefined') {
    return null; // 서버에서는 렌더링 안 함
  }
  const user = getUser();
  if (user) {
    return <AuthenticatedNav user={user} />;
  }
  return <nav><a href="/login">Login</a></nav>;
}
```

이 코드는 서버(컴파일 타임)와 클라이언트의 초기 HTML 구조를 일치시키지 못해 **하이드레이션 오류**를 일으킵니다. React는 하이드레이션 과정에서 DOM이 변경되지 않을 것이라 가정하고 빠르게 병합을 시도하므로, 서버가 생성한 HTML과 클라이언트가 예상하는 DOM이 다르면 UI가 깨지게 됩니다.

---

## 2. 해결 방법: 2패스 렌더링 (Two-pass Rendering)
시리얼 상자에 유통기한을 나중에 찍어 (스탬프처럼) 채우는 것과 같이, **2패스 렌더링** 개념을 적용하여 이 문제를 해결할 수 있습니다.

1. **첫 번째 패스 (빌드/서버 렌더링)**: 모든 사용자에게 공통적인 정적 콘텐츠만 먼저 렌더링합니다.
2. **두 번째 패스 (마운트 이후)**: 클라이언트에서 컴포넌트가 마운트된 후, 동적 상태를 반영하여 다시 렌더링합니다.

이를 구현하기 위해 `useEffect`와 `useState`를 활용해 컴포넌트가 클라이언트에 마운트되었는지 여부를 추적합니다.

```javascript
function Navigation() {
  const [hasMounted, setHasMounted] = React.useState(false);

  React.useEffect(() => {
    setHasMounted(true);
  }, []);

  // 마운트되기 전(서버 및 초기 하이드레이션 시점)에는 null 반환
  if (!hasMounted) {
    return null;
  }

  const user = getUser();
  if (user) {
    return <AuthenticatedNav user={user} />;
  }
  return <nav><a href="/login">Login</a></nav>;
}
```

---

## 3. 재사용 가능한 추상화 (`ClientOnly` 컴포넌트 및 커스텀 훅)
동일한 로직을 반복해서 작성하는 것을 피하기 위해 `<ClientOnly>` 컴포넌트나 커스텀 훅(`useHasMounted`)으로 추상화할 수 있습니다.

### 커스텀 훅 예시
```javascript
function useHasMounted() {
  const [hasMounted, setHasMounted] = React.useState(false);

  React.useEffect(() => {
    setHasMounted(true);
  }, []);

  return hasMounted;
}
```

### ClientOnly 컴포넌트 예시
```javascript
function ClientOnly({ children, ...delegated }) {
  const hasMounted = useHasMounted();

  if (!hasMounted) {
    return null;
  }

  return (
    <div {...delegated}>
      {children}
    </div>
  );
}
```

---

## 4. 핵심 요약
- **서버 사이드 렌더링(SSR)**과 **클라이언트 하이드레이션**의 동작 원리를 이해해야 합니다.
- 서버와 클라이언트의 초기 렌더링 결과가 다르면 **하이드레이션 불일치(Hydration Mismatch)** 문제가 발생합니다.
- `useEffect`를 활용한 **2패스 렌더링** 기법을 통해 동적 데이터를 안전하게 처리할 수 있습니다.
    