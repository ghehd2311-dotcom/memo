
    # 롯데GRS의 캠페인 AI 에이전트 CamBot: Amazon Bedrock과 Strands Agents로 설계부터 운영, 모델 전환까지

    링크:
    https://aws.amazon.com/ko/blogs/tech/lotte-grs-cambot-campaign-ai-agent-bedrock-strands-agents/

    ## AI 요약

    ## 롯데GRS의 AI 에이전트 **CamBot** 개요

롯데GRS는 전국 가맹점과 직영점의 마케팅 캠페인 작성 부담을 줄이기 위해 멀티 에이전트 기반 AI 어시스턴트인 **CamBot**(캠봇)을 도입했습니다. 기존에는 점포 사용자가 캠페인 하나를 설계하는 데 1~4시간이 소요되었으나, **CamBot** 도입 이후 대화와 버튼 조작만으로 5분 이내에 캠페인 초안을 완성할 수 있게 되었습니다.

---

## 주요 설계 및 아키텍처

### 1. 솔루션 아키텍처
- **서버리스 중심 설계**: 서울 리전(ap-northeast-2)에 구축되었으며, 개발/운영 계정을 분리한 멀티 어카운트 구조와 폐쇄망 연결을 기본으로 합니다.
- **주요 기술 스택**: 
  - **Amazon Bedrock** (`Claude Sonnet 5`) 기반 LLM 활용
  - **Amazon ECS Fargate** 및 **AWS Lambda**를 통한 애플리케이션 서비스
  - **Amazon Athena**와 **AWS Glue**를 활용한 정형 데이터 처리 및 하이브리드 RAG 구축

### 2. Strands Agents 기반 멀티 에이전트
**Strands Agents SDK**를 활용해 모델 주도형 아키텍처를 구현했습니다. 
- 파이썬 함수에 `@tool` 데코레이터를 붙여 분석 도구 34종을 간편하게 관리합니다.
- 오케스트레이터 LLM이 전문 Sub-Agent와 도구를 지휘하며, 권한 및 상태 검증 등 중요한 로직은 코드가 직접 제어합니다.

```python
from strands import Agent
from strands.models import BedrockModel

model = BedrockModel(model_id=params["model_id"])

def build_agent(is_campaign: bool, messages: list, state: dict) -> Agent:
    return Agent(
        model=model,
        system_prompt=CAMPAIGN_PROMPT if is_campaign else ANALYSIS_PROMPT,
        tools=[] if is_campaign else ANALYSIS_TOOLS,
        messages=messages[-1:] if is_campaign else messages,
        state=state,
    )
```

---

## 운영 및 모델 전환 (Sonnet 4 → Sonnet 5)

### 1. 주요 운영 이슈 해결
- **스트리밍 및 마크다운 안정화**: ECS 미들웨어를 통한 SigV4 서명 및 청크 중계, 마크다운 쌍 검사기를 적용했습니다.
- **안전장치(Human-in-the-Loop)**: **CamBot**은 초안 생성까지만 담당하며, 최종 검토 및 발송은 기존 **STORE360** 시스템의 룰 기반 필터링과 내부 절차를 따릅니다.

### 2. 모델 전환 프로세스
Claude Sonnet 4의 지원 종료(EOL)에 따라 **Sonnet 5**로 성공적으로 마이그레이션을 완료했습니다.
- **파라미터 호환성**: `Sonnet 5`에서 지원하지 않는 샘플링 파라미터(`temperature` 등)는 설정에서 `null` 처리했습니다.
- **요청별 모델 선택 구조**: 요청 본문의 `core_model` 키를 통해 운영 중인 Lambda 내에서 모델 및 프롬프트 조합을 유연하게 스위칭할 수 있도록 설계했습니다.

---

## 도입 효과 및 향후 계획

- **작성 시간 단축**: 시연 기준 캠페인 초안 작성 시간이 약 **2분**으로 단축되었습니다.
- **높은 사용자 만족도**: 정기 사용 비율이 54%에 달하며, 직영점과 가맹점 사용자들로부터 긍정적인 피드백을 받고 있습니다.
- **향후 계획**: 
  - **브리핑 에이전트** 및 **AI 상권 분석** 기능 추가
  - **프롬프트 캐싱**을 통한 응답 시간 및 비용 최적화
  - **모바일 지원** 및 **Amazon Bedrock Guardrails** 도입 등 에이전트 플랫폼으로 확장
    