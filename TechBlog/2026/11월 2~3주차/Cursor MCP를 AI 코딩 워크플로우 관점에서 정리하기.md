
    # Cursor MCP를 AI 코딩 워크플로우 관점에서 정리하기

    링크:
    https://blog.bespinglobal.com/post/cursor-mcp-in-ai-coding-workflow/?utm_source=rss&utm_medium=rss&utm_campaign=cursor-mcp-in-ai-coding-workflow

    ## AI 요약

    ## **Cursor AI와 MCP 서버 연동** 요약

### 1. **MCP(Model Context Protocol)** 개요와 핵심 개념
* **MCP**는 AI 응용프로그램(**MCP Host**, 예: **Cursor**)과 외부 시스템을 연결하는 오픈 표준입니다.
* **MCP Client**는 서버와 연결을 유지하며, **MCP Server**는 컨텍스트와 기능을 제공합니다.
* 주요 프리미티브(Primitive):
  * **tools**: 실행 가능한 함수 (파일 조작, API 호출, DB 쿼리 등 행동 수행)
  * **resources**: 컨텍스트 데이터 (문서, DB 스키마, 메타데이터 등 읽기 전용 정보)
  * **prompts**: 재사용 가능한 상호작용 템플릿 (작업 방식 정의)

```json
// mcp.json 설정 예시 (환경 변수 분리)
{
  "mcpServers": {
    "my-server": {
      "command": "node",
      "args": ["server.js"],
      "envFile": "${workspaceFolder}/.env"
    }
  }
}
```

---

### 2. **IDE 기반 개발 워크플로우와 장점**
* 개발자가 브라우저, 터미널, DB 클라이언트를 오가는 **Context Switching**을 줄여줍니다.
* 데이터 엔지니어링 업무에서 **Schema**, 업스트림/다운스트림 파이프라인 컨텍스트를 **Cursor Chat** 안에서 즉시 확인 가능합니다.
* **실패 격리(Failure Isolation)**: 특정 MCP 서버가 다운되어도 IDE 전체 워크플로우가 멈추지 않고 독립적으로 동작합니다.

---

### 3. **데이터 엔지니어링 업무 적용 후보**
* **문서 검색 서버**: 사내 운영 가이드, 배포 체크리스트 등 (`Resource` 활용)
* **Schema 조회 서버**: Unity Catalog, Glue 등의 메타데이터 **Read-only** 조회
* **Job 상태 조회 서버**: Databricks, Airflow DAG, CloudWatch 로그의 제한적 조회
* **Issue 및 PR 조회 서버**: Jira, GitHub 등을 통한 코드 변경 의도 파악
* **내부 API 명세 조회 서버**: OpenAPI spec 및 샘플 요청 확인

---

### 4. **보안 기준 및 운영 원칙**
* **최소 권한 원칙**: 초기에는 **Read-only** 서버만 허용하고, 민감 정보(고객 데이터 등)가 포함된 리소스는 제외합니다.
* **Secret 관리**: API 키나 토큰은 코드나 `mcp.json`에 직접 기입하지 않고 환경 변수나 별도 시크릿 관리 도구를 사용합니다.
* **통신 방식**: 민감한 내부 시스템 접근 시 Local 환경 및 `stdio` Transport 방식을 우선 고려합니다.

---

### 5. **Tool 승인(Approval) 및 디버깅**
* **Tool Approval (3단계 승인 체계)**:
  1. *낮은 수준*: 읽기 전용 조회 (자동 승인 가능)
  2. *중간 수준*: 비용 발생 또는 외부 API 호출 (변경 없음)
  3. *높은 수준*: 데이터 변경, 배포, Job 실행, Ticket 변경 (필수 수동 승인)
* **디버깅**: Output Panel의 **MCP Logs**를 통해 서버 초기화, Tool 호출, 에러 메시지를 추적하여 문제 원인을 파악합니다.

---

### 6. **도구별 역할 구분**
* **Cursor**: IDE 안에서 코드 맥락을 파악하고 즉각적인 이해 및 수정, 외부 Context 결합에 최적화
* **Claude Code**: 터미널 중심 작업, 로컬 커맨드, 저장소 단위의 자동화 및 리뷰 흐름에 강점
* **Codex**: 다중 파일 읽기, 문서화, 검증 명령 실행 및 결과 정리 작업에 적합
    