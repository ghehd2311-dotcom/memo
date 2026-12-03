
    # Claude Code Skills, MCP, Hooks를 팀 표준으로 묶어보기

    링크:
    https://blog.bespinglobal.com/post/bundling-claude-code-skills-mcp-hooks-into-team-standards/?utm_source=rss&utm_medium=rss&utm_campaign=bundling-claude-code-skills-mcp-hooks-into-team-standards

    ## AI 요약

    ## Claude Code를 활용한 팀 단위 AI 코딩 표준 워크플로우 설계 요약

AI 플랫폼 엔지니어링팀 손재홍 작성 데이터를 바탕으로, 개인 생산성 중심의 Claude Code 사용을 넘어 **팀 단위 표준화 워크플로우**를 구축하기 위한 핵심 내용을 요약합니다.

### 1. 팀 단위 표준화의 필요성
AI 도구를 개인이 혼자 사용하면 빠른 수정과 문서 정리에 유용하지만, 팀 단위에서는 프롬프트 방식의 차이, 실행 방법 중복 설명, MCP server 혼선, 검증 절차 부재 등으로 작업 방식이 흩어지게 됩니다. 이를 해결하기 위해 **Skills, MCP, Hooks, Settings Scope**를 조합한 표준화가 필요합니다.

### 2. 핵심 구성 요소 및 역할

*   **Skills (`SKILL.md`)**
    *   **반복 작업 절차**를 문서화하여 필요할 때만 toolkit에 로드하는 기능입니다.
    *   상시 규칙을 담는 `CLAUDE.md`와 달리, 특정 작업(예: PR 리뷰, 파이프라인 검토, 릴리즈 노트 작성)에만 사용됩니다.
    *   적용 범위(`Personal`, `Project`, `Enterprise`, `Plugin`) 중 팀 표준화를 위해서는 **Project scope (`.claude/skills/`)**를 사용해 Git으로 관리해야 합니다.

*   **MCP (Model Context Protocol)**
    *   외부 시스템(GitHub, Monitoring, Database, Ticket system 등)의 **공통 도구와 데이터 소스**를 연결합니다.
    *   팀원마다 다른 컨텍스트를 보는 문제를 해결하지만, 외부 입력으로 인한 **프롬프트 Injection 위험**이 있으므로 **읽기 전용(Read-only)** 위주의 권한 관리가 필수적입니다.

*   **Hooks**
    *   `SessionStart`, `PreToolUse`, `PostToolUse`, `Stop` 등의 이벤트 시점에 **검증을 자동화**하는 장치입니다.
    *   코드 수정 후 포맷팅, 린트, 테스트 등을 자동으로 수행하여 휴먼 에러를 방지합니다.

*   **Settings Scope**
    *   설정 공유 범위를 구분하여 보안과 협업을 유지합니다.
    *   코드블록 예시: 설정 범위 관리 기준
    ```json
    {
      "Managed": "조직 보안 정책 및 필수 권한",
      "Project": "팀 공통 hooks, MCP server, skills (.claude/)",
      "User": "개인 도구 및 인증 정보 (~/.claude/)",
      "Local": "개인별 임시 override 설정"
    }
    ```

### 3. 팀 표준 워크플로우 구축 5대 원칙
1.  **`CLAUDE.md`**: 레포지토리 구조, 컨벤션, 테스트 명령 등 상시 규칙 정의
2.  **Skills**: 반복 수행하는 업무 절차 지정 (예: `/review-pipeline`)
3.  **MCP**: 이슈, 모니터링, 메타데이터 등 외부 컨텍스트 연동
4.  **Hooks**: 포맷 검사, 린트, 민감정보 패턴 검사 등 자동 검증
5.  **Settings**: Project scope를 통한 팀 공통 설정 공유 및 개인 정보 분리

### 4. 적용 시 주의사항 및 결론
*   **작게 시작하기**: 처음부터 모든 것을 자동화하려 하지 말고, 자주 반복되는 3개의 업무와 확실한 검증 항목부터 적용해야 합니다.
*   **보안 철저**: 민감정보와 토큰은 절대 레포지토리에 포함하지 않습니다.
*   **핵심 철학**: AI가 "알아서" 하게 만드는 것보다 **"같은 기준으로 일하게 만드는 것"**이 우선입니다. Claude Code를 단순 코딩 도구가 아닌 팀 개발 환경 표준화 도구로 활용해야 합니다.
    