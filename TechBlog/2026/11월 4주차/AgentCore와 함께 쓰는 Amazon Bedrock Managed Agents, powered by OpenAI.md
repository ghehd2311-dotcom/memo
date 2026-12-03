
    # AgentCore와 함께 쓰는 Amazon Bedrock Managed Agents, powered by OpenAI

    링크:
    https://aws.amazon.com/ko/blogs/tech/agentcore-managed-agents-openai/

    ## AI 요약

    제공된 AWS 기술 블로그 데이터를 규칙에 맞춰 3000자 이내로 요약했습니다.

---

## # Amazon Bedrock Managed Agents와 AgentCore 개요

에이전트 운영에는 모델 외에도 추론과 행동의 루프, 세션 상태 유지, 컨텍스트 압축, 실패 복구 및 실행 환경을 통합한 **하네스(Harness)**가 필수적입니다. **Amazon Bedrock Managed Agents**(코드명: BMA)는 AWS가 관리형으로 OpenAI의 Codex 하네스와 모델 추론을 **Amazon Bedrock** 안에서 제공하는 서비스입니다. 

에이전트의 명령과 로컬 도구는 고객 계정의 **AgentCore Runtime** 또는 자체 호스팅 컴퓨팅에서 실행되며, 하네스 운영은 AWS에 맡기고 세션 격리, 자격 증명 분리, 관측 등의 장치는 고객 계정 내 **AgentCore 모듈**을 통해 구축할 수 있습니다.

---

## ## 1. Managed Agents 주요 구성 및 실행 방식

* **주요 구성 요소**: 대화 상태를 유지하는 **세션**, 메시지 처리 단위인 **턴**, 명령을 실행하는 **실행 환경(Runtime/자체 호스팅)**, 결과가 저장되는 **아이템**, 실시간 진행 상황인 **이벤트 스트림**, AWS 연동에 쓰이는 **세션 역할**이 있습니다.
* **실행 환경**: 세션마다 격리된 microVM인 **AgentCore Runtime**을 사용하면 호스트 직접 운영 없이 프라이빗 리소스 액세스가 가능합니다. 반면 자체 호스팅 컴퓨팅은 기존 인프라를 그대로 활용할 수 있습니다.
* **시작 경로**: AgentCore CLI 템플릿, 공식 예제 번들(CDK), REST API 및 OpenAI SDK 직접 호출 경로를 지원합니다.
* **플랫폼 버전**: microVM Runtime은 V1과 V2를 지원하며, V2는 스냅샷 복원을 통해 일정한 콜드 스타트를 보장하지만 초기 실행 시 인증 로드 등으로 첫 턴 지연이 발생할 수 있습니다.

```bash
# AgentCore CLI로 관리형 에이전트 프로젝트 생성 및 배포 예시
npm install -g @aws/agentcore
agentcore create --name MyManagedAgent --template environment-python-bma
cd MyManagedAgent
agentcore deploy
```

---

## ## 2. AgentCore 모듈을 통한 역할 분담과 조합 루프

모듈별 역할을 분담하고 유기적으로 연결하면 별도의 모델 재학습 없이도 에이전트의 성능과 보안을 지속해서 개선할 수 있습니다.

* **Runtime 및 Gateway**: 실행 환경을 격리하고 도구 대상 인증을 Gateway의 아웃바운드 인증에 위임하여 에이전트 셸 권한과 도구 자격 증명을 분리합니다.
* **Observability**: CloudWatch를 통해 Runtime 세션, 스팬, 로그를 수집하며 **환경 ID**와 **turn_id**를 기반으로 Managed Agents 아이템과 이력을 상호 연결합니다.
* **Evaluations 및 Memory**: 
  * **Evaluations**를 통해 다른 판정 모델과 코드로 결과를 객관적으로 채점합니다.
  * 판정을 통과한 유효한 결과만 **Memory**에 기록하여 다음 세션의 지침(Instructions)에 참고 데이터로 주입합니다.

---

## ## 3. 장애 분석 데모 및 권한/보안 설계

* **장애 분석 데모 시나리오**: 결제 API(`checkout-api`) 설정 배포 후 발생한 503 오류 및 `PoolAcquireTimeout` 원인을 분석하는 RCA(Root Cause Analysis) 데모입니다. 
* **최소 권한 원칙**: 세션 역할에는 선택한 모델 추론과 Runtime 제어 권한만 부여하고, Runtime 실행 역할에는 불필요한 모델 호출 및 로그 읽기 권한을 명시적으로 거부합니다. 또한 간접 프롬프트 주입(Indirect Prompt Injection) 방어를 위해 에이전트에게 노출되는 도구는 인수가 없는 제한된 MCP 도구 6개로 한정했습니다.
* **혼동된 대리자 방지**: IAM 신뢰 정책에 `aws:SourceAccount` 및 `aws:SourceArn` 조건 키를 적용하여 교차 서비스 혼동된 대리자 공격을 예방합니다.

---

## ## 4. Observability, Memory, Evaluations 연동 및 테스트 결과

* **Observability**: CLI 템플릿 로그와 아이템을 `turn_id`로 연결하여 에이전트 판단과 시스템 실행 로그를 통합 추적할 수 있으며, 오류 상태 코드나 재시작 로그에 대한 경보 설정이 필수적입니다.
* **Memory 테스트**: 이벤트를 기록한 뒤 의미·요약 전략을 통해 추출된 데이터(예: 자원 상한 우선순위)가 다음 세션의 프롬프트 지침에 반영되어 응답 우선순위를 변화시킴을 확인했습니다. 단, 메모리 오염(Memory Poisoning)을 막기 위해 앱 수준에서의 대상 선별과 네임스페이스 격리가 필요합니다.
* **Evaluations 테스트**: 에이전트 모델과 분리된 별도의 판정 모델(`openai.gpt-5.6-sol`)을 사용한 사용자 지정 평가자 및 코드 기반 평가자(Lambda) 테스트 결과, 잘못된 원인을 지목하거나 허위 근거를 인용한 대조용 답을 정확하게 필터링(0.0점)해 냄을 검증했습니다.

---

## ## 5. 운영 시 주의사항 및 프리뷰 제약

* **오류 처리 및 페이지 매김**: 이벤트 스트림은 `Accept: text/event-stream` 헤더를 지정해 사용하며, 아이템 목록 조회 시 `order=asc`와 `after` 커서를 이용해 시간순으로 누락 없이 처리해야 합니다. 재전송 전에는 반드시 세션/아이템 상태를 확인하여 중복 실행을 방지해야 합니다.
* **리소스 정리**: 세션 삭제 후 Runtime 정의, CloudFormation 스택, 로그 그룹, KMS 키 등 잔여 리소스와 Evaluations/Memory 관련 설정을 수동으로 정리해야 합니다.
* **공개 프리뷰 제약**: 현재 `bedrock-mantle` 엔드포인트만 사용 가능하며, 교차 리전 추론 프로파일, 서브에이전트, 내장 장기 메모리 등은 프리뷰 단계에서 지원되지 않으므로 서비스 구성 시 유의해야 합니다.
    