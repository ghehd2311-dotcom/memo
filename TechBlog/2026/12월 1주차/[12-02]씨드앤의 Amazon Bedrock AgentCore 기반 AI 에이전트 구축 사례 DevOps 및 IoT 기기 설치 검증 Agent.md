
    # 씨드앤의 Amazon Bedrock AgentCore 기반 AI 에이전트 구축 사례: DevOps 및 IoT 기기 설치 검증 Agent

    링크:
    https://aws.amazon.com/ko/blogs/tech/seed-and-bedrock-agentcore-ai-agent-devops-iot/

    ## AI 요약

    # 씨드앤의 **Amazon Bedrock AgentCore** 기반 AI 에이전트 구축 사례

에너지 공조 및 관리 서비스 기업 **씨드앤(SeedN)**은 내부 업무 자동화를 위해 **Amazon Bedrock AgentCore**를 활용하여 **AWS DevOps Agent**와 **IoT 기기 설치 검증 Agent**를 구축했습니다. 이를 통해 소프트웨어 오류 분석과 현장 기기 설치 검수 과정을 혁신적으로 자동화하였습니다.

---

## ## 1. **Amazon Bedrock AgentCore** 도입 배경
다양한 시스템 연동, 자격 증명 관리, 그리고 실행 과정의 추적을 안정적으로 처리하기 위해 씨드앤은 **Amazon Bedrock AgentCore**의 핵심 기능들을 도입했습니다.

- **AgentCore Runtime**: 에이전트 코드를 독립적으로 배포 및 실행하며, 로그 분석과 설치 검증에 적합한 모델과 프레임워크를 유연하게 선택할 수 있게 지원합니다.
- **AgentCore Gateway**: **Model Context Protocol(MCP)** 표준을 사용하여 기존 API(Loki, Git, 사내 기기 및 사진 조회 API)를 에이전트가 안전하게 호출할 수 있는 도구로 연결합니다.
- **AgentCore Identity**: 외부 서비스(Loki, GitHub 등) 접근에 필요한 자격 증명과 API Key를 안전하게 관리하여 업무 코드와 분리합니다.
- **AgentCore Observability**: **Amazon CloudWatch**와 연동하여 전체 처리 시간, 데이터 조회, 모델 호출 단계별 지연 및 실패를 추적합니다.

---

## ## 2. 구현된 두 가지 AI 에이전트

### ### **AWS DevOps Agent**
- **역할**: Grafana Loki의 애플리케이션 로그를 모니터링하여 실제 오류를 선별하고, Git 저장소에서 관련 소스 코드를 분석한 뒤 수정 방안을 **Slack**과 HTML 리포트(Amazon S3/CloudFront)로 전달합니다.
- **주요 특징**: 
  - 중복 분석 방지를 위한 에러 메시지 정규화 및 심각도별 **쿨다운** 정책 적용
  - 규칙 기반 마스킹과 **Amazon Bedrock Guardrails**를 결합하여 민감정보 노출 방지
- **검증 결과**: 오류 최초 감지부터 결과 전달까지 중앙값 39초(목표 120초 이내 충족), 오류 선별 정밀도 93% 기록.

### ### **IoT 기기 설치 검증 Agent**
- **역할**: 매장에 설치된 온습도 센서, 에어컨 컨트롤러 등의 설치 사진과 기기 정보를 분석하여 기준 부합 여부(통과, 재작업, 확인 불가, 검수자 확인)를 판정합니다.
- **주요 특징**:
  - **Bedrock 프롬프트 캐시**를 적용하여 매장당 모델 비용을 50% 이상 절감
  - 모델의 유연한 판단과 철저한 **코드 기반 응답 검증(`checkJudgements`)**을 결합하여 결과의 신뢰성 확보
- **검증 결과**: 매장 당 검수 시간이 약 20분에서 7분으로 **50% 이상 단축**, 검수자와의 판정 일치율 77% 기록.

---

## ## 3. 코드 구현 예시 (설치 검증 결과 검증 로직)

에이전트가 반환한 JSON 응답의 정합성을 보장하기 위해 씨드앤은 다음과 같은 검증 함수를 코드로 구현하여 예외 상황을 통제합니다.

```javascript
function checkJudgements(out, itemIds, subConditions) {
  const errors = [];
  // 항목마다 정확히 한 번 답했는지 확인
  for (const id of itemIds) {
    const n = out.items.filter((i) => i.itemId === id).length;
    if (n !== 1) errors.push(`${id}: ${n}번 답함`);
  }
  for (const item of out.items) {
    // 해당 항목의 기준에 없는 조건 ID를 썼는지 확인
    const allowed = subConditions[item.itemId];
    const wrong = item.codes.filter((c) => !allowed.includes(c));
    if (wrong.length) errors.push(`${item.itemId}: 없는 조건 ID ${wrong}`);
    // 재작업인데 근거가 되는 조건 ID가 없는지 확인
    if (item.result === "rework" && item.codes.length === 0) {
      errors.push(`${item.itemId}: 재작업인데 조건 ID가 없음`);
    }
  }
  return errors; // 오류가 있으면 모델에게 재요청
}
```

---

## ## 4. 결론 및 향후 계획
씨드앤은 **Amazon Bedrock AgentCore**를 통해 AI 에이전트를 안정적으로 운영하며 내부 개발 및 검수 업무의 효율성을 극대화했습니다. 향후 계획으로는 **DevOps Agent**의 로그 누락 방지 및 재시도 정책을 보완하고, **설치 검증 Agent**의 판정 정확도를 높이기 위한 평가셋 고도화와 동시 요청 최적화를 지속해서 추진할 예정입니다.
    