---
title: "GPT-6.3 Astra 101% 활용 가이드: AGENTS.md 다이어트, Persistent 모드, 중도 스티어링과 네이티브 오디오·비디오 검증"
date: 2026-12-16T22:30:00+09:00
draft: false
categories:
  - AI
tags:
  - prompt-engineering
  - agents
  - llm
description: "GPT-6.3 Astra를 기존 6.2 방식으로 프롬프팅할 때 성능이 떨어지는 이유를 분석하고, 구형 AGENTS.md 규칙 삭제, 결과·검증 중심 설계, Persistent 모드(∞), 중도 스티어링, 네이티브 오디오·비디오 자기 검증, 실전 프롬프트 템플릿을 정리합니다."
---

GPT-6.3 Astra를 며칠 써 보고 "기대보다 조심스럽거나 생각보다 성능이 안 나온다"고 느끼는 개발자 중 상당수는 **모델 자체가 아니라 기존 GPT-6.2 시절의 프롬프팅 습관과 400줄짜리 구형 `AGENTS.md` 규칙** 때문에 발목이 잡히고 있습니다. X의 `@j4kcdq` 님이 4일간 Astra를 사용한 뒤 공유한 인사이트와, 해당 포스트가 인용한 `@0xCodez` 의 전체 프롬프팅 가이드(*"GPT-6.3 Astra - how to get 101% of the best OpenAI model"*)를 바탕으로 GPT-6.3 Astra의 아키텍처 변화와 실전 프롬프팅 전략, 그리고 한계점까지 체계적으로 정리했습니다.

<!--more-->

## Sources

- **원본 X 포스트**: https://x.com/j4kcdq/status/2133045943285240171 (작성자: `@j4kcdq`, 2026-12-16 — 추출 방식: `insane-search` Phase 0 및 FxTwitter API 장문 트윗 전문 수집)
- **인용된 원문 X 포스트 및 아티클**:
  - X 포스트: https://x.com/0xCodez/status/2131667061084446925 (`@0xCodez`, 2026-12-12)
  - X 아티클 전문: https://x.com/i/article/2131645813109460992 (*"GPT-6.3 Astra - how to get 101% of the best OpenAI model (full prompting course)"* — FxTwitter API로 341개 본문 블록 및 27개 `entityMap` 코드 블록 추출)
- **아티클 내 참조된 OpenAI 공식 가이드**: https://developers.openai.com/api/docs/guides/latest-model

---

## 1. GPT-6.3 Astra의 본질적 변화와 모델·Effort 라우팅

2026년 12월 11일 출시된 GPT-6.3 Astra는 단순히 "벤치마크가 조금 오른 6.2"가 아닙니다. 아티클은 6.3의 설계 목표를 **"목표를 받아 스스로 결과물을 보고 들으며, 기준을 충족할 때까지 최대 24시간 동안 자율 실행하는 모델"** 로 요약합니다.

- **비용 대비 성능(아티클 인용 수치)**: Terminal-Bench 4.1 기준 **67.3% (작업당 $4.40)** 를 기록해, Claude Fable 5.2의 **65.8% (작업당 $49.98)** 대비 비슷한 수준의 작업을 약 **11배 저렴하게** 수행합니다.
- **구독 한도와 컨텍스트 윈도우 주의점**:
  - **Codex 앱/CLI**: Plus·Pro·Business 구독자는 6.2 대비 **3배의 Astra 사용량** 을 제공받습니다. 단, Codex의 기본 컨텍스트는 **272,000 토큰** 입니다.
  - **API**: **1.05M(105만) 토큰 컨텍스트** 와 24시간 Persistent 실행 창을 지원합니다. 거대한 모노레포 덤프는 Codex 단일 프롬프트가 아니라 API나 잘 쪼개진 스레드에서 처리해야 합니다.
  - **ChatGPT Work**: 코드 Diff가 아니라 문서·슬라이드·리서치·Drive/Slack 연동 파일 산출물이 목적일 때 사용합니다.
- **Effort 기본값 전략**: OpenAI에 따르면 주요 벤치마크에서 최고 점수와 최저 작업당 비용을 동시에 달성한 구간은 **`medium` effort** 입니다. `medium` 을 기본으로 두고, 깊은 설계가 필요할 때만 `high`, 다른 검증 수단이 없을 때만 `max` 를 쓰는 것이 정석입니다.

```mermaid
flowchart TD
    Task["작업 유형 판단"] -->|"멀티 서비스 버그 · 마이그레이션 · 디자인 · 3D · 리서치"| Med["GPT-6.3 Astra (medium effort)<br>일상 고난도 작업 기본값 (최적 가성비)"]
    Task -->|"측정 가능한 완료 조건이 있는 장기 목표"| Pers["GPT-6.3 Astra (Persistent ∞ / /goal)<br>최대 24시간 자율 반복 · 자체 검증"]
    Task -->|"단일 파일 수정 · 간단한 보고서 · 일상 잡무"| Sol["GPT-6.2 Sol<br>OpenAI 권장 경량 코딩 레인"]
    Task -->|"빠른 글쓰기 · 스크린샷 · Computer Use"| Terra["GPT-6.1 Terra<br>초고속 경량 작업"]
    Task -->|"초대형 모노레포 전체 분석 (>272K 토큰)"| API["GPT-6.3 Astra API<br>1.05M 컨텍스트 윈도우 활용"]
```

---

## 2. AGENTS.md 대청소: 6.3을 똑똑하게 만드는 첫 단계는 "삭제"

가장 즉각적인 성능 향상을 가져오는 작업은 새 규칙을 추가하는 것이 아니라 **기존 규칙을 지우는 것** 입니다. OpenAI의 6.3 공식 프롬프팅 가이드 역시 *"기존 프롬프트에서 포맷팅, 코딩 스타일, 프론트엔드 디자인에 대한 광범위한 규칙을 하나씩 제거해 보라"* 고 권고합니다. 약한 모델을 보조하려고 붙여 둔 400줄짜리 `AGENTS.md` 패치가 6.3에서는 오히려 **더 똑똑한 모델을 구형 기본값에 묶어 두고("every hard rule costs the model IQ") 모델을 지나치게 소극적으로 만들기 때문** 입니다.

### 기존 방식: 약한 모델용 과잉 규칙 `AGENTS.md`

```mermaid
flowchart LR
    Old["400줄짜리 구형 AGENTS.md<br>포맷·스타일·디자인 취향·매번 승인 대기"] --> Pin["GPT-6.3 Astra 판단력 제약<br>소극적 동작 · 불필요한 중단 반복"]
```

### 새로운 방식: 6.3용 경량 결과·경계 중심 `AGENTS.md`

```mermaid
flowchart LR
    New["핵심 경계만 남긴 AGENTS.md<br>아키텍처·보안·파싱 포맷 + 핵심 행동 원칙 3줄"] --> Unlock["GPT-6.3 Astra 자율 추론 극대화<br>장애물 우회 · 근거 기반 반론 · 주기적 진행 보고"]
```

### 무엇을 지우고 무엇을 남길 것인가

- **1순위 삭제 대상**: "항상 요약과 다음 단계로 끝내라", "불릿 포인트를 써라", 일반적인 코드 스타일 강의, 40줄짜리 프론트엔드 디자인 취향 규칙
- **2순위 삭제 대상**: 자동 테스트가 이미 존재하는 작업에서 "모든 변경 전에 멈추고 물어보라"는 과도한 확인 규칙
- **반드시 유지할 대상**: 아키텍처 컨벤션, 보안 경계 및 권한 규칙, 앱이 직접 파싱하는 출력 포맷, 기존 제품의 디자인 토큰
- **6.3에서 깨지는 구형 설정 마이그레이션**: 6.3에서는 **Pro mode** (`reasoning: {"mode": "pro"}`)와 **Ultrafast** (`service_tier: "ultrafast"`)가 제거되었으며, 조용히 폴백되지 않고 **즉시 에러로 실패** 합니다. Codex에서 `$openai-docs migrate this project to gpt-6.3-astra` 를 실행하거나, `mode` 를 제거하고 `service_tier` 를 `"fast"` 또는 생략으로 수정해야 합니다(Agents API 저장 에이전트는 모델 변경과 같은 요청 안에서 `service_tier` 를 수정해야 실패하지 않습니다).

### Astra 스스로 규칙을 감사하게 만드는 프롬프트

원본 X 포스트의 `@j4kcdq` 님은 공식 가이드 링크를 GPT에 넘기며 다음과 같이 지시하는 방법을 추천했습니다.

> *"이 가이드를 바탕으로 내 기존 커스텀 지침, 프롬프트, 워크플로를 전면 감사하고, 모델의 역량을 제한하는 불필요한 규칙을 모두 삭제한 뒤 목표·산출물·인수 기준으로 재구성하라. 지속 실행·자율 오류 수정·결과 검증을 기본값으로 켜라."*

`@0xCodez` 의 아티클에서는 이를 Codex 저장소용으로 더 정교하게 다듬은 감사 프롬프트를 제공합니다.

```text
Read https://developers.openai.com/api/docs/guides/latest-model
(section "Prompting best practices").

Then review AGENTS.md, every skill under .agents/ and any OpenAI API
calls in this repo against it.

Flag, with file and line:
1. Broad rules on formatting, code style or frontend design that the
   guide says to test-remove. Rank them by how much they constrain you.
2. Configs still using Pro mode or Ultrafast.
3. Rules that make you stop for confirmation on tasks that have tests.
4. Tasks with no way to verify the result.

For each: quote my line, quote the guide, propose the smallest diff.
List security and permission rules separately and do NOT touch them.
Show me the plan first. Change nothing yet.
```

### 삭제 후 반드시 다시 넣어야 할 `AGENTS.md` 핵심 3줄

불필요한 규칙을 걷어낸 뒤에는 에이전트의 3대 고질병(**사용자 반론에 무조건 굴복하기**, **첫 장애물에서 멈춰 서기**, **1시간 동안 무응답으로 잠수타기**)을 막아 주는 아래 3줄을 추가합니다.

```markdown
## Working style (AGENTS.md)
- When I push back, judge it on the merits. Defend your reasoning if
  it still holds, investigate if unsure, name the exact mistake if wrong.
- If your approach hits an obstacle, change approach inside the task
  scope and keep going. Stop only for my instructions, a policy, or a
  real technical dependency.
- On long runs, post a short progress update about every 60 seconds,
  at a natural break, then continue.
```

---

## 3. 절차 대신 결과와 검증으로 프롬프팅하기 (Outcome + Verification)

6.3은 "어떻게(How)"를 스스로 찾는 능력이 크게 높아졌습니다. 따라서 사람의 역할은 단계별 절차를 나열하는 것이 아니라 **무엇을(Goal), 어떤 맥락에서(Context), 어떤 산출물로(Output), 건드리지 말아야 할 경계(Boundary), 그리고 완료 검증 기준(Verify)** 을 명확히 정의하는 쪽으로 이동했습니다.

```text
GOAL      Users on Safari can export the report as PDF again.
CONTEXT   Broke after the Dec 3 deploy. Repro: /reports/42 -> Export.
          Logs in @logs/safari-export.txt. Old working commit: a1f9c2e.
OUTPUT    A fix + regression test + 3-line note for the changelog.
BOUNDARY  Don't change the public API. Don't touch billing/.
VERIFY    Repro passes in Playwright WebKit. Full test suite green.
          If a blocker hits one part, finish the rest and tell me
          exactly what you couldn't do and why.
```

아티클이 강조하는 3가지 실전 팁은 다음과 같습니다.

1. **도구 이름 대신 느낌과 결과를 설명하라**: 초기 테스터(Pavel Rabtsevich, 180억 토큰 테스트)는 프롬프트에서 특정 도구·설정 이름을 빼고 결과의 느낌을 묘사했을 때 품질이 급상승했다고 보고했습니다. 애니메이션 작업에서도 "WebGL/Blender를 쓰라"고 강제하기보다 "캐릭터의 발이 다음 걸음을 내딛기 전까지 지면에 단단히 고정된 느낌"처럼 움직임의 물리적 감각을 설명하는 편이 낫습니다.
2. **모른다고 솔직하게 말하라**: `"Fix X"` 라고 하면 말 그대로 땜질 패치를 내놓지만, `"여기에 뭔가 이상한데 원인을 모르겠다. 같이 원인을 찾아 달라"` 고 하면 근본 원인 진단을 수행합니다.
3. **부분 블로커 대응 문장을 넣어라**: `"일부에 블로커가 생기면 나머지 가능한 부분을 끝내고, 못한 부분과 이유를 정확히 보고하라"` 는 문장이 없으면 Astra가 조기에 중단하거나 임의로 다른 결과물로 대체해 버릴 수 있습니다.

---

## 4. Persistent 모드(∞ / `/goal`)와 중도 스티어링(Mid-Flight Steering)

**Persistent 모드** 는 6.3의 대표 기능이자, 잘못 쓰면 일주일 치 사용 한도를 일요일까지 전부 태워 버릴 수 있는 양날의 검입니다.

- **활성화 방법**: 데스크톱 앱에서는 `Settings › General › Persistent mode` 를 켠 뒤 모델 선택기에서 **`∞`** 를 클릭하고, Codex 앱·CLI·IDE에서는 `/persistent` 또는 `/goal` 명령을 사용합니다. 완료 기준이 모호하다면 먼저 `/plan` 으로 인터뷰를 거쳐 계획을 세운 뒤 목표로 전환합니다.
- **성능 향상 폭**: KernelGen 1P 벤치마크에서 `max` effort **60.8%** → Persistent 모드 **76.5%**, 고난도 미해결 수학 문제에서 **67.3%** → **78.5%** 로 크게 상승했습니다.
- **절대 원칙 — 자동 검증 기준 없는 Persistent 금지**: 테스트 통과, 컴파일 성공, 60fps 렌더링, 1,200회 시뮬레이션 완료처럼 **Astra가 스스로 통과 여부를 확인할 수 있는 체크** 가 없으면 모델이 "충분히 좋다"를 판단하지 못하고 토큰을 끝없이 소모합니다. 만약 영상·디자인처럼 객관적 테스트가 어려운 취향 영역이라면 프롬프트 안에 `"Work on this for 6h to get the best possible result"` 처럼 **명시적 시간 예산(Time budget)** 을 적어 두어야 합니다.

```text
/goal Migrate this codebase from JavaScript to TypeScript.

Outcome:      Same behavior, every file in .ts, strict mode on.
Constraints:  No explicit `any`. Don't change public exports.
              Don't upgrade dependencies unless a type needs it.
Verification: tsc --strict passes with zero errors.
              Full test suite passes. Report the diff stats.

Send a short update when you finish each package or change
direction. If nothing changed, skip the update.
```

### 끝날 때까지 기다리지 말고 비행 중에 방향을 틀어라 (Steering)

6.3은 작업이 끝날 때까지 기다렸다가 수정하는 대신, **실행 도중(mid-flight)에 새 제약이나 방향을 주입해도 원래 목표를 잊지 않고 자연스럽게 합류** 하도록 설계되었습니다.

- **Codex CLI**: 실행 중 `Enter` 를 누르면 현재 턴을 즉시 스티어링하고, `Tab` 을 누르면 다음 턴 큐에 적재합니다.
- **API**: WebSockets의 `ws.response.steer(...)` 로 중도 개입합니다(주의: 스티어링만으로는 24시간 제한 시간이 연장되지 않으므로, 연장이 필요하면 `persistent` 설정을 담은 `configuration_update` 아이템을 다시 전송해야 합니다).
- **실전 사례**: OpenAI DevX 팀의 Dominik Kundel은 런칭 영상을 Codex Persistent 스레드 하나로 연출하면서, 취침 전 6.5시간 마감과 서브에이전트 분할 권한을 준 뒤 45분 후 **휴대폰에서 로봇 팔 레퍼런스 추가 스티어링** 을 한 번 보내 5.5시간 만에 두 가지 컷을 완성했습니다.

```mermaid
sequenceDiagram
    actor User as 사용자 (데스크톱 · 모바일)
    participant Astra as GPT-6.3 Astra (Persistent ∞)
    participant Sub as 병렬 서브에이전트

    User->>Astra: /goal 목표 + 제약 + 자동 검증 기준 + 6.5h 마감
    Astra->>Sub: 독립 하위 작업 분할 실행
    Astra-->>User: 약 60초·단계별 짧은 진행 보고
    User->>Astra: [모바일 중도 스티어링] "원래 목표·완료 작업 유지 + 새 제약 추가"
    Astra->>Astra: 영향받는 구간만 재검토 후 기존 흐름 이어가기
    Sub-->>Astra: 각 하위 결과물 및 테스트 통과 보고
    Astra->>Astra: 최종 검증 (테스트 · 렌더링 시청 · Self-QA)
    Astra-->>User: 마감 내 완성본 및 변경 리포트 전달
```

---

## 5. 네이티브 오디오·비디오 자기 검증(Self-QA)과 멀티 에이전트 패턴

이전 모델들은 외부 STT로 음성을 텍스트로 바꾸거나 프레임을 따로 잘라 넣어야 했지만, **GPT-6.3 Astra는 오디오와 비디오를 토큰으로 직접 입력** 받습니다.

### 오디오·비디오 API 스펙과 핵심 요령

- **오디오 입력**: 클립당 최대 **20분**, 파일 최대 **100 MiB** (인라인 50 MiB), `wav·mp3·m4a·webm·ogg·raw pcm(8~48 kHz)` 지원. 1시간짜리 회의 녹음은 **15분짜리 4개로 분할해 병렬 처리** 한 뒤 각 클립 시작 시간을 타임스탬프에 더합니다. 같은 녹음에 여러 질문을 던질 때는 **지시문 + 오디오를 앞쪽에 동일하게 고정하고 질문만 맨 뒤에 배치** 해야 프롬프트 캐싱이 적중합니다.
- **비디오 입력 (`video_read` 서버 도구)**: 영상 전체를 고프레임으로 읽지 말고, **먼저 오디오로 문제 시점을 찾은 뒤 해당 몇 초 구간만 고프레임으로 확대 검사** 하는 패턴이 공식 권장 기법입니다.
- **자기 렌더링 검수(Self-QA)**: 피아노 데모 영상에서 개별 정지 프레임은 모두 멀쩡했지만 Astra가 직접 영상을 시청해 **60fps 영상 안에서 손만 24fps로 끊기는 모션 버그** 를 잡아낸 사례처럼, 렌더링 결과물을 스스로 보고 고치게 만드는 루프가 품질을 가릅니다.

```python
response = client.responses.create(
    model="gpt-6.3-astra",
    tools=[{"type": "video_read", "execution": "server"}],
    input=[{"role": "user", "content": [
        {"type": "input_video_reference", "execution": "server",
         "file_id": "file-xyz789"},
        {"type": "input_text", "text":
         "Listen for the presenter to say the price changed. Read the "
         "price on screen just before and after. Monthly or annual?"},
    ]}],
)
```

### 디자인·3D·멀티 에이전트 실전 패턴

- **웹·디자인·3D**: 855개 웹사이트 프롬프트 블라인드 평가에서 리뷰어의 **약 5명 중 4명(nearly 4 of 5)** 이 6.2보다 6.3의 결과물을 선호했습니다. 아티클은 디자인 프롬프트에서 구형 40줄 규칙을 지우고 **대상 사용자·제품·3단어 감성·실제 레퍼런스 1개** 만 준 뒤 Playwright 데스크톱/모바일(390px) 스크린샷 자가 검수를 붙이라고 조언합니다.
- **두 가지 안을 동시에 만들어 비교하기 (Two Options Side-by-Side)**: 일주일간 617개의 서브에이전트를 돌린 테스터의 핵심 기법은 고민될 때 **서로 다른 Git 워크트리에서 두 서브에이전트에게 A안과 B안을 동시에 구현** 시켜 나란히 스크린샷을 찍고 동일 기준으로 채점하게 하는 것입니다(절대 자동 머지 금지).
- **같은 스레드에서 프로덕션 시니어 관점 자기 감사(Self-Audit)**: 새 스레드가 아니라 **전체 맥락이 살아 있는 동일 스레드** 에서 "네가 프로덕션에서 책임져야 할 시니어 엔지니어라면 영향도 상위 10개 문제(버그·누락 상태·보안·성능·스펙에 없던 제품 결함)를 `file:line` 증거와 함께 뽑고 상위 3개를 고쳐 증명하라"고 지시하면 단순 버그를 넘어 제품 결함까지 찾아냅니다.

---

## 6. 한계점(Where Astra Still Breaks)과 첫날 저녁 75분 세팅 플랜

과열된 찬사 속에서 일주일간 **4,500억 토큰** 을 소모하며 테스트한 Matt Shumer의 균형 잡힌 평가도 주목할 만합니다.

- **강점**: 소프트웨어 엔지니어링, 3D 제작, 커뮤니케이션, 디자인 감각, Persistent 기반 장기 작업
- **약점**: **개인 비서형 에이전트(Personal Agent)로 쓰면 목표를 쉽게 놓치고, 문제를 해결하는 대신 단순화해 버리며, 밀어붙이지 않으면 게을러지는 경향** 이 있음 → Matt Shumer 본인은 **Opus 5.5가 매니저를 맡고 GPT-6.3 Astra 워커를 지휘하는 하이브리드 구조** 를 채택

흥미로운 점은 이 약점들이 모두 앞서 다룬 프롬프팅 장치로 방어된다는 것입니다. **명문화된 Outcome** 이 목표 이탈을 막고, **자동 검증(Verify)** 이 문제 단순화를 차단하며, **동일 스레드 Self-Audit** 이 "적당히 타협하는 태도"를 밀어냅니다.

### 오늘 저녁 75분 실전 적용 플랜

1. **업데이트 및 전환 (5분)**: Codex를 최신 버전으로 업데이트하고 `GPT-6.3 Astra (medium effort)` 로 전환
2. **`AGENTS.md` 감사 (20분)**: 메인 저장소에서 감사 프롬프트를 실행해 계획 검토 후 안전한 삭제부터 적용 + 핵심 3줄 추가
3. **실제 작업 재작성 (30분)**: 다음 실무 작업을 `Goal / Context / Output / Boundary / Verify` 형식으로 써서 실행
4. **오디오/비디오 입력 체험 (10분)**: 녹음 파일이나 화면 녹화 영상 1개를 Codex에 넣고 타임스탬프 기반 분석 요청
5. **Persistent `/goal` 실행 (5분)**: 테스트 기반 자동 검증이 가능한 작업 하나를 골라 Persistent 모드 시작
6. **취침 전 모바일 스티어링 (5분)**: 휴대폰에서 방향 한 번 조정 후 다음 날 아침 리포트 확인

---

## 핵심 요약

- **덜 쓰고, 더 검증하고, 더 오래 돌려라**: GPT-6.3 Astra의 핵심 원칙은 절차 나열을 줄이고 **명확한 결과(Outcome) + 자동 검증 기준(Verify)** 을 정의해 모델이 스스로 탐색·수정하게 두는 것입니다.
- **`AGENTS.md` 다이어트와 3줄 보강**: 구형 모델을 위한 포맷·스타일·디자인 취향 규칙과 과도한 승인 대기 규칙을 걷어내고(`Pro`/`Ultrafast` 구형 설정 제거 필수), **근거 기반 반론·장애물 우회·60초 주기 진행 보고** 3줄을 넣어야 6.3의 지능이 온전히 발휘됩니다.
- **Persistent 모드와 스티어링의 조합**: `∞` / `/goal` 은 자동 검증 기준이나 명확한 시간 예산이 있을 때만 켜야 한도 낭비를 막을 수 있으며, 실행 중 `Enter` 또는 모바일 스티어링으로 원래 목표를 유지한 채 방향을 조정할 수 있습니다.
- **네이티브 멀티모달 Self-QA와 하이브리드 보완**: 오디오로 시점을 찾고 비디오로 확대 검수하는 자기 검증 루프를 적극 활용하되, 개인 에이전트 성격의 목표 이탈·문제 단순화 성향은 검증 게이트와 동일 스레드 Self-Audit(또는 상위 매니저 모델 조합)으로 보완해야 합니다.

## 결론

GPT-6.3 Astra 프롬프팅의 본질은 **추가하기가 아니라 덜어내기** 입니다. 약한 모델을 보살피기 위해 쌓아 둔 규칙과 단계별 체크리스트를 걷어내고, **완료의 모습을 정확히 정의하고, 기계가 검증할 수 있는 기준을 세우고, 결과물이 아닐 때 "이건 아니다"라고 말해 줄 수 있는 사람의 판단력** 을 남기는 것 — 이것이 6.3 시대의 101% 활용법입니다.
