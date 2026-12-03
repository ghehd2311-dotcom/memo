
    # How a senior PM uses LogRocket’s MCP to catch bugs before they become support tickets

    링크:
    https://blog.logrocket.com/senior-pm-logrockets-mcp-catch-bugs/

    ## AI 요약

    제공해주신 데이터를 바탕으로 작성한 요약 내용입니다.

## 1. 개요 및 배경
소프트웨어 산업의 시니어 제품 매니저인 엘리엇(Elliot)은 내부 데이터베이스, 데이터 웨어하우스, CRM 등 여러 곳에 흩어져 있는 데이터로 인해 인사이트를 도출하는 데 어려움을 겪었습니다. 이를 해결하기 위해 그는 버그를 포착하고 **기능 채택(Feature Adoption)**을 자동으로 추적하는 내부 제품 인텔리전스 플랫폼인 **오토(Otto)**를 개발했습니다.

## 2. LogRocket MCP와 Otto의 작동 방식
* **LogRocket MCP 통합**: Otto는 **LogRocket MCP**에 연결되어 사용자 경험 데이터(세션, 이슈, 지표, AI 기반 인사이트)를 AI 에이전트나 내부 도구에서 쉽게 조회할 수 있도록 지원합니다.
* **자동화된 스크립트 실행**: 매주 월요일 아침, 오토는 자연어 프롬프트를 기반으로 여러 데이터 소스를 분석하여 버그, 지원 문제, 사용자 이탈 지점 등을 자동으로 탐색합니다.

```json
{
  "routine": "Monday Morning Automation",
  "data_sources": ["internal databases", "data warehouse", "CRM", "LogRocket MCP"],
  "actions": ["detect bugs", "track feature adoption", "create Jira tickets"]
}
```

## 3. 주요 활용 사례
* **사전 예방적 버그 수정**: 비정상적으로 높은 **분노 클릭(Rage Click)** 횟수를 감지하여 자동으로 **Jira 티켓**을 생성하고 세션 녹화를 제공합니다. 이를 통해 고객이 문제를 겪고 지원 티켓을 접수하기 전에 빠르게 수정할 수 있었습니다.
* **기능 성능 및 채택 개선**: 무료 체험(Trial) 전환율 하락 추세를 분석하여 사용자가 특정 단계에서 이탈하는 원인(로딩 오류 등)을 파악하고 수정함으로써 지표를 다시 정상화했습니다.

## 4. 도입 효과
* **시간 단축**: 문제 발견, 식별, 분류 및 수정에 며칠씩 걸리던 작업이 **몇 시간** 단축되었습니다.
* **부서 간 협업 강화**: 제품 관리자뿐만 아니라 지원, 엔지니어링, 영업 운영 등 다양한 팀이 동일한 데이터를 기반으로 협업할 수 있게 되었습니다.

> **핵심 요약**: **LogRocket**과 자체 개발한 **Otto** 플랫폼의 결합은 기업이 수동으로 데이터를 찾는 대신, AI를 통해 문제를 선제적으로 파악하고 해결하는 **사전 예방적(Proactive)** 제품 관리 환경을 구축하도록 돕습니다.
    