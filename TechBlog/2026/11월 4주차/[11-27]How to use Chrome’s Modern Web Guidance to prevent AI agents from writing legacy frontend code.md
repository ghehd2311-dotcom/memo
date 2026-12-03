
    # How to use Chrome’s Modern Web Guidance to prevent AI agents from writing legacy frontend code

    링크:
    https://blog.logrocket.com/chromes-modern-web-guidance-prevent-ai-coding-agents/

    ## AI 요약

    ## AI 코딩 에이전트의 한계와 **Modern Web Guidance**

AI 코딩 에이전트는 유용하지만, 학습 데이터의 한계로 인해 모던 프론트엔드 문제를 해결할 때 자바스크립트 라이브러리나 레거시 패턴을 과도하게 사용하는 **레거시 의존성 문제**를 가지고 있습니다. 웹 플랫폼은 빠르게 발전하지만 모델의 지식은 제한되어 있기 때문입니다.

Chrome 팀이 개발한 **Modern Web Guidance**는 최신 웹 표준, 브라우저 호환성 데이터, 모범 사례를 AI 코딩 워크플로우에 직접 주입하여 에이전트가 코드를 작성하기 전에 최신 플랫폼 기능을 검색하고 활용할 수 있도록 돕는 솔루션입니다.

---

## 주요 기능 및 적용 영역

**Modern Web Guidance**는 프론트엔드 개발의 다양한 영역에서 에이전트의 의사결정을 돕습니다.

- **사용자 경험(UX):** 뷰 트랜지션, 애니메이션, 스크롤 기반 효과
- **CSS 레이아웃:** 컨테이너 쿼리, 서브그리드, **CSS Anchor Positioning**, oklch 색상 공간
- **성능:** INP 진단, **`scheduler.yield()`**를 활용한 비동기 작업 분할
- **폼 및 UI:** 네이티브 `<dialog>` 요소, Popover API
- **접근성 및 보안:** 포커스 관리, 시맨틱 HTML, CSP 및 안전한 기본값

---

## 설치 및 설정 방법

CLI를 통해 프로젝트별 또는 전역(Global)으로 설치할 수 있습니다.

```bash
# 최신 버전 설치
npx modern-web-guidance@latest install

# 가이드 검색 및 조회 예시
npx modern-web-guidance@latest search "animate a dialog modal backdrop"
npx modern-web-guidance@latest retrieve "animate-to-from-top-layer"
```

또한 프로젝트의 브라우저 지원 목표를 명시(`AGENTS.md` 또는 `CLAUDE.md` 파일 활용)하여 에이전트가 최신 API를 적극적으로 활용할지, 폴리필이나 폴백을 포함할지 제어할 수 있습니다.

```markdown
# Browser support target
This project's Baseline target is Baseline 2024.
Prefer native browser APIs when they meet this target.
```

---

## 실습 비교: Task Manager 앱 구축

동일한 프롬프트로 작업 관리자 앱을 구축했을 때, 일반 에이전트와 **Modern Web Guidance**가 적용된 에이전트 간에는 큰 차이가 있었습니다.

| 기능 영역 | 가이드 미적용 (taskmanager1) | 가이드 적용 (taskmanager2) |
| :--- | :--- | :--- |
| **모달 애니메이션** | 커스텀 자바스크립트 상태 및 `setTimeout` 타이머 활용 | 네이티브 **`<dialog>`**와 모던 CSS 애니메이션 활용 |
| **태스크 카드** | 뷰포트 너비 기반의 미디어 쿼리 사용 | **CSS Container Queries**를 활용한 컨테이너 적응형 레이아웃 |
| **검색 필터링** | `useMemo`를 사용한 동기식 필터링 (메인 스레드 차단 가능) | **`scheduler.yield()`**를 이용한 작업 청크 분할로 UI 반응성 유지 |
| **도움말 툴팁** | 외부 플로팅 UI 라이브러리 의존성 추가 | **CSS Anchor Positioning** 활용 |

---

## 결론 및 핵심 요약

- **Modern Web Guidance**는 에이전트가 불필요한 의존성을 추가하는 대신 **"브라우저가 이미 이 기능을 지원하는가?"**를 먼저 고민하게 만듭니다.
- 네이티브 API가 항상 라이브러리를 대체할 수는 없지만, 에이전트가 더 나은 기술적 트레이드오프를 하도록 돕습니다.
- AI 생성 코드를 배포하기 전에는 반드시 **브라우저 지원 대상, 폴백 전략, 접근성 및 성능 요구사항**을 검토해야 합니다.
    