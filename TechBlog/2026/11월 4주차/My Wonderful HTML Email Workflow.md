
    # My Wonderful HTML Email Workflow

    링크:
    https://www.joshwcomeau.com/react/wonderful-emails-with-mjml-and-mdx/

    ## AI 요약

    # HTML 이메일 제작 시스템 구축 요약

기존의 **HTML 이메일** 작성은 CSS Grid나 Flexbox를 지원하지 않는 오래된 `<table>` 태그를 사용해야 하고 클라이언트별 호환성 문제도 복잡합니다. 저자는 이러한 문제를 해결하기 위해 **Next.js**, **MJML**, 그리고 **MDX**를 결합하여 블로그 포스트를 쓰듯 이메일을 작성할 수 있는 새로운 시스템을 구축했습니다.

---

## 주요 목표 및 해결 과제

새로운 시스템을 구축하면서 설정한 주요 목표는 다음과 같습니다:
- 모든 주요 이메일 클라이언트에서 완벽한 호환성 유지
- 수동으로 `<table>` 태그를 작성하지 않고 상위 레벨에서 추상화
- Markdown 유사 문법(MDX)을 사용해 문서 편집처럼 이메일 작성
- React 앱처럼 **커스텀 컴포넌트**를 재사용
- 고유 URL을 통한 웹 버전 자동 생성 및 "View on Web" 링크 삽입

---

## 핵심 기술 스택

### 1. MJML 도입
**MJML**은 이메일 클라이언트의 호환성 문제를 해결해주는 반응형 이메일 프레임워크입니다. 원시 HTML 대신 간결한 태그(`mj-section`, `mj-column`, `mj-text` 등)를 사용하여 코드를 작성하면, 클라이언트 친화적인 복잡한 HTML로 컴파일해 줍니다.

```html
<mjml>
  <mj-body width="500">
    <mj-section background-color="#EFEFEF">
      <mj-column>
        <mj-text font-size="20px">Hello World</mj-text>
      </mj-column>
    </mj-section>
  </mj-body>
</mjml>
```

### 2. React와 mjml-react 활용
Wix에서 개발한 **mjml-react** 라이브러리를 활용하면 React 환경에서 컴포넌트 기반으로 이메일을 작성할 수 있습니다. `render` 함수를 통해 React 코드를 MJML 문자열로 변환한 뒤, 이메일 안전한 HTML로 최종 컴파일합니다.

```javascript
import { render, Mjml, MjmlBody, MjmlSection, MjmlColumn, MjmlText } from 'mjml-react';

const { html, errors } = render(
  <Mjml>
    <MjmlBody width={500}>
      <MjmlSection backgroundColor="#EFEFEF">
        <MjmlColumn>
          <MjmlText fontSize="20px">Hello world!</MjmlText>
        </MjmlColumn>
      </MjmlSection>
    </MjmlBody>
  </Mjml>,
  { validationLevel: 'soft' }
);
```

### 3. MDX를 통한 작성 경험 개선
블로그 포스트 작성에 쓰이는 **MDX**(Markdown with components)를 이메일 작성에도 적용했습니다. `next-mdx-remote`를 사용하여 MDX 콘텐츠를 직렬화(serialize)하고, Markdown 태그(예: 단락 `<p>`)를 커스텀 컴포넌트(`<MjmlText>`)로 매핑하여 쾌적한 작성 환경을 제공합니다.

---

## API 엔드포인트 및 이메일 전송

- **동적 ID 로딩**: `/api/generate-email?id=001`과 같은 쿼리 파라미터를 사용하여 파일 시스템에서 특정 `001.mdx` 파일을 불러와 동적으로 HTML을 생성합니다.
- **ESP(이메일 서비스 제공업체) 연동**: ConvertKit 등의 ESP를 사용할 때, ESP 템플릿을 빈껍데기(`{{ message_content }}`) 상태로 두고, API에서 생성한 완전한 HTML 문서를 복사하여 붙여넣는 방식으로 복잡성을 해결했습니다.

---

## 결론

이메일 구조와 스타일링은 웹 개발과 달라 다소 복잡하지만, **MJML**, **React**, **MDX**를 파이프라인으로 엮어 블로그 포스트를 작성하는 것과 같은 훌륭한 작성 경험을 구현해낼 수 있습니다.
    