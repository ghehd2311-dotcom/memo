
    # React Labs: What We've Been Working On – June 2022

    링크:
    https://react.dev/blog/2022/06/15/react-labs-what-we-have-been-working-on-june-2022

    ## AI 요약

    # React Labs: 2022년 6월 진행 상황 요약

React 팀은 **React 18** 출시 경험을 바탕으로, 커뮤니티와 투명하게 소통하기 위해 현재 연구 및 개발 중인 프로젝트들을 정기적으로 공유하고자 합니다. 이는 명확한 출시 일정이 정해진 로드맵이 아니며, 현재 고민하고 있는 문제 영역과 배운 점을 나누기 위한 목적을 가집니다.

---

## 주요 프로젝트 및 연구 내용

### 1. 서버 컴포넌트 (Server Components, RSC)
* **비동기 모델 채택**: 기존의 포크된 I/O 라이브러리(`react-fetch`) 아이디어를 폐기하고, 더 나은 호환성을 위해 **`async/await`** 모델을 채택했습니다.
* **생태계 통합**: Vercel 및 Shopify와 협력하여 Webpack과 Vite 전반에서 일관된 의미(Semantics)를 갖도록 번들러 지원을 통합하고 있으며, 이는 안정 버전(Stable) 도달을 위한 주요 과제입니다.

### 2. 자산 로딩 (Asset Loading)
* 스크립트, 스타일, 폰트, 이미지 같은 외부 자산을 모든 React 환경에서 중복 없이 로드하고 사전 로드(Preload)할 수 있는 API를 연구 중입니다.
* **Suspense 통합**: 스트리밍과 동시성 렌더링(Concurrent Rendering)을 차단하지 않으면서, 자산이 로드될 때까지 화면 출력을 지연시켜 레이아웃 시프트(`popcorning` 현상)를 방지하는 기능을 개발하고 있습니다.

### 3. 정적 서버 렌더링 최적화 (Static Server Rendering Optimizations)
* 캐시 가능한 페이지를 위한 SSG, ISR 외에도 컴파일 및 정적 패스를 활용하여 동적 **SSR(Server Side Rendering)**의 성능을 최적화하는 방법을 탐색 중입니다.

### 4. React 최적화 컴파일러 (React Optimizing Compiler)
* **React Forget**의 컴파일러 아키텍처를 재작성하여 신뢰성과 성능을 높였습니다.
* 로컬 변이(Local mutations) 같은 복잡한 패턴을 분석·메모이제이션하며, 수동 `useMemo`나 `useCallback`을 대체하는 컴파일러 출력을 실시간으로 확인할 수 있는 **플레이그라운드**도 함께 제공될 예정입니다.

### 5. 오프스크린 (Offscreen)
* UI를 시각적으로 숨기면서도 콘텐츠의 우선순위를 낮추어 백그라운드에서 렌더링을 지연시킬 수 있는 저수준(Low-level) 기능입니다.
* 이를 통해 다음과 같은 고수준 패턴을 구현할 수 있습니다.
  * 즉각적인 화면 전환 (**Instant transitions**)
  * 재사용 가능한 상태 유지 (**Reusable state**)
  * 가상화된 리스트 렌더링 최적화 (**Virtualized list rendering**)
  * 백그라운드 콘텐츠 관리 (**Backgrounded content**)

### 6. 트랜지션 추적 (Transition Tracing)
* 기존의 `Interaction Tracing API`의 결함을 보완하는 새로운 버전인 **Transition Tracing**을 개발 중입니다.
* 개발자가 특정 상호작용(버튼 클릭, 초기 로드, 페이지 이동 등)을 추적하여 성능 저하의 근본 원인을 파악할 수 있도록 돕습니다.

### 7. 새로운 React 문서 (New React Docs)
* 새 공식 문서 웹사이트(`react.dev`) 완성 작업을 활발히 진행 중입니다.
* Hooks를 먼저 가르치며, 인터랙티브 예제와 다이어그램을 포함하고 있습니다. 효과(Effects) 동기화 관련 내용을 다루고 있으며, 이와 관련해 **`useEvent` RFC** 등 새로운 프리미티브 연구도 병행하고 있습니다.
    