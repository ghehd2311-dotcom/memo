
    # Deploy a Remix+Drizzle Shopify App on Cloudflare Pages, D1 & KV

    링크:
    https://codefrontend.com/deploy-shopify-apps-on-cloudflare/

    ## AI 요약

    ## Shopify 앱을 **Cloudflare Pages**, **D1**, **KV** 환경에 **Remix**와 **Drizzle ORM**을 활용하여 배포하는 방법

이 문서는 **Shopify 앱**을 **Cloudflare** 인프라(Pages, D1, KV)에서 실행하고 배포하기 위한 단계별 가이드입니다. **Remix** 프레임워크와 **Drizzle ORM**을 결합하여 빠르고 확장 가능한 서버리스 앱을 구축하는 방법을 설명합니다.

---

## 1. Cloudflare를 선택하는 이유

* **Cloudflare Pages**: 서버리스 에지(Edge) 런타임을 제공하여 사용자와 가까운 곳에서 백엔드 코드를 실행하며, 콜드 스타트 지연이 없습니다.
* **D1 Database**: 에지 환경에 최적화된 SQLite 기반의 서버리스 데이터베이스(퍼블릭 베타)입니다.
* **Cloudflare Workers KV**: Shopify 세션을 저장하기 위한 키-값(Key-Value) 저장소로, CDN을 통해 매우 빠른 읽기 속도를 보장합니다.

---

## 2. 프로젝트 설정 및 초기화

### 단계 0: Shopify 파트너 계정 및 개발 스토어 생성
* **Shopify 파트너 계정**에 가입한 후, 앱 테스트를 위한 **개발 스토어(Development Store)**를 생성합니다.

### 단계 1: Remix로 Shopify 앱 초기화
Shopify CLI를 사용하여 기본 Remix 기반 Shopify 앱을 생성합니다.

```bash
npm run dev
```
(개발 서버 실행 후 앱을 생성하고 개발 스토어와 연결합니다. 완료되면 `Ctrl+C` 등으로 서버를 중지합니다.)

---

## 3. Cloudflare용 설정 업데이트

### 패키지 설치 및 설정
Cloudflare 종속성을 설치하고 `package.json`과 설정을 변경합니다.

```bash
npm i @remix-run/cloudflare @remix-run/cloudflare-pages @shopify/shopify-app-session-storage-kv @remix-run/css-bundle
npm i -D @cloudflare/workers-types wrangler
```

`package.json`의 `start` 스크립트를 수정하여 로컬 개발 환경에서 Wrangler를 사용합니다:
```json
"start": "wrangler pages dev ./public --live-reload --kv=SESSION"
```

### TypeScript 및 서버 설정
* `tsconfig.json`의 모듈 해상도를 `Bundler`로 변경하고 ESModules 호환성을 설정합니다.
* 루트 디렉토리에 환경 변수를 로더와 액션에 전달하기 위한 `server.ts` 파일을 생성합니다.
* `remix.config.js`를 수정하여 `wrangler pages dev`를 통한 로컬 개발 환경을 구성합니다. Shopify CLI가 생성하는 환경 변수를 `.dev.vars` 파일에 자동으로 동기화하도록 설정합니다.

---

## 4. Shopify 설정 수정 (`process.env` 대체)

Cloudflare 환경에서는 `process.env`를 직접 사용할 수 없으므로, **Context**를 통해 환경 변수를 전달받도록 수정해야 합니다.

* `shopify.server.ts` 파일을 수정하여 Shopify 객체를 함수형태로 감싸고, 세션 스토리지를 `KVSessionStorage`로 교체합니다.
* `entry.server.tsx`, `root.tsx`, 그리고 각 라우트(`app/routes/*`) 파일들에서 Node.js 모듈 임포트를 Cloudflare 용으로 변경하고 `process.env`를 `context.env`로 교체합니다.

---

## 5. Drizzle ORM과 D1 데이터베이스 연동

### D1 데이터베이스 설정
1. Cloudflare 문서에 따라 새로운 **D1 데이터베이스**를 생성합니다.
2. 프로젝트 루트에 `wrangler.toml` 파일을 생성하고 데이터베이스 자격 증명 및 바인딩 설정을 추가합니다.

### Drizzle 설치 및 구성
```bash
npm i drizzle-orm
npm i -D drizzle-kit
```

* `drizzle/schema.ts`에 테스트용 테이블 스키마를 정의합니다.
* `drizzle.config.ts` 설정 파일을 생성합니다.
* `app/db.server.ts`를 생성하여 D1 데이터베이스와 Drizzle을 연결합니다.

### 로컬 마이그레이션 실행
```bash
npx drizzle-kit generate:sqlite
npx wrangler d1 execute <DATABASE_NAME> --local --file=./drizzle/migrations/0000_xxxx.sql
```

---

## 6. 프로덕션 배포

### 데이터베이스 및 앱 배포
1. **원격 D1 마이그레이션 실행**:
   ```bash
   npx wrangler d1 execute <DATABASE_NAME> --file=./drizzle/migrations/0000_xxxx.sql
   ```
2. **Cloudflare Pages 배포**:
   GitHub 저장소를 연결하거나 Wrangler CLI를 통해 정적 빌드 파일을 배포합니다.
   ```bash
   npx wrangler pages project create
   npx wrangler pages deploy
   ```

### Cloudflare 대시보드 설정
* **KV Namespace 바인딩**: `Workers & Pages` > `KV`에서 네임스페이스를 생성하고, 앱의 `Settings` > `Functions`에서 `SESSION`으로 바인딩합니다.
* **D1 바인딩**: 동일한 메뉴에서 D1 데이터베이스를 `DB` 변수로 바인딩합니다.
* **환경 변수 설정**: `.dev.vars`에 정의된 Shopify 환경 변수들을 프로덕션 환경 변수에 등록합니다. (`SHOPIFY_APP_URL`에는 배포된 Pages URL 입력)

### Shopify 파트너 대시보드 업데이트
* 파트너 대시보드의 앱 설정에서 **App URL**과 **Callback URL**을 새로 배포된 Cloudflare Pages URL로 변경합니다.
    