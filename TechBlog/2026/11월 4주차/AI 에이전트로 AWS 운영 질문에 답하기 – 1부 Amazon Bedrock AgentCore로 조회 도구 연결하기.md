
    # AI 에이전트로 AWS 운영 질문에 답하기 – 1부: Amazon Bedrock AgentCore로 조회 도구 연결하기

    링크:
    https://aws.amazon.com/ko/blogs/tech/connecting-operational-queries-to-amazon-bedrock-agentcore-1/

    ## AI 요약

    # AI 에이전트로 AWS 운영 질문에 답하기: Amazon Bedrock AgentCore 활용

복잡한 클라우드 환경에서 리소스 간의 연결 관계나 보안 설정을 파악하는 일은 수많은 콘솔 화면을 확인해야 하는 번거로운 작업입니다. **AWSops** 샘플은 이러한 운영 조사 과정을 AI 에이전트로 간소화하기 위해 개발되었습니다. 본문은 **Amazon Bedrock AgentCore**를 활용해 ENI(Elastic Network Interface) 설정을 조회하는 첫 번째 실행 경로를 다룹니다.

---

## ## AWSops 및 AgentCore 주요 구성 요소

운영 질문에 답변하는 에이전트는 모델 추론뿐만 아니라 실행 환경, 도구 정의, 자격 증명 관리, 대화 문맥 유지 등 다양한 기능이 필요합니다. **Amazon Bedrock AgentCore**는 이러한 에이전트 운영 기능을 조합하는 핵심 서비스를 제공합니다.

- **Amazon Bedrock**: 에이전트가 사용하는 기본 모델 추론 제공
- **Strands Agents**: 모델과 도구 결과를 연결하는 에이전트 로직 구성
- **AgentCore Runtime**: 에이전트 코드를 실행하고 호출을 받는 관리형 환경
- **AgentCore Gateway**: Model Context Protocol(MCP)을 통해 도구 정의와 호출 경로를 연결
- **AgentCore Memory**: 대화 스레드별 기록을 저장하여 문맥 유지에 활용
- **AWS Lambda**: 실제 AWS 구성 및 관측 자료를 조회하는 역할

---

## ## ENI 조회 프로세스 (질문부터 답변까지)

운영자가 특정 ENI의 보안 그룹, 네트워크 ACL, 라우팅 설정을 질문하면 다음과 같은 5단계를 거쳐 답변이 생성됩니다.

1. **웹 라우팅**: 웹 백엔드가 도메인별 키워드 규칙(또는 하이브리드 라우팅 분류기)을 통해 적절한 AgentCore Gateway를 선택합니다.
2. **도구 목록 확인**: 에이전트가 `MCP Streamable HTTP`를 통해 AgentCore Gateway에 연결하고, **SigV4 서명**을 거쳐 사용 가능한 도구 목록(`tools/list`)을 받아옵니다.
3. **모델 도구 선택**: 모델이 질문과 도구 설명을 분석하여 적절한 도구(`get_eni_details`)와 입력값을 결정합니다.
4. **Lambda를 통한 AWS 조회**: Lambda가 콘솔에서 수동으로 확인하던 여러 API(`DescribeNetworkInterfaces`, `DescribeSecurityGroups`, `DescribeRouteTables` 등)를 한 번에 호출합니다.
5. **결과 해석 및 답변**: 조회된 사실뿐만 아니라 권한 부족 등으로 **확인하지 못한 범위(unknown)**를 명확히 구분하여 답변을 구성합니다.

---

## ## 보안 및 권한 구조

운영 데이터와 AI를 안전하게 연동하기 위해 **인증(Authentication)**과 **인가(Authorization)**를 철저히 분리합니다.

- **Amazon Cognito**를 통해 웹 사용자를 인증하며, 브라우저에는 AWS 자격 증명을 직접 배포하지 않습니다.
- **AgentCore Gateway**는 `authorizerType="AWS_IAM"`으로 설정하여, 서명이 누락된 요청(`HTTP 401`)이나 권한이 없는 접근을 원천 차단합니다.
- 각 구성 요소(웹, 런타임, 게이트웨이, 람다)는 전용 **IAM 역할**을 통해 최소 권한 원칙을 준수합니다.

---

## ## 실습 및 배포 명령어 예시

샘플 환경을 배포하고 검증하기 위한 주요 명령어는 다음과 같습니다.

```bash
# 1. 저장소 복제 및 체크아웃
git clone https://github.com/aws-samples/sample-awsops.git
cd sample-awsops
git checkout 9cd368ff54dd86960acaa254b14c843c1f35105b

# 2. 설정 및 인프라 배포
export AWS_REGION=ap-northeast-2
npm ci --prefix web
make configure
terraform -chdir=terraform/foundation init -backend-config=backend.hcl
terraform -chdir=terraform/foundation apply tfplan

# 3. 마이그레이션 및 에이전트 배포
INITIALIZE_EMPTY_DB=1 make migrate
make deploy
make agentcore SMOKE=1
```

인증 설정이 정상적으로 적용되었는지 확인하려면 아래와 같이 `curl` 명령을 통해 서명 없는 요청이 거부(`401`)되는지 테스트할 수 있습니다.

```bash
curl -s -o /dev/null -w '%{http_code}\n' -X POST '<GATEWAY_URL>' \
-H 'Content-Type: application/json' \
-H 'Accept: application/json, text/event-stream' \
-d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

---

## ## 마치며

**Amazon Bedrock AgentCore**를 활용하면 복잡한 수동 조회 과정을 질문 하나와 도구 호출 하나로 단축할 수 있습니다. 특히 확인된 사실과 확인하지 못한 공백 영역을 명확히 구분하여 제공함으로써, 운영자가 정확한 다음 점검 단계를 파악할 수 있도록 돕습니다. 이후 파트에서는 다계정 환경에서의 운영 현황 파악과 비용 개선 조치 과정이 다뤄집니다.
    