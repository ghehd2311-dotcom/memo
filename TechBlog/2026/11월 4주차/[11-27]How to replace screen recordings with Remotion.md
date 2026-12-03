
    # How to replace screen recordings with Remotion

    링크:
    https://blog.logrocket.com/remotion-screen-recordings/

    ## AI 요약

    ## Remotion을 활용한 프로덕트 데모 영상 자동화 요약

이 문서는 **Next.js**로 개발한 외환 포지션 크기 계산기 앱을 바탕으로, 전통적인 화면 녹화(Screen Recording) 방식 대신 **Remotion**을 활용해 코드로 비디오를 제작하는 과정을 다루고 있습니다.

### ## Remotion이란 무엇인가?
**Remotion**은 **React**를 사용하여 비디오를 프로그래밍 방식으로 제작할 수 있는 프레임워크입니다. JSX를 작성하고, Headless Chrome과 FFmpeg를 통해 실제 PNG와 MP4 파일로 렌더링합니다.

React 개발자라면 핵심 API 3가지만 익히면 쉽게 사용할 수 있습니다:
- **`useCurrentFrame()`**: 현재 프레임 번호(시간의 흐름)를 반환합니다.
- **`interpolate(frame, inputRange, outputRange)`**: 프레임 숫자를 애니메이션 값으로 매핑합니다.
- **`<Sequence from={60} durationInFrames={150}>`**: 시간 창을 기준으로 컴포넌트의 등장 시점을 조율합니다.

---

### ## Remotion 빌드 및 구현 과정

1. **컴포넌트 어댑테이션 (Adaptation)**:
   Remotion 환경에서는 `useState`, `useEffect`, `localStorage` 등의 브라우저 API나 Next.js 전용 라우터 사용이 불가합니다. 따라서 기존 앱 컴포넌트를 **순수 컴포넌트(Pure Component)**로 수정하여 props로 데이터를 읽도록 변경해야 합니다. (약 15분 소요)
2. **목 데이터(Mock Data) 활용**:
   실제 앱 구동 화면 대신 정밀하게 제어된 목 데이터를 주입하여 영상을 생성합니다.
3. **액션 타임라인 훅 (`useActionTimeline`)**:
   마우스 클릭 대신 "특정 프레임에 특정 필드를 채운다"는 식의 결정론적이고 재사용 가능한 인터랙션 스크립트를 작성합니다.

저자는 이를 바탕으로 총 4가지 컴포지션을 제작했습니다:
- **Feature Walkthrough**: 단계별 계산기 입력 및 결과 카드 페이드인 애니메이션
- **Changelog Recap**: JSON 데이터 기반 월간 변경 사항 애니메이션 카드 생성
- **Bug Fix Comparison**: 모바일 뷰포트 레이아웃 수정 전후의 동기화된 비교 화면
- **AI Power Rankings**: Remotion의 AI 에이전트 연동 기능을 활용해 자연어 프롬프트만으로 7분 만에 생성한 AI 모델 순위 영상

---

### ## AI 에이전트 연동 (Agent Skills)
2026년 1월에 출시된 Remotion Agent Skills를 활용하면, AI 코딩 에이전트(예: Claude Code)에 자연어로 프롬프트를 입력하여 복잡한 애니메이션 코드를 자동 생성할 수 있습니다. 
- 복잡한 다중 장면 연출이나 브랜드 가이드라인 준수가 엄격한 경우가 아니라면, 데이터 중심의 컴포지션 생성 속도가 수동 작업보다 훨씬 빠릅니다.

---

### ## Remotion vs 화면 녹화: ROI 분석

초기 설정 비용(약 85분 소요)은 발생하지만, 반복적인 콘텐츠 제작에 있어 **Remotion**이 압도적인 효율을 자랑합니다.

| 영상 제작 횟수 | Remotion 소요 시간 | 화면 녹화 소요 시간 | 승자 |
| :--- | :--- | :--- | :--- |
| **첫 번째 영상** | 약 35분 (설정+코드+렌더링) | 약 20분 (녹화+편집+내보내기) | 화면 녹화 |
| **두 번째 영상** | 약 15분 (새 컴포지션+렌더링) | 약 45분 (녹화+동기화+편집) | **Remotion (3배 빠름)** |
| **다섯 번째 영상 (데이터 변경)**| 약 10분 | 약 30분 (전체 재녹화) | **Remotion (3배 빠름)** |

- **Remotion 도입 기준**: *"이 영상을 나중에 다시 제작해야 하는가?"* 그렇다면 코드로 관리되는 **Remotion**을 선택하는 것이 UI 변경 시 유지보수 측면에서 유리합니다.
- **화면 녹화 유지 기준**: 일회성 내부 데모, 실시간 외부 서비스 연동(OAuth 등)이 필요한 경우.

```bash
# Remotion 렌더링 명령어 예시
npx remotion render remotion/index.ts feature-walkthrough output/feature-walkthrough.mp4
```
    