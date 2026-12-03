
    # React Labs: View Transitions, Activity, and more

    링크:
    https://react.dev/blog/2025/04/23/react-labs-view-transitions-activity-and-more

    ## AI 요약

    ## React Labs 최신 소식 요약 (2025년 4월)

React 팀은 **React Labs** 블로그 포스트를 통해 현재 활발히 연구 및 개발 중인 실험적 기능과 향후 계획을 공개했습니다. 이번 발표의 핵심 내용은 **View Transitions**와 **Activity**의 실험적 버전 공개, 그리고 현재 개발 중인 다양한 기능들입니다.

---

## 1. 새로운 실험적 기능 (`react@experimental`)

현재 `react@experimental` 및 `react-dom@experimental` 버전을 통해 다음 기능들을 테스트해 볼 수 있습니다.

### 🟩 View Transitions (`<ViewTransition>`)
모던 브라우저의 `startViewTransition` API를 기반으로, UI 전환 애니메이션을 선언적으로 쉽게 적용할 수 있는 컴포넌트입니다.
- **애니메이션 대상 지정**: `<ViewTransition>`으로 요소를 감싸서 지정합니다.
- **트리거 (언제 애니메이션할 것인가)**: `startTransition`, `useDeferredValue`, `<Suspense>` 등을 통해 실행됩니다.
- **주요 기능**: 페이지 전환 애니메이션, 공유 요소(Shared Element) 전환, 전환 원인(`addTransitionType`)에 따른 커스텀 애니메이션, 그리고 리스트 재정렬 애니메이션 등을 지원합니다.

```jsx
// ViewTransition 사용 예시
<ViewTransition>
  {url === '/' ? <Home /> : <Details />}
</ViewTransition>
```

### 🟧 Activity (`<Activity>`)
UI의 일부를 시각적으로 숨기거나 우선순위를 낮추면서도 상태를 보존할 수 있는 새로운 컴포넌트입니다. 언마운트하거나 CSS로 숨기는 것보다 성능 비용이 적습니다.
- **상태 보존**: 사용자가 페이지를 이동했다가 돌아와도 이전 상태(입력 폼에 입력한 텍스트 등)가 유지됩니다.
- **사전 렌더링(Pre-rendering)**: 숨겨진 상태로 미리 렌더링하여 데이터 로딩을 미리 수행할 수 있습니다.
- **SSR 최적화**: `mode="hidden"`인 콘텐츠는 SSR 응답에서 제외하고 클라이언트 렌더링을 스케줄링합니다.

```jsx
// Activity 사용 예시
<Activity mode={isVisible ? 'visible' : 'hidden'}>
  <Page />
</Activity>
```

---

## 2. 현재 개발 중인 주요 기능들

React 팀은 커뮤니티의 혼란을 줄이기 위해 구체적인 API 대신 해결하고자 하는 문제 위주로 개발 중인 기능들을 공유했습니다.

* **React Performance Tracks**: 브라우저 API를 활용하여 React 앱의 성능 정보를 커스텀 트랙으로 제공하는 프로파일러 기능입니다.
* **자동 Effect 의존성 (Automatic Effect Dependencies)**: **React Compiler**를 활용하여 `useEffect`의 의존성 배열을 자동으로 추론하고 삽입하는 기능입니다. 이를 통해 컴포넌트 생명주기가 아닌 Effect의 동기화 관점에 집중할 수 있게 돕습니다.
* **Compiler IDE Extension**: React Compiler의 정적 분석을 바탕으로 IDE에서 직접 규칙 위반 진단, 최적화 여부, 자동 삽입된 Effect 의존성 등을 보여주는 LSP 기반 확장 프로그램입니다.
* **Fragment Refs**: 단일 요소가 아닌 여러 DOM 요소 그룹을 참조할 수 있도록 Fragment에 ref를 지원하는 연구입니다.
* **제스처 애니메이션 (Gesture Animations)**: 스와이프나 스크롤 등 연속적이고 완료되지 않을 수 있는 제스처 입력을 View Transitions에서 지원하기 위한 연구입니다.
* **Concurrent Stores**: `use` API를 활용하여 외부 스토어(Store)를 동시성(Concurrent) 기능과 매끄럽게 연동하기 위한 새로운 프리미티브 연구입니다.
    