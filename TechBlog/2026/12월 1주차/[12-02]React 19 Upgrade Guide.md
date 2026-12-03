
    # React 19 Upgrade Guide

    링크:
    https://react.dev/blog/2024/04/25/react-19-upgrade-guide

    ## AI 요약

    # React 19 업그레이드 가이드 요약

이 문서는 **React 19**로 업그레이드하는 과정에서 알아야 할 설치 방법, 주요 **Breaking Changes(파괴적 변경 사항)**, 그리고 **TypeScript** 관련 변경 사항을 요약한 가이드입니다.

---

## 1. 설치 방법 (Installing)

최신 버전의 **React**, **React DOM**, 그리고 **TypeScript** 타입 정의를 설치하려면 아래 명령어를 사용합니다.

```bash
# npm을 사용할 경우
npm install --save-exact react@^19.0.0 react-dom@^19.0.0
npm install --save-exact @types/react@^19.0.0 @types/react-dom@^19.0.0

# Yarn을 사용할 경우
yarn add --exact react@^19.0.0 react-dom@^19.0.0
yarn add --exact @types/react@^19.0.0 @types/react-dom@^19.0.0
```

또한, 코드를 자동으로 변환해주는 **Codemod**를 활용하면 업그레이드 과정을 더욱 원활하게 진행할 수 있습니다.

---

## 2. 주요 Breaking Changes 및 변경 사항

### 렌더링 중 발생한 에러 처리 방식 변경
- 렌더링 중에 발생한 에러가 더 이상 재적용(re-thrown)되지 않고 중복 로그를 줄이도록 개선되었습니다.
- 커스텀 에러 처리를 위해 `createRoot` 및 `hydrateRoot`에 **`onUncaughtError`**와 **`onCaughtError`** 옵션이 추가되었습니다.

```javascript
const root = createRoot(container, {
  onUncaughtError: (error, errorInfo) => {
    // 에러 리포트 로깅
  },
  onCaughtError: (error, errorInfo) => {
    // 에러 리포트 로깅
  }
});
```

### 제거된 주요 API
- **PropTypes 및 defaultProps**: 함수 컴포넌트의 `propTypes` 체크가 제거되었으며, `defaultProps` 대신 **ES6 기본 매개변수(default parameters)** 사용이 권장됩니다.
- **Legacy Context**: `contextTypes`와 `getChildContext`가 제거되었으며, 새로운 `contextType` API로 마이그레이션해야 합니다.
- **String Refs**: 문자열 형태의 ref가 제거되었으며, **ref 콜백**이나 **`useRef`**를 사용해야 합니다.
- **ReactDOM API 변경**: 기존의 `ReactDOM.render`, `ReactDOM.hydrate`, `unmountComponentAtNode`, `ReactDOM.findDOMNode` 등이 제거되었으며 각각 `createRoot`, `hydrateRoot`, `root.unmount()`, DOM ref로 대체되었습니다.
- **UMD 빌드 제거**: UMD 빌드 대신 `esm.sh`와 같은 **ESM 기반 CDN** 사용이 권장됩니다.

### Strict Mode 및 Suspense 개선
- **Strict Mode**: 개발 환경에서 두 번째 렌더링 시 `useMemo`와 `useCallback`이 첫 번째 렌더링의 메모이제이션된 결과를 재사용합니다.
- **Suspense**: 컴포넌트가 중단(suspend)될 때 형제 트리 전체를 기다리지 않고 가장 가까운 Suspense 경계의 폴백(fallback)을 즉시 커밋하여 더 빠르게 표시됩니다.

---

## 3. TypeScript 관련 주요 변경 사항

### `useRef`의 변경
- **`useRef`에 인자(Argument)가 필수로 요구**되도록 변경되었습니다.
- 모든 ref가 가변(mutable) 상태가 되었으며, `MutableRefObject`는 단일 **`RefObject`** 타입으로 대체되었습니다.

```typescript
// 필수 인자가 없어 에러 발생
useRef(); 

// 정상 동작
useRef(undefined);
```

### JSX 네임스페이스 변경
- 전역 `JSX` 네임스페이스 대신 **`React.JSX`**를 사용하여 다른 UI 라이브러리 간의 타입 충돌을 방지합니다. 모듈 augmentation 시 `declare module` 감싸기가 필요합니다.

```typescript
// global.d.ts 예시
declare module "react" {
  namespace JSX {
    interface IntrinsicElements {
      "my-element": { myElementProps: string };
    }
  }
}
```

### `useReducer` 타입 추론 개선
- 더 나은 타입 추론을 위해 `useReducer`에 수동으로 전체 reducer 타입을 전달하기보다, **타입 인자를 전달하지 않거나 함수 파라미터에 직접 어노테이션을 작성**하는 것이 새로운 모범 사례(Best Practice)가 되었습니다.

```typescript
// 변경 전
useReducer<React.Reducer<State, Action>>(reducer)

// 변경 후 (권장)
useReducer(reducer)
```
    