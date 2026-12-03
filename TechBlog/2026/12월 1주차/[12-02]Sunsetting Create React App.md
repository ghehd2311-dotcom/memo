
    # Sunsetting Create React App

    링크:
    https://react.dev/blog/2025/02/14/sunsetting-create-react-app

    ## AI 요약

    ## # Create React App(CRA) 지원 중단(Sunsetting) 요약

React 팀은 **Create React App(CRA)**의 공식적인 **지원 중단(Deprecation)**을 선언했습니다. 앞으로 새로운 프로젝트는 **프레임워크(Framework)**를 사용하거나 **Vite, Parcel, Rsbuild** 같은 빌드 도구를 사용할 것을 권장합니다.

---

## # CRA 지원 중단 배경

2016년 출시된 **Create React App**은 복잡한 도구 설정 없이 리액트 앱을 쉽게 구축할 수 있도록 도우며 큰 인기를 끌었습니다. 그러나 다음과 같은 한계로 인해 더 이상 프로덕션용 앱 개발에 적합하지 않게 되었습니다.

- **유지보수 부재**: 현재 CRA에는 활성화된 메인테이너가 없습니다.
- **프로덕션 앱의 한계**: 실제 서비스 구축에 필요한 라우팅, 데이터 페칭, 코드 분할 등의 기능이 기본 포함되어 있지 않아 개발자가 직접 복잡한 설정을 구현해야 합니다.

---

## # 마이그레이션 가이드

기존 CRA 앱이나 신규 앱은 아래의 대안으로 마이그레이션해야 합니다.

### 1. 프레임워크로 마이그레이션 (권장)
최신 리액트 개발은 라우팅, 데이터 페칭, 렌더링 최적화가 통합된 **프레임워크** 사용을 권장합니다.
- **추천 프레임워크**: Next.js, React Router, Expo 등
- 라우팅이 필요한 대부분의 앱은 프레임워크를 사용하는 것이 유리합니다.

### 2. 빌드 도구로 마이그레이션
독특한 제약이 있거나 직접 프레임워크를 구축하려는 경우 아래의 **빌드 도구**를 활용할 수 있습니다.
- **추천 빌드 도구**: Vite, Parcel, Rsbuild

```bash
# Vite를 활용한 예시 설정 등 빌드 도구별 마이그레이션 문서 제공
```

---

## # 빌드 도구의 한계와 프레임워크가 필요한 이유

단순 빌드 도구만 사용할 경우 개발자가 직접 해결해야 하는 문제들이 많아 복잡성이 증가합니다.

1. **라우팅 (Routing)**
   - CRA는 자체 라우팅을 지원하지 않아 `useState`로 상태를 관리하면 URL 공유가 불가능합니다.
   - 해결책으로 **React Router** 같은 라이브러리를 도입해야 합니다.
   ```javascript
   // React Router 활용 예시
   import { RouterProvider, createBrowserRouter } from 'react-router';
   const router = createBrowserRouter([
     { path: '/', element: <Home /> },
     { path: '/dashboard', element: <Dashboard /> }
   ]);
   ```

2. **데이터 페칭 (Data Fetching)**
   - 컴포넌트 렌더링 후 데이터를 불러오면 **네트워크 워터폴(Network Waterfalls)** 현상이 발생할 수 있습니다.
   - 라우터 로더(Loader) 패턴이나 TanStack Query 등을 활용해 병렬로 데이터를 가져와야 성능이 향상됩니다.

3. **코드 분할 (Code Splitting)**
   - 전체 코드가 하나의 번들 파일로 묶이면 로딩 속도가 느려집니다.
   - 라우터와 연동된 지연 로딩(Lazy loading)을 통해 필요한 코드만 다운로드하도록 최적화해야 합니다.

---

## # 프레임워크 및 서버 렌더링의 이점

- **다양한 렌더링 전략**: 클라이언트 사이드 렌더링(CSR)뿐만 아니라 **정적 사이트 생성(SSG)**, **서버 사이드 렌더링(SSR)**을 페이지별로 선택하여 **FCP(First Contentful Paint)** 등 성능을 극대화할 수 있습니다.
- **React Server Components (RSC)**: 라우팅과 데이터 페칭을 서버로 이동시키고 자바스크립트 번들 크기를 줄여 최적의 로딩 시퀀스를 제공합니다.
    