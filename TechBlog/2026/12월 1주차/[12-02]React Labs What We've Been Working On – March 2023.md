
    # React Labs: What We've Been Working On – March 2023

    링크:
    https://react.dev/blog/2023/03/22/react-labs-what-we-have-been-working-on-march-2023

    ## AI 요약

    # React Labs: 2023년 3월 주요 연구 및 개발 업데이트 요약

본 문서는 2023년 3월 React 팀이 발표한 **React Labs** 포스트의 핵심 내용을 요약한 것입니다. 현재 활발히 연구 및 개발 중인 주요 프로젝트들의 진행 상황을 다루고 있습니다.

## 1. React Server Components (RSC)
**React Server Components**는 서버와 클라이언트의 장점을 결합한 새로운 애플리케이션 아키텍처입니다.
- **주요 특징**: 서버 컴포넌트는 미리 실행되어 JavaScript 번들에서 제외되며, 빌드 타임이나 서버에서 직접 데이터 레이어에 접근할 수 있습니다.
- **데이터 페칭 및 뮤테이션**: `async / await`가 서버 컴포넌트의 데이터 페칭 표준 방식으로 도입되었으며, `use` 훅을 통해 클라이언트에서도 Promise를 처리할 수 있게 됩니다. 또한, **Server Actions**를 통해 클라이언트에서 서버로 데이터를 전송하고 데이터베이스 뮤테이션을 실행할 수 있습니다.
- **생태계**: Next.js App Router 등에 적용되었으며, 번들러 개발자들과 협력하여 RSC 기본 지원을 강화하고 있습니다.

## 2. Asset Loading (에셋 로딩)
기존에는 데이터와 코드가 로드될 때 **Suspense**를 사용했지만, 스타일시트, 폰트, 이미지 등은 독립적으로 로드되어 UI 점프 현상이 발생할 수 있었습니다.
- React 팀은 **Suspense**를 에셋(스타일시트, 폰트, 이미지)의 로딩 라이프사이클과 완전히 통합하여, 콘텐츠가 완전히 준비되었을 때 렌더링되도록 개선 중입니다.

## 3. Document Metadata (문서 메타데이터)
`<title>`, `<meta>`, `<link>` 등의 메타데이터 태그를 컴포넌트 트리 내 어디서나 선언할 수 있는 내장 기능을 개발 중입니다.
- 기존의 서드파티 라이브러리나 서버 렌더링 방식의 한계(예: 스트리밍 서버 렌더링 지연 등)를 극복하고, 클라이언트 사이드 코드, SSR, RSC 등 모든 환경에서 동일하게 작동하도록 지원할 예정입니다.

## 4. React Optimizing Compiler (React Forget)
자동 메모이제이션 컴파일러인 **React Forget**은 **자동 반응성(Automatic Reactivity) 컴파일러**로 재정의되고 있습니다.
- **목표**: 객체의 참조(Identity)가 바뀔 때가 아니라, 실제 **의미론적 값(Semantic value)**이 변경될 때만 컴포넌트가 리렌더링되도록 최적화합니다.
- 현재 Meta 내부의 일부 프로덕션 환경에서 사용 중이며, 검증을 마친 후 오픈소스화할 예정입니다.
- 컴파일 코어는 Babel과 분리되어 있으며, 점진적으로 전체 JavaScript 언어 지원을 확대하고 있습니다.

## 5. Offscreen Rendering (오프스크린 렌더링)
성능 저하 없이 백그라운드에서 화면을 렌더링할 수 있는 **Offscreen Rendering** API입니다.
- **활용 사례**: 라우터의 백그라운드 미리 렌더링, 탭 전환 시 상태 유지, 가상화된 리스트 최적화, 모달 팝업 실행 시 백그라운드 모드 전환 등.
- 컴포넌트의 가시성을 토글하더라도 내부 상태(`state`)와 `useEffect` 등의 라이프사이클이 안전하게 유지됩니다. 현재 React Native(Android/iOS) 환경에서 실험적 테스트를 진행 중입니다.

## 6. Transition Tracing
**Transition Tracing API**는 React Transition의 속도가 느려지는 시점을 감지하고 원인을 조사할 수 있는 성능 측정 도구입니다.
- 초기 디자인과 RFC 작성이 완료되었으며, 향후 Next.js App Router와 같은 라우터 성능 측정에 유용하게 활용될 예정입니다. 현재는 프로젝트가 일시 중단된 상태입니다.

---

### 관련 명령어 및 코드 예시 참고
서버 컴포넌트에서 `async / await`를 사용하는 기본적인 패턴의 예시는 다음과 같습니다:

```jsx
// Server Component 예시
async function MyServerComponent() {
  const data = await fetchDataFromDB();
  
  return (
    <div>
      <h1>{data.title}</h1>
      <ClientComponent data={data.items} />
    </div>
  );
}
```
    