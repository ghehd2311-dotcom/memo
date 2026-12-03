
    # Text-to-SQL에서 AM Digital Twin까지: Amazon Bedrock AgentCore로 확장한 Datarize AI Studio

    링크:
    https://aws.amazon.com/ko/blogs/tech/datarize-ai-studio-text2sql-to-am-digital-twin-with-bedrock-agentcore/

    ## AI 요약

    ## # 데이터라이즈(Datarize) AI 플랫폼: DAIS와 Amazon Bedrock AgentCore 도입 요약

이 문서는 이커머스 AI 마케팅 기업 **데이터라이즈**가 사내 AI Agent 플랫폼인 **DAIS(Datarize AI Studio)**를 구축하고, 이를 **Amazon Bedrock AgentCore** 기반으로 확장 및 전환한 과정을 요약한 내용입니다.

---

## ## 1. DAIS 도입 배경과 발전 과정

* **반복 업무의 자동화:** 계정 매니저(AM)들이 매주 수십 건씩 처리하던 캠페인 세팅, 타겟 모수 제안 등의 반복 실무를 **AI Agent**가 지원하여 AM이 전략적인 업무에 집중할 수 있도록 했습니다.
* **Text-to-SQL에서 Workflow Agent로:** 초기 단순 질의응답 형태의 **Text-to-SQL** 방식에서 벗어나, 되묻기(Clarification)와 결과 검증 단계를 거치는 **Workflow Agent**로 발전했습니다.
* **Behavior 분리:** 개발자 배포 없이 현업 담당자가 직접 Agent의 판단 규칙과 지침을 수정할 수 있도록 **Behavior**를 별도의 Git 저장소로 분리하여 **SSOT(Single Source of Truth)**로 관리했습니다.

---

## ## 2. AM Digital Twin과 고객 응대 Agent '김데라'

* **AM Digital Twin:** 개별 AM의 판단 기준과 말투를 반영한 **Persona** 기반의 Agent로, 답변 초안을 작성하여 업무 효율성을 극대화합니다.
* **역할 분담 및 원칙:** **AM Twin**은 초안 작성과 의도 파악을 맡고, 수치 데이터는 **Data Agent**, 트래픽 신호는 **Realtime Signal Agent** 등 전문 Agent와 협업합니다. 
* **고객 응대 Agent '김데라':** 브랜드의 Slack 채널에서 고객의 1차 응대를 직접 담당하며, 실제 실행은 **Datarize AI**를 통해 사람이 최종 승인하는 구조로 운영됩니다.

---

## ## 3. Amazon Bedrock AgentCore 기반 실행 구조 전환

기존 **Subprocess** 방식의 한계(Agent 간 통신 부재, 인증 관리 부담 등)를 극복하기 위해 **Amazon Bedrock AgentCore**로 아키텍처를 전면 마이그레이션했습니다.

```json
{
  "migration_benefits": [
    "A2A(Agent-to-Agent) 프로토콜을 통한 자율적 Agent 간 호출",
    "세션별 전용 microVM을 통한 강력한 실행 격리",
    "AWS IAM 및 SigV4 기반의 표준화된 인증 및 권한 관리",
    "런타임 버전 관리 및 트래픽에 따른 자동 확장"
  ]
}
```

* **테넌트 격리(Tenant Isolation):** 고객사(브랜드) 간 데이터 유출을 원천 차단하기 위해 모델 응답에 의존하지 않고 플랫폼 차원에서 다중 경계를 설정하여 안전성을 확보했습니다.
* **운영 안정화:** 런타임 종료 시간(idle timeout) 최적화, 타이머 동기화 문제 해결, 쓰지 않는 런타임의 자동 정리 스크립트 도입 등을 통해 안정적인 운영 환경을 구축했습니다.

---

## ## 4. 주요 성과 및 활용 현황

* **운영 규모:** 팀 Agent **55개**(최근 30일간 11,350건 처리), 개인 Agent **44개**가 운영 중이며, Behavior를 직접 수정하는 현업 Commit 참여자가 대폭 증가했습니다.
* **고객 채널 변화:** **김데라** 도입 후 전체 고객 대화가 **72% 증가**하였으며, 데이터 조회 및 성과 분석 관련 대화가 크게 늘어나는 등 AM과 고객 간 소통의 질과 양이 향상되었습니다.
    