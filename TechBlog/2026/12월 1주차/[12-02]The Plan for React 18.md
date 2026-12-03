
    # The Plan for React 18

    링크:
    https://react.dev/blog/2021/06/08/the-plan-for-react-18

    ## AI 요약

    ## React 18 출시 계획 요약

React 팀이 발표한 **React 18** 주요 업데이트 내용과 출시 계획에 대한 요약입니다. 이번 버전은 주로 서드파티 라이브러리 메인테이너들을 대상으로 하며, 점진적인 도입을 목표로 하고 있습니다.

---

### 1. React 18의 주요 특징
* **자동 배치(Automatic Batching)**: 기본적으로 성능을 향상시키는 기능 제공
* **새로운 API (`startTransition`)**: 상태 전환을 부드럽게 처리할 수 있는 API 도입
* **스트리밍 서버 렌더러**: `React.lazy`를 기본 지원하는 새로운 서버 렌더링 기능
* **동시성 렌더링(Concurrent Rendering)**: 
  * React가 UI의 여러 버전을 동시에 준비할 수 있게 해주는 옵트인(opt-in) 메커니즘입니다.
  * 기존의 강제적인 "Concurrent Mode" 방식에서 변경되어, 새로운 기능을 사용하는 업데이트에만 동시성이 활성화되므로 **코드 전면 수정 없이 점진적 도입**이 가능합니다.

---

### 2. 점진적 도입 전략 (Gradual Adoption)
* **Breaking Changes 최소화**: 컴포넌트 동작에 큰 파괴적 변화가 없어 최소한의 수정으로 업그레이드가 가능합니다.
* 많은 사용자들이 대형 React 버전 업그레이드와 비슷한 수준의 노력으로 하루 만에 업그레이드를 마칠 수 있을 것으로 예상됩니다.

---

### 3. React 18 워킹 그룹 (Working Group)
* 커뮤니티의 원활한 생태계 적응을 위해 전문가, 개발자, 라이브러리 제작자 등으로 구성된 **React 18 Working Group**을 신설했습니다.
* **GitHub Discussions**를 통해 운영되며, 누구나 토론 내용을 읽을 수 있습니다. (초기에는 생산성을 위해 초대된 멤버만 스레드 작성 및 댓글 참여 가능)

---

### 4. React 18 Alpha 체험 방법
* 현재 알파 버전은 npm을 통해 `@alpha` 태그로 배포되고 있습니다.
* 다음 명령어를 통해 최신 알파 버전을 테스트해 볼 수 있습니다 (단, 프로덕션 환경에는 권장하지 않음):

```bash
npm install react@alpha react-dom@alpha
```

---

### 5. 예상 출시 일정
정확한 날짜는 정해지지 않았으나, 피드백과 반복 과정을 거쳐 수개월이 소요될 예정입니다.
* **Library Alpha**: 오늘부터 이용 가능
* **Public Beta**: 최소 수개월 후
* **Release Candidate (RC)**: Beta 이후 최소 수주 후
* **General Availability (GA, 정식 출시)**: RC 이후 최소 수주 후
    