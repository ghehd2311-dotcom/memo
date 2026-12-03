
    # 스마일샤크, AWS Transform 으로 Microsoft SQL Server를 Amazon Aurora PostgreSQL로 현대화한 사례

    링크:
    https://aws.amazon.com/ko/blogs/tech/smileshark-aws-transform-sql-server-aurora-postgresql/

    ## AI 요약

    ## 스마일샤크의 AWS Transform을 활용한 데이터베이스 현대화 사례 요약

### 1. 개요 및 전환 배경
* **핵심 키워드**: **Microsoft SQL Server**, **Amazon Aurora PostgreSQL**, **스마일샤크**, **라이선스 비용 절감**
* **배경**: 레거시 환경에서 코어 기반의 Microsoft SQL Server를 운영할 경우, 시스템 확장이나 가상 머신 사양 변경, 고가용성 구성 시 라이선스 비용과 계약 조건에 대한 부담이 큼.
* **목표**: 상용 데이터베이스 의존도를 낮추고 운영 선택지를 넓히기 위해 **Amazon Aurora PostgreSQL Serverless v2**로의 이기종 전환을 추진함.

---

### 2. AWS Transform for SQL Modernization 활용
* **핵심 키워드**: **에이전틱 AI 서비스**, **스키마 변환**, **AWS DMS**
* **동작 방식**: 
  1. 원본 DB에서 스키마 정보를 **DDL 파일** 형식으로 추출하여 AWS Transform 웹 콘솔에 업로드.
  2. 구조적·의미적·기능적 검증의 3단계 워크플로우를 거쳐 PostgreSQL용 스키마 초안을 생성 및 배포.
  3. 실제 데이터는 **AWS DMS(Database Migration Service)**를 통해 이관함.
* **장점**: DDL을 처음부터 작성하는 수고를 덜고, AI가 생성한 초안을 바탕으로 원본과 대조 및 검토를 진행하여 작업 속도를 크게 가속화함.

---

### 3. 운영 적용 전 주요 검토 사항
* **핵심 키워드**: **문자열 비교 방식**, **인덱스 조건**
* **검토 사례**:
  * **문자열 및 정렬(Collation)**: 대소문자 구분이 없는 검색 동작을 유지하기 위해 일부 컬럼에 ICU Collation을 적용하거나 애플리케이션 레벨에서 처리하도록 범위를 조율함.
  * **데이터 타입 변경**: `BIT` 타입이 `NUMERIC(1,0)`으로 변환되는 등 타입 변경이 쿼리 인덱스 사용 조건에 미치는 영향을 점검하고 조건식을 조정함.

---

### 4. 프로젝트 성과
* **핵심 키워드**: **작업 공수 87% 절감**, **작업 기간 67% 단축**
* **성과 요약**: 담당자 1명이 AWS Transform을 활용하여 스키마 변환 작업을 수행한 결과, 수동 작업 대비 다음과 같은 혁신적인 효율성을 달성함.
  * 투입 인원: **50% 감소**
  * 작업 공수: **87% 감소**
  * 작업 기간: **67% 단축**

```bash
# 데이터베이스 현대화 주요 파이프라인 요약
1. 원본 DB (MS SQL Server) -> DDL 파일 추출
2. AWS Transform 웹 콘솔 업로드 -> Aurora PostgreSQL 스키마 자동 변환
3. 변환 결과 검토 및 예외 사항 보완 (AI 에이전트 활용)
4. AWS DMS를 통한 데이터 이관 및 애플리케이션 검증
```
    