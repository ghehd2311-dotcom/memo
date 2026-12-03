
    # CSS in React Server Components

    링크:
    https://www.joshwcomeau.com/react/css-in-rsc/

    ## AI 요약

    ## 1. React Server Components(RSC)와 CSS-in-JS의 호환성 문제

Next.js 13.4에서 안정화된 **React Server Components (RSC)**는 서버에서만 실행되어 자바스크립트 번들에 포함되지 않는 새로운 컴포넌트 패러다임입니다. 이로 인해 서버와 클라이언트 모두에서 실행되도록 설계된 기존의 **styled-components**나 Emotion 같은 **CSS-in-JS** 라이브러리와의 근본적인 호환성 문제가 발생했습니다.

- **문제점**: CSS-in-JS는 내부적으로 `useContext`와 같은 클라이언트 라이프사이클 훅에 의존하며 브라우저 환경을 가정하지만, RSC는 브라우저를 거치지 않습니다. 따라서 styled-components를 사용하는 컴포넌트는 모두 **Client Component**(`use client`)로 지정해야 하는 제약이 생겼습니다.
- **SSR과의 차이**: 전통적인 **SSR(Server Side Rendering)**은 초기 HTML을 서버에서 생성한 뒤 클라이언트에서 하이드레이션(Hydration)을 수행하지만, RSC는 서버 전용 컴포넌트를 분리하여 성능을 최적화하는 더 진화된 개념입니다.

---

## 2. 제로 런타임(Zero-Runtime) CSS-in-JS 대안 라이브러리

런타임에 스타일을 주입하는 방식의 한계를 극복하기 위해, 컴파일 타임에 스타일을 추출하는 **제로 런타임** 혹은 **빌드 타임 CSS-in-JS** 대안들이 주목받고 있습니다.

### 주요 라이브러리 비교
- **Linaria**: 2017년에 만들어진 라이브러리로, 빌드 시점에 styled-components 문법을 **CSS Modules**로 변환해 줍니다.
- **Panda CSS**: Chakra UI 팀이 개발했으며, Tailwind 스타일의 유틸리티 클래스로 컴파일합니다. 단, 컴포넌트 간 상호 참조(Cross-referencing)가 어렵다는 단점이 있습니다.
- **Pigment CSS**: Material UI 팀에서 공개한 라이브러리로, Linaria처럼 CSS Modules를 활용하며 높은 확장성과 DX(개발자 경험)를 제공합니다. Material UI의 차세대 버전에서 지원될 예정입니다.
- **기타 프로젝트**: `next-yak`, `Kuma UI`, `Parcel macros` 등이 생태계에서 대안으로 실험되고 있습니다.

---

## 3. 실무에서의 조언과 마이그레이션 결론

최신 기술에 대한 **FOMO(소외될 것 같은 두려움)**로 인해 무리하게 마이그레이션을 진행할 필요는 없습니다.

```javascript
// 기존 Pages Router + styled-components 조합도 
// 성능과 사용자 경험 측면에서 여전히 훌륭한 선택일 수 있습니다.
```

- **TTI(Time To Interactive)** 개선이 절실한 대규모 애플리케이션이 아니라면, 기존의 방식을 유지하는 것이 더 현명할 수 있습니다.
- 저자가 직접 블로그를 Next.js App Router와 Linaria 조합으로 마이그레이션해본 결과, 예상과 달리 초기 요청 속도가 느려지는 등 성능이 오히려 저하되는 경험을 하기도 했습니다.
- 애플리케이션의 성능에 만족하고 있다면, 굳이 서둘러 최신 기술로 마이그레이션할 필요는 없으며 생태계가 성숙해지기를 기다리는 것이 좋습니다.
    