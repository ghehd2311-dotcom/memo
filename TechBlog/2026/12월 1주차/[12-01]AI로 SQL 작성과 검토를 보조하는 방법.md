
    # AI로 SQL 작성과 검토를 보조하는 방법

    링크:
    https://blog.bespinglobal.com/post/how-to-use-ai-to-assist-sql-writing-and-review/?utm_source=rss&utm_medium=rss&utm_campaign=how-to-use-ai-to-assist-sql-writing-and-review

    ## AI 요약

    ## AI 기반 **SQL** 작성 및 검토 가이드 요약

Databricks Genie Code, Google BigQuery Gemini, Microsoft Fabric Copilot, Snowflake Copilot 등 다양한 플랫폼에서 **AI**를 활용한 **SQL** 생성 및 보조 기능을 제공하고 있습니다. **AI**는 쿼리 작성 생산성을 크게 높여주지만, 잘못된 쿼리는 비용 증가, 보고서 오류, 데이터 변조를 유발할 수 있으므로 **“빠르게 만들기”**와 **“안전하게 검토하기”**를 병행해야 합니다.

---

## 1. **AI**를 활용한 **SQL** 작성 핵심 요령

* **구체적인 입력 제공하기:** 단순한 요청("매출 집계 쿼리 만들어줘") 대신 목적, 대상 테이블, 주요 컬럼, 결과 grain, 기간 조건, 제외 조건, join 기준, null 처리, 중복 처리 등을 명시해야 합니다.
* **스키마와 컬럼 설명 정비하기:** `dt`, `amt` 같은 모호한 이름 대신 `order_status_code`처럼 의미 있는 이름을 사용하고, **column descriptions**를 제공해야 **AI**가 정확히 해석할 수 있습니다.
* **구조화된 자연어 요청:** 프롬프트를 체계적으로 작성하여 **AI**가 임의로 비즈니스 로직을 채우지 않도록 유도합니다.

---

## 2. **AI**가 생성한 **SQL** 검토 및 실행 전 체크리스트

**AI**가 만든 **SQL**은 완성본이 아닌 **초안**으로 취급해야 합니다. 

### 읽기 쿼리 주요 체크리스트
* partition filter 포함 여부
* 필수 컬럼만 `SELECT` 하는지 확인
* **Join**으로 인한 중복 집계(`one-to-many` 관계 등) 발생 여부
* 날짜 기준 및 **timezone**(`Asia/Seoul` 등) 설정 확인
* **null** 처리 및 **grain** 일치 여부

### DML(변경) 쿼리 주요 체크리스트
* `UPDATE`, `DELETE`, `MERGE`, `INSERT OVERWRITE` 포함 여부 (운영 테이블 대상 시 각별한 주의)
* 백업, 롤백 방안 및 승인자 확인 유무

---

## 3. 안전한 **AI** 활용 방법 및 프롬프트 패턴

* **검증 쿼리 동시 요청:** 결과만 뽑는 쿼리뿐만 아니라 원천 row count 확인, 필터 전후 비교, null/중복 key 확인 등의 검증 쿼리를 함께 생성하도록 요청합니다.
* **프롬프트 템플릿 활용:** 아래와 같은 고정 프롬프트를 활용해 위험 요소를 사전에 차단합니다.

```sql
-- SQL 생성용 프롬프트 예시
아래 요구사항을 기준으로 read-only SQL을 작성해줘. 
SQL dialect는 지정한 기준을 따르고, CTE로 단계별로 분리해줘. 
각 CTE에는 주석으로 역할을 적어줘. partition filter를 반드시 포함하고, 
결과 검증 쿼리 3개를 함께 작성해줘.
```

---

## 4. **Text-to-SQL**의 한계와 환경 구축

* **한계점:** 비즈니스 용어의 모호함(예: "활성 고객" 또는 "매출"의 정의가 회사마다 다름)으로 인해 **AI**가 임의로 해석할 위험이 있습니다. 지표는 **metric dictionary**나 **semantic layer**로 관리해야 합니다.
* **권장 환경:** 의미 있는 테이블/컬럼명 지정, **column description** 작성, **curated view** 활용 등이 뒷받침되어야 **AI** 보조 기능의 품질을 극대화할 수 있습니다.
    