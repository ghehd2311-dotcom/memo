
    # Collecting Web Behavior Logs at Karrot: Building the KarrotAnalytics Web SDK

    링크:
    https://medium.com/daangn/collecting-web-behavior-logs-at-karrot-building-the-karrotanalytics-web-sdk-16b483ca404b?source=rss----4505f82a2dbd---4

    ## AI 요약

    ## 당근(Karrot) 웹 분석 SDK 개발 요약

당근(Karrot) 데이터 팀의 프론트엔드 엔지니어 Mika가 작성한 글로, 기존 앱 중심의 사용자 행동 로깅 시스템(**KarrotAnalytics**)을 웹 환경으로 확장하기 위해 **KarrotAnalytics Web SDK**를 구축한 과정과 기술적 고민을 다룹니다.

---

## 1. 배경 및 도입 이유
* **데이터 단절 문제:** 기존 앱 로그는 내부 시스템인 **KarrotAnalytics**에, 웹 로그는 서드파티 서비스에 분산되어 있어 앱과 웹 데이터를 통합 분석하기 어려웠습니다.
* **통합의 이점:** 웹 로깅을 내부 시스템으로 가져오면서 앱과 웹의 사용자 여정을 하나의 플랫폼에서 추적할 수 있게 되었으며, 내부 도구 활용, 일관된 명명 규칙 적용, 데이터 소유권 확보(샘플링 비용 절감)가 가능해졌습니다.

---

## 2. 웹 이벤트의 특성과 정책 수립
앱과 달리 웹 환경은 다음과 같은 특성이 있어 별도의 정책이 필요했습니다.
* **로그인 부재:** 사용자가 로그인하지 않고 익명으로 방문하는 경우가 많아 사용자 대신 **브라우저 ID**(`web_device_id`)로 식별합니다.
* **봇(Bot) 트래픽:** 검색 크롤러, AI 봇, 헤드리스 브라우저 등으로 인해 데이터가 왜곡될 수 있어, 데이터를 무조건 삭제하기보다 **`is_bot` 컬럼으로 태깅**하여 분석 시 필터링하도록 설계했습니다.
* **세션 정의:** 명확한 시작과 끝이 없는 웹의 특성을 고려하여, 마지막 활동 이후 **30분 동안 활동이 없으면 방문(세션)이 종료**되는 것으로 정의했습니다.

---

## 3. KarrotAnalytics Web SDK 핵심 구현
SDK는 최소한의 API(`init`, `track`)를 제공하면서 내부적으로 복잡한 웹 환경의 예외 상황을 처리합니다.

* **브라우저 고유 ID 및 세션 관리:** 
  * 첫 방문 시 UUID를 생성하고 `localStorage`에 저장하며, 프라이빗 브라우징 등 저장소 사용 불가 환경에서는 메모리에 유지합니다.
  * 30분 타임아웃은 타이머(`setTimeout`) 대신 읽기 시점에 타임스탬프를 비교하는 방식을 사용하여 백그라운드 탭이나 MPA 환경에서의 오작동을 방지합니다.
* **서버 측 봇 감지:** 
  * 브라우저가 보낸 정보는 위변조가 가능하므로, 수집 서버와 Flink(클렌징 단계)에서 HTTP 요청 헤더의 **User-Agent**와 자동화 플래그(`navigator.webdriver`)를 기반으로 봇 여부를 판정합니다.
* **호스트 앱 보호 (Invariants):**
  * SDK 오류가 호스트 제품 전체로 전파되지 않도록 예외를 삼키고(`try-catch`), 서버 사이드 렌더링(SSR) 환경과 `shutdown()` 시의 안전성을 보장합니다.
* **안정적인 데이터 전송:**
  * 이벤트를 버퍼링하여 전송하며, 페이지가 언로드될 때는 `navigator.sendBeacon`을 활용합니다.
  * 네트워크 실패 시 **지수 백오프(Exponential Backoff)** 전략(3초 시작, 최대 30초 제한)을 적용해 재시도합니다.
* **기본 이벤트 자동 수집 (Autocapture):**
  * `web_first_visit`, `web_session_start`, `web_page_view`, `web_page_leave` 등의 이벤트를 MPA, SPA, SSR, bfcache(뒤로 가기 캐시) 등 다양한 렌더링 환경에 맞춰 정확하게 수집합니다.

---

## 4. 개발자 도구 및 생태계
* **크롬 확장 프로그램:** 3초 단위로 일괄 처리(batching)되고 압축(gzip)되어 네트워크 탭에서 확인하기 어려운 로그를 개발자 도구 내에서 직접 검사할 수 있도록 지원합니다.
* **AI 및 MCP 연동:** 로깅 컨벤션을 스킬(Skill) 패키지로 만들어, AI 에이전트와 **MCP(Model Context Protocol)**를 통해 이벤트 명명, 중복 확인, 데이터 계보(Lineage) 조회가 가능하도록 구현했습니다.
    