---
title: "Claude Code에 자체 내장된 에이전트 디자인 패턴 8가지: ReAct, /goal, Code Mode, 워크플로(COS)까지"
date: 2026-12-24T14:55:00+09:00
draft: false
categories:
  - AI
tags:
  - claude-code
  - agents
  - workflow
description: "Threads(@yodadayo.ai)가 2026년 12월 24일 Claude Code 공식 문서 기준으로 정리한 8가지 내장 에이전트 디자인 패턴(ReAct, /goal 평가-개선, 라우팅, 64개 병렬 처리, 오케스트레이터-워커, Code Mode/CodeAct, 워크플로/COS, /advisor 및 2027년 1월 5일 종료 안내)을 아키텍처 다이어그램과 함께 정리합니다."
---

AI 에이전트를 제대로 활용하려면 ReAct, 라우팅, 병렬 처리, 평가-개선 루프, CodeAct 같은 디자인 패턴을 직접 하네스로 구현해야 할 것 같지만, 실은 **대표적인 에이전트 디자인 패턴 12가지 중 8가지는 Claude Code 안에 이미 기본 내장** 되어 있습니다. Threads의 `@yodadayo.ai` 님이 **2026년 12월 24일 Claude Code 공식 문서** 를 기준으로 정리한 8가지 내장 패턴과 실전 사용법, 그리고 커뮤니티 댓글에서 보충된 `Code Mode` 실행 주의사항까지 한눈에 볼 수 있게 정리했습니다.

<!--more-->

## Sources

- **원본 Threads 포스트 및 작성자 연속 답글**: https://www.threads.com/share/FRqcTbwsY → https://www.threads.com/@yodadayo.ai/post/DhUXyPyEst2 (작성자: `@yodadayo.ai`, 2026-12-24 Claude Code 공식 문서 기준, 댓글 보충: `@teamdocore` — 추출 방식: `browser` (`agent-browser`))
- **인용된 선행 정리 스레드**: `@yodadayo.ai` 의 "에이전트 디자인 패턴 12가지" (실행 흐름 4종 · 역할 분담 4종 · 컨텍스트 관리 2종 · 코드 기반 실행 2종)

---

## 1. 12가지 에이전트 디자인 패턴 중 Claude Code가 기본 제공하는 8가지 지도

원문 작성자는 에이전트의 실행 순서, 역할 분담, 컨텍스트 관리, 코드 기반 실행을 아우르는 12가지 대표 디자인 패턴 중 **8가지를 별도 구현 없이 Claude Code에서 바로 사용할 수 있다** 고 정리합니다.

| 영역 | 패턴 | Claude Code 내장 여부 | Claude Code 대응 기능 |
|---|---|---|---|
| **실행 흐름** | 프롬프트 체이닝 | 미내장 (외부/스킬 구성) | — |
| **실행 흐름** | **① ReAct** | **내장** | 기본 작업 루프 (추론 → 도구 실행 → 재추론) |
| **실행 흐름** | **③ 라우팅** | **내장** | 메인 에이전트의 서브에이전트 선택 (`Explore`, `Plan` 등) |
| **실행 흐름** | **④ 병렬 처리** | **내장** | 동시 서브에이전트 실행 (세션당 기본 최대 64개) |
| **역할 분담** | **⑤ 오케스트레이터와 워커** | **내장** | 메인 에이전트(분배·취합) ↔ 서브에이전트(실행·요약) |
| **역할 분담** | 핸드오프 | 미내장 | — |
| **역할 분담** | **② 평가와 개선** | **내장** | `/goal` (소형 평가 모델의 완료 조건 검증 루프) |
| **역할 분담** | **⑧ 어드바이저** | **내장 (종료 예정)** | `/advisor` (2027-01-05 구독·콘솔 지원 종료 예정) |
| **컨텍스트 관리** | RLM · ReFold | 미내장 | — |
| **코드 기반 실행** | **⑥ CodeAct** | **내장 (실험 기능)** | `Code Mode` (JavaScript 코드로 도구 묶음 실행) |
| **코드 기반 실행** | **⑦ COS** | **내장** | `워크플로` (서브에이전트 협업을 코드로 실행, 최대 1,000개) |

```mermaid
flowchart TD
    Root["Claude Code 내장 에이전트 패턴 8가지"] --> G1["단일 루프 · 자기 검증<br>① ReAct · ② 평가와 개선(/goal)"]
    Root --> G2["서브에이전트 협업<br>③ 라우팅 · ④ 병렬 처리(64) · ⑤ 오케스트레이터-워커"]
    Root --> G3["코드 기반 실행<br>⑥ CodeAct(Code Mode) · ⑦ COS(워크플로 1,000)"]
    Root --> G4["상위 모델 자문<br>⑧ 어드바이저(/advisor · 2027-01-05 종료 예정)"]

    classDef rootTone fill:#c5dcef,stroke:#6b9bc3,color:#333
    classDef loopTone fill:#c0ecd3,stroke:#5ca378,color:#333
    classDef subTone fill:#e0c8ef,stroke:#936bb0,color:#333
    classDef codeTone fill:#fde8c0,stroke:#c99a49,color:#333
    classDef warnTone fill:#ffc8c4,stroke:#c96b65,color:#333

    class Root rootTone
    class G1 loopTone
    class G2 subTone
    class G3 codeTone
    class G4 warnTone
```

---

## 2. 기본 실행과 자기 검증: ① ReAct와 ② 평가와 개선 (`/goal`)

### ① ReAct: Claude Code의 기본 작업 루프

**ReAct** 는 추론(**Reasoning**)과 행동(**Acting**)을 결합한 패턴입니다. 모델이 무엇을 할지 생각하고, 파일 읽기·검색·수정·터미널 실행 같은 도구를 호출한 뒤, 돌아온 결과를 관찰해 다음 행동을 다시 결정합니다. Claude Code는 사용자가 별도 설정을 하지 않아도 작업이 끝날 때까지 이 ReAct 루프를 기본으로 반복합니다.

### ② 평가와 개선 (`/goal`): 작업 모델과 평가 모델의 분리

일반 세션에서는 Claude Code가 스스로 "다 했다" 고 판단하면 그대로 작업을 마칩니다. 반면 **`/goal`** 을 사용하면 **작업하는 메인 모델** 과 **완료 여부를 판정하는 별도의 작은 평가 모델** 이 분리됩니다.

```text
/goal 테스트 전부 통과하고 lint 에러 없을 때까지 고쳐줘
```

메인 모델이 작업을 끝내려고 할 때마다 작은 평가 모델이 대화 기록을 읽고 목표 조건이 실제로 충족되었는지 점검합니다. 조건이 아직 미달이면 부족한 지점을 구체적으로 피드백하고, 메인 모델이 그 피드백을 받아 이어서 수정합니다.

```mermaid
flowchart TD
    Start["사용자 목표 입력<br>/goal 테스트 통과 + lint 에러 0"] --> Act["메인 모델 ReAct 루프<br>(추론 → 도구 실행 → 코드 수정)"]
    Act --> TryEnd["메인 모델이 종료 시도"]
    TryEnd --> Eval["별도의 작은 평가 모델<br>대화 기록과 완료 조건 검증"]
    Eval -->|"조건 미달 (부족한 점 피드백)"| Act
    Eval -->|"모든 조건 충족"| Done["작업 최종 완료"]

    classDef inTone fill:#c5dcef,stroke:#6b9bc3,color:#333
    classDef procTone fill:#e0c8ef,stroke:#936bb0,color:#333
    classDef evalTone fill:#fde8c0,stroke:#c99a49,color:#333
    classDef okTone fill:#c0ecd3,stroke:#5ca378,color:#333

    class Start inTone
    class Act,TryEnd procTone
    class Eval evalTone
    class Done okTone
```

---

## 3. 서브에이전트 협업 3종 세트: ③ 라우팅, ④ 병렬 처리, ⑤ 오케스트레이터와 워커

복잡한 코드베이스를 다룰 때 Claude Code는 세 가지 멀티에이전트 패턴을 자연스럽게 결합해 동작합니다.

- **③ 라우팅 (Routing)**: Claude Code에는 코드 검색에 특화된 `Explore`, 계획을 수립하는 `Plan`, 조사부터 수정까지 수행하는 `general-purpose` 등 목적별 서브에이전트가 내장되어 있습니다. 각 서브에이전트 정의에 "언제 사용하는지" 가 명시되어 있어, 사용자와 대화하는 메인 에이전트가 요청 성격을 보고 적절한 에이전트로 라우팅합니다.
- **④ 병렬 처리 (Parallelization)**: 예를 들어 `"인증, DB, API 코드를 서브에이전트로 나눠서 조사해줘"` 라고 지시하면 3개의 서브에이전트가 각 영역을 맡아 동시에 탐색합니다. 원문에 따르면 Claude Code는 **한 세션에서 기본 최대 64개** 의 서브에이전트를 동시에 실행할 수 있습니다.
- **⑤ 오케스트레이터와 워커 (Orchestrator-Workers)**: 작업을 쪼개 배분하는 메인 에이전트가 **오케스트레이터**, 개별 업무를 수행하는 서브에이전트가 **워커** 역할을 맡습니다. 각 워커가 탐색·작업 결과를 요약해서 돌려주면 메인 에이전트가 이를 취합해 최종 답변이나 통합 수정으로 연결합니다.

```mermaid
flowchart TD
    U["사용자 요청<br>'인증 · DB · API 코드를 나눠서 조사해줘'"] --> O["메인 에이전트 (오케스트레이터)<br>요청 분석 및 서브에이전트 라우팅"]
    O --> W1["워커 1 (Explore)<br>인증 모듈 조사"]
    O --> W2["워커 2 (Explore)<br>DB 레이어 조사"]
    O --> W3["워커 3 (Explore)<br>API 엔드포인트 조사"]
    W1 -->|"요약 결과 반환"| Agg["메인 에이전트 결과 취합<br>(세션당 기본 최대 64개 동시 실행)"]
    W2 -->|"요약 결과 반환"| Agg
    W3 -->|"요약 결과 반환"| Agg
    Agg --> Ans["통합 분석 답변 출력"]

    classDef inTone fill:#c5dcef,stroke:#6b9bc3,color:#333
    classDef orchTone fill:#e0c8ef,stroke:#936bb0,color:#333
    classDef workTone fill:#fde8c0,stroke:#c99a49,color:#333
    classDef okTone fill:#c0ecd3,stroke:#5ca378,color:#333

    class U inTone
    class O,Agg orchTone
    class W1,W2,W3 workTone
    class Ans okTone
```

---

## 4. 코드 기반 실행 패턴: ⑥ CodeAct (`Code Mode`)와 ⑦ COS (`워크플로`)

기존 툴 콜 방식은 모델이 도구를 한 번 부를 때마다 전체 결과를 컨텍스트로 다시 읽어야 해서 턴 수와 토큰이 빠르게 불어납니다. Claude Code는 이를 해결하는 두 가지 코드 기반 실행 패턴을 제공합니다.

### ⑥ CodeAct → `Code Mode` (실험 기능)

원래 Claude Code는 "파일 검색 → 수정 → 테스트" 를 한 단계씩 도구로 호출하며 매번 중간 결과를 읽습니다. **`Code Mode`** 를 켜면 모델이 이 세 단계를 **하나의 JavaScript 코드로 작성해 한 번에 실행하고, 꼭 필요한 최종 결과만** 읽어들입니다.

댓글에서 `@teamdocore` 님이 공식 문서 기준으로 공유한 활성화 및 재개 주의사항도 실무에 중요합니다.
- **활성화 방법 (macOS / Linux)**: 터미널에서 `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1 claude` 로 실행한 뒤, 처음 표시되는 확인 창에서 `Yes, turn on Code Mode` 를 선택하면 해당 세션에서만 켜집니다.
- **세션 재개 주의**: 이 세션을 나중에 `claude --resume` 으로 이어 열 때도 **반드시 같은 환경 변수(`CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1`)를 앞에 붙여야** 하며, 변수를 빼면 세션이 열리지 않는다고 공식 문서에 명시되어 있습니다.

### 기존 방식: 도구 1회 호출마다 컨텍스트 왕복

```mermaid
flowchart TD
    A1["도구 1: 파일 검색"] --> R1["전체 검색 결과 컨텍스트 유입"]
    R1 --> A2["도구 2: 파일 수정"]
    A2 --> R2["수정 결과 컨텍스트 유입"]
    R2 --> A3["도구 3: 테스트 실행"]
    A3 --> R3["테스트 로그 컨텍스트 유입"]

    classDef stepTone fill:#fde8c0,stroke:#c99a49,color:#333
    classDef warnTone fill:#ffc8c4,stroke:#c96b65,color:#333

    class A1,A2,A3 stepTone
    class R1,R2,R3 warnTone
```

### Code Mode (CodeAct) 방식: JS 코드 일괄 실행 후 핵심 결과만 수신

```mermaid
flowchart TD
    C1["검색 · 수정 · 테스트 절차를<br>JavaScript 코드 하나로 작성"] --> C2["샌드박스에서 일괄 실행"]
    C2 --> C3["필요한 최종 결과만 요약 반환<br>(왕복 턴 · 컨텍스트 절감)"]

    classDef codeTone fill:#c5dcef,stroke:#6b9bc3,color:#333
    classDef okTone fill:#c0ecd3,stroke:#5ca378,color:#333

    class C1,C2 codeTone
    class C3 okTone
```

### ⑦ COS → `워크플로` (Workflows)

**COS** 는 CodeAct와 발상이 같지만, 단일 도구 대신 **서브에이전트 간의 협업 절차를 코드로 설계하고 실행** 합니다. Claude Code에서는 이를 **워크플로** 라고 부릅니다.

- 메인 에이전트가 "어떤 서브에이전트에게 무엇을 맡기고, 결과를 어떻게 취합할지" 를 코드로 작성해 실행한 뒤 **최종 결과만** 돌려받습니다.
- **파일 500개 마이그레이션** 처럼 대화형 프롬프트로 감당하기 어려운 대규모 작업에 적합합니다.
- 워크플로 하나에서 **서브에이전트 최대 1,000개**, **동시 실행 기본 16개** 까지 확장할 수 있습니다.

---

## 5. ⑧ 어드바이저 (`/advisor`)와 2027년 1월 5일 지원 종료 안내

**어드바이저** 패턴은 평소 작업 모델이 일하다가 어려운 분기점에서만 더 강력한 모델에게 조언을 구하는 방식입니다. Claude Code에서는 `/advisor opus` 처럼 조언 모델을 지정해 두면, 메인 에이전트가 다음과 같은 시점에 알아서 조언을 요청합니다.

- 구현 방법을 최종 결정하기 전
- 동일한 에러가 반복적으로 발생할 때
- 작업을 마무리하고 종료하기 전

다만 원문은 중요한 변경 사항을 함께 짚어 줍니다.
- **종료 일정**: 구독·콘솔 계정 기준 **`/advisor` 기능은 2027년 1월 5일에 지원이 종료** 됩니다.
- **우회 및 공식 권장 방향**: 환경 변수를 설정하면 종료 이후에도 당분간 사용할 수는 있지만, Anthropic 공식 문서는 어드바이저 없이도 충분히 잘 동작하도록 Claude Code를 최적화했으므로 **강한 모델 하나를 선택해 사용하는 것** 을 권장합니다.
- **API 도구 유지**: CLI의 `/advisor` 명령과 별개로 **API에서 제공하는 어드바이저 도구는 계속 사용** 할 수 있습니다.

```mermaid
flowchart TD
    Work["작업 모델 실행 중"] --> Trig{"조언 트리거 발생?<br>(구현 결정 전 · 동일 에러 반복 · 종료 전)"}
    Trig -->|"예"| Adv["/advisor 지정 상위 모델<br>(예: opus)에 자문 요청"]
    Adv --> Work
    Trig -->|"참고: 2027-01-05 이후"| Sunset["구독 · 콘솔 /advisor 종료 예정<br>(강한 단일 모델 사용 권장 · API 도구는 유지)"]

    classDef workTone fill:#c5dcef,stroke:#6b9bc3,color:#333
    classDef decTone fill:#fde8c0,stroke:#c99a49,color:#333
    classDef advTone fill:#e0c8ef,stroke:#936bb0,color:#333
    classDef warnTone fill:#ffc8c4,stroke:#c96b65,color:#333

    class Work workTone
    class Trig decTone
    class Adv advTone
    class Sunset warnTone
```

---

## 핵심 요약

- **12개 중 8개가 기본 내장**: 프롬프트 체이닝·핸드오프·RLM·ReFold를 제외한 8가지 핵심 에이전트 패턴이 Claude Code에 이미 통합되어 있습니다.
- **단일 세션 품질 끌어올리기**: 기본 `ReAct` 루프 위에 `/goal` 을 얹으면 별도의 작은 평가 모델이 테스트·lint 완료 여부를 끝까지 검증해 미완성 종료를 막아 줍니다.
- **서브에이전트 확장성**: `Explore`/`Plan`/`general-purpose` **라우팅**, 세션당 **기본 64개 병렬 처리**, **오케스트레이터-워커** 요약 취합이 기본 동작합니다.
- **대규모·고효율 코드 실행**: `Code Mode`(CodeAct, `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1` 필요 및 `--resume` 시 동일 변수 필수)는 도구 호출을 JS로 묶고, `워크플로`(COS)는 서브에이전트 최대 1,000개(동시 기본 16개)를 코드로 지휘합니다.
- **`/advisor` 변화 주의**: 구독·콘솔 계정의 `/advisor` 는 **2027년 1월 5일 지원 종료** 예정이며, 공식 문서에서는 강한 단일 모델 사용을 권장합니다(API 어드바이저 도구는 유지).

---

## 결론

에이전트 디자인 패턴을 공부할 때 가장 흔한 함정은 모든 패턴을 외부 프레임워크로 직접 조립하려는 시도입니다. Claude Code가 이미 내장한 8가지 패턴—특히 일상 작업의 **`/goal`** 과 **서브에이전트 병렬 조사**, 대규모 마이그레이션의 **워크플로(COS)**—이 각각 어떤 문제에 대응하는지만 정확히 구분해도 별도 하네스 없이 실무 생산성을 크게 높일 수 있습니다. 원문 작성자 역시 댓글에서 `Code Mode` 나 `COS` 는 일상 작업에서는 굳이 쓰지 않는다고 솔직히 밝힌 만큼, 평소에는 ReAct·`/goal`·서브에이전트 병렬 처리부터 익히고 파일 수백 개 단위 작업이 필요할 때 코드 기반 패턴을 꺼내 쓰는 접근이 가장 현실적입니다.
