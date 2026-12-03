
    # JWT authentication: Best practices and when to use it

    링크:
    https://blog.logrocket.com/jwt-authentication-best-practices/

    ## AI 요약

    ## # JWT 인증(JSON Web Token Authentication) 가이드 요약

이 문서는 모던 웹 개발에서의 **JWT(JSON Web Token)** 인증 방식, 보안 고려사항, **OAuth 2.0 및 OIDC**와의 관계, 그리고 **서버 사이드 세션(Server-side Session)**과의 비교를 다루고 있습니다.

---

## ## 1. JWT의 구조와 기본 개념
**JWT**는 서버와 클라이언트 간에 데이터를 주고받기 위한 표준 포맷입니다. 주로 인증(Authentication) 및 권한 부여(Authorization)에 사용됩니다.

* **구조**: `(Header).(Payload).(Signature)` 형태의 마침표(.)로 구분된 문자열입니다.
* **Header (JOSE Header)**: 암호화 또는 서명 알고리즘 정보(`alg`) 등을 담고 있습니다.
* **Payload (Claims)**: 사용자 ID, 이름, 권한 등 실제 전달할 데이터(클레임)를 포함합니다. 단, **Base64URL**로 인코딩만 되어 있을 뿐 암호화되지 않으므로 민감한 정보를 담아서는 안 됩니다.
* **Signature**: 서명된 토큰(JWS)의 경우, 위변조를 방지하기 위해 비밀 키(Secret Key)로 생성된 암호화 서명이 포함됩니다.

---

## ## 2. 인증 표준과의 관계 (OAuth 2.0 & OIDC)
* **OAuth 2.0**: 자격 증명을 노출하지 않고 제3자에게 리소스 접근 권한을 부여하는 **인증 프레임워크**입니다. 주로 **Access Token** 발행에 사용됩니다.
* **OpenID Connect (OIDC)**: OAuth 2.0 위에 구축된 **인증 레이어**로, 사용자 신원 정보를 담은 **ID Token**(항상 JWT 형태)을 발급합니다. (예: "Google로 로그인")
* **주의점**: API 호출 시 권한 확인에는 **ID Token이 아닌 Access Token을 사용**해야 합니다.

---

## ## 3. 토큰 저장소와 보안 위협 (XSS vs CSRF)
JWT는 어디에 저장하느냐에 따라 보안 취약점이 달라집니다.

* **localStorage / sessionStorage**: 
  * 자바스크립트로 접근 가능하여 **XSS(크로스 사이트 스크립팅)** 공격에 매우 취약합니다.
* **HttpOnly 쿠키**: 
  * 자바스크립트로 접근할 수 없어 XSS를 방어할 수 있지만, 자동으로 전송되기 때문에 **CSRF(크로스 사이트 요청 위조)** 위험이 있습니다. `SameSite=Strict` 설정을 통해 완화할 수 있습니다.
* **권장 저장 방식**: 
  * **Access Token**은 메모리(인 메모리)에 저장하고, **Refresh Token**은 `HttpOnly`, `Secure`, `SameSite=Strict` 설정이 된 쿠키에 저장하는 것이 안전합니다.

---

## ## 4. 토큰 관리 전략: 만료와 갱신
* **Access Token 수명 단축**: 탈취 시 피해를 최소화하기 위해 수명을 **5~15분** 정도로 짧게 유지합니다.
* **Refresh Token 회전(Rotation)**: 리프레시 토큰을 사용할 때마다 새로운 리프레시 토큰을 발급하고 기존 토큰은 즉시 무효화하여 보안을 강화합니다.

---

## ## 5. JWT vs 서버 사이드 세션
모든 상황에서 JWT가 정답은 아니며, 다음과 같은 경우 전통적인 **서버 사이드 세션**이 더 나은 선택일 수 있습니다.

| 비교 항목 | JWT (JSON Web Token) | 서버 사이드 세션 |
| :--- | :--- | :--- |
| **확장성 (무상태성)** | 우수함 (DB 조회 불필요) | 세션 저장소 필요 (Redis, DB 등) |
| **즉시 무효화 (취소)** | 어려움 (블랙리스트 관리 필요) | 매우 쉬움 (세션 레코드 삭제) |
| **토큰 크기** | 클레임이 많아지면 커짐 | 매우 작음 (세션 ID만 유지) |
| **구현 복잡도** | 높음 (갱신 로직, 저장 전략 필요) | 낮음 (프레임워크 기본 지원) |

---

## ## 6. 프로덕션 환경을 위한 권장 사항
안전한 프로덕션 애플리케이션 구축을 위해 다음 사항들을 조합하여 사용하는 것이 좋습니다.

* 짧은 수명을 가진 **Access Token** 사용
* `RS256` 알고리즘을 이용한 서명 검증
* `HttpOnly` 쿠키를 활용한 **Refresh Token Rotation** 구현
* 프로젝트의 위험 허용 범위에 맞는 명확한 토큰 무효화 전략 수립

```javascript
// 예시: LogRocket 초기화 코드 (클라이언트 사이드)
import LogRocket from 'logrocket';
LogRocket.init('app/id');
```
    