
    # 웅진씽크빅의 AI-Ready Data 기반 콘텐츠 추천 에이전트 구축기 Part 1 – Amazon Neptune으로 콘텐츠용 시맨틱 레이어 만들기

    링크:
    https://aws.amazon.com/ko/blogs/tech/woongjin-ai-ready-data-semantic-layer-part-1/

    ## AI 요약

    ## 웅진씽크빅 AI-Ready Data 기반 콘텐츠 추천 에이전트 구축기 Part 1 요약

### 1. 개요 및 배경
* **웅진씽크빅 AX연구소**는 교육 데이터를 기반으로 AI 서비스를 위한 기반 환경을 구축하고 전사 AI 전환(AX)을 추진하고 있습니다.
* 스마트 학습 서비스인 **웅진스마트올**은 약 500억 건의 학습 데이터를 보유하고 있으나, 콘텐츠 메타데이터가 여러 테이블에 흩어져 있어 콘텐츠 간의 관계를 추적하고 맞춤형 추천을 제공하는 데 한계가 있었습니다.
* 이를 해결하기 위해 **AWS**와 협력하여 **AI Ready Data** 환경을 구축하고, AI가 직접 활용할 수 있는 **시맨틱 레이어(Semantic Layer)**를 설계했습니다.

---

### 2. 프로젝트 목표 및 설계 원칙
* **지식 그래프 구축**: 교육과정, 콘텐츠, 개념을 하나의 **그래프**로 연결합니다.
* **설명 가능한 추천 로직**: 개념 간 선후관계 체인을 활용해 추천 근거를 제시합니다.
* **메타데이터 보강**: 파이프라인과 그래프 구조를 통해 누락된 태그를 찾아 보강합니다.
* **질문 중심 설계**: 데이터베이스 테이블을 먼저 보는 대신, 서비스가 그래프에 던질 질문(유스케이스)에서 출발하여 스키마를 정의했습니다.

---

### 3. 데이터 파이프라인 및 구축 과정
* **아키텍처 구성**:
  * **Amazon RDS**: 원천 데이터 추출 후 **Amazon S3**에 적재
  * **Apache Airflow & Amazon EMR**: 원천 데이터를 **Amazon Neptune**의 `openCypher` 벌크 적재 형식(CSV)으로 변환
  * **Amazon Neptune**: 속성 그래프(Labeled Property Graph)로 지식 그래프 저장 및 질의 처리
* **구현 핵심**:
  * 노드와 관계를 분리하여 적재(`start_loader_job` 활용)하고, 중복 관계 방지를 위해 `updateSingleCardinalityProperties` 옵션을 적용했습니다.
  * 최종적으로 노드 약 91만 개, 관계 약 137만 개(각 라벨/타입 11종) 규모의 지식 그래프를 완성하고 원천 데이터와 개수를 대조 검증했습니다.

```python
# 예시: Amazon Neptune 벌크 적재 실행 코드
client = boto3.client("neptunedata", region_name="<REGION>", endpoint_url="<NEPTUNE_ENDPOINT>")
resp = client.start_loader_job(
    source="s3://<BUCKET>/bulk/nodes/",
    format="opencypher",
    s3BucketRegion="<REGION>",
    iamRoleArn="arn:aws:iam::<ACCOUNT_ID>:role/<NEPTUNE_S3_READ_ROLE>",
    mode="NEW",
    updateSingleCardinalityProperties=True,
    userProvidedEdgeIds=True,
)
```

---

### 4. 주요 활용 및 향후 계획
* **그래프 탐색 쿼리 활용**: 단 한 번의 탐색으로 문항이 측정하는 개념의 선수개념과 연관 영상을 효율적으로 검색할 수 있게 되었습니다.
```cypher
// 예시: 문항이 측정하는 개념의 선수개념을 다루는 영상 찾기
MATCH (q:Question {question_id: $code})-[:MEASURES]->(s:Subconcept)<-[:HAS_SUBCONCEPT]-(con:Concept)
WHERE con.curriculum = $curriculum
MATCH (pre:Subconcept)-[:PREREQUISITE_OF]->(s)
MATCH (pre)<-[:MEASURES]-(:Question)-[:QUESTION_IN_CHAP]->(c:Chap)<-[:VIDEO_IN_CHAP]-(v:Video)
RETURN s.subconcept_name AS concept, pre.subconcept_name AS prerequisite, count(DISTINCT v) AS videos
LIMIT 10
```
* **향후 과제**: 
  1. 비식별화된 **학습자 노드**를 그래프에 포함하여 이력 기반 개인화 추천으로 확장
  2. LLM을 활용한 콘텐츠-개념 간 관계(`TEACHES_CONCEPT`) 추출 및 메타데이터 자동 보강
  3. 콘텐츠 담당자가 지식맵을 직접 활용할 수 있는 환경 고도화
    