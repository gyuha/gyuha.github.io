---
title: "클로드 코드·코덱스 멀티 에이전트 관리 앱 3종 비교: 오르카(Orca), 파세오(Paseo), T3 Code"
date: 2026-12-14T17:25:00+09:00
draft: false
categories:
  - Developer Tools
tags:
  - agents
  - claude-code
  - vibe-coding
description: "여러 터미널 창에서 클로드 코드와 코덱스를 동시에 돌리는 번거로움을 해결하는 무료 오픈소스 에이전트 관리 앱 3종(오르카·파세오·T3 Code)과 경량 대안 허더(Herdr)의 아키텍처·기능·장단점을 비교합니다."
---

클로드 코드(Claude Code)와 코덱스(Codex)로 바이브 코딩을 하다 보면 터미널 창을 여러 개 띄워 두고 "어디서 무엇이 돌고 있는지" 일일이 확인하는 일이 금세 병목이 됩니다. 최근에는 단순한 멀티 창 관리를 넘어, 나만의 AI 개발 팀을 구성하거나 서로 다른 컴퓨터에 떠 있는 에이전트끼리 협업시키는 오픈소스 에이전트 관리 앱들이 빠르게 진화하고 있습니다. 유튜브 채널 **AI학과 민둥이** 의 실사용 비교 영상을 바탕으로 **오르카(Orca)**, **파세오(Paseo)**, **T3 Code** 3종(및 경량 대안 **허더(Herdr)**)의 핵심 기능과 아키텍처 차이를 정리했습니다.

<!--more-->

## Sources

- **원본 YouTube 영상**: https://youtu.be/_RYYWmEcwUw?si=m3TiPODPNp7wRr2u (정규화 URL: https://www.youtube.com/watch?v=_RYYWmEcwUw, 채널: AI학과 민둥이 | 요즘 AI 사용법, 길이: 약 8분 24초 — 추출 방식: `youtube_transcript_api` 자동 생성 한국어 자막 및 영상 설명란 파싱)
- **영상에서 소개된 공식 도구 링크**:
  - 오르카(Orca): https://orca.dev
  - 파세오(Paseo): https://paseo.sh
  - T3 Code: https://t3.codes
  - 허더(Herdr): https://herdr.dev

---

## 1. 오르카(Orca): 개발부터 업무 자동화 봇까지 담는 올인원 환경

**오르카(Orca)** 는 Y 콤비네이터(Y Combinator) 출신 스타트업 스테이블리 AI(Stably AI)가 만든 올인원 오픈소스 에이전트 개발 도구입니다([00:48](https://youtu.be/_RYYWmEcwUw?t=48)). 클로드 코드, 코덱스뿐만 아니라 안티그래비티(Antigravity), 오픈코드(OpenCode) 등 다양한 에이전트를 한 앱에 연결해 쓸 수 있습니다([00:56](https://youtu.be/_RYYWmEcwUw?t=56)).

### 화면 분할, 디자인 모드, 그리고 한국어 음성 입력

오르카의 가장 큰 강점은 **개발과 검증에 필요한 대부분의 작업을 하나의 앱 안에서 끝낼 수 있다** 는 점입니다([01:04](https://youtu.be/_RYYWmEcwUw?t=64)).

- **유연한 레이아웃과 오케스트레이션**: 터미널과 채팅 UI를 자유롭게 전환할 수 있으며, 여러 에이전트 작업 화면·수정된 코드(Diff)·내장 브라우저를 원하는 대로 분할 배치합니다. 왼쪽 사이드바에서 프로젝트·워크스페이스별 에이전트 상태를 한눈에 확인하고, **오케스트레이션 스킬** 로 총괄 에이전트가 하위 에이전트에게 작업을 분배하도록 구성할 수 있습니다([01:10](https://youtu.be/_RYYWmEcwUw?t=70)–[01:32](https://youtu.be/_RYYWmEcwUw?t=92)).
- **내장 브라우저 디자인 모드 & 모바일 에뮬레이터**: 내장 브라우저의 디자인 모드에서 수정하고 싶은 UI 요소를 클릭하면 **해당 요소의 HTML, CSS, 스크린샷이 에이전트에게 자동으로 함께 전달** 됩니다. 여러 위치에 수정 사항을 모아 한 번에 요청하거나 코드에 직접 코멘트를 남길 수 있고, 에이전트가 직접 브라우저를 조작해 기능을 테스트하거나 모바일 에뮬레이터로 앱 개발을 검증할 수도 있습니다([01:35](https://youtu.be/_RYYWmEcwUw?t=95)–[02:00](https://youtu.be/_RYYWmEcwUw?t=120)).
- **백그라운드 유지 & 한국어 음성 입력**: 앱을 닫아도 에이전트가 백그라운드에서 계속 작업하며, 음성 입력 시 다양한 음성 모델을 고를 수 있고 자주 쓰는 개발 용어 등록 및 "음, 어" 같은 군말 제거를 지원해 한국어 인식 만족도가 높다는 평가를 받았습니다([02:00](https://youtu.be/_RYYWmEcwUw?t=120)–[02:19](https://youtu.be/_RYYWmEcwUw?t=139)).

### 오르카 봇(Orca Bot): 개발을 넘어선 AI 팀 자동화

최근 오르카가 주력으로 내세우는 기능은 **오르카 봇** 입니다([02:21](https://youtu.be/_RYYWmEcwUw?t=141)). 오픈클로(OpenClaw)나 헤르메스 에이전트(Hermes Agent)와 유사하게 역할별 봇을 만들고 메모리 기능을 부여할 수 있으며, **기존 헤르메스에서 쓰던 봇을 그대로 가져오는 것도 가능** 합니다([02:25](https://youtu.be/_RYYWmEcwUw?t=145)–[02:38](https://youtu.be/_RYYWmEcwUw?t=158)).

메일·일정 관리 봇, 프로젝트 총괄 봇, 코드 리뷰 봇으로 AI 팀을 짜고, 개발 팀장 봇에게 기능을 요청하면 봇이 직접 워크스페이스를 열어 클로드 코드나 코덱스에 작업을 분배합니다. 스케줄 실행과 Slack·GitHub·Linear 연동을 지원해 개발 외 업무 자동화까지 아우르지만, 기능이 방대한 만큼 **다소 무겁게 느껴질 수 있다는 점** 이 트레이드오프입니다([02:40](https://youtu.be/_RYYWmEcwUw?t=160)–[03:09](https://youtu.be/_RYYWmEcwUw?t=189), [07:55](https://youtu.be/_RYYWmEcwUw?t=475)).

```mermaid
flowchart TD
    Input["사용자 입력<br>채팅 · 터미널 · 한국어 음성(군말 제거) · 디자인 모드(HTML/CSS/캡처)"] --> Orca["Orca 올인원 앱"]
    Orca --> Bot["Orca Bot (메모리 · 스케줄 · Hermes 봇 가져오기)<br>개발 팀장 · 코드 리뷰 · 일정 관리"]
    Bot --> Agents["워크스페이스별 멀티 에이전트<br>Claude Code · Codex · Antigravity · OpenCode"]
    Agents --> Verify["내장 브라우저 자동 테스트 · 모바일 에뮬레이터"]
    Bot <--> Ext["외부 서비스 연동<br>Slack · GitHub · Linear"]
```

---

## 2. 파세오(Paseo): 데몬 분리로 어디서든 원격·분산 협업하는 에이전트 환경

**파세오(Paseo)** 는 스페인어로 "산책"이라는 뜻으로, 개발자가 산책하면서도 에이전트에게 일을 시키고 싶어서 만든 오픈소스 도구입니다(1인 전업 개발자 주도, [03:22](https://youtu.be/_RYYWmEcwUw?t=202)–[03:35](https://youtu.be/_RYYWmEcwUw?t=215)). 기본적인 멀티 에이전트·워크스페이스·Git 워크트리·터미널 세션 불러오기 기능을 갖추고 있으며, 채팅 UI가 기본이라 이미지 확인과 긴 대화 읽기에 편합니다([03:37](https://youtu.be/_RYYWmEcwUw?t=217)–[03:58](https://youtu.be/_RYYWmEcwUw?t=238)).

### 데몬 분리 아키텍처, Docker + Mesh, 그리고 Paseo Hub

파세오가 다른 도구와 뚜렷하게 갈리는 지점은 **실행 데몬(Daemon)과 UI 앱의 분리** 입니다([04:36](https://youtu.be/_RYYWmEcwUw?t=276)).

- **어디서든 이어가는 원격 제어**: 데몬을 백그라운드에서 계속 켜 두면 데스크톱 앱을 닫아도 휴대폰이나 웹 브라우저에서 바로 데몬에 붙어 작업을 이어갈 수 있습니다. 집과 회사 컴퓨터의 데몬을 호스트로 등록해 앱 하나에서 여러 기기의 에이전트를 통합 관리합니다([04:41](https://youtu.be/_RYYWmEcwUw?t=281)–[04:56](https://youtu.be/_RYYWmEcwUw?t=296)).
- **에이전트 간 협업 & Docker + Paseo Mesh**: 클로드 코드에게 코덱스 에이전트 두 개를 띄워 병렬 작업을 맡기고, 각 에이전트의 대화를 실시간으로 보며 개입할 수 있습니다([04:23](https://youtu.be/_RYYWmEcwUw?t=263)). 여기에 **Docker** 로 한 컴퓨터에 여러 독립 실행 환경을 만들고 **파세오 메시(Paseo Mesh)** 플러그인을 더하면, 서로 다른 컴퓨터나 컨테이너에 있는 에이전트끼리 메시지를 주고받으며 작업을 위임합니다([04:58](https://youtu.be/_RYYWmEcwUw?t=298)–[05:13](https://youtu.be/_RYYWmEcwUw?t=313)).
- **파세오 허브(Paseo Hub)**: GitHub, Slack, Discord 같은 외부 서비스에서 내 컴퓨터의 에이전트를 원격 실행합니다. 예를 들어 GitHub 새 이슈가 올라오면 자동 분석을 시작하거나, Slack에서 버그 수정을 요청하면 로컬 클로드 코드·코덱스가 코드를 고쳐 PR을 올린 뒤 결과를 다시 Slack으로 보고합니다([05:14](https://youtu.be/_RYYWmEcwUw?t=314)–[05:36](https://youtu.be/_RYYWmEcwUw?t=336)).

### 실사용 시 확인된 아쉬운 점

영상의 직접 테스트 기준 두 가지 제약이 지적되었습니다:
- 영상 파일 첨부 시 **50MB 용량 제한** 이 존재합니다([03:58](https://youtu.be/_RYYWmEcwUw?t=238)).
- 음성 입력과 양방향 음성 대화 모드를 지원하지만, **한국어 인식률이 떨어지고 음성 답변도 영어식 발음으로 출력되어** 한국어 실무 활용에는 한계가 있습니다([04:08](https://youtu.be/_RYYWmEcwUw?t=248)–[04:21](https://youtu.be/_RYYWmEcwUw?t=261)).

```mermaid
flowchart TD
    Remote["모바일 · 웹 브라우저"] --> DaemonA["집 PC Paseo Daemon"]
    Remote --> DaemonB["회사 PC Paseo Daemon"]
    Hub["Paseo Hub<br>GitHub 이슈 · Slack · Discord"] --> DaemonA
    DaemonA <-->|"Paseo Mesh 플러그인<br>원격 에이전트 간 메시지·위임"| DaemonB
    DaemonA --> Docker["Docker 독립 환경 · Git Worktree<br>Claude Code · Codex 병렬 실행"]
```

---

## 3. T3 Code: 채팅 중심 UI, 실시간 협업, 그리고 커밋 전 작업 마이그레이션

**T3 Code** 는 유명 개발 유튜버 테오(Theo)가 만든 오픈소스 도구로, "이제 터미널에서 일하지 않는다"는 철학 아래 **깔끔한 채팅 UI 중심 개발 환경** 을 추구합니다([05:37](https://youtu.be/_RYYWmEcwUw?t=337)–[06:00](https://youtu.be/_RYYWmEcwUw?t=360)). 멀티 에이전트 연결, 이전 대화 불러오기, 코드 리뷰, 내장 브라우저, 모바일 에뮬레이터 등 기본기를 모두 갖추면서 **소통·협업·기기 이동 경험** 에 특화된 기능들을 제공합니다([06:01](https://youtu.be/_RYYWmEcwUw?t=361)).

- **비주얼 리플라이즈(Visual Replies)**: 에이전트 답변을 텍스트로만 보지 않고, **다이어그램·차트·디자인 시안** 등을 채팅창 안에서 바로 시각적으로 렌더링해 확인합니다([06:15](https://youtu.be/_RYYWmEcwUw?t=375)).
- **스냅샷(Snapshot)**: 다른 앱을 보다가 **양쪽 Shift 키를 동시에 누르면** 현재 보고 있는 화면 캡처, 앱 이름, 텍스트 정보가 채팅창에 즉시 첨부됩니다. 에러 화면을 따로 캡처해 붙여 넣는 번거로움을 없애 줍니다([06:25](https://youtu.be/_RYYWmEcwUw?t=385)).
- **게스트 링크스(Guest Links)**: 링크 하나만 공유하면 동료가 에이전트의 작업 과정을 실시간으로 함께 볼 수 있고, 호스트가 승인하면 **상대방도 에이전트에게 직접 메시지를 보내 협업** 할 수 있습니다([06:41](https://youtu.be/_RYYWmEcwUw?t=401)).
- **T3 커넥트(T3 Connect)**: 모바일·웹 연동과 함께 **무료로 컴퓨터 3대까지 연결** 합니다. 특히 진행 중인 작업을 다른 컴퓨터로 옮길 때 **기존 대화 내역은 물론 아직 Git에 커밋하지 않은 코드 변경 사항까지 통째로 이전** 해 줍니다. 영상에서는 맥북에서 코드를 작성하다가 우분투 컴퓨터로 작업을 그대로 옮겨 실제 로봇에서 테스트하는 시나리오를 예시로 들었습니다([06:57](https://youtu.be/_RYYWmEcwUw?t=417)–[07:28](https://youtu.be/_RYYWmEcwUw?t=448)).

```mermaid
sequenceDiagram
    actor Dev as 개발자 (MacBook)
    actor Guest as 동료 (Guest Links)
    participant T3 as T3 Code + T3 Connect
    participant Ubuntu as Ubuntu 머신 (로봇 테스트)

    Dev->>T3: 양쪽 Shift (Snapshot)로 오류 화면 즉시 첨부
    T3-->>Dev: Visual Replies (다이어그램·차트·시안 렌더링)
    Guest->>T3: 공유 링크로 실시간 관전 (승인 시 직접 메시지 참여)
    Dev->>T3: 작업 마이그레이션 요청
    T3->>Ubuntu: 대화 맥락 + Git 미커밋 코드 변경 사항 통째로 이전
    Ubuntu-->>Dev: 실제 로봇 환경에서 테스트 이어서 진행
```

---

## 4. 한눈에 비교하기 & 상황별 선택 가이드 (+ 경량 대안 허더)

영상에서 소개된 3종 도구와 마지막에 경량 대안으로 추천된 **허더(Herdr)** ([07:59](https://youtu.be/_RYYWmEcwUw?t=479))의 핵심 차이를 정리하면 다음과 같습니다.

| 구분 | 오르카 (Orca) | 파세오 (Paseo) | T3 Code | 허더 (Herdr) |
|---|---|---|---|---|
| **핵심 지향점** | 개발~업무 자동화 올인원 | 데몬 분리 기반 원격·분산 실행 | 채팅 중심 UI · 실시간 협업 | 가볍고 빠른 에이전트 관리 |
| **UI 스타일** | 터미널 ↔ 채팅 자유 전환 · 화면 분할 | 채팅 UI 기본 · 워크트리/터미널 지원 | 깔끔한 채팅 UI 중심 | 경량 관리 UI |
| **킬러 기능** | 디자인 모드(HTML/CSS/캡처 자동 전달), Orca Bot(Hermes 봇 가져오기) | 데몬 분리, 멀티 호스트, Docker+Mesh, Paseo Hub(Slack/GitHub) | Visual Replies, 양쪽 Shift Snapshot, Guest Links, T3 Connect(미커밋 변경 이전) | 무거운 올인원 대비 빠른 반응성 |
| **원격·멀티 기기** | 백그라운드 유지 중심 | 모바일/웹 원격 접속 + 다중 호스트 + Mesh | T3 Connect (무료 3대, 미커밋 diff 포함 마이그레이션) | 로컬 경량 중심 |
| **음성·한국어** | 군말 제거·용어 등록, 한국어 인식 양호 | 음성 대화 지원하나 한국어 인식·발음 아쉬움 | 스냅샷·시각 응답 등 텍스트/화면 소통 특화 | — |
| **주의할 점** | 기능이 많아 다소 무거움 | 영상 첨부 50MB 제한, 한국어 음성 품질 | 봇 자동화보다는 개발·협업 워크플로 중심 | 올인원 부가기능 최소 |

```mermaid
flowchart TD
    Start["멀티 에이전트 관리 앱 선택"] --> Q1{"개발 + 봇 기반<br>업무 자동화까지 한 앱에서?"}
    Q1 -->|"예"| Orca["Orca (오르카)<br>디자인 모드 · Orca Bot · 한국어 음성"]
    Q1 -->|"아니오"| Q2{"외출·모바일 원격 실행과<br>Slack/GitHub·멀티 PC 자동화가 핵심?"}
    Q2 -->|"예"| Paseo["Paseo (파세오)<br>데몬 분리 · Paseo Mesh · Paseo Hub"]
    Q2 -->|"아니오"| Q3{"깔끔한 채팅 UI · 동료 실시간 협업<br>· 기기 간 미커밋 작업 이동?"}
    Q3 -->|"예"| T3["T3 Code<br>Visual Replies · Guest Links · T3 Connect"]
    Q3 -->|"아니오: 가볍고 빠른 도구"| Herdr["Herdr (허더)<br>경량 에이전트 관리 대안"]
```

---

## 핵심 요약

- **오르카(Orca)** 는 디자인 모드(HTML/CSS/스크린샷 자동 전달), 브라우저 자동 테스트·모바일 에뮬레이터, 한국어에 강한 음성 입력, 그리고 헤르메스 봇을 가져올 수 있는 **오르카 봇** 까지 갖춘 **올인원 개발·자동화 앱** 입니다.
- **파세오(Paseo)** 는 **데몬과 UI의 분리** 를 바탕으로 데스크톱을 닫아도 모바일·웹에서 이어가고, 멀티 호스트·Docker·**Paseo Mesh**·**Paseo Hub**(GitHub/Slack/Discord 트리거)로 **원격·분산 에이전트 자동화** 에 가장 강합니다(단, 한국어 음성 인식/발음과 영상 50MB 제한은 유의).
- **T3 Code** 는 깔끔한 채팅 UI 위에 **Visual Replies**(다이어그램·시안 렌더링), **양쪽 Shift Snapshot**, **Guest Links**(실시간 공동 작업), **T3 Connect**(무료 3대 연결 및 **미커밋 Git 변경 사항 포함 작업 이전**)로 **소통과 협업, 기기 간 개발 이동 경험** 을 극대화했습니다.
- 올인원 도구가 무겁게 느껴진다면 경량 대안인 **허더(Herdr)** 를 함께 검토할 수 있습니다.

## 결론

세 도구 모두 무료 오픈소스이면서 클로드 코드와 코덱스를 한 화면에서 병렬 관리하는 기본기를 이미 넘어섰습니다. **봇 기반 올인원 자동화면 오르카**, **어디서든 원격·분산 실행이면 파세오**, **채팅 중심 협업과 기기 간 무중단 작업 이동이면 T3 Code**, **가벼움이 최우선이면 허더** 로 기준을 잡고 직접 써 보며 자신의 개발 리듬에 맞는 앱을 고르는 것이 가장 효율적입니다([07:37](https://youtu.be/_RYYWmEcwUw?t=457)).
