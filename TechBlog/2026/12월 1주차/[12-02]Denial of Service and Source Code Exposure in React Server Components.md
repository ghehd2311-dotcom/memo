
    # Denial of Service and Source Code Exposure in React Server Components

    링크:
    https://react.dev/blog/2025/12/11/denial-of-service-and-source-code-exposure-in-react-server-components

    ## AI 요약

    # React Server Components 보안 취약점 요약

React 팀은 **React Server Components(RSC)**에서 발견된 추가적인 보안 취약점(서비스 거부 및 소스 코드 노출)에 대한 내용을 공지하고 즉각적인 패치를 권고했습니다. 이번 취약점들은 원격 코드 실행(RCE)과는 무관하며, 기존의 React2Shell 패치는 RCE 방어에 여전히 유효합니다.

## 1. 주요 취약점 내용

* **서비스 거부 (Denial of Service - 고위험, CVSS 7.5)**
  * **CVE 목록**: `CVE-2025-55184`, `CVE-2025-67779`, `CVE-2026-23864`
  * **내용**: 서버 함수(Server Function) 엔드포인트로 조작된 HTTP 요청을 보내면 무한 루프, 메모리 부족(OOM), 과도한 CPU 사용을 유발하여 서버를 중단시킬 수 있습니다.
* **소스 코드 노출 (Source Code Exposure - 중위험, CVSS 5.3)**
  * **CVE 목록**: `CVE-2025-55183`
  * **내용**: 취약한 서버 함수에 악성 HTTP 요청을 보내어 서버 함수의 소스 코드가 외부로 유출될 수 있는 취약점입니다. 패치를 통해 서버 함수 소스 코드의 문자열화(stringification)를 차단하도록 수정되었습니다.

## 2. 영향 받는 버전 및 대응 방안

서버를 사용하지 않거나 React Server Components를 지원하는 프레임워크/번들러를 사용하지 않는 앱은 영향을 받지 않습니다.

* **취약한 버전**: `19.0.0` ~ `19.0.3`, `19.1.0` ~ `19.1.3`, `19.2.0` ~ `19.2.3`
* **해결(패치)된 버전**: `19.0.4`, `19.1.5`, `19.2.4` 이상으로 **즉시 업그레이드**해야 합니다.
* **영향 받는 주요 프레임워크/번들러**: `next`, `react-router`, `waku`, `@parcel/rsc`, `@vitejs/plugin-rsc`, `rwsdk`

## 3. React Native 사용자 가이드

모노레포 환경에서 React Native를 사용하는 경우, 버전 불일치 오류를 방지하기 위해 전체 패키지 대신 아래의 영향받는 패키지만 업데이트해야 합니다.

```bash
# 모노레포 환경에서 업데이트가 필요한 패키지 예시
react-server-dom-webpack
react-server-dom-parcel
react-server-dom-turbopack
```
    