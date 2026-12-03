
    # 웅진씽크빅의 AI-Ready Data 기반 콘텐츠 추천 에이전트 구축기 Part 2 – Amazon Bedrock AgentCore로 그래프 에이전트 만들기

    링크:
    https://aws.amazon.com/ko/blogs/tech/woongjin-ai-ready-data-graph-agent-part-2/

    ## AI 요약

    ## 웅진씽크빅 AI 콘텐츠 추천 그래프 에이전트 구축기 요약

웅진씽크빅은 **Amazon Neptune** 기반의 지식그래프와 **Amazon Bedrock AgentCore**를 활용하여 자연어 기반의 교육 콘텐츠 추천 그래프 에이전트를 구축했습니다. 본 요약은 에이전트 구현, 평가 체계, 아키텍처 마이그레이션, 그리고 관측성 구성 과정을 다룹니다.

---

## 1. 그래프 에이전트 구현 및 도구 설계

* **자연어 인터페이스**: 사용자가 자연어로 질문하면 에이전트가 `openCypher` 쿼리를 생성하여 그래프를 탐색하고 근거와 함께 답변을 제공합니다.
* **진행 방식**: Strands Agents 프레임워크를 사용하며, 단순 안내 질문은 LLM을 거치지 않고 규칙으로 즉시 응답하고 분석 및 추천은 에이전트가 처리합니다.
* **점진적 공개(Progressive Disclosure)**: LLM의 컨텍스트 과부하를 방지하기 위해 도구는 요약과 개수를 먼저 반환하고, 필요 시 ID로 상세 조회를 수행합니다.

```python
# 읽기 전용 쿼리 가드 예시 코드
_WRITE_RE = re.compile(
    r"\b(CREATE|DELETE|DETACH|SET|MERGE|REMOVE|DROP|CALL|LOAD|FOREACH)\b",
    re.IGNORECASE,
)

def assert_read_only(query: str) -> None:
    match = _WRITE_RE.search(query)
    if match:
        raise WriteQueryError(f"Write/procedure operations are not allowed: {match.group(1).upper()}")
```

---

## 2. 골든 데이터셋과 평가 체계

* **골든 데이터셋**: 6개 페르소나와 47종의 카테고리를 바탕으로 총 56건(개발용 29건, 홀드아웃 27건)의 골든셋을 구축했습니다.
* **Strands Evals 평가 하네스**: 답변 품질(`OutputEvaluator`), 그라운딩(`FaithfulnessEvaluator`), 도구 선택 정확도(`ToolSelectionAccuracyEvaluator`) 등을 기준으로 성능을 정량적으로 평가했습니다.
* **프롬프트 캐싱 최적화**: 모델 ID 대신 추론 프로파일 ARN 사용 시 발생하는 캐싱 문제를 해결하기 위해 캐싱 전략을 직접 지정(`CacheConfig`)하여 입력 토큰 비용을 약 70% 절감했습니다.

---

## 3. Amazon Bedrock AgentCore 마이그레이션

웅진씽크빅은 기존 **Amazon EKS** 중심의 아키텍처를 **Amazon Bedrock AgentCore** 기반으로 전환하여 인프라 관리 부담을 줄였습니다.

* **Amazon Bedrock AgentCore Runtime**: 세션 단위로 격리된 환경에서 에이전트를 서버리스로 실행합니다.
* **AgentCore Gateway & Identity**: 단일 MCP 게이트웨이를 통해 도구 호출 경로를 모으고, 인바운드(SigV4) 및 아웃바운드(OAuth2) 인증을 표준화했습니다.
* **AgentCore Memory**: 자체 구축했던 DynamoDB 세션 저장소를 대체하여 대화 이력 및 장기 기억(요약 전략)을 관리합니다.

```python
# AgentCore Runtime(MCP 프로토콜) 진입점 예시 코드
mcp = FastMCP("neptune-graph-agent", stateless_http=True, json_response=True, streamable_http_path="/mcp")

@mcp.tool()
async def neptune_data_query(question: str, session_id: str = "") -> dict:
    history = await asyncio.to_thread(_store.load, session_id) if session_id else []
    agent = _builder.build_agent_for(_backend, messages=history)
    answer = str(await asyncio.to_thread(agent, question))
    if session_id:
        await asyncio.to_thread(_store.save, session_id, agent.messages)
    return {"summary": answer}
```

---

## 4. Amazon CloudWatch Omni를 활용한 관측성

* **OpenTelemetry 기반 모니터링**: AWS Distro for OpenTelemetry(ADOT)를 활용해 트레이스와 프롬프트 버전을 함께 기록합니다.
* **버전별 비교**: `OmniPromptProcessor`를 통해 프롬프트 템플릿과 버전을 태그하여 응답 품질과 토큰 사용량 변화를 추적합니다.
* **주요 지표**: 응답 시간, 토큰 사용량, 도구 호출 횟수, 모델별 비용을 실시간으로 모니터링합니다.

---

## 5. 성과 및 향후 계획

* **성능 개선**: 반복적인 평가와 개선을 통해 답변 품질(Output)이 향상되었으며, 턴당 총 토큰은 **53% 감소**, 응답 시간은 **37% 단축**되었습니다.
* **향후 계획**: 학습자의 학습 이력과 숙달도를 그래프에 연동하여 개인화된 추천 기능을 고도화하고, 신규 콘텐츠 적재 시 자동 품질 점검 체계를 도입할 예정입니다.
    