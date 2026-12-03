
    # Amazon Bedrock과 AWS Device Farm을 활용한 자연어 테스트케이스 자동 실행 시스템 구축 과정

    링크:
    https://aws.amazon.com/ko/blogs/tech/automating-natural-language-test-cases-amazon-bedrock-aws-device-farm/

    ## AI 요약

    ## 우아한형제들의 자연어 테스트케이스 자동 실행 시스템 구축 요약

우아한형제들은 웹, 모바일 앱, API 전반의 반복적인 회귀 테스트가 지닌 유지보수 비용과 실기기 확보의 한계를 극복하기 위해 **Amazon Bedrock**, **Strands Agents SDK**, **MCP(Model Context Protocol)**, **AWS Device Farm**을 결합한 자연어 테스트 자동화 시스템을 구축했습니다.

### 1. 솔루션 개요 및 아키텍처
* **구조**: 웹 콘솔, FastAPI 백엔드(AI 에이전트), MCP 도구 계층으로 구성됩니다.
* **실행 분기**: 웹은 `playwright-mcp`, 앱은 `devicefarm-mcp`, API는 전용 도구를 사용하며 타겟별 워커 큐와 세마포어를 통해 트래픽을 분산합니다.
* **학습 루프**: 실행 결과는 **Amazon S3**에 적재되며, **Amazon Bedrock Knowledge Bases**의 벡터 검색을 통해 다음 실행 시 과거의 성공 이력을 재활용합니다.

```python
# 예시: Strands Agents SDK를 활용한 앱(APP) 스텝 실행 에이전트 초기화
import os
from mcp import stdio_client, StdioServerParameters
from strands import Agent
from strands.models import BedrockModel, CacheConfig
from strands.tools.mcp import MCPClient

model = BedrockModel(
    model_id=os.environ["BEDROCK_MODEL_ID"],
    max_tokens=10_000,
    cache_config=CacheConfig(strategy="auto"),
)

devicefarm_mcp = MCPClient(lambda: stdio_client(
    StdioServerParameters(
        command="node",
        args=["devicefarm-mcp/index.js"],
        env={"APPIUM_URL": appium_url},
    )
))

agent = Agent(
    model=model,
    system_prompt=SYSTEM_PROMPT,
    tools=[devicefarm_mcp],
)
result = agent(step_prompt)
```

### 2. 주요 구축 단계
* **단계 1 (테스트케이스 작성)**: 자연어 행동 설명(`action_description`)과 선택적 실행 힌트(`mcp_instruction`) 구조로 구성하며, 웹은 Chrome Recorder JSON을 자동 변환할 수 있습니다.
* **단계 2 (에이전트 실행 계층)**: 테스트 타입(`WEB`/`API`/`APP`/`WEBVIEW`)에 따라 실행기를 분기합니다.
* **단계 3 (AWS Device Farm 활용)**: `INTERACTIVE` 모드로 실기기 원격 접속 세션을 생성하고, 앱 사전 설치, 자동 온보딩, 다중 세션 병렬화, STS 기반 Live view를 구성합니다.
* **단계 4 (MCP 속도 튜닝)**: 화면 요소 XML 컴팩션(87% 압축), 웹뷰 컨텍스트 및 폴링/대기 시간 최적화, 프롬프트 캐싱을 적용했습니다.
* **단계 5 (프롬프트 엔지니어링)**: 시스템 프롬프트를 통해 도구 사용을 규칙화하고 툴 호출 간 **LLM 턴 수**를 대폭 감소시켰습니다.
* **단계 6 (결과 학습)**: S3와 Bedrock Knowledge Bases를 연동하여 RAG 기반으로 과거 실행 이력을 학습합니다.

### 3. 주요 성과
* **실기기 온보딩 시간 단축**: 120초에서 **36초**로 단축되었습니다.
* **실행 시간 단축**: 웹 테스트는 795초에서 **약 255초**, 앱 테스트는 482초에서 **약 270초**로 대폭 단축되었습니다.
* **유지보수 효율화**: QA 담당자가 코드가 아닌 **자연어**로 테스트를 작성할 수 있으며, 셀렉터 변경 시 AI가 유연하게 복구합니다.
    