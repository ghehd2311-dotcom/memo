---
title: "Open Design 사용법: 클로드 디자인의 한도가 아쉬웠던 분들께 | 이랜서 블로그"
source: "https://www.elancer.co.kr/blog/detail/1095"
author:
  - "[[이랜서]]"
published: 2026-05-20
created: 2026-11-30
description: "Claude Design의 사용량 제한이 아쉬웠다면 Open Design을 주목하세요. 16개 AI 에이전트와 148개 디자인 시스템을 무료로 제공하는 오픈소스 AI 디자인 도구로, 사용량 제한 없이 전문 디자이너 수준의 결과물을 만들 수 있습니다. 설치부터 실제 사용법까지 한눈에 확인하세요."
tags:
  - "clippings"
---
![이제 코딩을 넘어 ai를 활용한 디자인 툴이 출시되고 있습니다.](https://img-svr.elancer.co.kr/storage/app/blog/content/202605/20173641omhhx.jpg)

이제 코딩을 넘어 ai를 활용한 디자인 툴이 출시되고 있습니다.

**Claude Design의 아쉬움을 채워줄 오픈소스 AI 디자인 도구가 등장** 했습니다.

16개의 AI 에이전트를 지원하고, **148개의 디자인 시스템과 120개 이상의 스킬을 바탕** 으로 전문 디자이너 수준의 결과물을 생성하는 도구인데, 놀라운 점은 **이 모든 기능을 무료 오픈소스로 제공한다는 것입니다.** 바로**'Open Design'**입니다.

Claude Design 출시 직후 등장한 만큼 탄탄한 기능을 갖추고 있으며, 공개된 지 얼마 되지 않아 GitHub 스타 4만 7천 개를 돌파하며 빠르게 주목받고 있는데요.

**Open Design의 디자인 기능이 실제로 얼마나 뛰어난지** 직접 확인해보겠습니다.

## Open Design 핵심 요약

- **Claude Design의 대안으로 등장한 오픈소스 AI 디자인 도구** Open Design은 Claude Design의 사용량 제한에 대한 아쉬움에서 출발한 로컬 퍼스트 오픈소스 프로젝트입니다. 16개 AI 에이전트와 148개 디자인 시스템을 제공해 디자인 전문 지식 없이도 전문 디자이너 수준의 결과물을 만들 수 있습니다.
- **비용·모델·데이터 통제권에서 Claude Design과 차별화** 사용량 한도 없이 연결한 모델 프로바이더에 토큰 비용만 지불하고, [Claude Cod](https://www.elancer.co.kr/blog/detail/1012) e부터 Gemini CLI까지 원하는 에이전트를 자유롭게 선택할 수 있습니다. 모든 파일이 로컬에 저장되어 데이터 흐름을 사용자가 직접 통제합니다.
- **설치부터 디자인 생성까지 간단한 실행 구조** 공식 홈페이지에서 데스크톱 앱을 다운로드하면 Windows와 macOS에서 바로 실행할 수 있으며, 한국어 UI도 지원합니다. 디자인 시스템과 타겟 플랫폼을 선택하고 프롬프트를 입력하면 에이전트가 결과물을 자동으로 생성합니다.
- **리서치 프리뷰 단계로 실무 적용 시 주의 필요** 현재 v0.7.0 단계로 일부 기능이 불안정할 수 있으며, 연결한 에이전트의 데이터 정책과 사용량 소진 문제를 사전에 확인해야 합니다. NDA 프로젝트나 사내 코드베이스를 다룰 때는 에이전트 선택에 신중해야 합니다.

## Open Design이란?

![Open Design에 대한 내용을 설명했습니다.](https://img-svr.elancer.co.kr/storage/app/blog/content/202605/20173649KyU3s.jpg)

Open Design에 대한 내용을 설명했습니다.

**\* 이미지 출처:** [**Open Design**](https://open-design.ai/) **홈페이지**

**Open Design** 은 2026년 nexu-io 스튜디오가 공개한 **로컬 퍼스트 오픈소스 AI 디자인 도구** **입니다.**

Claude Design과 유사한 방식으로 디자인 아티팩트를 생성하되, Claude Code, Codex, Cursor 등 **16개 에이전트를 디자인 엔진으로 활용** 해 코드 품질, 속도, 비용 등 **작업 목적에 맞는 에이전트를 선택해 최적화된 디자인 작업이 가능** 합니다.

Linear, Vercel, Stripe, Apple, Figma 등 실제 프로덕트 기반의 **148개 디자인 시스템을 DESIGN.md 형태로 제공** 해 디자인 전문 지식이 없어도 전문 디자이너 수준의 결과물을 바로 얻을 수 있습니다.

## Open Design vs Claude Design,

## 무엇이 다를까?

![Open Design와 Claude Design의 차이점을 섦영했습니다.](https://img-svr.elancer.co.kr/storage/app/blog/content/202605/20173653BvFhH.jpg)

Open Design와 Claude Design의 차이점을 섦영했습니다.

### 비용과 사용량 구조

**Open Design** 은 Claude Design 출시 이후 **사용량 제한에 대한 아쉬움이 커지면서 등장한 오픈소스 프로젝트** 입니다.

Claude Design은 Pro 구독 기준으로 약 25분 만에 주간 사용량의 80%가 소진된 사례가 보고될 정도로 한도가 빠르게 소진됩니다.

반면 **Open Design은 사용량 한도가 없습니다.** 토큰 비용은 연결한 AI 에이전트의 모델 프로바이더에 직접 지불하는 구조로, 작업량에 관계없이 원하는 만큼 사용할 수 있습니다.

### 에이전트·모델 선택권

**Open Design은 다양한 AI 에이전트를 디자인 엔진으로 활용** 할 수 있습니다.

[Claude Opus 4.7 모델로만 동작](https://www.elancer.co.kr/blog/detail/1073) 해 다른 모델을 구독하고 있는 경우나 로컬 모델로는 사용하지 못하는 Claude Design과는 다르게 16개 코딩 에이전트를 지원하고, BYOK 방식으로 API 연동도 가능해 **이미 쓰던 에이전트 환경을 그대로 디자인 작업에 활용할 수 있습니다.**

### 데이터와 파일 통제권

**Open Design은 데이터와 파일을 사용자가 직접 관리하는 구조입니다** Anthropic 서버에서 모든 작업이 처리되는 Claude Design과 달리, 로컬 데몬이 프로젝트 폴더에서 직접 실행되어 디자인 파일, 스킬, 디자인 시스템이 모두 사용자 컴퓨터에 저장됩니다.

프롬프트와 컨텍스트는 연결한 AI 모델 프로바이더로 전송되지만, **Ollama나 vLLM 같은 로컬 모델을 연결하면 외부 서버로 데이터가 나가지 않게 구성할 수도 있습니다.**

민감한 프로젝트나 사내 코드베이스를 다루는 팀이라면 **데이터 흐름을 직접 통제할 수 있다는 점에서 현실적인 선택지가 됩니다.**

## Open Design 사용법, 설치부터 실행까지

### Open Design 설치 방법

![Open Design를 설치하기 위해서는 메인 홈페이지에서 앱을 다운받아야 합니다,.](https://img-svr.elancer.co.kr/storage/app/blog/content/202605/20173701EJYmd.jpg)

Open Design를 설치하기 위해서는 메인 홈페이지에서 앱을 다운받아야 합니다,.

**\* 이미지 출처:** [**Open Design**](https://open-design.ai/) **홈페이지**

Open Design은 공식 홈페이지(open-design.ai)에서 데스크톱 앱을 다운로드하거나 GitHub 소스 빌드로 설치할 수 있습니다. Windows와 macOS Apple Silicon 사용자는 데스크톱 앱을 바로 사용할 수 있으며, macOS Intel과 Linux 사용자는 소스 빌드로 실행해야 합니다.

Open Design 설치를 위해 **Download desktop 버튼** 을 클릭합니다.

![Open Design은 깃허브에서 다운로드 파일을 제공합니다.](https://img-svr.elancer.co.kr/storage/app/blog/content/202605/20173714E7Heo.jpg)

Open Design은 깃허브에서 다운로드 파일을 제공합니다.

**\* 이미지 출처:** [**Open Design Git Hub**](https://github.com/nexu-io/open-design/releases) **페이지**

**GitHub의 nexu-io/open-design 저장소 릴리즈 페이지로 연결** 됩니다. 현재 최신 버전인 Open Design 0.7.0이 표시되어 있습니다. 페이지를 아래로 내려 Download 섹셕을 찾습니다.

![Open Design은 macOS와 Window 용 데스크탑 앱을 지원합니다.](https://img-svr.elancer.co.kr/storage/app/blog/content/202605/20173718avpmj.jpg)

Open Design은 macOS와 Window 용 데스크탑 앱을 지원합니다.

**\* 이미지 출처:** [**Open Design Git Hub**](https://github.com/nexu-io/open-design/releases) **페이지**

macOS와 Windows용 설치 파일을 제공합니다. 운영체제에 맞는 파일을 선택해 다운로드하면 됩니다.

![Open Design의 메인 화면입니다.](https://img-svr.elancer.co.kr/storage/app/blog/content/202605/20173837FMZGD.jpg)

Open Design의 메인 화면입니다.

Open Design을 실행하면 대시보드 화면이 나옵니다. Claude Design을 따라 만든 오픈소스 프로그램답게 유사한 인터페이스로 구성된 것을 확인할 수 있습니다.

### Open Design 한국어 설정 방법

![Open Design을 한국어로 설정하는 방법을 정리했습니다.](https://img-svr.elancer.co.kr/storage/app/blog/content/202605/20174124QJrBL.jpg)

Open Design을 한국어로 설정하는 방법을 정리했습니다.

Open Design은 한국어 모드를 지원합니다. 앱 설정에서 언어 변경이 가능한데요. 상단 우측에 있는 설정 버튼을 누른 뒤 한국어를 클릭합니다.

![Open Design의 한국어 모드를 통해 한국어가 적용되었습니다.](https://img-svr.elancer.co.kr/storage/app/blog/content/202605/201741373zdOR.jpg)

Open Design의 한국어 모드를 통해 한국어가 적용되었습니다.

한국어 설정이 완료되면 메뉴와 버튼 등 모든 UI 요소가 한국어로 표시된 것을 볼 수 있습니다.

### Open Design AI 모델 설정하기

![Open Design는 16개의 ai 에이전트를 연동할 수 있습니다.](https://img-svr.elancer.co.kr/storage/app/blog/content/202605/20174230Z1TFq.jpg)

Open Design는 16개의 ai 에이전트를 연동할 수 있습니다.

**Open Design은 16개의 AI 에이전트를 연동할 수 있습니다.** 상단 우측 설정(⚙️)을 누르면 사용 가능한 에이전트 목록이 나타납니다.

원하는 에이전트를 터미널에서 설치한 뒤 우측 상단의 **다시 스캔 버튼** 을 클릭하면 Open Design이 자동으로 인식해 연동됩니다.

![Open Design의 설정창에서 원하는 ai 모델의 설치창을 누르면 설치 방법을 볼 수 있습니다.](https://img-svr.elancer.co.kr/storage/app/blog/content/202605/2017425004o6a.jpg)

Open Design의 설정창에서 원하는 ai 모델의 설치창을 누르면 설치 방법을 볼 수 있습니다.

각각의 AI 에이전트 설치 방법의 링크를 제공하고 있어, 설치 버튼을 클릭하면 설치하는 방법을 볼 수 있습니다.

![gemini cli의 설치 방법입니다.](https://img-svr.elancer.co.kr/storage/app/blog/content/202605/20174303NVlbp.jpg)

gemini cli의 설치 방법입니다.

Gemini CLI의 설치 버튼을 클릭하면 공식 설치 가이드 페이지로 연결되어 설치 방법을 확인할 수 있습니다.

**▶** [**터미널에서 Gemini CLI를 초 간단하게 설치하는 방법** **보러가기**](https://www.elancer.co.kr/blog/detail/1006)

![ai 에이전트가 설치되면 open design에서 자동으로 인식합니다.](https://img-svr.elancer.co.kr/storage/app/blog/content/202605/20174315h20n4.jpg)

ai 에이전트가 설치되면 open design에서 자동으로 인식합니다.

터미널에서 Gemini CLI 설치가 완료된 후 우측 상단의 **다시 스캔 버튼을 클릭** 하면 **Open Design에서 자동으로 인식되어 바로 사용할 수 있습니다.**

![Open Design의 byok를 설정하면 ai 에이전트의 api를 연동할 수 있습니다,](https://img-svr.elancer.co.kr/storage/app/blog/content/202605/20174345Weml5.jpg)

Open Design의 byok를 설정하면 ai 에이전트의 api를 연동할 수 있습니다,

AI 모델을 API로 직접 연동하려면 **우측 상단 설정에서 BYOK 탭을 선택** 합니다. Anthropic, OpenAI, Azure OpenAI, Google Gemini, Ollama Cloud 중 **원하는 프로바이더를 선택하고 API 키와 모델 정보를 입력하면 바로 사용할 수 있습니다.**

## Open Design으로

## 독서 큐레이터 웹 페이지 만들기

![Open Design를 실행하기 위한 메인 화면입니다.](https://img-svr.elancer.co.kr/storage/app/blog/content/202605/20174411fvQEV.jpg)

Open Design를 실행하기 위한 메인 화면입니다.

**Open Design** 은 **와이어프레임** 과 **랜딩 페이지** 를 포함한 다양한 디자인 결과물을 생성할 수 있습니다.

메인 화면 왼쪽 패널에서 디자인 시스템, 타겟 플랫폼, 피델리티 등 컨셉 관련 설정을 선택한 뒤 생성 버튼을 클릭하면 됩니다.

![Open Design는 약 148개의 디자인 시스템을 제공합니다.](https://img-svr.elancer.co.kr/storage/app/blog/content/202605/20174449xSjcA.jpg)

Open Design는 약 148개의 디자인 시스템을 제공합니다.

**디자인 시스템 선택 화면** 입니다. 생성할 디자인의 비주얼 스타일을 결정하는 옵션으로, Linear, Vercel, Stripe, Apple, Figma 등 실제 프로덕트 기반의 148개 디자인 시스템 레퍼런스를 제공합니다.

![Open Design는 6가지의 템플릿 옵션을 제공합니다.](https://img-svr.elancer.co.kr/storage/app/blog/content/202605/20174428UHf6P.jpg)

Open Design는 6가지의 템플릿 옵션을 제공합니다.

**Target platforms** 는 **디자인 결과물을 어떤 플랫폼에 맞게 만들지 선택하는 옵션** 입니다. 아래 6가지 옵션에 맞춰 디자인 결과물을 생성할 수 있습니다.

- **Responsive web** — 데스크톱과 모바일 모두 대응하는 웹 (현재 선택됨)
- **Desktop web** — 브라우저 기반 데스크톱 전용 웹
- **iOS app** — iPhone 기준 앱 화면
- **Android app** — Android 기준 앱 화면
- **Tablet app** — 태블릿 전용 화면
- **Desktop app** — macOS/Windows 앱 화면
![Open Design에서 옵션을 선택한 뒤 생성을 누르면 디자인 작업 창으로 넘어갑니다.](https://img-svr.elancer.co.kr/storage/app/blog/content/202605/20174457Kb41v.jpg)

Open Design에서 옵션을 선택한 뒤 생성을 누르면 디자인 작업 창으로 넘어갑니다.

원하는 디자인 시스템과 타겟 플랫폼을 선택한 뒤 **생성 버튼을 클릭하면 디자인 생성이 시작됩니다.**

![Open Design의 왼쪽에 인터페이스 푸롬프트를 입력하면 오른쪽 캔버스에 디자인이 생성됩니다.](https://img-svr.elancer.co.kr/storage/app/blog/content/202605/20174503INihd.jpg)

Open Design의 왼쪽에 인터페이스 푸롬프트를 입력하면 오른쪽 캔버스에 디자인이 생성됩니다.

**디자인 생성 작업 화면이 나옵니다.** 왼쪽은 채팅 인터페이스에 프롬프트를 입력하면 오른쪽 캔버스에 디자인 생성 과정이 표시됩니다.

![Open Design에서 디자인을 진행할 때 원하는 컨셉이나 디자인 확인을 요청합니다.](https://img-svr.elancer.co.kr/storage/app/blog/content/202605/20174508Dj4k8.jpg)

**디자인 컨셉을 선택하는 옵션 화면입니다.** 기본적으로 영어로 표기되어 있으며, 한글로 변경을 요청하면 한글로 다시 제공됩니다. 원하는 스타일에 맞는 옵션을 선택하면 됩니다.

![Open Design로 독서 규레이던 디자인이 완성되었습니다.](https://img-svr.elancer.co.kr/storage/app/blog/content/202605/201745131YzC9.gif)

Open Design로 독서 규레이던 디자인이 완성되었습니다.

옵션 선택이 완료되면 **오른쪽 화면에 디자인 결과물이 나옵니다.** 독서 큐레이션 서비스에 맞게 모던한 톤의 랜딩페이지가 생성된 것을 확인할 수 있습니다.

![Open Design에서 결과물 편집을 원한다면 우측 상단의 편집 버튼을 클립하면 됩니다.](https://img-svr.elancer.co.kr/storage/app/blog/content/202605/20174517Om5Lq.jpg)

Open Design에서 결과물 편집을 원한다면 우측 상단의 편집 버튼을 클립하면 됩니다.

Open Design은 [**Claude Design과 마찬가지로 편집 기능을 제공합니다.**](https://www.elancer.co.kr/blog/detail/1075) 우측 상단에 편집 버튼을 클릭하면 Editor 화면으로 전환됩니다.

![Open Design는 editor 기능을 제공해 디테일하게 편집할 수 있습니다.](https://img-svr.elancer.co.kr/storage/app/blog/content/202605/20174522K3bm6.gif)

Open Design는 editor 기능을 제공해 디테일하게 편집할 수 있습니다.

**폰트 스타일, 텍스트 내용, 사이즈 등 세부적인 요소까지 수정할 수 있습니다.** 수정이 완료되면 Apply Style 버튼을 클릭해 변경 내용을 적용합니다.

## Open Design 사용 시 주의사항

![Open Design 사용 시 주의사항을 4가지로 정리했습니다.](https://img-svr.elancer.co.kr/storage/app/blog/content/202605/20174528fF4Hr.jpg)

Open Design 사용 시 주의사항을 4가지로 정리했습니다.

### 1\. 리서치 프리뷰 단계의 안정성

**Open Design은 현재 v0.7.0 리서치 프리뷰 단계** 로, 빠른 업데이트 주기에 따라 일부 **기능이 불안정하거나 변경될 수 있습니다.** 실무 프로젝트에 적용하기 전에 테스트 환경에서 충분히 검증해야 합니다.

### 2\. 연결한 에이전트에 따라 달라지는 데이터 통제권

Open Design 자체는 로컬에서 동작하지만, **연결한 코딩 에이전트(Claude Code, Gemini CLI 등)의 데이터 정책이 그대로 적용** 됩니다.

Claude Code를 사용하면 Anthropic, Gemini CLI를 사용하면 Google의 정책이 적용되므로 NDA 프로젝트나 사내 코드베이스를 다룰 때는 **어떤 에이전트를 연결할지 신중하게 선택해야 합니다.**

### 3\. 셸 커맨드 실행 구조에 따른 보안 위험

데이터베이스 처리, 디자인 시스템 프리뷰 등 핵심 동작이 셸 커맨드를 직접 실행하는 구조로 설계되어 있어 **서드파티 보안 평가 기준 중간(Medium) 수준의 위험이 있습니다.** 신뢰할 수 없는 외부 입력을 그대로 처리하지 않도록 주의해야 합니다.

### 4\. 연결한 에이전트의 사용량 소진

Open Design에서 디자인 작업을 진행하면 **연결한 에이전트의 사용량이 소진됩니다**. 예를 들어 Claude Code를 연결하면 Claude Code의 주간 사용량이 줄어듭니다.

**디자인 작업량이 많다면** 사용량 제한이 없는 **Gemini CLI나 BYOK API 방식을 선택하는 것이 안전합니다.**

#### 디자인 작업, 아직도 손으로만 하고 있다면

[**클로드 디자인(Claude Design) 사용법, 디자인 작업 방식이 달라지고 있습니다**](https://www.elancer.co.kr/blog/detail/1075)

[**Stitch 사용법, AI로 웹사이트 UI를 만드는 바이브 디자인 툴 활용법**](https://www.elancer.co.kr/blog/detail/1065)

[**Paper, 이것까지 된다고? AI 시대 Figma의 대항마로 주목받는 이유**](https://www.elancer.co.kr/blog/detail/1063)

### AI를 활용한 브랜딩과 UX·UI 디자인,

### 검증된 프리랜서 디자이너와 시작하세요.

### 대한민국 최대 IT 프리랜서 매칭 플랫폼 이랜서

이랜서는 27년간 삼성·현대·SK·카카오 등 주요 기업과 함께하며 축적한 8만 건 이상의 IT 프리랜서 매칭 데이터를 바탕으로, 생성형 AI 활용 경험과 디자인 실무 역량이 검증된 전문 디자이너를 매칭합니다.

포트폴리오만 보고 연결하는 것이 아니라, 프로젝트 목표와 디자인 분야, 활용 도구, 협업 방식까지 고려한 정밀 매칭으로 **98%의 재의뢰율을 기록하고 있습니다.**

브랜드 디자인과 UX·UI 설계부터 디자인 시스템 구축까지 AI 활용 역량이 **검증된 프리랜서 디자이너와 함께하세요.** 프로젝트에 적합한 디자이너를 24시간 이내에 매칭해 드립니다.

[![프리랜서-디자이너-이랜서](https://img-svr.elancer.co.kr/storage/app/blog/content/202607/24111511WsnWZ.png)](https://www.elancer.co.kr/signup-enterprise_cert?utm_source=elancer_blog&utm_medium=cta&utm_campaign=blog_content&utm_content=1095)

프리랜서-디자이너-이랜서

## FAQ

Open Design은 무료인가요?

Open Design은 어떤 AI 에이전트를 연동할 수 있나요?

Open Design은 한국어를 지원하나요?

![freelancerBanner](https://www.elancer.co.kr/_next/static/media/freelancer-banner.fee923b2.svg) ![projectBanner](https://www.elancer.co.kr/_next/static/media/project-banner.88c4d53f.svg)

**댓글** **0**

![](https://www.elancer.co.kr/_next/static/media/ico-noCmmt.2eb26b17.svg)

등록된 댓글이 없습니다

이랜서에 로그인하고 댓글을 남겨보세요!

0자

/200자

실시간 인기 게시물

[![Gpt images 2.6 썸네일 이미지](https://img-svr.elancer.co.kr/storage/app/blog/1221_mo_1.jpg)](https://www.elancer.co.kr/blog/detail/1221)

[Images 2.6 소개, 달라진 기능부터 GIF 이미지 생성까지 직접 테스트해 보았습니다.](https://www.elancer.co.kr/blog/detail/1221)

[OpenAI가 새로운 이미지 생성 모델 ChatGPT Images 2.6을 공개했습니다.기존 Images 2.5보다 생성 속도와 반복 편집 능력을 개선하며, GIF 제작 기능을 더해 결과물의 활용 범위도 넓혔습니다.기존 이미지를 유지하면서 여러 시안을 만들고 움직이는 콘텐츠까지 바로 제작할 수 있어, 피드백을 받는 즉시 이미지를 수정할 수 있습니다.이번 글에서는 Images 2.6이 기존 Images 2.5와 비교해 무엇이 달라졌는지, 실제 제작 업무에서는 어떻게 활용할 수 있는지 살펴보겠습니다.Images 2.6이란?\* 이미지 출](https://www.elancer.co.kr/blog/detail/1221)

23일 전

조회수

344

[![ChatGPT Images 2.5 출시 안내 이미지](https://img-svr.elancer.co.kr/storage/app/blog/1194_mo_1.jpg)](https://www.elancer.co.kr/blog/detail/1194)

[ChatGPT Images 2.5 출시, 이미지 생성 속도부터 반복 편집까지 모두 달라졌다](https://www.elancer.co.kr/blog/detail/1194)

[

OpenAI가 ChatGPT Images 2.5를 공개했습니다.이전 버전인 Images 2.0보다 세부 묘사와 편집 정확도를 높이고, 이미지 생성 속도도 개선하며, 원하는 이미지를 만들고 수정하는 과정이 한층 수월해지면서, 실제 디자인 업무에서 어떻게 활용할 수 있을지 관심이 모이고 있습니다.ChatGPT Images 2.5는 이전 버전과 비교해 무엇이 달라졌고, 실제 이미지 제작 업무는 어떻게 바뀌었을지 주요 변화를 중심으로 살펴보겠습니다.ChatGPT Images 2.5 핵심 요약이미지 생성 속도가 최대 50% 빨라졌습니다. I

](https://www.elancer.co.kr/blog/detail/1194)

2026\. 09. 09

조회수

1,403

[![Google Pic의 특징을 표현한 이미지](https://img-svr.elancer.co.kr/storage/app/blog/1192_mo_1.jpg)](https://www.elancer.co.kr/blog/detail/1192)

[Google Pics 출시, Workspace에서 문구·객체 수정까지 가능한 AI 이미지 편집기](https://www.elancer.co.kr/blog/detail/1192)

[

구글이 AI 이미지 생성·편집 도구 ‘Google Pics’를 선보였습니다.나노 바나나와 NotebookLM 등 생성형 AI를 일상으로 꾸준하게 확장해 온 구글이 이번에는 Google Workspace 안에 별도 이미지 제작 앱을 제공합니다.Google Pics는 텍스트 프롬프트로 이미지를 새로 만들고, 기존 이미지의 특정 요소를 수정할 수 있는 도구로 Google Docs와 Slides 등 업무용 앱에서 시각 자료를 만들고 편집하는 흐름까지 고려됐는데요..이번 글에서는 Google Pics가 기존 AI 이미지 생성 도구와 무엇이

](https://www.elancer.co.kr/blog/detail/1192)

2026\. 09. 08

조회수

361