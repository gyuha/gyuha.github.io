---
title: "jcode 심층 분석: Rust로 만든 초경량 멀티 에이전트 코딩 하네스의 아키텍처와 스웜·Self-Dev 설계"
date: 2026-12-15T07:45:00+09:00
draft: false
categories:
  - Developer Tools
tags:
  - agents
  - terminal
  - mcp
description: "세션당 추가 메모리 ~3.3MB, 첫 입력 응답 19.1ms를 기록한 Rust 기반 멀티 에이전트 코딩 하네스 jcode의 단일 서버·공유 MCP 풀 구조, 파일 충돌 감지 스웜, agentgrep·KV 캐시 모니터, Self-Dev 핫 리로드 아키텍처를 분석합니다."
---

코딩 에이전트를 10개, 20개씩 병렬로 띄워 개발하는 워크플로가 일상화되면서, 이제는 모델의 추론 성능만큼이나 **하네스(Harness) 자체의 메모리 점유율, 기동 속도, 세션 간 충돌 제어** 가 실질적인 생산성 병목으로 떠오르고 있습니다. **jcode** (`1jehuang/jcode`, Y Combinator S26, MIT 라이선스)는 "**기계를 녹이지 않고 수십 개의 에이전트를 병렬 실행한다**"는 목표 아래 Rust(Edition 2024)로 처음부터 설계된 고성능 코딩 에이전트 하네스입니다. 공식 저장소의 벤치마크와 핵심 설계 문서(`SERVER_ARCHITECTURE.md`, `SWARM_ARCHITECTURE.md`, `HARNESS.md`)를 바탕으로 jcode의 내부 아키텍처를 깊이 분석했습니다.

<!--more-->

## Sources

- **원본 GitHub 저장소**: https://github.com/1jehuang/jcode (추출 방식: GitHub REST API — 메타데이터, `README.md`, `Cargo.toml`, 2026-12-15 기준 ★22,605 / Fork 2,670 / 최신 릴리스 `v1.8.0`)
- **공식 홈페이지**: https://jcode.sh
- **교차 참조한 저장소 내부 아키텍처 문서**:
  - https://github.com/1jehuang/jcode/blob/master/docs/SERVER_ARCHITECTURE.md
  - https://github.com/1jehuang/jcode/blob/master/docs/SWARM_ARCHITECTURE.md
  - https://github.com/1jehuang/jcode/blob/master/docs/HARNESS.md

---

## 1. 성능 벤치마크: 왜 Rust 기반 단일 서버 하네스인가

기존 CLI 코딩 에이전트들은 세션을 하나 열 때마다 별도의 런타임 프로세스와 MCP 서버 풀을 중복 기동하는 경우가 많아, 10개 이상의 세션을 띄우면 수 GB의 RAM을 소비하고 초기 입력까지 수 초를 기다려야 합니다. jcode 저장소에 공개된 재현 가능 벤치마크(`scripts/bench_headless_memory.py`)와 10회 인터랙티브 기동 측정 결과는 이 격차를 수치로 보여줍니다.

### 헤드리스(Headless) 세션당 RAM 사용량 비교

| 도구 | 첫 번째 세션 | 추가 세션당 RAM | 추가 세션 배수 비교 |
|---|---|---|---|
| **jcode** | **71.3 MB** | **~3.3 MB** | 기준 (1.0×) |
| **OpenCode** | 637.1 MB | ~5.9 MB | 1.8× 더 사용 |
| **pi** | 84.0 MB | ~79.6 MB | 24.1× 더 사용 |
| **Claude Code** | 272.9 MB | ~169.3 MB | 51.3× 더 사용 |
| **Codex CLI** | 398.6 MB | ~194.1 MB | 58.8× 더 사용 |

### 첫 입력 표시까지의 시간 (Time to first input)

| 도구 | 첫 입력 응답 시간 | 속도 비교 |
|---|---|---|
| **jcode** | **19.1 ms** | 기준 (1.0×) |
| **pi** | 596.4 ms | 31.2× 느림 |
| **Codex CLI** | 905.8 ms | 47.4× 느림 |
| **OpenCode** | 1,047.9 ms | 54.9× 느림 |
| **Claude Code** | 3,512.8 ms | 183.9× 느림 |

Claude Code나 Codex CLI 대비 **추가 세션당 메모리는 50배 이상 적고, 첫 입력 응답은 47~183배 빠릅니다**. 이 수치는 단순히 Rust 언어의 속도 덕분만이 아니라, 아래에서 설명할 **단일 서버·멀티 클라이언트 구조** 와 **공유 MCP 풀** 설계에서 비롯됩니다.

---

## 2. 단일 서버·멀티 클라이언트 아키텍처와 90+ 크레이트 모듈화

`docs/SERVER_ARCHITECTURE.md` 에 따르면 jcode는 **Single-Server, Multi-Client** 구조를 채택합니다. 하나의 `jcode serve` 데몬 프로세스가 모든 세션 상태, 프로바이더 연결, **세션 간 공유 MCP 풀(MCP pool)** 을 중앙에서 관리하고, 가벼운 TUI 클라이언트들이 Unix 소켓(`/run/user/$UID/jcode.sock`, 디버그용 `jcode-debug.sock`)으로 접속하는 방식입니다.

- **세션 식별 네이밍**: 서버는 기동 시 형용사/동사 이름(`🔥 blazing`, `❄️ frozen`, `⚡ swift` 등)을 받고, 각 세션은 동물 명사(`🦊 fox`, `🐻 bear`, `🦉 owl` 등)를 부여받아 UI에 `"🔥 blazing 🦊 fox"` 처럼 직관적으로 표시됩니다. 서버 레지스트리는 `~/.jcode/servers.json` 에 기록됩니다.
- **투명한 재연결(Transparent Reconnect)**: TUI 연결이 끊기거나 서버가 `/reload` 로 새 바이너리로 교체(`exec`)되더라도, 클라이언트는 세션을 잃지 않고 투명하게 재연결됩니다.
- **광범위한 프로바이더 및 OAuth 지원**: `Cargo.toml` 워크스페이스는 90개 이상의 세분화된 Rust 크레이트(`jcode-agent-runtime`, `jcode-swarm-core`, `jcode-tui-*`, `jcode-provider-*`)로 모듈화되어 있으며, **Claude OAuth**, **OpenAI Codex OAuth**, Gemini, AWS Bedrock, GitHub Copilot, OpenRouter, Cursor, Antigravity, Grok 등 폭넓은 프로바이더를 지원합니다.
- **서브프로세스 환경 격리(`SetSessionEnv`)**: `docs/HARNESS.md` 에 정의된 세션별 환경변수 오버라이드는 데몬 프로세스나 다른 세션·공유 MCP 서버를 오염시키지 않고 해당 세션이 실행하는 Bash 서브프로세스 스냅샷에만 적용됩니다(단, 오버라이드는 메모리상 임시 상태이므로 데몬 재시작/리로드 시 복원되지 않으며 클라이언트가 재적용해야 합니다).

```mermaid
flowchart TD
    subgraph Server["jcode serve 데몬 (예: 🔥 blazing)"]
        Sock["Unix Socket<br>/run/user/$UID/jcode.sock"]
        Prov["멀티 프로바이더 런타임<br>Claude · Codex OAuth · Gemini · Bedrock · OpenRouter"]
        MCP["공유 MCP 서버 풀<br>(세션 간 중복 기동 제거)"]
        Sess["세션 레지스트리 (~3.3MB/세션)<br>🦊 fox · 🐻 bear · 🦉 owl"]
    end

    C1["TUI Client 1 (🦊 fox)"] <--> Sock
    C2["TUI Client 2 (🐻 bear)"] <--> Sock
    C3["TUI Client 3 / SDK Bridge (🦉 owl)"] <--> Sock
    Sock --> Sess
    Sess --> Prov
    Sess --> MCP
```

---

## 3. 파일 충돌 감지 기반 네이티브 스웜(Swarm) 아키텍처

같은 저장소에서 여러 에이전트를 동시에 돌릴 때 가장 흔한 사고는 **에이전트 A가 파일을 수정했는데, 에이전트 B가 예전 내용을 기준으로 덮어쓰거나 충돌을 일으키는 문제** 입니다. jcode는 단일 서버가 모든 세션의 파일 읽기·쓰기를 인지한다는 구조적 이점을 살려 **락(Lock) 없는 네이티브 스웜 협업** 을 구현했습니다.

### 실시간 파일 변경 알림("Code shifting under its feet")

동일한 저장소에 두 개 이상의 에이전트를 띄우면 서버가 자동으로 협업을 관리합니다. 에이전트 A가 에이전트 B가 앞서 읽었던 파일을 수정하는 순간, **서버가 에이전트 B에게 변경 사실을 즉시 통지** 합니다. 에이전트 B는 관련 없는 변경이면 무시하고, 충돌 가능성이 있으면 Diff를 확인해 스스로 작업을 조정합니다. 또한 각 에이전트는 특정 에이전트에게 DM을 보내거나, 동일 저장소 에이전트 그룹 또는 서버 전체에 브로드캐스트할 수 있습니다.

### Root-Only 1단계 팬아웃과 장애 복구 설계

`docs/SWARM_ARCHITECTURE.md` 에는 무분별한 재귀 에이전트 생성을 막고 장애 상황에서도 스웜을 안정적으로 유지하기 위한 정교한 규칙이 담겨 있습니다.

- **1단계 팬아웃 제한(Root-only spawning)**: `/effort swarm` 모드에서 스웜을 생성할 수 있는 주체는 깊이(depth) 0인 **루트 세션** 뿐입니다. 스폰된 워커는 결과를 루트(`report_back_to_session_id`)에 보고하며 또 다른 하위 세대를 생성할 수 없어, 구조적으로 에이전트 폭주를 차단합니다.
- **안전한 중단과 재부모화(Reparenting)**: 코디네이터를 중단(interrupt)해도 워커들은 계속 실행되어 결과를 보고할 수 있습니다(워커를 멈추려면 명시적으로 `swarm stop` 호출). 중간 계층 멤버가 종료·크래시·연결 해제되더라도 자식 세션은 고아(orphan)가 되지 않고 살아 있는 상위 노드나 코디네이터에 자동 재연결됩니다.
- **리로드·크래시 생존성**: 스웜 런타임 상태는 데몬 스냅샷으로 보존되며, 공유 플랜(`propose`/`approve`/`assign_task`)은 저장소 밖(out-of-band)에서 관리되고 필요할 때만 선택적으로 Git 워크트리를 사용합니다.

```mermaid
flowchart TD
    Root["루트 코디네이터 (Depth 0)<br>/effort swarm · 공유 플랜 관리"]
    Root -->|"1단계 팬아웃 스폰"| W1["워커 1 (🦊 fox)"]
    Root -->|"1단계 팬아웃 스폰"| W2["워커 2 (🐻 bear)"]
    Root -->|"1단계 팬아웃 스폰"| W3["워커 3 (🦉 owl)"]
    W1 -->|"파일 수정 이벤트"| Notify["서버 파일 변경 감지기<br>(Code shifting under its feet)"]
    Notify -->|"읽은 파일 변경 통지 + Diff 확인"| W2
    W1 <-->|"DM · Repo 브로드캐스트"| W2
    W1 -.->|"report_back_to_session_id"| Root
    W2 -.->|"report_back_to_session_id"| Root
    W3 -.->|"report_back_to_session_id"| Root
```

---

## 4. 하네스 엔지니어링: `agentgrep`, KV 캐시 모니터, 구조화 Todo와 Hill-Climbing

jcode가 단순한 빠른 터미널 클라이언트를 넘어 "**고성능 하네스**"로 평가받는 이유는 `docs/HARNESS.md` 에 정리된 토큰·캐시·계획·검증 메커니즘에 있습니다.

### 1) `agentgrep` 기반 토큰 최적화

에이전트 전용 검색 도구 `agentgrep` (`crates/jcode-app-core/src/tool/agentgrep.rs`)은 단순 문자열 매칭 대신 **함수 정의와 위치 같은 파일 구조 정보** 를 함께 반환해, 에이전트가 파일 전체를 통째로 읽지 않고도 주변 맥락을 파악할 수 있게 합니다. 더 나아가 **에이전트가 이미 읽은 컨텍스트를 추적해 중복 결과를 적응적으로 잘라내(adaptive trimming)** 토큰 낭비를 줄입니다.

### 2) KV 캐시 모니터(KV Cache Monitor)

프로바이더 측 프롬프트 캐시(Prompt Caching)가 깨지면 비용과 지연 시간이 급증합니다. jcode는 에이전트 내부에 **KV 캐시 모니터** (`kv_cache_monitor.rs`)를 내장해 프로바이더가 보고하는 캐시 사용량과 요청 시그니처를 비교하고, 의미 있는 **캐시 미스(Cache Cold) 이벤트를 분류해 TUI에 직접 알림** 으로 띄워 줍니다.

### 3) Phases → Lanes → Items 계층형 Todo와 Hill-Climbable 측정

jcode의 작업 계획 시스템은 단순 체크리스트가 아니라 **Phases(순차) → Lanes(단계 내 병렬) → Items(레인 내 순차)** 3계층 구조로 설계되었습니다.

- **세밀한 선행 조건(`after`)**: 기본 단계 장벽(phase barrier) 대신 `"after": ["Implement the change"]` 처럼 이전 단계의 특정 태스크 이름을 선행 조건으로 지정하면, 관련 없는 병렬 레인이 아직 끝나지 않았더라도 테스트 레인을 즉시 시작할 수 있습니다.
- **모호한 `blocked` 상태 제거**: 미완료 Todo는 `blocked` 대신 명확한 일시 정지 조건만 허용합니다. 다른 백그라운드 작업 완료를 기다리는 `waiting_on`, 에이전트가 대신할 수 없는 로그인·2FA를 표시하는 `requires_user_auth` (TUI에 **✋ Needs your login** 표시), 진짜 불가능한 목표를 표시하는 `cannot_complete` 로 구분하며, 독립된 작업은 멈추지 않고 계속 진행됩니다. 취소된 항목은 `todos/cancellations/<session-id>.json` 에 사유와 함께 이력이 남습니다.
- **Hill-Climbable 측정(검증 루프 추적)**: 단순히 "코드를 고쳤다"고 선언하고 멈추는 대신, Todo 평가 스키마에 `closed_feedback_loop`, `feedback_loop_coverage`, `feedback_loop_relevance`, `feedback_loop_traceability` 필드를 기록해 **실제 사용자 워크플로가 반복 측정으로 검증되었는지** 를 구분합니다.

```mermaid
flowchart LR
    subgraph P1["Phase 1 (병렬 Lanes)"]
        L1["Lane: implementation<br>1. Implement the change"]
        L2["Lane: docs<br>1. Update README (진행 중)"]
    end
    subgraph P2["Phase 2 (선행 게이트)"]
        L3["Lane: tests<br>after: [Implement the change]<br>1. Test & Hill-climb 측정"]
    end
    L1 -->|"완료 즉시 진입<br>(docs 완료 대기 안 함)"| L3
    L3 -->|"closed_feedback_loop 검증"| Done["검증된 완료"]
```

---

## 5. Self-Dev 모드(자기 수정·핫 리로드)와 설치 방법

jcode의 가장 독특한 철학은 **플러그인 API의 한계를 넘는 커스터마이징 방식인 Self-Dev 모드** 입니다. jcode 에이전트에게 "self dev 모드에 들어가라"고 지시하면, 에이전트가 **jcode 자신의 Rust 소스 코드를 직접 수정·빌드·테스트한 뒤, 실행 중인 자신의 바이너리를 자동으로 핫 리로드** 하고 기존에 열려 있던 수많은 세션을 끊김 없이 그대로 이어서 작업합니다.

또한 TUI 환경에서도 **인라인 이미지 렌더링, 인라인 LaTeX 수식 렌더링, Mermaid 다이어그램 렌더링, 프리뷰 포함 세션 재개(Resume) 메뉴** 등 풍부한 시각 기능을 네이티브로 제공합니다.

### 빠른 설치

```bash
# macOS & Linux (x64 / ARM64 자동 감지)
curl -fsSL https://jcode.sh/install | bash

# Linux x86_64 프리릴리스(실행 중 세션 라이브 업데이트 지원)
curl -fsSL https://jcode.sh/install | bash -s -- --prerelease
```

Windows 환경에서는 Git Bash가 아닌 **PowerShell** 에서 아래 명령으로 설치합니다.

```powershell
irm https://jcode.sh/install.ps1 | iex
jcode
```

---

## 핵심 요약

- **압도적인 멀티 세션 경량성**: Rust 기반 단일 서버(`jcode serve`) + 공유 MCP 풀 구조 덕분에 추가 세션당 RAM은 **~3.3 MB**(Claude Code 대비 51.3×, Codex CLI 대비 58.8× 절감), 첫 입력 응답 시간은 **19.1 ms** 를 달성했습니다.
- **락 없는 네이티브 스웜 협업**: 동일 저장소의 여러 세션 간 파일 읽기·수정 충돌을 서버가 실시간 감지해 통지하고, Root-only 1단계 팬아웃과 재부모화(reparenting)·데몬 스냅샷으로 대규모 병렬 실행을 안정적으로 제어합니다.
- **측정 가능한 하네스 엔지니어링**: `agentgrep`(구조 기반 검색 + 적응형 중복 제거), 내부 KV 캐시 미스 모니터, `Phases → Lanes → Items` 병렬 Todo 계획 및 `closed_feedback_loop` 기반 Hill-Climbing 검증 체계를 내장했습니다.
- **Self-Dev 핫 리로드와 멀티 프로바이더**: Claude/Codex OAuth를 포함한 주요 LLM 프로바이더를 모두 지원하며, 에이전트가 자기 자신의 Rust 코드를 고쳐 빌드·테스트하고 무중단 리로드하는 자기 진화 워크플로를 제공합니다.

## 결론

여러 코딩 에이전트를 병렬로 띄울수록 메모리 부족, 느린 기동, 파일 덮어쓰기 충돌, 프롬프트 캐시 깨짐 같은 시스템 레벨의 문제가 드러납니다. **jcode** 는 이를 UI 래퍼 수준에서 덮는 대신, Rust 단일 서버 데몬·공유 MCP 풀·파일 변경 감지 스웜·KV 캐시 모니터링이라는 **시스템 엔지니어링 관점의 하네스 재설계** 로 정면 돌파한 프로젝트입니다. Claude Code나 Codex OAuth 구독을 그대로 유지하면서 수십 개의 세션을 가볍고 빠르게 병렬 운용해 보고 싶다면 직접 설치해 검증해 볼 가치가 충분합니다.
