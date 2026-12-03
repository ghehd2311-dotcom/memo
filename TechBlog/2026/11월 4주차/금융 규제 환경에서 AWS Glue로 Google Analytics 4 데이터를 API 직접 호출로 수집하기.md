
    # 금융 규제 환경에서 AWS Glue로 Google Analytics 4 데이터를 API 직접 호출로 수집하기

    링크:
    https://aws.amazon.com/ko/blogs/tech/ingest-ga4-data-in-regulated-environments-using-aws-glue/

    ## AI 요약

    ## 금융 규제 환경에서 **AWS Glue**로 **Google Analytics 4 (GA4)** 데이터 수집하기

### 1. 개요 및 배경
금융 규제 환경에서는 보안을 위해 워크로드를 인터넷에서 격리하고 외부 통신을 통제된 경로로만 허용합니다. 프라이빗 서브넷 환경에서 실행되는 **AWS Glue** 작업이 외부 서비스인 **GA4** API를 호출하려면 프록시를 경유해야 합니다. 
기본 제공되는 네이티브 커넥터는 프록시 미지원 및 사용자 계정 기반(`AUTHORIZATION_CODE`) 인증으로 인한 토큰 만료 문제가 있어, 본 문서에서는 **직접 API 호출 방식**을 활용하는 아키텍처를 다룹니다.

---

### 2. 주요 아키텍처 및 인증 방식
- **인증 방식**: 개인 키 대신 **Google Cloud 서비스 계정**과 **AWS KMS(Key Management Service)**를 활용한 **JWT(JSON Web Token)** 서명 방식을 사용합니다.
- **보안성**: KMS의 개인 키는 외부로 유출되지 않으며, 사용자 계정에 종속되지 않아 담당자 변경 시에도 수집이 중단되지 않습니다.
- **통신 경로**: 
  - 외부 API 호출은 **포워드 프록시**를 경유하여 추적 가능하도록 구성합니다.
  - AWS 서비스(KMS, S3) 통신은 **VPC 엔드포인트**를 통해 프록시를 우회합니다.

---

### 3. 구현 단계별 핵심 코드

#### 단계 1: AWS KMS를 이용한 JWT 서명
```python
import base64, boto3, json, time

def _b64url(data):
    if isinstance(data, str):
        data = data.encode("utf-8")
    return base64.urlsafe_b64encode(data).rstrip(b"=").decode("utf-8")

def get_access_token(kms_client, http_session, sa_email, gcp_key_id, kms_key_id):
    now = int(time.time())
    header = _b64url(json.dumps({"alg": "RS256", "typ": "JWT", "kid": gcp_key_id}))
    claims = _b64url(json.dumps({
        "iss":   sa_email,
        "scope": "https://www.googleapis.com/auth/analytics.readonly",
        "aud":   "https://oauth2.googleapis.com/token",
        "iat":   now,
        "exp":   now + 3600,
    }))
    signing_input = f"{header}.{claims}".encode("utf-8")
    
    signature = kms_client.sign(
        KeyId=kms_key_id,
        Message=signing_input,
        MessageType="RAW",
        SigningAlgorithm="RSASSA_PKCS1_V1_5_SHA_256",
    )["Signature"]
    
    signed_jwt = f"{header}.{claims}.{_b64url(signature)}"
    return signed_jwt
```

#### 단계 2: 프록시 경유 및 액세스 토큰 발급
```python
import os, requests
from requests.adapters import HTTPAdapter
from urllib3.util.retry import Retry

def enable_proxy(env):
    proxy = f"http://proxy.{env}.<internal-domain>:3128"
    os.environ["https_proxy"] = os.environ["http_proxy"] = proxy
    os.environ["no_proxy"] = ".amazonaws.com,.aws.internal"

def build_http_session():
    s = requests.Session()
    retry = Retry(total=4, backoff_factor=1.5,
                  status_forcelist=[429, 500, 502, 503, 504],
                  allowed_methods=["GET", "POST"], raise_on_status=False)
    s.mount("https://", HTTPAdapter(max_retries=retry))
    return s
```

#### 단계 3: GA4 Data API 호출
```python
def run_report(http_session, token, property_id, dims, mets, date_from, date_to):
    url = f"https://analyticsdata.googleapis.com/v1beta/properties/{property_id}:runReport"
    headers = {"Authorization": f"Bearer {token}", "Content-Type": "application/json"}
    body = {
        "dimensions":  [{"name": d} for d in dims],
        "metrics":     [{"name": m} for m in mets],
        "dateRanges":  [{"startDate": date_from, "endDate": date_to}],
    }
    resp = http_session.post(url, json=body, headers=headers, timeout=120)
    if resp.status_code != 200:
        raise Exception(f"runReport 실패 | status={resp.status_code} | {resp.text[:300]}")
    return resp.json().get("rows", [])
```

---

### 4. 결론
- **AWS Glue**와 **AWS KMS**, **포워드 프록시**를 조합하면 추가적인 외부 Python 라이브러리 설치 없이도 금융 규제 환경에서 안전하게 **GA4** 데이터를 수집할 수 있습니다.
- 모든 외부 통신은 프록시 로그에 기록되어 감사(Audit) 요건을 충족하며, 수집된 리포트는 **Amazon S3**에 Parquet 형태로 적재되어 후속 분석에 활용됩니다.
    