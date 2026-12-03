
    # Amazon Bedrock 및 Amazon Neptune을 이용한 미래에셋증권의 상품지식 온톨로지 및 상품AI검색 서비스구축기 ( 혁신금융서비스 )

    링크:
    https://aws.amazon.com/ko/blogs/tech/miraeasset-sercurites-knowledgedb-ontology/

    ## AI 요약

    ## 미래에셋증권의 **Amazon Bedrock** 및 **Amazon Neptune** 기반 상품 AI 검색 서비스 구축 요약

### 1. 프로젝트 배경 및 문제점
* **AI-Ready Data** 부재: 생성형 AI 프로젝트가 실패하는 주원인은 모델 성능이 아닌 데이터 준비 상태의 미비에 있음.
* **데이터 단절**: 사내 시스템 DB, 외부 공시정보, 수작업 내부 문서, 전문 리서치 자료 등 4개 영역이 서로 연결되지 않아 **Cross-domain 검색** 및 관계형 질의(예: "삼성전자 자회사를 편입한 ETF")가 불가능함.
* **기존 검색의 한계**: 단순 **LIKE 검색**(키워드 일치) 방식에 의존하여 유사어, 의미 기반, 복합 조건 검색을 수행하지 못함.

---

### 2. **Target 아키텍처** 및 지식 구축
* **보안 및 네트워크**: **AWS Control Tower**와 **AWS Transit Gateway**를 활용해 모든 온프레미스와 AWS 간 네트워크를 Private로 구성함.
* **계정 구성**: 
  * AWS 데이터 플랫폼 계정 (공시 데이터 수집)
  * AWS 지식DB 운영 계정 (**Amazon EKS**, **Aurora PostgreSQL**, **Amazon Neptune**, **Amazon OpenSearch Service**)
  * AWS AI Governance 계정 (**AI Gateway**로 LLM 호출 통제)
  * AWS 지식DB AI 계정 (**Amazon Bedrock**의 파운데이션 모델 호출)
* **문서 파싱 및 지식 추출**: VLM 기반 문서 파싱 모델을 통해 PDF/HTML 문서를 Markdown으로 변환하고, **역량질문(CQ)**을 정의하여 **온톨로지** 및 **지식그래프**(RDF/LPG)로 구축함.

```
[원천 데이터] -> [Document Parsing] -> [Graph Indexing (Amazon Bedrock)] 
-> [지식 적재 (Aurora PostgreSQL, Neptune, OpenSearch)]
```

---

### 3. **상품검색 Assistant Agent** (P-E-W 구조)
답변 정확도와 확장성을 높이기 위해 Assistant Agent를 세 가지 역할로 분리함:
* **Planner Agent**: 대화 맥락을 파악하고 검색 계획(Plan)을 수립함.
* **Executor Agent**: 독립 요청은 병렬, 의존 요청은 순차(Wave)로 실행하여 근거를 수집함.
* **Writer Agent**: 수집된 근거 원문만을 활용해 문장별 출처와 함께 답변을 작성함 (**할루시네이션 방지**).

---

### 4. 주요 성과 및 결과
* **정확도 및 속성 개선**: 자체 평가 시스템 기준 평균 점수가 **0.450에서 0.828로 84% 향상**되었으며, 첫 답변 토큰 생성 시간은 25% 단축됨.
* **혁신금융서비스 등록**: 2026년 8월 미래에셋증권의 1호 혁신금융서비스로 실제 운영에 돌입하여, PB 중심의 450명 이상 사용자가 복합 질의 업무에 활용 중임.
    