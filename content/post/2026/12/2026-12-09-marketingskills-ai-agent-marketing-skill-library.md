---
title: "Marketing Skills: 53개 스킬과 공유 컨텍스트로 구축하는 AI 에이전트 마케팅 시스템"
date: 2026-12-09T23:40:00+09:00
draft: false
categories:
  - AI
tags:
  - skills
  - agents
  - claude-code
description: "GitHub 6.5만 스타를 넘긴 coreyhaines31/marketingskills 저장소의 53개 마케팅 스킬 아키텍처, .agents/product-marketing.md 공유 컨텍스트 패턴, v2.0 변경점, 9가지 설치 방식과 실제 광고·분석 계정 연결 보안 경계를 분석합니다."
---

개발자나 1인 창업가가 AI 코딩 에이전트(Claude Code, OpenAI Codex, Cursor, Windsurf)로 제품을 빠르게 만든 뒤 가장 자주 막히는 구간은 코드가 아니라 **마케팅 실행** 입니다. "랜딩 페이지 카피 좀 고쳐줘"나 "SEO 점검해줘"라고 물으면 에이전트가 매번 일반적인 교과서 답변만 내놓거나, 제품의 타깃 고객·포지셔닝·경쟁 구도를 매 세션마다 다시 설명해야 하는 피로가 쌓입니다.

Corey Haines가 MIT 라이선스로 공개한 [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills)(GitHub ⭐ 65,300+, 포크 9,700+)는 이 문제를 [Agent Skills 스펙](https://agentskills.io) 기반의 **53개 전문 마케팅 스킬** 과 **공유 컨텍스트 문서(`.agents/product-marketing.md`)** 구조로 풀어낸 오픈소스 라이브러리입니다.

<!--more-->

## Sources

- [GitHub 공식 저장소: coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) — 저장소 메타데이터, README, 디렉터리 구조 확인
- [스킬 버전 목록: VERSIONS.md](https://github.com/coreyhaines31/marketingskills/blob/main/VERSIONS.md) — 53개 스킬별 시맨틱 버전 및 업데이트 이력 확인
- [공유 컨텍스트 스킬: skills/product-marketing/SKILL.md](https://github.com/coreyhaines31/marketingskills/blob/main/skills/product-marketing/SKILL.md) — `.agents/product-marketing.md` 자동 초안 생성 및 버전 관리 절차 확인
- [외부 마케팅 툴 연결 가이드: tools/SETUP.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/SETUP.md) — Google Ads, Meta Ads, LinkedIn Ads, GA4, Stripe 및 MCP 보안 연결 절차 확인
- [공식 웹사이트: marketing-skills.com](https://marketing-skills.com) — 프로젝트 배포 및 파트너 생태계 안내 확인

---

## 1. 단순 프롬프트 모음이 아닌 이유: 공유 컨텍스트와 상호 참조 구조

`marketingskills`의 가장 큰 설계 특징은 53개 스킬이 서로 고립되어 있지 않고, 하나의 **단일 진실 공급원(Single Source of Truth)** 을 중심으로 연결된다는 점입니다.

1. **`.agents/product-marketing.md` 공유 컨텍스트**:
   - 새 프로젝트에서는 먼저 `product-marketing` 스킬을 실행합니다. 에이전트가 저장소의 `README`, 랜딩 페이지, 마케팅 카피, `package.json` 등을 직접 읽고 제품 개요·타깃 ICP·포지셔닝·경쟁사·실제 고객 표현(verbatim customer language)·브랜드 보이스를 초안으로 작성합니다.
   - 내용을 수정할 때마다 문서 버전과 변경 이력(Changelog)을 남겨, 나머지 52개 스킬이 최신 제품 맥락을 자동으로 참조합니다.
2. **스킬 간 상호 참조(Cross-Reference)**:
   - 각 스킬의 `Related Skills` 섹션을 통해 자연스럽게 다음 작업으로 이어집니다. 예를 들어 `customer-research` 결과는 `copywriting`, `cro`, `competitors`로 흘러가고, `seo-audit ↔ schema ↔ ai-seo`, `revops ↔ sales-enablement ↔ cold-email`처럼 인접 영역이 서로 연결됩니다.
3. **디자인 스킬과의 파일 레벨 연동**:
   - 관련 라이브러리인 `zstvns/design-skills` 역시 `.agents/product-marketing.md`를 읽어 `.agents/brand.md`와 `.agents/design.md`를 생성하고, `marketingskills`의 `image`, `ad-creative`, `video`, `social`, `sales-enablement` 스킬이 이를 참조해 색상·타이포그래피·로고 일관성을 유지합니다.

```mermaid
flowchart TD
    repo["코드베이스 분석<br>(README · 랜딩 페이지 · package.json)"] --> pm["product-marketing 스킬<br>(자동 초안 + 버전/변경 이력 관리)"]
    pm --> ctx[".agents/product-marketing.md<br>(ICP · 포지셔닝 · 고객 언어 · 브랜드 보이스)"]
    ctx --> design["선택 연동: design-skills<br>(.agents/brand.md · design.md 생성)"]
    ctx --> s1["전환·카피 루프<br>(customer-research → copywriting ↔ cro ↔ ab-testing)"]
    ctx --> s2["검색·발견 루프<br>(seo-audit ↔ schema ↔ ai-seo ↔ programmatic-seo)"]
    ctx --> s3["세일즈·그로스 루프<br>(prospecting → cold-email ↔ revops ↔ sales-enablement)"]
    design --> s1

    classDef inTone fill:#c5dcef,stroke:#6d9dc5,color:#333;
    classDef ctxTone fill:#fde8c0,stroke:#c79c50,color:#333;
    classDef loopTone fill:#c0ecd3,stroke:#6fa884,color:#333;
    classDef extTone fill:#e0c8ef,stroke:#9871b7,color:#333;
    class repo,pm inTone;
    class ctx ctxTone;
    class s1,s2,s3 loopTone;
    class design extTone;
```

---

## 2. 53개 스킬의 9대 영역 지도

저장소의 `skills/` 디렉터리에는 총 53개 스킬이 수록되어 있으며, `VERSIONS.md`에서 스킬별 시맨틱 버전을 관리해 에이전트가 로컬 설치본과 최신 버전을 비교할 수 있습니다.

- **전환 최적화(CRO)**: `cro`(페이지·폼 통합), `signup`, `onboarding`, `popups`, `paywalls`
- **콘텐츠·카피**: `copywriting`, `copy-editing`, `cold-email`, `emails`, `social`, `image`, `video`, `sms`
- **SEO·AI 검색 발견성**: `seo-audit`, `ai-seo`(AEO/GEO/LLMO), `link-building`, `programmatic-seo`, `site-architecture`, `competitors`, `competitor-profiling`, `schema`, `content-strategy`, `aso`
- **유료 광고·배포**: `ads`(Google/Meta/LinkedIn), `ad-creative`, `events`, `influencer-marketing`, `public-relations`, `directory-submissions`
- **측정·실험**: `analytics`, `conversion-tracking`, `attribution`, `ab-testing`
- **리텐션·커뮤니티**: `churn-prevention`, `community-marketing`, `lead-magnets`
- **그로스 엔지니어링**: `co-marketing`, `free-tools`, `referrals`, `marketing-loops`(에이전트 주기 실행 마케팅 루프)
- **전략·수익화**: `product-marketing`, `marketing-plan`, `marketing-council`(다각도 전문가 시점 검토), `marketing-ideas`(140개 SaaS 아이디어), `marketing-psychology`, `offers`, `launch`, `pricing`, `customer-research`, `reverse-engineer-marketing`
- **세일즈·RevOps**: `revops`, `sales-enablement`, `prospecting`

---

## 3. v2.0 개편 사항과 9가지 설치 경로

### v1.x → v2.0 주요 변화
v2.0에서는 17개 스킬 이름을 짧고 직관적으로 바꾸고(`ab-test-setup` → `ab-testing`, `analytics-tracking` → `analytics`, `email-sequence` → `emails`, `paid-ads` → `ads`, `pricing-strategy` → `pricing` 등), `page-cro`와 `form-cro`를 단일 `cro` 스킬로 합쳤습니다. 또한 컨텍스트 파일 경로가 `.claude/product-marketing-context.md`에서 `.agents/product-marketing.md`로 이동했습니다(기존 경로는 폴백으로 계속 인식).

주의할 점은 **v1.x 사용자가 그대로 재설치하면 구버전 폴더(`page-cro`, `form-cro` 등)가 삭제되지 않고 새 폴더와 나란히 남아 중복 트리거될 수 있다** 는 것입니다. README는 업그레이드 시 구 이름 19개 폴더를 먼저 `rm -rf`로 정리한 뒤 재설치하라고 안내합니다.

### 클라이언트별 설치 방식
`marketingskills`는 로컬 코딩 에이전트부터 웹 인터페이스까지 총 9가지 설치 경로를 제공합니다.

- **범용 CLI (권장)**: `npx skills add coreyhaines31/marketingskills` (특정 스킬만 설치 시 `--skill cro copywriting`). 단, **Claude Code 세션 내부에서** 이 명령을 실행하면 비대화형 모드로 동작해 `.agents/skills/`에만 설치되어 Claude Code가 읽지 못할 수 있으므로 `-a claude-code`를 명시해야 합니다.
- **Claude Code 플러그인**: 대화형 CLI에서는 `/plugin marketplace add coreyhaines31/marketingskills` 후 `/plugin install marketing-skills`. 웹·GitHub Actions 등 비대화형 환경에서는 `claude plugin marketplace add` / `claude plugin install` 또는 `npx skills`를 사용합니다.
- **OpenAI Codex 플러그인**: `codex plugin marketplace add coreyhaines31/marketingskills` 후 세션 내 `/plugins`에서 설치.
- **멀티 에이전트·Git 관리**: `npx skillkit install coreyhaines31/marketingskills`, `git clone` 복사, `git submodule add`, 또는 저장소 포크 후 커스터마이징.
- **웹 전용 ZIP 패키지**: Releases에서 `<name>-claude-web.zip`(Claude Web 업로드용)과 `<name>-perplexity.zip`(Perplexity Computer용 — `SKILL.md`가 압축 루트에 위치)을 별도 제공합니다.

---

## 4. 실제 마케팅 계정 연결(`tools/`)과 품질 검증(`evals/`)

이 저장소가 흥미로운 또 하나의 지점은 마케팅 조언에 그치지 않고 **실제 광고·분석 계정의 읽기 전용 데이터를 에이전트에 연결하는 가이드(`tools/SETUP.md`)** 와 **스킬 자체의 품질 평가(`evals/`)** 를 함께 운영한다는 점입니다.

```mermaid
flowchart TD
    agent["로컬 코딩 에이전트<br>(Claude Code · Codex · Cursor)"] --> mode{"연결 방식 선택"}
    mode -->|로컬 CLI| cli["저장소 무의존성 Node 18+ CLI<br>(.env.marketing + Node --env-file)"]
    mode -->|호스티드 MCP| mcp["MCP 커넥터 OAuth 인증<br>(클라이언트 내장 토큰 관리)"]
    cli --> apis["실제 계정 API 읽기 전용 조회<br>(Google Ads · Meta Ads · LinkedIn · GA4 · Stripe)"]
    mcp --> partners["외부 데이터/트래킹 MCP<br>(AISA · Omnia · Converly · Manifold MCP 등)"]
    apis --> skillRun["실데이터 기반 스킬 실행<br>(추측이 아닌 실제 지표로 감사·최적화)"]
    partners --> skillRun

    classDef agentTone fill:#c5dcef,stroke:#6d9dc5,color:#333;
    classDef gateTone fill:#fde8c0,stroke:#c79c50,color:#333;
    classDef connTone fill:#e0c8ef,stroke:#9871b7,color:#333;
    classDef outTone fill:#c0ecd3,stroke:#6fa884,color:#333;
    class agent agentTone;
    class mode gateTone;
    class cli,mcp,apis,partners connTone;
    class skillRun outTone;
```

- **보안 경계 원칙 (`tools/SETUP.md`)**:
  - 채팅창에 API 키나 토큰을 직접 붙여넣지 않도록 금지합니다.
  - `.env.marketing` 파일은 쉘 `source`/`eval` 대신 Node 20.6+의 `--env-file`이나 클라이언트 시크릿 설정으로 주입합니다.
  - 첫 연결은 반드시 최소 읽기 권한(`ads_read`, `analytics.readonly`, `r_ads_reporting`, Stripe 샌드박스 등)으로 제한하고, 리프레시 토큰과 앱 시크릿은 액세스 토큰 변수에 넣지 않도록 분리합니다.
- **스킬 검증과 파트너 정책**:
  - 저장소 루트에 `validate-skills.sh`, `validate-skills-official.sh`, `evals/triggers/`, `evals/tool-awareness/`를 두어 스킬이 의도한 질문에 정확히 트리거되고 도구를 인지하는지 자동 검증합니다.
  - MIT 무료 라이브러리의 유지 비용은 Verified Partners(Converly, Ploy, AISA, Omnia, Livestorm, Manifold MCP 등) 스폰서십으로 충당하되, `tools/PARTNERS.md`에 "파트너 통합은 중립 옵션과 나란히 표기하며 핵심 스킬의 추천 방향에 영향을 주지 않는다"는 경계를 공개하고 있습니다.

---

## 실전 적용 포인트

1. **처음부터 53개를 다 깔기보다 핵심 4~5개로 시작하기**:
   ```bash
   # Claude Code 환경 기준: 컨텍스트 + 핵심 전환/SEO/카피 스킬만 먼저 설치
   npx skills add coreyhaines31/marketingskills -a claude-code \
     --skill product-marketing cro copywriting seo-audit ai-seo
   ```
2. **첫 작업은 무조건 `/product-marketing`으로 `.agents/product-marketing.md` 만들기**: 이 문서 없이 다른 스킬을 바로 호출하면 매번 일반적인 SaaS 조언만 반복됩니다. 코드베이스 자동 초안 기능을 돌린 뒤 실제 고객이 쓰는 표현으로 다듬어 두면 나머지 스킬의 품질이 눈에 띄게 올라갑니다.
3. **v1.x 사용자라면 구버전 폴더 정리 필수**: `.claude/skills/`나 `.agents/skills/`에 남아 있는 `page-cro`, `form-cro`, `paid-ads` 등 구버전 디렉터리를 지운 뒤 v2.0을 설치해야 스킬 충돌을 피할 수 있습니다.
4. **계정 연동 시 읽기 전용부터 검증**: Google Ads(2026년 9월 개발자 토큰 폐지 이후 Cloud 프로젝트 OAuth 기준)나 GA4, Meta Ads를 붙일 때는 쓰기 권한을 열지 말고 `tools/SETUP.md` 절차대로 읽기 전용 리포트 조회부터 확인하는 것이 안전합니다.

---

## 핵심 요약

- `coreyhaines31/marketingskills`는 Claude Code, Codex, Cursor, Windsurf 등 Agent Skills 스펙 호환 에이전트를 위한 **53개 마케팅 스킬** (MIT 라이선스, GitHub 6.5만+ 스타) 라이브러리입니다.
- 모든 스킬이 `.agents/product-marketing.md`라는 **공유 제품 마케팅 컨텍스트 문서** 를 참조하고, `Related Skills`로 서로 연결되어 CRO·카피·SEO/AEO·광고·측정·리텐션·RevOps 전 과정을 일관되게 처리합니다.
- v2.0에서 17개 스킬 명칭을 단순화하고 `page-cro` + `form-cro`를 `cro`로 통합했으며, `npx skills`, Claude/Codex 플러그인, Claude Web·Perplexity 전용 ZIP까지 9가지 설치 경로를 지원합니다.
- `tools/SETUP.md`를 통해 최소 권한·로컬 시크릿 경계를 지키며 실제 광고·GA4·Stripe 계정이나 MCP 데이터 소스를 연결할 수 있고, `evals/`와 검증 스크립트로 스킬 트리거 품질을 유지합니다.

---

## 결론

`marketingskills`가 6만 5천 개 이상의 스타를 얻은 이유는 단순히 마케팅 프롬프트를 53개 모아놓아서가 아닙니다. **공유 컨텍스트 문서(`.agents/product-marketing.md`), 스킬 간 의존성 그래프, 시맨틱 버전 관리(`VERSIONS.md`), 트리거 평가(`evals/`), 그리고 최소 권한 기반 외부 툴 연결(`tools/SETUP.md`)** 까지 하나의 엔지니어링 시스템처럼 설계했기 때문입니다.

제품 개발을 AI 코딩 에이전트와 함께 진행하면서 랜딩 페이지 전환율, SEO·AI 검색 노출(AEO/GEO), 이메일 시퀀스, 가격 정책까지 같은 저장소 안에서 체계적으로 다루고 싶다면 가장 먼저 참고할 만한 레퍼런스 스킬 라이브러리입니다.
