
    # The Quest for the Perfect Dark Mode

    링크:
    https://www.joshwcomeau.com/react/dark-mode/

    ## AI 요약

    ## **다크 모드(Dark Mode)** 구현의 핵심과 도전 과제

정적 생성 사이트나 SSR(Server-Side Rendering) 프레임워크(예: **Next.js**, **Gatsby**)에서 **다크 모드**를 구현하는 것은 겉보기보다 훨씬 까다롭습니다. 가장 큰 이유는 서버에서 HTML이 미리 생성되기 때문에 사용자가 페이지를 열기 전까지는 사용자의 테마 선호도(`localStorage` 또는 OS 설정)를 알 수 없기 때문입니다. 이로 인해 첫 화면에서 깜빡임 현상(**Flicker**)이 발생할 수 있습니다.

---

## 주요 요구사항

완벽한 다크 모드 구현을 위해 충족해야 하는 조건들은 다음과 같습니다:
- 사용자가 토글을 클릭해 **Light 모드**와 **Dark 모드**를 전환할 수 있어야 합니다.
- 사용자의 선호도가 저장되어(`localStorage`) 재방문 시 유지되어야 합니다.
- 운영체제 설정(`prefers-color-scheme`)을 기본값으로 따르되, 설정이 없다면 기본값은 **Light 모드**로 지정합니다.
- 첫 로딩 시 잘못된 테마로 인한 **화면 깜빡임**이 없어야 합니다.
- 토글 버튼이 잘못된 초기 상태를 노출하지 않아야 합니다.

---

## 해결 방법: CSS 변수와 인라인 스크립트 활용

이 문제를 해결하기 위한 핵심 전략은 **CSS 변수(CSS Variables)**와 컴파일 타임에 HTML에 주입하는 차단용 스크립트`<script>`를 조합하는 것입니다.

### 1. 초기 테마 스크립트 주입 (`gatsby-ssr.js`)
Gatsby의 빌드 타임 라이프사이클인 `onRenderBody`를 활용해 본문 콘텐츠보다 먼저 실행되는 `<script>` 태그를 삽입합니다. 이 스크립트는 브라우저에서 실행되어 로컬 스토리지와 미디어 쿼리를 확인한 뒤 즉시 **CSS 변수**를 업데이트합니다.

```javascript
const MagicScriptTag = () => {
  const codeToRunOnClient = `
    (function() {
      function getInitialColorMode() {
        const persistedColorPreference = window.localStorage.getItem('color-mode');
        if (typeof persistedColorPreference === 'string') {
          return persistedColorPreference;
        }
        const mql = window.matchMedia('(prefers-color-scheme: dark)');
        if (typeof mql.matches === 'boolean') {
          return mql.matches ? 'dark' : 'light';
        }
        return 'light';
      }
      const colorMode = getInitialColorMode();
      const root = document.documentElement;
      root.style.setProperty('--initial-color-mode', colorMode);
    })()
  `;
  return <script dangerouslySetInnerHTML={{ __html: codeToRunOnClient }} />;
};

export const onRenderBody = ({ setPreBodyComponents }) => {
  setPreBodyComponents(<MagicScriptTag />);
};
```

### 2. React 상태 관리 (`ThemeContext`)
초기 렌더링 시에는 서버 환경이므로 `undefined`로 상태를 초기화한 후, 클라이언트에서 하이드레이션(Hydration)된 직후 `useEffect`를 통해 DOM에 설정된 `--initial-color-mode` 값을 읽어옵니다.

```javascript
export const ThemeProvider = ({ children }) => {
  const [colorMode, rawSetColorMode] = React.useState(undefined);

  React.useEffect(() => {
    const root = window.document.documentElement;
    const initialColorValue = root.style.getPropertyValue('--initial-color-mode');
    rawSetColorMode(initialColorValue);
  }, []);

  const setColorMode = (value) => {
    rawSetColorMode(value);
    localStorage.setItem('color-mode', value);
    // CSS 변수 업데이트 로직 추가
  };

  return (
    <ThemeContext.Provider value={{ colorMode, setColorMode }}>
      {children}
    </ThemeContext.Provider>
  );
};
```

---

## 추가 최적화 및 팁

- **동적 반복(Iteration) 처리:** 개별 `setProperty`를 수동으로 작성하는 대신, `Object.entries(COLORS)`를 활용해 디자인 토큰을 동적으로 생성하면 유지보수가 편리합니다.
- **JavaScript 비활성화 대응:** JS가 꺼진 환경을 위해 `gatsby-ssr.js`의 `setHeadComponents`를 통해 기본 `<style>` 태그를 주입할 수 있습니다.
- **토글 버튼 처리:** 컴파일 타임에는 `colorMode`가 `undefined`이므로, 토글 컴포넌트가 잘못된 체크박스 상태를 보여주지 않도록 값이 로드될 때까지 렌더링을 지연(`return null;`)시키는 것이 좋습니다.
    