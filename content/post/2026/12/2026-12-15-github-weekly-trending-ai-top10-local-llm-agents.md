---
title: "2026년 12월 GitHub 주간 트렌딩 AI TOP 10 + 신인 분석: 오르카 2주 연속 1위와 로컬 대형 AI 엔진 4파전"
date: 2026-12-15T20:45:00+09:00
draft: false
categories:
  - AI
tags:
  - ai
  - agents
  - llm
description: "유튜브 AI씬 주간 GitHub 트렌딩(2026년 12월 13일 기준) TOP 10과 주목할 신인 저장소 11종을 GitHub API로 교차 검증하여, 오르카 2주 연속 1위 배경과 Strata·Magnitude·Basalt·Unsloth 등 로컬 대형 AI 엔진 급부상 흐름을 정리합니다."
---

2026년 12월 둘째 주 GitHub 트렌딩 차트에서 가장 눈에 띄는 변화는 두 가지입니다. 첫째, 1위 **오르카(Orca)** 가 지난주 대비 5,000개 이상 늘어난 주간 스타(+19,578)로 **2주 연속 1위** 를 지켰고([00:00](https://youtu.be/BtBbA9UtniM?t=0)), 둘째, TOP 10 중 8개가 새롭게 진입한 얼굴이며 그중 **4개(2·3·7·10위)가 일반 PC·맥·단일 GPU에서 대형 AI 모델을 직접 돌리는 로컬 AI 도구** 라는 점입니다([00:03](https://youtu.be/BtBbA9UtniM?t=3)). 유튜브 채널 **AI씬** 의 주간 TOP 10 요약 영상(12월 13일 기준)과 11개 GitHub 저장소 메타데이터를 교차 검증해 핵심 기술 흐름과 도입 시 주의점을 정리했습니다.

<!--more-->

## Sources

- **원본 YouTube Shorts**: https://youtube.com/shorts/BtBbA9UtniM?si=le1Ez2WUObfPENyr (정규화 URL: https://www.youtube.com/watch?v=BtBbA9UtniM, 채널: AI씬, 길이: 약 1분 26초 — 추출 방식: `youtube_transcript_api` 자동 생성 한국어 자막 및 영상 설명란 파싱)
- **GitHub 저장소 11선 (2026-12-15 GitHub REST API 교차 검증)**:
  1. [stablyai/orca](https://github.com/stablyai/orca) (1위, 주간 ★+19,578 / 누적 ★184,761)
  2. [Niko1221/Strata](https://github.com/Niko1221/Strata) (2위, 주간 ★+9,831 / 누적 ★63,909)
  3. [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) (3위, 주간 ★+7,587 / 누적 ★20,090)
  4. [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) (4위, 주간 ★+6,685 / 누적 ★140,722)
  5. [thesysdev/openui](https://github.com/thesysdev/openui) (5위, 주간 ★+5,928 / 누적 ★23,843)
  6. [langbot-app/LangBot](https://github.com/langbot-app/LangBot) (6위, 주간 ★+3,346 / 누적 ★24,937)
  7. [jesdga95/basalt](https://github.com/jesdga95/basalt) (7위, 주간 ★+3,232 / 누적 ★7,252)
  8. [andrewyng/openworker](https://github.com/andrewyng/openworker) (8위, 주간 ★+2,919 / 누적 ★23,620)
  9. [Infisical/infisical](https://github.com/Infisical/infisical) (9위, 주간 ★+2,684 / 누적 ★34,141)
  10. [unslothai/unsloth](https://github.com/unslothai/unsloth) (10위, 주간 ★+2,539 / 누적 ★84,118)
  - 신인: [HKUDS/Game-Anything](https://github.com/HKUDS/Game-Anything) (12월 6일 생성, 일주일 ★6,470 / 누적 ★7,609)

---

## 1. 이번 주 트렌드 지형도: 3대 핵심 축

11개 저장소를 기술 영역별로 묶어 보면, 현재 오픈소스 AI 생태계가 **① 일반 하드웨어에서의 로컬 대형 모델 실행**, **② 메신저·구독 기반 에이전트 봇 운영 및 시크릿 보안**, **③ 에이전트 시대의 디자인·생성형 UI·인터랙티브 학습** 이라는 3개 축으로 빠르게 재편되고 있음을 확인할 수 있습니다.

```mermaid
flowchart TD
    Trend["2026년 12월 GitHub 주간 트렌딩 (11개 프로젝트)"] --> Local["축 1: 로컬 대형 AI 추론 · 파인튜닝 (4종)<br>Strata · Magnitude · Basalt · Unsloth"]
    Trend --> Agent["축 2: 에이전트 봇 협업 · 보안 거버넌스 (4종)<br>Orca · LangBot · OpenWorker · Infisical"]
    Trend --> UI["축 3: 디자인 시스템 · 생성형 UI · 학습 (3종)<br>awesome-design-md · OpenUI · Game-Anything"]
```

---

## 2. 로컬 대형 AI 엔진 4파전 (2·3·7·10위)

클라우드 API 비용과 프라이버시, 종속성 이슈가 커지면서, **고가의 데이터센터 GPU 없이 일반 소비자용 맥·PC·단일 GPU에서 대형 모델을 돌리려는 추론·학습 엔진** 이 차트의 40%를 차지했습니다.

- **2위 Strata (`Niko1221/Strata`, C++, MIT, 주간 ★+9,831 / 누적 ★63,909)** ([00:58](https://youtu.be/BtBbA9UtniM?t=58)): 9월 24일 공개 이후 석 달도 안 돼 6만 스타를 돌파한 원클릭 로컬 추론 엔진입니다. Windows·Linux·macOS 및 Intel·AMD·NVIDIA·Apple 하드웨어를 폭넓게 지원하며, **6GB VRAM 그래픽카드나 16GB RAM 맥** 같은 보급형 사양에서도 대형 모델을 실행할 수 있게 설계되었습니다.
- **3위 Magnitude (`magnitudedev/magnitude`, Rust, Apache-2.0, 주간 ★+7,587 / 누적 ★20,090)** ([00:51](https://youtu.be/BtBbA9UtniM?t=51)): GPU 메모리가 부족할 때 모델 가중치를 **GPU·시스템 RAM·SSD 계층에 분산 적재** 해 평범한 맥과 PC(Apple Silicon, NVIDIA, AMD, Intel, CPU 전용 포함)에서 대형 모델을 구동하는 Rust 기반 오픈소스 추론 엔진입니다.
- **7위 Basalt (`jesdga95/basalt`, C++, MIT, 주간 ★+3,232 / 누적 ★7,252)** ([00:26](https://youtu.be/BtBbA9UtniM?t=26)): **NVIDIA 블랙웰(Blackwell) 세대 GPU 전용** 으로 최적화된 로컬 추론 엔진입니다. 단일 카드 VRAM에 다 들어가지 않는 모델 영역을 시스템 메모리에 오프로딩해 비싼 멀티 GPU 서버 없이 큰 모델을 돌립니다. 단, 블랙웰 전용이므로 다른 GPU 사용자는 Strata나 Magnitude를 선택해야 합니다.
- **10위 Unsloth (`unslothai/unsloth`, Python, Apache-2.0, 주간 ★+2,539 / 누적 ★84,118)** ([00:10](https://youtu.be/BtBbA9UtniM?t=10)): 추론뿐 아니라 **로컬 파인튜닝(훈련)까지 지원하는 로컬 데스크톱 UI** 로 주목받고 있습니다. GGUF, MLX 포맷과 Qwen4, DeepSeek-V4.1, MiniMax-H3, Gemma 4, FLUX 등 최신 LLM·디퓨전 모델의 고속 실행과 학습을 지원합니다.

```mermaid
flowchart LR
    HW{"보유 하드웨어 및 목적"} -->|"보급형 PC·맥 (6GB GPU / 16GB Mac)<br>원클릭 추론"| Strata["2위 Strata (C++)"]
    HW -->|"VRAM 부족 시 RAM·SSD까지<br>계층 분산 추론"| Mag["3위 Magnitude (Rust)"]
    HW -->|"NVIDIA Blackwell 단일 GPU<br>특화 고속 추론"| Basalt["7위 Basalt (C++)"]
    HW -->|"로컬 추론 + 파인튜닝<br>(GGUF · MLX · Diffusion)"| Unsloth["10위 Unsloth (Python)"]
```

---

## 3. 에이전트 봇 협업과 시크릿 보안 거버넌스 (1·6·8·9위)

에이전트가 채팅방에서 호출되어 실제 로컬 컴퓨터와 코드베이스를 직접 제어하는 단계로 넘어가면서, **멀티 봇 오케스트레이션** 과 **자격 증명 보안** 이 나란히 트렌딩에 올랐습니다.

- **1위 Orca (`stablyai/orca`, TypeScript, MIT, 주간 ★+19,578 / 누적 ★184,761)** ([01:05](https://youtu.be/BtBbA9UtniM?t=65)): 지난주 14,211개에서 이번 주 19,578개(+5,367)로 가속도가 붙으며 2주 연속 1위를 기록했습니다. 사용자가 이미 보유한 **Claude Code·Codex·Grok·Agy 구독** 을 그대로 활용해 여러 AI 봇을 데스크톱·모바일·원격 런타임에서 동시에 돌리고, Slack·Linear·GitHub에 버그를 던져 두면 수정과 검증까지 마친 결과물로 돌려줍니다(주의: 기존 구독 사용량이 봇 가동량만큼 소모됩니다).
- **6위 LangBot (`langbot-app/LangBot`, Python, Apache-2.0, 주간 ★+3,346 / 누적 ★24,937)** ([00:32](https://youtu.be/BtBbA9UtniM?t=32)): Slack, Discord, Telegram, LINE, WhatsApp, WeChat 등 주요 메신저에 워크플로·지식베이스·플러그인을 갖춘 AI 에이전트 봇을 손쉽게 배치하는 플랫폼입니다. ChatGPT, Claude, Gemini, DeepSeek, Ollama는 물론 Dify·n8n·OpenClaw·Hermes Agent 연동과 한국어 README를 지원합니다.
- **8위 OpenWorker (`andrewyng/openworker`, Python, MIT, 주간 ★+2,919 / 누적 ★23,620)** ([00:20](https://youtu.be/BtBbA9UtniM?t=20)): 앤드루 응(Andrew Ng) 계정으로 공개된 AI 동료 데스크톱 앱입니다. Slack에서 `@OpenWorker` 를 멘션해 호출하면 사용자의 로컬 컴퓨터에서 작업을 수행하고 결과를 스레드로 회신합니다. AI가 로컬 환경에서 직접 행동하므로 **어떤 작업에 사용자 승인을 요구할지 권한 경계를 미리 설정** 하는 것이 필수입니다.
- **9위 Infisical (`Infisical/infisical`, TypeScript, 주간 ★+2,684 / 누적 ★34,141)** ([00:15](https://youtu.be/BtBbA9UtniM?t=15)): 비밀번호·API 키·인증서 같은 비밀값(Secrets)을 중앙 금고에서 관리해, 개발팀과 **AI 에이전트** 가 안전하게 권한 범위 내에서만 꺼내 쓰도록 통제하는 오픈소스 보안 플랫폼입니다. 에이전트 도입이 늘수록 시크릿 관리 수요가 동반 상승하고 있음을 보여줍니다.

```mermaid
flowchart TD
    Chat["채팅 · 이슈 트리거<br>Slack · Discord · Linear · GitHub"] --> Bots["에이전트 실행 레이어<br>Orca (구독 기반 봇 함대) · OpenWorker (로컬 동료) · LangBot (멀티 메신저)"]
    Vault["Infisical 시크릿 금고<br>API 키 · 인증서 · AI 에이전트 접근 통제"] -->|"최소 권한 자격 증명 주입"| Bots
    Bots --> Guard{"로컬 실행 승인 게이트<br>(Human-in-the-Loop)"}
    Guard -->|"승인된 작업 실행"| Work["코드 수정 · 테스트 검증 · 스레드/PR 회신"]
```

---

## 4. 디자인 시스템, 생성형 UI, 그리고 주목할 신인 (4·5위 + 신인)

텍스트 위주의 AI 출력을 **실제 제품 수준의 화면과 인터랙티브 경험으로 끌어올리는 도구** 들도 큰 호응을 얻었습니다.

- **4위 awesome-design-md (`VoltAgent/awesome-design-md`, MIT, 주간 ★+6,685 / 누적 ★140,722)** ([00:43](https://youtu.be/BtBbA9UtniM?t=43)): 지난주 7위에서 4위로 뛰어올랐습니다. 유명 브랜드·서비스의 디자인 시스템을 분석해 정리한 `DESIGN.md` 파일 모음으로, 프로젝트에 파일 하나만 넣어 두면 코딩 에이전트가 해당 브랜드의 톤앤매너와 디자인 언어에 맞춰 UI를 생성하도록 유도합니다.
- **5위 OpenUI (`thesysdev/openui`, TypeScript, MIT, 주간 ★+5,928 / 누적 ★23,843)** ([00:36](https://youtu.be/BtBbA9UtniM?t=36)): OpenAI와는 무관한 Thesys의 오픈소스 프로젝트로, **생성형 UI(Generative UI)를 위한 오픈 표준** 을 지향합니다. AI 응답을 줄글 텍스트 대신 표, 버튼, 차트가 포함된 동적 인터랙티브 화면으로 즉시 렌더링합니다.
- **신인 Game-Anything (`HKUDS/Game-Anything`, JavaScript, MIT, 주간 ★+6,470 / 누적 ★7,609)** ([01:13](https://youtu.be/BtBbA9UtniM?t=73)): 12월 6일에 공개된 지 일주일 만에 6,000개 넘는 스타를 모은 신인 저장소입니다. 슬로건은 "**Play Games. Learn Anything**" 으로, 사용자가 배우고 싶은 개념이나 주제를 AI가 직접 플레이하며 익힐 수 있는 게임으로 변환해 줍니다(신규 저장소인 만큼 초기 변동성과 완성도는 감안해야 합니다).

---

## 5. 11개 프로젝트 한눈에 비교하기

| 순위 | 프로젝트 | 영역 | 핵심 특징 | 언어 / 라이선스 | 주간 스타 (누적) |
|---|---|---|---|---|---|
| 1위 | `stablyai/orca` | 에이전트 봇 | 기존 구독으로 봇 함대 운영, Slack·Linear·GitHub 연동 | TypeScript / MIT | +19,578 (184,761) |
| 2위 | `Niko1221/Strata` | 로컬 AI 추론 | 6GB GPU·16GB Mac 원클릭 대형 모델 추론 | C++ / MIT | +9,831 (63,909) |
| 3위 | `magnitudedev/magnitude` | 로컬 AI 추론 | GPU·RAM·SSD 계층 분산 적재 추론 엔진 | Rust / Apache-2.0 | +7,587 (20,090) |
| 4위 | `VoltAgent/awesome-design-md` | 디자인/UI | 유명 브랜드 `DESIGN.md` 모음 (코딩 에이전트 UI 가이드) | Markdown / MIT | +6,685 (140,722) |
| 5위 | `thesysdev/openui` | 생성형 UI | AI 답변을 표·버튼·차트 화면으로 그리는 오픈 표준 | TypeScript / MIT | +5,928 (23,843) |
| 6위 | `langbot-app/LangBot` | 메신저 봇 | Slack·Discord·Telegram 등 멀티 메신저 AI 에이전트 | Python / Apache-2.0 | +3,346 (24,937) |
| 7위 | `jesdga95/basalt` | 로컬 AI 추론 | NVIDIA Blackwell GPU 전용 고속 로컬 추론 | C++ / MIT | +3,232 (7,252) |
| 8위 | `andrewyng/openworker` | 에이전트 봇 | Slack 멘션으로 로컬 PC에서 일하는 AI 동료 앱 | Python / MIT | +2,919 (23,620) |
| 9위 | `Infisical/infisical` | 보안/시크릿 | 팀과 AI 에이전트용 오픈소스 시크릿·접근 관리 플랫폼 | TypeScript / Custom | +2,684 (34,141) |
| 10위 | `unslothai/unsloth` | 로컬 추론·학습 | GGUF·MLX·최신 LLM/디퓨전 로컬 실행 및 파인튜닝 UI | Python / Apache-2.0 | +2,539 (84,118) |
| 신인 | `HKUDS/Game-Anything` | 인터랙티브 학습 | 학습 주제를 플레이 가능한 AI 게임으로 자동 변환 | JavaScript / MIT | +6,470 (7,609) |

---

## 핵심 요약

- **로컬 대형 AI의 대중화**: `Strata`(원클릭 보급형 사양), `Magnitude`(GPU+RAM+SSD 오프로딩), `Basalt`(Blackwell 특화), `Unsloth`(추론+파인튜닝 UI)가 TOP 10 중 4자리를 차지하며 "내 컴퓨터에서 대형 모델 돌리기"가 핵심 흐름으로 자리 잡았습니다.
- **메신저 중심 에이전트 운영과 보안의 동반 부상**: `Orca`(2주 연속 1위), `OpenWorker`, `LangBot` 처럼 Slack·GitHub·메신저에서 호출해 로컬 작업을 자동화하는 도구가 폭발적으로 성장하면서, `Infisical` 같은 AI 에이전트용 시크릿 관리 플랫폼의 중요성도 함께 커지고 있습니다.
- **텍스트를 넘는 UX 표준화**: 코딩 에이전트의 결과물 품질을 끌어올리는 `awesome-design-md`, 응답 자체를 UI로 바꾸는 `OpenUI`, 학습을 게임으로 바꾸는 `Game-Anything` 은 AI 출력 인터페이스의 진화를 보여줍니다.

## 결론

이번 주 GitHub 트렌딩은 AI 활용의 중심축이 "**웹 채팅창에서 질문하기**"에서 "**내 컴퓨터의 자원과 구독을 묶어 로컬에서 대형 모델을 돌리고, 메신저로 에이전트 팀을 호출하며, 보안과 UI 품질까지 체계적으로 관리하기**"로 이동하고 있음을 선명하게 보여줍니다. 하드웨어 환경에 맞춰 로컬 추론 엔진(`Strata`·`Magnitude`)을 시험해 보거나, 기존 프로젝트에 `awesome-design-md` 와 `Infisical` 같은 경량 구성 요소부터 적용해 보는 것이 부담 없는 첫걸음이 될 것입니다.
