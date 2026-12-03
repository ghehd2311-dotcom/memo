
    # 실리콘투의 바이브코딩 에셋을 위한 AWS 기반 표준 배포 파이프라인 구축기

    링크:
    https://aws.amazon.com/ko/blogs/tech/silicon2-vibe-coding-assets-aws-deployment-pipeline/

    ## AI 요약

    # 실리콘투의 AWS 기반 표준 배포 파이프라인 구축 요약

## 1. 개요 및 배경
실리콘투는 전사에 AI 도구를 도입하며 사내 데이터 조회를 위한 **MCP(Model Context Protocol)** 서버를 제공하기 시작했습니다. 이를 통해 현업 직원이 **바이브코딩(vibe coding)**으로 직접 생성한 업무용 대시보드(에셋)를 안전하게 사내 서비스로 공유하기 위해, 인프라보안팀과 개발팀은 **AWS** 기반의 표준 배포 체계를 구축했습니다.

## 2. 팀별 역할 및 워크플로 분리
에셋 운영 효율성과 보안을 위해 역할을 명확히 분담했습니다.
- **현업**: 업무 기준 수립(집계 대상, 계산 규칙), 결과 검수
- **개발팀**: 데이터 수집·정제 코드 개발 및 데이터 계약 관리
- **인프라보안팀**: AWS 리소스 관리, 배포 권한 제어, 사용자 인증 및 운영

배포 대상은 **인프라(AWS CDK)**, **백엔드(AWS Lambda)**, **화면(정적 파일)**으로 독립적으로 분리하여 관리합니다.

## 3. 핵심 아키텍처 및 기술 스택
- **CI/CD 및 인증**: **GitHub Actions**와 **OpenID Connect(OIDC)**를 활용하여 장기 액세스 키 없이 안전하게 배포합니다.
- **데이터 조회 및 갱신**: 
  - **Amazon EventBridge Scheduler**와 **AWS Step Functions**를 통해 평일 일정 간격으로 데이터 수집·정제를 자동화합니다.
  - 공통 수집 함수는 VPC 내에서 내부 NLB 및 S3 게이트웨이 엔드포인트를 통해 MCP 서버에 접근합니다.
- **보안 및 접근 제어**:
  - 사내 통합 SSO를 **Amazon ECS**와 **ALB**로 구축하고, **Lambda@Edge**를 통해 쿠키 내 ID 토큰 검증 및 인증 흐름을 관리합니다.
  - CloudFront와 **OAC(Origin Access Control)**를 연동해 비공개 S3 버킷의 정적 파일에 안전하게 접근합니다.

```json
{
  "Condition": {
    "StringEquals": {
      "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
      "token.actions.githubusercontent.com:sub": [
        "repo:example-org/web-repo-a:ref:refs/heads/main"
      ]
    }
  }
}
```

## 4. 화면 배포와 데이터 파일의 분리 보호
화면 정적 파일과 백엔드가 생성하는 데이터 파일(`data.csv` 등)이 동일한 S3 서빙 버킷 경로를 사용할 때 덮어쓰기나 삭제를 방지하기 위해 다음과 같이 조치했습니다.
- 화면 배포 시 `--delete` 옵션을 제거하고 허용된 파일 확장자만 업로드하도록 제한했습니다.
- 배포 스크립트를 통해 배포 전후 데이터 파일의 상태(`ETag`, `VersionId`, `ContentLength`)를 비교 검증합니다.

## 5. 결론 및 향후 계획
이번 표준화 파이프라인 구축을 통해 현업은 반복적인 데이터 정제 업무에서 벗어나 AI 토큰을 본래의 데이터 분석에 활용할 수 있게 되었습니다. 향후 실리콘투는 에셋 접수부터 배포까지의 과정을 자동화하고, 사용자 입력 기능을 갖춘 **Type 2(서비스형 에셋)**까지 표준 배포 체계를 확대할 계획입니다.
    