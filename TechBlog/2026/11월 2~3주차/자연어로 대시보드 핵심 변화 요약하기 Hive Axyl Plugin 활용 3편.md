
    # 자연어로 대시보드 핵심 변화 요약하기: Hive Axyl Plugin 활용 3편

    링크:
    https://on.com2us.com/tech/hive-axyl-plugin-dashboard-summary/

    ## AI 요약

    제공된 데이터를 바탕으로 주요 내용을 요약한 결과입니다.

## 1. Hive Axyl Plugin을 활용한 자연어 기반 데이터 분석
* **자연어 지표 조회 및 세그먼트 관리**: ChatGPT에 **Hive Axyl Plugin**을 설치하여 **자연어**로 **애널리틱스** 지표를 조회하고, 이용자 조건을 지정해 세그먼트 및 리텐션을 생성할 수 있습니다.
* **차트 및 대시보드 자동 구성**: 반복적인 설정 없이 자연어로 차트와 대시보드 구성을 요청할 수 있으며, 실행 전 사용자 승인 과정을 거칩니다.

## 2. 데이터 및 수익 관리
* **BigQuery 원본 데이터 활용**: **빅쿼리**(BigQuery)의 `habq-storage` 프로젝트에서 **SQL**을 이용해 이벤트 원본 데이터를 직접 조회할 수 있습니다. (UTC 시간의 KST 변환 및 중복 제거 필요)
* **예상 수익금 확인**: 구글 플레이와 애플 앱스토어의 결제 건에 대해 수수료와 세금을 반영한 **예상수익금** 메트릭을 제공하여 정산 전 수익 흐름을 파악할 수 있습니다.

## 3. 개발 및 테스트 자동화의 AI 활용
* **E2E 테스트 자동화**: AI와 **Playwright**를 활용하여 테스트 스펙 파일 정의부터 실행 및 결과 확인까지 **테스트자동화** 환경을 구축하고 있습니다.
* **개발 생산성 향상**: 코드 작성 외에도 **AI활용**(ClaudeCode, Codex 등)을 통해 Jira 일감 정리, PR 검토, 코드 흐름 파악 등 '코드 밖의 일'까지 효율화하고 있습니다.
* **AI 시대의 게임 개발**: 생성형 **AI게임개발** 환경(유니데브, 유니코드27 등)의 도입으로 한 개인이 다루는 개발 범위가 넓어지고 아이디어 구현 시간이 단축되고 있습니다.

```sql
-- BigQuery 원본 데이터 조회 예시 (날짜 파티션 및 중복 제거)
SELECT 
  DATETIME(dateTime, 'Asia/Seoul') as kst_time,
  *
FROM `habq-storage.dataset.events`
WHERE _PARTITIONDATE = '2023-10-25'
  AND checksum IS NOT NULL
```
    