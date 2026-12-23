---
title: "OmO (Oh My OpenAgent) 심층 분석: 'ultrawork'와 'mass ulw'로 토큰을 현실의 결과물로 컴파일하는 멀티모델 에이전트 하네스"
date: 2026-12-23T10:00:00+09:00
draft: false
categories:
  - AI
tags:
  - agents
  - workflow
  - skills
description: "GitHub 스타 71.6k, 누적 다운로드 590만 회를 기록한 Sisyphus Labs의 멀티모델 에이전트 하네스 OmO(Oh My OpenAgent)를 공식 사이트(omo.dev/ko), 매니페스토, 공식 문서 기준으로 심층 분석합니다. Ultrawork·Mass ulw 에이전트 그래프, Kibitzer 메모리 사이드카, 14종 온디맨드 스킬, 8가지 Crafted 런타임 최적화를 정리합니다."
---

단일 AI 모델 하나로 리서치, 설계, 코드 구현, 브라우저 QA, 보고서 작성까지 모두 처리하려다 보면 컨텍스트가 금세 비대해지고 비용과 품질의 균형이 무너집니다. Sisyphus Labs가 개발한 **OmO (Oh My OpenAgent)** 는 "**하나의 모델, 하나의 제공자, 하나의 작업 방식**" 이라는 제약을 깨고, 프롬프트에 `ultrawork` 나 `mass ulw` 같은 키워드 하나만 붙여 **작업 조각마다 가장 적합한 모델과 스킬을 자동 배치하는 멀티모델 에이전트 오케스트레이션 하네스** 입니다. 공식 한국어 사이트(`omo.dev/ko`), 매니페스토, 공식 문서, 그리고 GitHub 저장소를 종합해 OmO의 아키텍처와 런타임 설계를 심층 분석합니다.

<!--more-->

## Sources

- **공식 한국어 소개 페이지**: https://omo.dev/ko (추출 방식: `scrapling-get`, 2026-12-23 기준)
- **Ultrawork 매니페스토**: https://omo.dev/ko/manifesto (작성자: Q Kim, 2026-09-14 — 추출 방식: `scrapling-get`)
- **공식 문서 (OmO Native / Orchestration Guide)**: https://omo.dev/ko/docs (추출 방식: `scrapling-get`)
- **GitHub 저장소**: https://github.com/code-yeongyu/oh-my-openagent (추출 방식: GitHub REST API — 2026-12-23 기준 ★71,627 / Fork 5,860 / TypeScript / SUL-1.0 소스 공개 라이선스)

---

## 1. OmO란 무엇인가: 단일 모델 락인을 깨는 멀티모델 오케스트레이션 철학

OmO(Oh My OpenAgent)는 공식 소개에서 스스로를 "**Your tool for real work. But it's an agent.**" 로 정의합니다. 단순한 코드 자동완성 도구를 넘어 **10,000개가 넘는 소스가 필요한 딥 리서치, 발표 자료(덱), 백엔드·프론트엔드 코드 구현까지 토큰을 현실 세계의 가치 있는 결과물로 바꾸는 범용 작업 에이전트 하네스** 를 지향합니다. 2026년 12월 기준 GitHub 스타 **71.6k**(71,627), 누적 다운로드 **590만 회 이상(5.9M+)**, 최근 한 달 다운로드 **711.3k** 를 기록하며 오픈소스 에이전트 생태계에서 빠르게 확산되었습니다.

공식 문서와 **Ultrawork Manifesto**(2026-09-14, Q Kim)에는 OmO가 추구하는 두 가지 핵심 철학이 분명히 드러납니다.

1. **지혜와 토큰의 컴파일러**: 사용자는 하네스 구조, 모델별 특성, 스킬 조합을 일일이 공부할 필요가 없어야 합니다. 인간의 지혜와 경험이 고품질 토큰·컴퓨트를 만나면 곧바로 결과물로 컴파일되어야 하며, 매니페스토는 이를 "**just ulw ulw**" 로 압축합니다.
2. **단일 제공자 락인 탈피**: 과거에는 OmO를 "강화된 Claude Code" 로 부르기도 했으나, 공식 문서는 이를 정면으로 부정합니다. 모델마다 성향이 뚜렷이 분화되는 시대에는 Claude 계열(깊은 구조화·지시 준수), GPT 계열(명시적 추론·원칙 기반 자율 실행), 경량·고속 모델(코드베이스 탐색·단순 작업)을 작업 유형별로 자동 조합하는 멀티모델 오케스트레이션이 근본적으로 유리하다는 입장입니다.

### 기존 방식: 단일 모델·단일 에이전트 루프

```mermaid
flowchart TD
    U1["사용자 요청"] --> S1["단일 프론티어 모델<br>(탐색 · 설계 · 구현 · 검증 전담)"]
    S1 --> P1["순차 처리 병목 · 컨텍스트 비대화<br>단순 탐색에도 고비용 모델 소비"]
    P1 --> R1["세션 중단 시 맥락 유실<br>과거 실수 반복 위험"]

    classDef inTone fill:#c5dcef,stroke:#6b9bc3,color:#333
    classDef warnTone fill:#fde8c0,stroke:#c99a49,color:#333
    classDef failTone fill:#ffc8c4,stroke:#c96b65,color:#333

    class U1 inTone
    class S1,P1 warnTone
    class R1 failTone
```

### OmO 방식: 멀티모델 오케스트레이션 하네스

```mermaid
flowchart TD
    U2["사용자 요청 + 키워드<br>(ultrawork / mass ulw / /ulw-plan)"] --> IG["IntentGate<br>정규식 기반 모드 프롬프트 주입"]
    IG --> MA["메인 에이전트 (오케스트레이터)<br>계획 · 위임 · 검증 총괄"]
    MA --> CW["카테고리 워커<br>(작업별 최적 모델 + 전용 스킬)"]
    MA --> CA["큐레이션 읽기 전용 에이전트<br>(explore · plan-consultant · plan-reviewer)"]
    MA <--> KB["Kibitzer 사이드카<br>(소형 모델 상주 메모리 넛지)"]
    CW --> OUT["독립 검증 게이트 통과 후 결과물 병합"]
    CA --> OUT

    classDef inTone fill:#c5dcef,stroke:#6b9bc3,color:#333
    classDef procTone fill:#e0c8ef,stroke:#936bb0,color:#333
    classDef memTone fill:#fde8c0,stroke:#c99a49,color:#333
    classDef okTone fill:#c0ecd3,stroke:#5ca378,color:#333

    class U2,IG inTone
    class MA,CW,CA procTone
    class KB memTone
    class OUT okTone
```

---

## 2. 핵심 오케스트레이션 아키텍처: 메인 에이전트, 카테고리 워커, 큐레이션 에이전트

OmO Native(`omo`)의 내부 구조는 "**하나의 메인 에이전트가 `task` 도구를 통해 역할을 위임한다**" 는 원칙으로 동작합니다. 별도의 플래너 에이전트나 실행기 에이전트로 세션을 전환하지 않고, 사용자가 대화하는 메인 세션이 일관된 오케스트레이터 역할을 유지합니다.

### 1) IntentGate: 명시적 키워드 기반 모드 주입기

`IntentGate` 는 사용자 요청을 임의로 의미 분류(semantic classification)하지 않습니다. 대신 정규식 감지를 통해 `ultrawork`/`ulw`, `team mode`(`team-mode`, `team_mode`, `teammode`), `hyperplan`, 그리고 `hyperplan-ultrawork` 조합 같은 **명시적 모드 키워드** 가 포함되었을 때만 해당 모드 지침을 주입합니다. 키워드가 없는 일반 프롬프트는 불필요한 오버헤드 없이 그대로 통과합니다.

### 2) 카테고리 워커 (`task(category: "...")`)

실제 구현, 테스트, QA는 **카테고리 워커** 가 맡습니다. 호출할 때마다 해당 카테고리에 매핑된 모델과 스킬만 주입된 **깨끗한(fresh) 워커 세션** 이 생성되어 단일 작업을 수행하고 결과를 보고합니다. 다른 맥락이 섞이지 않기 때문에 무거운 추론 작업과 빠른 단순 작업이 나란히 예측 가능하게 동작합니다.

| 카테고리 | 역할 | 대표 모델 라우팅 예시 (공식 문서 기준) |
|---|---|---|
| `architect` | 시스템 전체 설계 자문, 트레이드오프 분석, 광범위 디버깅 | `claude-fable-5-2` (xhigh) |
| `visual-engineering` | 프론트엔드, UI 디자인 시스템, 차트·발표 덱 | `claude-fable-5-2` → `fable-5-1` → `opus-5-6` → `kimi-k3` (max) |
| `deep` | 깊은 코드 추적, 복잡한 로직, 자율 리서치·실행 | `gpt-6.3-astra` (medium) → `gpt-6.2-astra` |
| `quick` | 빠르고 저렴한 단순 수정·단발성 작업 | `gpt-6-luna-fast` (low), DeepSeek V4.1 Flash |
| `unspecified-low` | 저비용 범용 폴백 작업 | `claude-sonnet-5-5` → MiMo V2.6 Pro → Grok 4.7 |
| `unspecified-high` | 고난도 범용 폴백 작업 | `claude-opus-5-6` → `opus-5-5` → GLM 5.3 → Kimi K3.1 Pro |

### 3) 큐레이션 읽기 전용 에이전트와 `ulw-loop` 리뷰어

`task(subagent_type: "...")` 로 직접 호출하는 내장 에이전트는 권한에 따라 두 그룹으로 나뉩니다.

- **읽기 전용 전문가 (파일 수정 불가)**:
  - `explore`: 로컬 코드, 공식 문서, 웹, GitHub 코드를 검색하고 출처를 인용합니다.
  - `plan-consultant`: 계획 확정 전 숨겨진 의도, 모호성, AI 실패 지점, 범위 초과(scope creep)를 잡아내는 갭 분석가입니다. (`/ulw-plan` 실행 중이며 `.omo/plans/*.md` 가 생성된 상태에서만 호출 가능한 **Plan-gated** 제약이 걸려 있습니다.)
  - `plan-reviewer`: 완성된 계획서의 파일 실존 여부, 실행 가능성, 모순 여부, QA 시나리오 구체성을 검증하는 원샷(one-shot) 리뷰어입니다. (동일하게 Plan-gated 적용)
- **`ulw-loop` 검증 리뷰어 (리포트 아티팩트 작성 가능)**:
  - `omo-native-code-reviewer`: diff, 테스트, 리스크 검토
  - `omo-native-qa-executor`: 실제 시나리오 실행 및 화면·표면 증거 기록
  - `omo-native-gate-reviewer`: 실패한 성공 기준을 명시하지 못하는 한 승인하는 최종 게이트 판정자

---

## 3. 작업 규모별 4가지 실행 모드: Ultrawork, /ulw-plan, Mass ulw, Team Mode

OmO는 작업의 복잡도와 의존성 구조에 따라 4단계 실행 모드를 제공합니다.

```mermaid
flowchart TD
    Q1{"단일 파일의<br>간단한 수정인가?"} -->|예| M0["일반 프롬프트<br>(메인 에이전트 직접 처리)"]
    Q1 -->|아니오| Q2{"맥락 설명이 번거롭고<br>알아서 끝내길 원하는가?"}
    Q2 -->|예| M1["ultrawork / ulw<br>(자동 탐색 · 계획 · 구현 · 화면 검증)"]
    Q2 -->|아니오| Q3{"문서화된 계획과<br>사전 리뷰가 필요한가?"}
    Q3 -->|예| M2["/ulw-plan → /ulw-execute<br>(인터뷰 · 갭 분석 · 리뷰 · 게이트 실행)"]
    Q3 -->|아니오| Q4{"작업 간 순서/의존성 그래프 vs<br>동일 모듈 협업?"}
    Q4 -->|"다단계 의존성 그래프"| M3["mass ulw<br>(Wave 기반 대규모 에이전트 그래프)"]
    Q4 -->|"동일 모듈 중첩 협업"| M4["Team Mode (opt-in)<br>(공유 메일박스 · 태스크 리스트)"]

    classDef decTone fill:#fde8c0,stroke:#c99a49,color:#333
    classDef modeTone fill:#c5dcef,stroke:#6b9bc3,color:#333
    classDef advTone fill:#c0ecd3,stroke:#5ca378,color:#333

    class Q1,Q2,Q3,Q4 decTone
    class M0,M1,M2 modeTone
    class M3,M4 advTone
```

### 1) Ultrawork (`ultrawork` / `ulw`): 단어 하나로 끝내는 자율 실행

복잡한 설정을 공부할 필요 없이 프롬프트 끝에 `ultrawork` (또는 `ulw`) 한 단어만 붙이면 활성화됩니다. 공식 사이트는 Ultrawork의 동작 원칙을 세 단계로 요약합니다.
1. 한 줄을 고치기 전에 코드베이스 전체를 먼저 읽습니다.
2. 계획을 세우고, 단계마다 증명한 뒤 넘어갑니다.
3. 실제 화면에서 결과를 눈으로 확인한 뒤에 멈춥니다.

### 2) `/ulw-plan` + `/ulw-execute`: 인터뷰 기반 계획과 5중 게이트 실행

여러 날이 걸리는 프로젝트나 치명적인 프로덕션 변경에는 `/ulw-plan` 을 사용합니다.
- **인터뷰 및 의도 판별**: 먼저 `explore` 와 `architect` 로 리서치를 마친 뒤, 요구사항이 명확(CLEAR)하면 코드베이스에서 답할 수 없는 의사결정 질문만 던지고, 모호(UNCLEAR)하면 모범 사례 기본값을 채택하면서 고정밀 리뷰를 자동 활성화합니다.
- **계획 검증 파이프라인**: 초안(`.omo/drafts/<slug>.md`) → `plan-consultant` 갭 분석 → 승인 후 `.omo/plans/<slug>.md` 저장 → `plan-reviewer` 고정밀 리뷰 라운드 순으로 진행됩니다. 더욱 엄격한 검증이 필요하면 적대적(adversarial) 팀이 계획을 교차 비판하는 `/hyperplan` 을 쓸 수 있습니다.
- **실행과 세션 연속성 (`/ulw-execute`)**: 실행 단계에서 **메인 에이전트는 제품 코드를 직접 작성하지 않습니다.** 모든 구현·테스트·QA를 워커에게 위임하고, 각 체크박스마다 **5가지 게이트**(계획 재확인, 자동 검증, 수동 QA 아티팩트, 적대적 QA, 정리 영수증)를 통과시켜 `.omo/ulw-execute/ledger.jsonl` 에 증거를 남깁니다. 상태는 `.omo/boulder.json` 에 기록되므로 세션이 끊겨도 다음 세션에서 `/ulw-execute` 를 다시 치면 멈춘 체크박스부터 그대로 이어서 최대 8회 연속 자동 재개됩니다. `--worktree`, `--make-pr`, `--ship` 플래그로 브랜치 격리와 PR 머지까지 연결할 수 있습니다.

### 3) `mass ulw`: 키워드 하나로 수백 개 에이전트를 엮는 웨이브 그래프

`mass ulw` 는 전체 업무를 **의존성 에이전트 그래프(Workflow DAG)** 로 분해해 Wave 단위로 병렬 실행합니다. 공식 사이트가 시연하는 `12,000개 소스 시장 조사 → 랭킹 모델 학습 → 투자자 덱 완성` 예시는 총 **5개 Wave, 10개 노드, 7개 모델** 이 협업하는 구조를 보여줍니다.

```mermaid
flowchart TD
    W1["Wave 1: plan-interview<br>(planning · Claude Fable 5.1)"] --> W2A["Wave 2: scope-check<br>(verification · Claude Opus 5.6)"]
    W1 --> W2B["Wave 2: source-sweep<br>(deep · GPT 6.2 Astra)"]
    W2A --> W3A["Wave 3: chart-system<br>(visual-engineering · Claude Fable 5.1)"]
    W2B --> W3B["Wave 3: claim-graph<br>(analysis · Claude Opus 5.6)"]
    W2B --> W3C["Wave 3: dataset-build<br>(deep · GPT 5.6 Sol)"]
    W3A --> W4A["Wave 4: deck<br>(visual-engineering · GPT 6.2 Astra)"]
    W3C --> W4B["Wave 4: model-train<br>(deep · Kimi K3)"]
    W3B --> W4C["Wave 4: report-draft<br>(unspecified-low · Grok 4.6)"]
    W4A --> W5["Wave 5: gate-review<br>(unspecified-low · GLM 5.2)"]
    W4B --> W5
    W4C --> W5

    classDef w1Tone fill:#c5dcef,stroke:#6b9bc3,color:#333
    classDef w2Tone fill:#e0c8ef,stroke:#936bb0,color:#333
    classDef w3Tone fill:#fde8c0,stroke:#c99a49,color:#333
    classDef w4Tone fill:#ffc8c4,stroke:#c96b65,color:#333
    classDef w5Tone fill:#c0ecd3,stroke:#5ca378,color:#333

    class W1 w1Tone
    class W2A,W2B w2Tone
    class W3A,W3B,W3C w3Tone
    class W4A,W4B,W4C w4Tone
    class W5 w5Tone
```

---

## 4. 모델 라우팅과 Kibitzer: 프론티어 모델과 소형 메모리 사이드카의 분업

### 모델별 튜닝 프롬프트와 폴백 체인

OmO는 사용자가 연결한 여러 제공자(Anthropic, OpenAI, Google Gemini Antigravity OAuth, Amazon Bedrock, GitHub Copilot, Z.ai, OpenCode Zen 등)의 모델을 자동으로 조합합니다. 중요한 점은 **모델 패밀리마다 성향이 다르기 때문에 전용 시스템 프롬프트 프리셋을 함께 제공** 한다는 점입니다.
- **Claude 계열** (`Claude Fable 5`, `Opus 5.6`, `Sonnet 5.5` 등 + 유사 성향의 `Kimi K3`, `GLM 5.2/5.3`): 긴 절차적·기계적 지침을 충실히 따르는 특성에 맞춘 오케스트레이션 프롬프트 적용
- **GPT 계열** (`GPT-6.3 Astra`, `GPT-6.2 Astra`, `GPT-6.1/5.6 Sol`, `GPT-6 Luna Fast`): 단계별 레시피 대신 목표와 원칙을 부여하는 `gpt-6-astra` 네이티브 프롬프트 적용

세션 메인 모델은 `omo.json` 의 `model_profile`(예: `"capable"`, `"deep"` 또는 `"anthropic/claude-opus-5-6"` 고정 핀)로 간단히 지정할 수 있으며, 우선순위는 `--model` 플래그 > 핀 지정 > 프로파일 체인 > 기본값 순입니다. 각 카테고리와 에이전트는 우선순위 폴백 체인을 갖기 때문에 특정 제공자에 장애가 생겨도 다음 모델로 끊김 없이 작업이 이어집니다.

### Kibitzer: 비싼 메인 에이전트 곁을 지키는 소형 메모리 사이드카

에이전트 세션이 길어지거나 프로젝트가 누적될수록 "지난번에 겪었던 장애를 또 반복하는 문제" 가 발생합니다. OmO는 이를 해결하기 위해 비싼 메인 모델에 과거 메모리를 통째로 밀어 넣는 대신, **작고 저렴한 모델로 동작하는 상주 읽기 전용 사이드카 `Kibitzer`** 를 옆에 붙입니다.

- **이벤트 구독과 비밀 마스킹**: 메인 세션의 프롬프트, 툴 호출, 툴 결과는 크기 제한 및 시크릿 마스킹을 거친 이벤트로 Kibitzer에 전달됩니다.
- **지연 기동(Lazy Wake)과 엄격한 예산**: 아직 판단하지 않은 관련 메모리가 떠올랐을 때만 모델 턴을 소비하며(머신당 동시 최대 2개 wake), 한 번 깨어날 때 워크스페이스 `read`/`grep`, 부모 트랜스크립트 `session_entries`, 메모리 `search`/`read` 를 합쳐 **최대 8회 읽기 전용 툴 호출** 만 수행합니다.
- **유일한 행동은 '넛지(Nudge)'**: Kibitzer는 파일이나 메모리를 절대 수정하지 않습니다. 예를 들어 메인 에이전트가 DB 스키마 변경 후 마이그레이션을 작성할 때, 과거 메모리의 *"지난 마이그레이션 때 테스트를 건너뛰었다가 프로덕션이 멈췄습니다"* 를 확인하고 `recalled memory: 지난번엔 프로덕션에 장애가 났어요. 마이그레이션 테스트부터 돌리세요.` 라는 넛지를 넣어 사고를 예방합니다.

```mermaid
flowchart TD
    M1["메인 에이전트 (프론티어 모델)<br>1. 계획 · 스키마 변경 → 2. 마이그레이션 작성"] -->|"마스킹된 이벤트 전달"| K1["Kibitzer (소형 모델 · 독립 루프)<br>1. 관찰 → 2. 메모리 확인 → 3. 판단"]
    MEM["저장된 과거 메모리<br>'지난 마이그레이션 테스트 생략 → 프로덕션 장애'"] --> K1
    K1 -->|"읽기 전용 검증 (최대 8회 툴 호출)<br>recalled memory 넛지 주입"| M2["메인 에이전트 반응<br>3. 마이그레이션 테스트 먼저 실행"]
    M2 --> M3["4. 검증 완료된 변경만 안전 배포"]

    classDef mainTone fill:#c5dcef,stroke:#6b9bc3,color:#333
    classDef sideTone fill:#fde8c0,stroke:#c99a49,color:#333
    classDef memTone fill:#ffc8c4,stroke:#c96b65,color:#333
    classDef okTone fill:#c0ecd3,stroke:#5ca378,color:#333

    class M1,M2 mainTone
    class K1 sideTone
    class MEM memTone
    class M3 okTone
```

---

## 5. 온디맨드 스킬(14종)과 보이지 않는 8가지 Crafted 런타임 최적화

### 필요한 순간에만 불러오는 14가지 실전 스킬 (+ 내장 MCP)

OmO는 모든 도구를 세션 시작부터 컨텍스트에 욱여넣지 않습니다. 현실 업무 노하우를 스킬 단위로 패키징하고, **각 스킬에 필요한 전용 MCP 서버를 내장** 해 작업에 필요할 때만 로드함으로써 컨텍스트 창을 깨끗하게 유지합니다. 공식 사이트에 소개된 주요 스킬 14종은 다음과 같습니다.

- **개발·리팩터링·디버깅**: `frontend`(디자인 시스템·레이아웃·모션·비주얼 QA), `debugging`(가설 루프·실패 테스트 우선), `refactor`(정리용 분해 전략), `git`(커밋·워크트리·베이스 동기화·히스토리), `ast-grep`(구조적 코드 검색 및 코드모드), `lsp-setup`(에이전트용 언어 서버 연결)
- **리서치·데이터·시각화**: `ulw-research`(수천 개 소스·주장 그래프·인용 보고서), `data-scientist`(DuckDB·Polars·원본 파일 차트 생성), `visualize`(독립 실행형 HTML 페이지 시각화)
- **브라우저·QA·계획 검증**: `ultimate-browsing`(JS 렌더링 페이지·로그인·스크린샷), `browser`(코드 기반 실제 브라우저 제어), `visual-qa`(HIG 체크리스트·라이트/다크·모바일/데스크톱 검증), `review-work`(단일 리뷰어·실제 QA 증거 검증), `hyperplan`(작업 전 적대적 계획 수립)

### 모든 세션 아래에서 조용히 돌아가는 8가지 Crafted 런타임 기술

공식 사이트의 **06 Crafted** 섹션은 사용자 눈에 띄지 않지만 에이전트의 체감 속도와 안정성을 결정짓는 8가지 하부 엔지니어링을 공개합니다.

1. **코드 모드 툴 콜 (Code Mode Tool Calls)**: 서로 독립적인 여러 툴 호출을 작은 프로그램 하나로 묶어 한 번에 실행해 느린 왕복(round-trip) 지연을 제거합니다.
2. **툴 콜 흡수 (Tool Call Absorption)**: 수십 개의 읽기·검색·조회 호출을 한 단계로 접어 턴 수, 대기 시간, 토큰 소모를 동시에 줄입니다.
3. **툴 콜 보정 (Tool Call Healing)**: 모델이 잘못 만든 인자를 실행 직전에 자동 보정해 사소한 오타 때문에 한 턴을 통째로 버리는 일을 막습니다.
4. **팀 모드 (Team Mode)**: 작업이 나눌 만큼 크면 리드 에이전트가 전문가 팀을 동시에 구동합니다(opt-in, 12개 `team_*` 도구, 공유 메일박스·태스크 리스트, 선택적 tmux 레이아웃).
5. **폴링 대신 모니터 (Monitor instead of Polling)**: 빌드·배포·파일 대기 시 반복 폴링하지 않고 구독(subscription) 방식으로 전환해 에이전트가 다른 일을 계속하다 이벤트 도착 시 깨어납니다.
6. **살아남는 목표 (Surviving Goals)**: 긴 작업은 테스트 결과와 스크린샷 증거를 남기며 중간 저장되어, 세션이 재시작돼도 멈춘 지점에서 그대로 이어집니다.
7. **전부 핫 리로드 (Full Hot Reload)**: 설정, 스킬, 프롬프트를 수정하면 세션 재시작 없이 즉시 반영됩니다.
8. **백그라운드 컴퓨터 사용 (Computer Use)**: macOS, Linux, Windows의 네이티브 앱에서 화면과 접근성 트리를 읽고 **사용자의 포커스와 커서를 빼앗지 않은 채 백그라운드로 클릭·입력** 합니다. 중지 단축키로 즉시 멈출 수 있으며 재개 권한은 사용자에게만 있습니다.

여기에 공식 문서가 강조하는 **Hash-anchored edits (`LINE#ID` 해시라인 편집)** 옵션(`hashline_edit: true`)까지 더하면, 모델이 기존 코드 줄을 완벽하게 재현하지 못해 편집이 실패하는 고질적인 문제도 사전 해시 검증으로 방지할 수 있습니다.

```mermaid
flowchart TD
    R1["툴 호출 효율화 계층<br>코드 모드 툴 콜 · 툴 콜 흡수 · 툴 콜 보정"] --> CORE["OmO 런타임 엔진"]
    R2["비동기 · 지속성 계층<br>폴링 대신 모니터 · 살아남는 목표 · 핫 리로드"] --> CORE
    R3["확장 실행 계층<br>팀 모드 · 백그라운드 컴퓨터 사용 · 해시라인 편집"] --> CORE
    CORE --> RES["더 적은 턴 · 더 낮은 토큰 비용<br>중단 없는 장시간 작업 완수"]

    classDef effTone fill:#c5dcef,stroke:#6b9bc3,color:#333
    classDef asyncTone fill:#fde8c0,stroke:#c99a49,color:#333
    classDef extTone fill:#e0c8ef,stroke:#936bb0,color:#333
    classDef coreTone fill:#c0ecd3,stroke:#5ca378,color:#333

    class R1 effTone
    class R2 asyncTone
    class R3 extTone
    class CORE,RES coreTone
```

---

## 6. 실행 환경, 에디션 구성, 설치 및 Sisyphus Labs 생태계

OmO는 현재 **터미널 CLI(`omo`)** 를 중심으로 **데스크톱 앱(베타, macOS·Windows·Linux)** 을 제공하며, 앞으로 Slack, Discord, Teams, Webex, Telegram, WhatsApp, LINE, WeChat, iMessage, Instagram, KakaoTalk, Channel Talk, Lark 등 **13개 메신저 플랫폼** 연동을 순차 지원할 예정입니다.

공식 문서 기준으로 설치 가능한 에디션은 세 가지로 나뉩니다.
- **OmO Native (`omo`)**: 독립 실행 CLI 하네스 (공식 홈페이지 메인 설치 대상)
- **Ultimate (OpenCode 플러그인)**: OpenCode 환경에 통합되는 풀 에디션
- **Light (Codex CLI)**: Codex CLI용 경량 에디션

### 한 줄 설치 명령어 (OmO Native)

**macOS, Linux, WSL**
```bash
curl -fsSL https://get.omo.dev/install.sh | bash
```

**Windows PowerShell**
```powershell
irm https://get.omo.dev/install.ps1 | iex
```

**Windows CMD**
```cmd
powershell -ExecutionPolicy Bypass -c "irm https://get.omo.dev/install.ps1 | iex"
```

설치 후 새 터미널에서 `omo` 를 실행하고 `omo setup` 으로 제공자 인증과 프로파일을 설정하면 바로 사용할 수 있습니다.

### Sisyphus Labs의 연결된 생태계

OmO를 만든 Sisyphus Labs는 두 가지 보완 제품을 함께 운영하고 있습니다.
- **Dori** (`sisyphuslabs.ai`): Slack·Discord·Telegram 메신저 안에서 동작하는 엔지니어 에이전트. 할 일을 지시하면 작업마다 별도의 코딩 에이전트 세션을 열고 PR이 머지되면 보고합니다.
- **doriterm** (`doriterm.com`): 사용자의 모든 기기를 종단간 암호화(E2EE) 메시로 연결해 하나의 터미널에 담는 도구. 집의 Mac mini에서 OmO를 실행하고 이동 중 휴대폰에서 이어서 응답하는 워크플로우를 지원합니다.

---

## 핵심 요약

- **단일 모델 한계를 넘는 멀티모델 하네스**: OmO(Oh My OpenAgent)는 Claude, GPT, Kimi, GLM, Grok, DeepSeek 등 여러 모델에 맞춤 프롬프트와 폴백 체인을 결합해 작업 유형별로 자동 라우팅합니다.
- **작업 규모에 맞춘 유연한 제어**: 간단한 지시는 일반 프롬프트, 복잡한 자율 처리는 `ultrawork`, 문서화된 계획과 5중 게이트 검증은 `/ulw-plan` → `/ulw-execute`, 대규모 의존성 그래프는 `mass ulw`, 중첩 협업은 `Team Mode` 로 대응합니다.
- **Kibitzer 메모리 사이드카**: 비싼 프론티어 모델 대신 소형 읽기 전용 모델이 상주하며 과거 장애·실수 기억을 `recalled memory` 넛지로 전달해 같은 실수를 방지합니다.
- **온디맨드 스킬과 8가지 Crafted 최적화**: 14종 실전 스킬(내장 MCP 포함)을 필요할 때만 로드하고, 코드 모드 툴 콜·툴 콜 흡수·보정·구독형 모니터·살아남는 목표·핫 리로드·백그라운드 컴퓨터 사용으로 체감 성능을 극대화합니다.
- **오픈 생태계와 라이선스**: GitHub 71.6k 스타, 누적 590만+ 다운로드를 기록 중이며 SUL-1.0 소스 공개 라이선스로 배포됩니다.

---

## 결론

AI 코딩 에이전트의 경쟁 축은 이제 "어느 단일 모델이 가장 똑똑한가" 에서 "**여러 모델과 스킬, 메모리, 검증 게이트를 얼마나 매끄럽게 오케스트레이션하는가**" 로 이동하고 있습니다. OmO는 사용자가 복잡한 하네스 내부를 신경 쓰지 않고 `ultrawork` 나 `mass ulw` 한 마디로 멀티모델 그래프와 독립 QA 게이트를 가동할 수 있게 만든 대표적인 실전 사례입니다. 단일 모델 에이전트의 컨텍스트 한계나 비용·품질 트레이드오프를 체감하고 있다면, 터미널에 `omo` 를 설치해 자신의 실제 프로젝트에서 `ulw` 와 `/ulw-plan` 워크플로우를 직접 검증해 볼 가치가 충분합니다.
