
    # Technical SEO Basics for React Developers

    링크:
    https://codefrontend.com/introduction-to-seo-for-react-developers/

    ## AI 요약

    ## React 개발자를 위한 테크니컬 SEO 가이드

웹 개발자, 특히 **React 개발자**가 검색엔진 최적화(SEO)를 고려하는 것은 Google 등 검색엔진을 통한 트래픽 확보를 위해 매우 중요합니다. 웹사이트 런칭 전 반드시 확인해야 할 **12가지 테크니컬 SEO 체크리스트**는 다음과 같습니다.

### 1. 타이틀과 설명(Title & Description) 추가
* 검색 결과에 처음 노출되는 요소로, 클릭률(CTR)과 순위에 직접적인 영향을 줍니다.
* HTML의 `<head>` 태그 내에 아래와 같이 추가합니다.

```html
<head>
  <title>페이지 제목</title>
  <meta name="description" content="페이지 설명">
</head>
```
* **권장 사항**: 타이틀은 60자 내외(최대 75자), 설명은 160자 미만으로 작성합니다. 페이지별 커스텀은 `react-helmet` 라이브러리를 활용할 수 있습니다.

### 2. 오픈 그래프(Open Graph) 메타 태그 추가
* 소셜 미디어(페이스북, 트위터, 링크드인 등)에 링크 공유 시 미리보기 형태를 결정합니다.
* `<head>` 태그 내에 `property="og:<property>"` 형태로 설정합니다 (`og:title`, `og:type`, `og:image`, `og:url`).

### 3. 구조화된 데이터 마크업(Structured Data) 적용
* 레시피, 리뷰, 쇼핑몰 등의 상세 정보(가격, 평점 등)를 검색엔진에 전달합니다.
* `<script type="application/ld+json">` 형식으로 감싸며, `react-helmet` 등을 통해 동적으로 생성할 수 있습니다.

### 4. 사이트맵(Sitemap) 및 Robots.txt 설정
* **Robots.txt**: 검색엔진 크롤러가 접근하지 말아야 할 관리자 페이지 등의 리소스를 차단합니다.
* **Sitemap**: 크롤링할 URL 목록과 우선순위를 제공하며, XML 형식(`lastmod` 메타데이터 포함)을 주로 사용합니다.

### 5. 뛰어난 성능(Performance) 확보
* **페이지 로드 속도**는 Google이 선호하는 핵심 요소입니다.
* 코드 분할(Code-splitting), 빌드 시 이미지 최적화 및 런타임 지연 로딩, 서버 사이드 렌더링 등을 활용합니다. Next.js 같은 프레임워크를 사용하면 기본적으로 많은 성능 최적화가 제공됩니다.

### 6. 서버 사이드 렌더링(SSR) 도입
* 단일 페이지 애플리케이션(SPA)은 초기 빈 HTML을 보내므로 검색엔진 크롤링에 불리합니다.
* 콘텐츠 중심 웹사이트라면 서버에서 미리 렌더링(`Pre-render`)하고 클라이언트에서 하이드레이션하는 **Next.js**, **Remix**, **Astro** 등의 프레임워크 사용을 권장합니다.

### 7. 올바른 파일 형식 및 이미지 사용
* 용량이 큰 PNG 대신 **JPEG, WEBP, SVG** 같은 최적화된 포맷을 사용합니다.
* SVG는 JSX에 직접 넣는 것보다 `<img>` 태그를 사용하는 것이 비동기 로딩 및 성능 면에서 유리합니다. 화면 크기에 맞는 반응형 이미지를 위해 `srcset`과 `sizes` 속성을 활용합니다.

### 8. 코드 난독화 및 압축(Minification)
* 공백을 제거하고 짧은 이름으로 대체하여 코드 크기를 줄입니다. Vite, Parcel, Next.js 등의 현대적인 빌드 도구를 사용하면 자동 처리됩니다.

### 9. 웹 접근성(Accessibility) 준수
* 모바일 기기와 스크린 리더 사용자를 위한 접근성은 검색엔진의 콘텐츠 이해도 높여줍니다.
* `<img>` 태그의 `alt` 속성, 버튼의 `aria-label`, 적절한 `<a>` 태그 사용 등이 이에 해당합니다.

### 10. 올바른 콘텐츠 구조(Content Structure)
* `<div>` 남용을 피하고 `<article>`, `<nav>`, `<p>` 같은 **시멘틱 태그**를 사용합니다.
* 제목 태그(`<h1>`, `<h2>` 등)는 순서에 맞게 계층적으로 사용해야 검색엔진이 콘텐츠 의미를 잘 파악할 수 있습니다.

### 11. 올바른 URL 구조(URL Structure)
* 짧고 명확하며, 주요 **핵심 키워드**를 포함하는 직관적인 URL을 구성합니다.
* 중복 페이지는 캐노니컬(Canonical) 링크를 설정하고, 모든 페이지가 루트 URL에서 트리 구조로 접근 가능해야 합니다.

### 12. HTTPS 사용
* 보안이 취약한 사이트는 Google 검색 순위에서 불이익을 받습니다.
* 사용자 데이터 수집이 필수적인 React 앱에서는 **HTTPS** 적용이 필수적이며, Cloudflare 등을 통해 무료로 인증서와 캐싱을 관리할 수 있습니다.
    