
    # Set up a React App With Typescript in 5 Minutes

    링크:
    https://codefrontend.com/set-up-react-app/

    ## AI 요약

    # Vite와 TypeScript로 5분 만에 React 앱 설정하기

이 가이드는 **Vite**를 사용하여 **React**와 **TypeScript** 환경을 갖춘 모던 프론트엔드 애플리케이션을 빠르게 구축하는 방법을 설명합니다.

## 1. React 앱 생성 방식의 비교
새로운 React 앱을 만드는 방법은 여러 가지가 있습니다.
- **create-react-app**: 빠르게 시작하는 표준적인 방법이었으나 현재는 노후화되었습니다.
- **React 프레임워크**: 자체 스타터 템플릿을 제공하지만, 불필요하게 무거울 수 있습니다.
- **스타터 킷(Starter-kits)**: 인기가 많지만 불필요한 보일러플레이트와 기능이 많아 미니멀한 시작에는 적합하지 않습니다.

**Vite**는 네이티브 ES 모듈을 사용하여 **매우 빠른 속도**를 자랑하며, 개발 서버(HMR 지원)와 빌드 툴체인을 제공하는 최적의 도구입니다.

---

## 2. Vite로 React + TypeScript 프로젝트 시작하기

터미널에서 아래 명령어를 실행하여 `my-first-app`이라는 이름의 프로젝트를 생성합니다.

```bash
npm create vite@latest my-first-app -- --template react-ts
```

생성된 폴더로 이동하여 의존성 패키지를 설치합니다.

```bash
cd my-first-app
npm install
```

---

## 3. 개발 환경 추가 설정

개발을 시작하기 전, 코드 품질과 형식을 위해 몇 가지 추가 설정을 진행합니다.

### 1) ESLint 설정
**ESLint**는 선언되지 않은 변수 등의 오류를 잡고, React 훅(`useEffect`, `useMemo`)의 의존성 배열 누락 같은 모범 사례를 강제하는 데 도움을 줍니다.

설치 명령어:
```bash
npm install -D eslint eslint-config-react-app
```

프로젝트 루트 폴더에 `.eslintrc` 파일을 생성하고 아래 코드를 추가합니다.
```json
{
"extends": "react-app"
}
```

### 2) Prettier 설정
**Prettier**는 코드 포맷을 자동으로 정리하여 협업 시 일관된 스타일을 유지하도록 돕습니다. IDE(예: VSCode) 확장 프로그램을 설치하고, 저장 시 자동 포맷팅 기능을 활성화합니다. 필요시 루트에 `.prettierrc` 파일을 생성해 규칙을 커스텀할 수 있습니다.

### 3) 불필요한 파일 정리
Vite 템플릿에 기본 포함된 데모 앱 파일을 정리하여 빈 상태로 시작합니다.
- `assets` 폴더 및 `App.css` 삭제
- `index.css` 내부 내용 비우기
- `App.tsx` 내부 내용 비우기

---

## 결론
현재 **Vite**는 프론트엔드 개발을 시작하는 가장 빠르고 쉬운 방법입니다. `create-react-app`과 달리 **ESLint**와 **Prettier**를 수동으로 설정해야 하지만, 그 과정이 매우 간단하며 필요에 따라 플러그인(`vite-plugin-svgr` 등)을 통해 기능을 확장할 수 있습니다.
    