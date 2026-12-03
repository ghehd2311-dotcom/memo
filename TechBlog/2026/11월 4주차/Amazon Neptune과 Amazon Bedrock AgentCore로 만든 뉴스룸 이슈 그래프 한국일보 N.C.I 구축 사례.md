
    # Amazon Neptune과 Amazon Bedrock AgentCore로 만든 뉴스룸 이슈 그래프: 한국일보 N.C.I 구축 사례

    링크:
    https://aws.amazon.com/ko/blogs/tech/hankookilbo-journal-ontology-nci/

    ## AI 요약

    # 한국일보 N.C.I(New Context Insights) 구축 사례 요약

## 1. 개요 및 구축 배경
한국일보는 AWS를 기반으로 편집회의 지원 서비스인 **N.C.I**를 구축했습니다. 
- **목적**: 부장과 국장이 기사를 이슈 단위로 파악하고, 과거 맥락과 타사 보도를 효율적으로 확인하여 후속 취재(발제)를 준비할 수 있도록 지원합니다.
- **핵심 기술**: **Amazon Bedrock**, **Amazon Neptune**, **Amazon Bedrock AgentCore**를 활용하여 기사 간 관계를 판정하고 그래프 형태로 축적합니다.

---

## 2. 주요 아키텍처 및 데이터 파이프라인
- **새벽 배치 (AWS Step Functions)**: 매일 05:10에 시작하여 8단계의 작업을 순서대로 실행하며, AI 판정 및 후속 발제를 생성합니다.
- **비용 및 모델 관리**: 
  - **통계 모델**을 먼저 적용하여 불필요한 LLM 호출을 줄이고, **Claude Sonnet 5.5** 및 **Claude Opus 5**를 역할별로 분리하여 비용과 성능을 최적화했습니다.
  - 질의 에이전트 모델으로는 비용 효율적인 **Claude Haiku 5.5**를 채택했습니다.
- **보안 및 네트워크**: 그래프 데이터베이스와 관련 Lambda는 인터넷 게이트웨이가 없는 사설 VPC 내부에 배치하였고, **Amazon Cognito**를 통해 안전한 인증을 제공합니다.

---

## 3. 핵심 구현 상세
- **기사 이슈화 및 검증**: 
  - 통계 모델로 후보 기사 쌍을 1차 선별한 뒤, LLM 판정을 거쳐 이슈 단위로 재검증하여 서로 다른 사안이 섞이는 문제를 방지합니다.
- **온톨로지와 그래프 모델 (`Amazon Neptune`)**:
  - 기사, 이슈, 전개, 물음, 발제의 5가지 개념을 정의하고, 판단 이유와 원문 인용을 관계(Edge)에 직접 저장하여 근거 추적이 가능하도록 설계했습니다.
- **에이전트 질의 응답 (`Amazon Bedrock AgentCore`)**:
  - 업무 단위로 구성된 19개의 MCP 도구를 활용해 사용자의 질문에 정확한 근거와 함께 응답합니다.

```json
{
  "service": "N.C.I",
  "database": "Amazon Neptune",
  "ai_models": ["Claude Sonnet 5.5", "Claude Opus 5", "Claude Haiku 5.5"],
  "orchestration": "AWS Step Functions"
}
```

---

## 4. 운영 교훈 및 주요 성과
- **데이터 적재 최적화**: 매일 데이터를 덮어쓰는 과정에서 **관계 ID 고정**(`userProvidedEdgeIds: TRUE`)을 적용하여 불필요한 전체 삭제 및 재생성을 방지했습니다.
- **그래프 질의 호환성**: 운영 중인 Neptune 엔진 버전에서 지원하지 않는 표준 Cypher 문법(예: `date()`, `EXISTS {}`)은 대체 문법으로 우회하여 에이전트가 처리하도록 구성했습니다.
- **주요 성과**: 
  - AI 판정 대상 개수 **48.4% 감소**
  - 질문당 모델 비용 약 **95% 절감**
  - 편집회의 전 자동 자료 준비 완료
    