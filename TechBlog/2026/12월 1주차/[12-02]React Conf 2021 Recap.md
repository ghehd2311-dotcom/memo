
    # React Conf 2021 Recap

    링크:
    https://react.dev/blog/2021/12/17/react-conf-2021-recap

    ## AI 요약

    # React Conf 2021 요약

2021년 12월 17일, Jesslyn Tannady와 Rick Hanlon이 작성한 **React Conf 2021** 행사의 주요 내용 요약입니다. 올해 컨퍼런스는 최초로 온라인에서 무료로 개최되었으며, 8개 언어로 번역되어 전 세계 5만 명 이상이 등록하고 6만 회 이상의 조회수를 기록했습니다.

## 주요 발표 내용

### 1. **React 18**과 동시성 기능 (Concurrent Features)
* **React 18**은 주요 breaking changes 없이 오랜 기간 기다려온 concurrent renderer와 **Suspense** 업데이트를 제공합니다.
* 기존의 'Concurrent Mode' 개념은 사라지고, 점진적으로 도입 가능한 **동시성 기능(concurrent features)** 형태로 제공됩니다.

### 2. 개발자를 위한 **React 18** 시작하기
현재 **React 18 RC** 버전이 공개되었으며, 패키지 설치 및 새로운 `createRoot` API를 통해 테스트할 수 있습니다.

```bash
npm install react@rc react-dom@rc
```

```javascript
// 변경 전
const container = document.getElementById('root');
ReactDOM.render(<App />, container);

// 변경 후
const container = document.getElementById('root');
const root = ReactDOM.createRoot(container);
root.render(<App/>);
```

### 3. **Suspense**를 활용한 스트리밍 서버 렌더링
* 서버에서 HTML을 생성하여 사용자에게 스트리밍하는 성능이 향상되었습니다.
* **Suspense**를 사용해 앱을 독립된 단위로 쪼개어 차단 없이 스트리밍할 수 있으므로 사용자가 콘텐츠를 더 빨리 확인하고 상호작용할 수 있습니다.

### 4. 생태계 및 도구 (Tooling)
* **React Working Group**: 전문가 및 라이브러리 메인이너들과 협력하여 점진적 도입 전략과 `useId`, `useSyncExternalStore`, `useInsertionEffect` 등의 새 API를 정제했습니다.
* **React DevTools & Timeline Profiler**: 디버깅을 돕기 위해 새로 결성된 팀과 타임라인 프로파일러를 발표했습니다.
* **자동 메모이제이션 컴파일러(Auto-memoizing compiler)**: React Labs의 미래 연구 방향으로 소개되었습니다.
* **React Docs**: 새로운 공식 문서 사이트(`react.dev`)에 대한 투자와 발표가 진행되었습니다.

이 외에도 Relay, React Native, PyTorch 팀과 커뮤니티 연사들의 다양한 접근성, 도구, 서버 컴포넌트 관련 발표가 진행되었으며, 성공적으로 행사를 마칠 수 있도록 도움을 준 모든 기여자들과 참가자들에게 감사를 전하며 행사가 마무리되었습니다.
    