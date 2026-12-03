
    # React Compiler v1.0

    링크:
    https://react.dev/blog/2025/10/07/react-compiler-1

    ## AI 요약

    # React Compiler v1.0 출시 요약

React 팀은 **React Compiler 1.0**의 첫 번째 안정 버전(Stable Release) 출시를 발표했습니다. 이 컴파일러는 코드 재작성 없이 컴포넌트와 훅을 자동으로 최적화해 주는 빌드 타임 도구입니다.

## 🚀 주요 특징 및 성능
- **자동 메모이제이션**: 수동 메모이제이션(`useMemo`, `useCallback`)으로는 불가능한 조건부 반환 이후의 코드까지 세밀하게 최적화합니다.
- **프로덕션 검증 완료**: Meta Quest Store 등의 주요 앱에서 초기 로드 및 페이지 간 이동 속도가 최대 **12%** 향상되었으며, 특정 상호작용은 **2.5배 이상** 빨라졌습니다.
- **하위 호환성**: React 17 이상 버전과 호환되며, React 19가 아니더라도 최소 타겟을 설정하여 사용할 수 있습니다.

## 🛠️ 설치 및 사용 방법
프로젝트에 컴파일러를 추가하려면 패키지 매니저에 맞춰 아래 명령어를 실행합니다.

```bash
# npm
npm install --save-dev --save-exact babel-plugin-react-compiler@latest

# pnpm
pnpm add --save-dev --save-exact babel-plugin-react-compiler@latest

# yarn
yarn add --dev --exact babel-plugin-react-compiler@latest
```

새로운 앱의 경우 **Expo**(SDK 54 이상), **Vite**, **Next.js** 환경에서 기본적으로 컴파일러가 활성화되거나 템플릿을 통해 쉽게 적용할 수 있습니다.

## 🔍 린트 규칙 및 `useMemo` 활용
- **컴파일러 기반 린트**: `eslint-plugin-react-hooks@latest`를 통해 React 규칙 위반을 감지하는 진단 기능을 제공합니다.
- **`useMemo`/`useCallback`의 역할**: 대부분의 경우 컴파일러가 자동 처리하지만, 효과(Effect)의 의존성 관리 등 세밀한 제어가 필요한 탈출구(Escape Hatch)로서 기존 훅을 계속 활용할 수 있습니다.
    