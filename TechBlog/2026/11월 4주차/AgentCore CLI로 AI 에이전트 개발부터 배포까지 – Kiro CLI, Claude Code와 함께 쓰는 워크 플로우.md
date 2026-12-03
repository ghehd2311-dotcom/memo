
    # AgentCore CLI로 AI 에이전트 개발부터 배포까지 – Kiro CLI, Claude Code와 함께 쓰는 워크 플로우

    링크:
    https://aws.amazon.com/ko/blogs/tech/bedrock-agentcore-cli/

    ## AI 요약

    ## # AgentCore CLI를 활용한 AI 에이전트 개발 및 배포 워크플로우 요약

AWS는 AI 에이전트의 전체 수명 주기(생성, 로컬 개발, 배포, 호출, 운영)를 터미널 하나로 관리할 수 있는 **AgentCore CLI** 1.0을 정식 출시했습니다. 이 도구는 **AWS CDK**를 활용한 코드형 인프라(IaC) 관리와 비대화형 `--json` 출력을 지원하여, 개발자뿐만 아니라 **Kiro CLI**나 **Claude Code** 같은 AI 코딩 에이전트와의 결합에 최적화되어 있습니다.

---

## ## 1. 주요 특징 및 핵심 워크플로우 (4단계 수명 주기)

AgentCore CLI는 프로젝트 생성부터 운영까지 일관된 터미널 명령을 제공합니다.

```
[create] ➔ [dev (로컬 실험)] ➔ [deploy (AWS 배포)] ➔ [invoke (에이전트 호출)]
```

* **`agentcore create`**: 프로젝트 생성 및 AWS CDK 기반 인프라 구성 (대화형 마법사 또는 `--template` 플래그 사용)
* **`agentcore dev`**: 핫 리로드(Hot-reload)를 지원하는 로컬 개발 서버 구동 (브라우저 인스펙터 지원)
* **`agentcore deploy`**: AWS에 CloudFormation 스택 합성 및 배포 (CodeZip 또는 Container 빌드 타입 지원)
* **`agentcore invoke`**: 배포된 에이전트 또는 로컬 에이전트 호출 및 응답 테스트

---

## ## 2. 주요 설치 및 사용 명령어

### 설치 및 업데이트
```bash
npm install -g @aws/agentcore
agentcore --version
```

### 프로젝트 생성 및 개발 서버 실행
```bash
# Strands 기반 Python 에이전트 프로젝트 생성
agentcore create --name MyProject --template agent-python-strands
cd MyProject

# 터미널 1: 로컬 개발 서버 실행
agentcore dev

# 터미널 2: 로컬 에이전트 호출 테스트
agentcore invoke --runtime agent --local --payload '{"prompt":"너는 어떤 일을 할 수 있니?"}'
```

### AWS 배포 및 운영
```bash
# 아티팩트 빌드 및 배포
agentcore build
agentcore deploy

# 실시간 로그 및 트레이스 확인
agentcore logs runtime --name agent --tail
agentcore traces runtime list --name agent --since 30m
```

---

## ## 3. 프로젝트 확장 (`agentcore add`)

프로젝트가 성장함에 따라 다양한 리소스를 명령어 하나로 쉽게 추가할 수 있습니다.
* **`runtime`**: 직접 작성한 에이전트 코드 등록
* **`memory`**: 대화 맥락 유지를 위한 메모리 전략 추가 (`SEMANTIC`, `SUMMARIZATION` 등)
* **`gateway` / `gateway-target`**: 외부 도구 및 MCP 서버 연동
* **`evaluator` / `online-eval`**: LLM-as-a-Judge 기반 성능 평가 및 상시 모니터링

---

## ## 4. AI 코딩 에이전트(Kiro CLI, Claude Code)와의 결합

**AgentCore CLI**는 비대화형 실행과 구조화된 JSON 출력을 지원하여 AI 코딩 에이전트가 자율적으로 제어하기에 적합합니다. 결합 방식은 크게 3가지로 나뉩니다.

1. **CLI 직접 실행**: 코딩 에이전트가 직접 코드를 수정하고, `agentcore dev` 및 `agentcore invoke`를 통해 오류를 스스로 수정하며 테스트 반복 루프를 수행합니다.
2. **스킬(Skill) 설치**: 최신 AgentCore 명령어 및 모범 사례를 스킬 형태로 주입하여 정확도를 높입니다. (예: Kiro 파워 카탈로그 또는 Claude Code의 `aws-agents` 플러그인)
3. **MCP 서버 연결**: 최신 문서 검색 및 리소스 조작을 위한 **Amazon Bedrock AgentCore MCP 서버**를 연동합니다.

```json
{
  "mcpServers": {
    "bedrock-agentcore-mcp-server": {
      "command": "uvx",
      "args": ["awslabs.amazon-bedrock-agentcore-mcp-server@latest"],
      "env": { "FASTMCP_LOG_LEVEL": "ERROR" },
      "disabled": false,
      "autoApprove": ["search_agentcore_docs", "fetch_agentcore_doc"]
    }
  }
}
```
    