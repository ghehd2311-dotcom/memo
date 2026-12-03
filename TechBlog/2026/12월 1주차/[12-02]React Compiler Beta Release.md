
    # React Compiler Beta Release

    링크:
    https://react.dev/blog/2024/10/21/react-compiler-beta-release

    ## AI 요약

    ## React Compiler 베타 버전 출시 주요 내용 요약

React 팀은 2024년 10월 21일, **React Compiler Beta** 버전을 공식 발표했습니다. 이번 릴리스는 개발자들이 자동 메모이제이션(Automatic Memoization) 기능을 미리 체험하고 피드백을 제공할 수 있도록 지원하기 위해 공개되었습니다.

### 🚀 주요 업데이트 및 특징

- **React 17+ 하위 호환성 지원**: 선택적 패키지인 `react-compiler-runtime`을 통해 **React 17** 및 **React 18** 환경에서도 컴파일러를 사용할 수 있습니다.
- **ESLint 플러그인 권장**: 컴파일러를 당장 도입하지 않더라도, **Rules of React** 위반을 사전에 감지하기 위해 **ESLint 플러그인**(`eslint-plugin-react-compiler`)을 먼저 사용할 것을 강력히 권장합니다.
- **라이브러리 지원**: 라이브러리 메인테이너들이 직접 코드를 컴파일하여 npm에 배포함으로써, 사용자들이 별도의 설정 없이도 자동 메모이제이션 혜택을 누릴 수 있게 되었습니다.
- **React Compiler Working Group 전면 개방**: 커뮤니티의 점진적인 채택을 돕기 위해 기존 초대 전용이었던 워킹 그룹을 모든 사람에게 개방합니다.

### 📦 설치 방법 (Beta)

React Compiler Beta 및 관련 ESLint 플러그인은 npm 또는 Yarn을 통해 설치할 수 있습니다.

```bash
# npm을 사용하는 경우
npm install -D babel-plugin-react-compiler@beta eslint-plugin-react-compiler@beta

# Yarn을 사용하는 경우
yarn add -D babel-plugin-react-compiler@beta eslint-plugin-react-compiler@beta
```

ESLint 플러그인만 별도로 설치하여 사용할 수도 있습니다.

```bash
# 린터만 단독 설치하는 경우 (npm)
npm install -D eslint-plugin-react-compiler@beta
```

### 📈 Meta에서의 적용 성과

Meta(페이스북)는 Quest Store, Instagram에 이어 **Facebook**, **Threads** 등 주요 웹 애플리케이션에 **React Compiler**를 성공적으로 배포했습니다. 
- 수많은 컴포넌트로 이루어진 대규모 모노레포 환경에서도 코드 수정은 최소화되면서 유의미한 **성능 향상**을 이루어냈습니다.
- 데이터 분석 결과, 수동 메모이제이션(Manual Memoization)은 전체 React Pull Request의 약 8%에 불과했으며 작성 시간도 31~46% 더 소요되는 것으로 나타났습니다. **React Compiler**는 이러한 인지적 부담을 줄이고 기본적으로 모든 코드가 최적화되도록 돕습니다.

### 🗺️ 정식 출시(Stable) 로드맵

1. **Experimental (완료)**: React Conf 2024에서 초기 사용자 피드백을 위해 공개
2. **Public Beta (현재)**: 광범위한 커뮤니티 피드백을 위해 공개됨
3. **Release Candidate (RC) (예정)**: 규칙을 준수하는 대다수의 앱과 라이브러리에서 문제없이 동작할 때 출시
4. **General Availability (Stable)**: 최종 피드백 수렴 후 정식 버전 출시 (모든 앱과 라이브러리에 컴파일러 및 ESLint 플러그인 도입 강력 권장)

정식 출시 이후에도 지속적인 최적화와 새로운 기능 추가, 그리고 **React IDE 확장 프로그램** 프로토타입 연구 등이 진행될 예정입니다.
    