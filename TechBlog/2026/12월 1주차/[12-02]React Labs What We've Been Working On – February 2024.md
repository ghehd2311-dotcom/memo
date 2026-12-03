
    # React Labs: What We've Been Working On – February 2024

    링크:
    https://react.dev/blog/2024/02/15/react-labs-what-we-have-been-working-on-february-2024

    ## AI 요약

    ## React Labs: 2024년 2월 주요 업데이트 요약

본 글은 React 팀이 활발히 연구 및 개발 중인 프로젝트들의 진행 상황을 공유하는 **React Labs**의 2024년 2월 발표 내용입니다. 주요 업데이트 내용은 다음과 같습니다.

### 1. React Compiler (React 컴파일러)
* **React Compiler**는 더 이상 순수 연구 프로젝트가 아니며, 현재 프로덕션 환경의 `instagram.com`에 적용되어 작동하고 있습니다.
* 기존 React는 상태 변경 시 불필요한 렌더링을 막기 위해 `useMemo`, `useCallback`, `memo` 같은 **수동 메모이제이션(manual memoization)**을 사용해야 했으나, 이는 코드를 복잡하게 만들고 휴먼 에러를 유발했습니다.
* **React Compiler**는 자바스크립트 규칙과 React의 규칙(예: 컴포넌트의 순수성 유지, props/state 불변성)을 모델링하여, 개발자가 수동으로 최적화하지 않아도 UI의 필요한 부분만 **자동으로 리렌더링**하도록 설계되었습니다.
* 코드의 규칙 준수 여부를 확인하기 위해 **Strict Mode** 활성화 및 **ESLint plugin** 설정을 권장합니다.

### 2. Actions (액션)
* 클라이언트에서 서버로 데이터를 전송하기 위한 **Server Actions**에서 발전하여, 클라이언트 전용 애플리케이션의 데이터 처리까지 지원하는 **Actions** 개념으로 확장되었습니다.
* DOM 요소에 함수를 직접 전달하여 동기 및 비동기 작업을 처리할 수 있습니다.
```jsx
<form action={search}>
  <input name="query" />
  <button type="submit">Search</button>
</form>
```
* `useFormStatus`, `useActionState`, 그리고 낙관적 업데이트를 위한 **`useOptimistic`** 등의 훅을 제공하여 데이터 제출과 상태 관리를 간소화합니다.
* 클라이언트와 서버 환경 모두에서 일관된 프로그래밍 모델을 제공하는 것을 목표로 합니다.

### 3. React Canary와 차기 주요 버전 (React 19)
* **React Canary** 채널을 통해 커뮤니티와 함께 공개적으로 기능을 개발하고 검증해 왔습니다.
* Canary에 포함된 주요 기능들은 다음과 같습니다:
  * **Directives**: `"use client"`와 `"use server"`를 통해 클라이언트와 서버 환경의 분기점을 명시합니다.
  * **Document Metadata**: `<title>`, `<meta>`, `<link>` 등의 메타데이터 태그를 컴포넌트 트리 어디서나 렌더링할 수 있습니다.
  * **Asset Loading**: 스타일시트, 폰트 등의 리소스 로딩 주기를 `Suspense` 및 `preload`, `preinit` API와 통합했습니다.
  * **Actions**: 폼 및 데이터 전송을 위한 기능 세트.
* 위 기능들과 **Web Components** 지원 등 주요 개선사항들이 안정화 단계에 접어들면서, **React 19**가 다음 메이저 버전으로 출시될 예정입니다.

### 4. 기타 연구 중인 기능 (Activity)
* 기존 **"Offscreen"**이라는 명칭으로 연구되던 기능의 이름이 **"Activity"**로 변경되었습니다.
* 모달 뒤에 가려진 콘텐츠처럼 화면에는 보이지만 상호작용하지 않는(inactive) 상태 등을 명확히 반영하기 위한 변경이며, 현재는 보다 완성도 높은 기능 출시를 위해 우선순위가 잠시 조정된 상태입니다.
    