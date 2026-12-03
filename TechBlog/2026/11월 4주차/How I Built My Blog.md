
    # How I Built My Blog

    링크:
    https://www.joshwcomeau.com/blog/how-i-built-my-blog/

    ## AI 요약

    ## 기술 블로그 구축 과정 및 아키텍처 요약

이 문서는 개발자 블로그를 구축할 때 사용하는 기술 스택과 아키텍처, 그리고 **MDX**를 활용한 커스텀 콘텐츠 제작 방법에 대한 핵심 내용을 요약합니다.

---

## 1. 기술 스택 (The Stack)

블로그는 최신 웹 개발 트렌드에 발맞추어 강력하고 유연한 도구들을 조합하여 구성되었습니다.

* **프레임워크**: **Next.js**를 사용하여 사전 렌더링(Static Site Generation) 방식으로 블로그 포스트를 미리 빌드합니다.
* **배포**: 최적화와 성능이 뛰어난 **Vercel** 플랫폼을 사용합니다.
* **스타일링**: 별도의 CSS 프레임워크 없이 **styled-components**를 활용해 처음부터 직접 작성합니다.
* **애니메이션**: 주로 **React Spring**을 사용하며, 최근에는 **Framer Motion**도 도입하고 있습니다.
* **데이터베이스**: **MongoDB**를 활용해 조회수 및 좋아요(Like) 같은 백엔드 영구 데이터를 관리합니다.

---

## 2.핵심 비밀 재료: MDX

이 블로그의 가장 중요한 핵심은 **MDX**입니다. MDX는 일반 마크다운(Markdown)을 확장하여 문서 내에서 커스텀 **React 컴포넌트**를 자유롭게 임포트하고 사용할 수 있게 해줍니다.

* **장점**: 
  * 단순한 텍스트 서식을 넘어서 차트, 인터랙티브 위젯, 애니메이션 시연 도구 등 복잡한 요소를 포스트 안에 직접 삽입할 수 있습니다.
  * 마크다운의 데이터 특성을 활용해 메타데이터를 추출하고, 홈페이지에 최신 글이나 인기 글 목록을 쉽게 렌더링할 수 있습니다.
* **사용 도구**: 
  * Next.js 환경에서는 여러 MDX 도구 중 **next-mdx-remote**를 주로 활용하여 번들 사이즈를 최적화합니다.

---

## 3. 메타데이터와 인덱스 페이지

블로그 포스트의 제목, 요약, 발행일 등의 정보는 **frontmatter**를 통해 문서 상단에 키-값 형태로 정의합니다.

* Next.js의 빌드 타임 메서드인 `getStaticProps`를 사용하여 로컬 파일 시스템의 `.mdx` 파일들을 읽어옵니다.
* `gray-matter` 패키지로 frontmatter를 파싱하고, 최신순 또는 조회수(MongoDB 연동) 기준으로 정렬하여 메인 페이지의 인덱스 목록을 구성합니다.

```javascript
export async function getStaticProps() {
  const newestContent = await getLatestContent({ limit: 20 });
  const popularContent = await getPopularContent({ limit: 10 });
  return {
    props: { newestContent, popularContent },
  };
}
```

---

## 4. 백엔드 기능 및 빌드 도우미

정적 사이트의 한계를 보완하기 위해 **Next.js API Routes**(또는 Route Handlers)를 적극 활용합니다.

* **조회수 및 좋아요**: 페이지 로드 시 조회수를 증가시키고, 사용자의 IP 주소를 해싱하여 중복을 방지한 좋아요 기능을 구현합니다.
* **빌드 스크립트 (`build-helpers`)**: Gatsby에서 Next.js로 마이그레이션하면서 RSS 피드, 사이트맵, Open Graph 이미지 생성 등을 직접 Node 스크립트로 구현했습니다.

```json
"scripts": {
  "build:rss": "babel-node ./build-helpers/generate-rss-feed.js",
  "build:sitemap": "babel-node ./build-helpers/generate-sitemap.js",
  "prebuild": "yarn build:sitemap && yarn build:rss",
  "build": "next build"
}
```

---

## 5. 컴포넌트 구조 및 디자인 팁

* **컴포넌트 관리**: 전역 컴포넌트는 `src/components` 아래에 각각 개별 디렉토리(`index.js`, 컴포넌트 파일, 헬퍼 등)로 구조화하여 관리합니다. 특정 포스트에서만 쓰이는 일회성 컴포넌트는 `src/post-helpers`에 분리합니다.
* **디자인 접근법**: 
  * 디자인을 처음부터 새로 만들기보다는 Dribbble 같은 사이트에서 레퍼런스를 참고하여 레이아웃, 컬러, 타이포그래피를 조합하는 방식을 활용합니다.
  * 작업 후 하루 이틀 정도 거리를 두고 객관적으로 평가하는 과정을 거칩니다.
    