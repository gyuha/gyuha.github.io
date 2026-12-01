---
title: "OpenMausBot: 채팅 앱 안에서 여러 로컬 AI 에이전트를 팀으로 운영하기"
date: 2026-11-30T00:00:00+09:00
draft: false
categories:
  - Developer Tools
tags:
  - agents
  - claude-code
  - mcp
description: "OpenMausBot의 로컬 우선 에이전트 하네스, 컴퓨터 사용·승인 브로커·Composio 연동·MCP·헤드리스 CLI 구조를 공식 저장소 기준으로 정리합니다."
---

OpenMausBot은 하나의 입력창에 모든 작업을 몰아넣는 대신, **채팅 앱 안에 여러 AI 에이전트를 연락처처럼 배치**하는 오픈소스 프로젝트입니다. 각 봇은 고유한 성격·모델·대화 맥락·컴퓨터·연결 앱을 가질 수 있고, Claude·Codex·Grok CLI를 사용자의 컴퓨터에서 실행합니다.

<!--more-->

## Sources

- [OpenMausBot 공식 GitHub 저장소](https://github.com/milind-soni/OpenMausBot) (추출 방법: `scrapling-get`)
- [OpenMausBot 공식 사이트](https://www.openmausbot.com)
- [MCP 서버 설정 및 도구 레퍼런스](https://github.com/milind-soni/OpenMausBot/blob/main/docs/mcp-server.md)
- [헤드리스 CLI·CI 가이드](https://github.com/milind-soni/OpenMausBot/blob/main/docs/headless-cli.md)
- [컴퓨터 사용 통합 가이드](https://github.com/milind-soni/OpenMausBot/blob/main/docs/computer-use-integration.md)

## “AI 한 명”이 아니라 “에이전트 팀”인 이유

공식 README는 OpenMausBot을 Grok Bot의 오픈소스 대안으로 설명하면서도, xAI·Meta·OpenAI·Manus와 제휴한 제품이 아니라고 명시합니다. 핵심 아이디어는 메시징 앱의 익숙한 형태를 에이전트에 적용하는 것입니다. 사이드바의 각 봇을 사람처럼 선택해 대화하고, 작업 중인 화면을 보며, 위험한 행동은 승인 카드로 결정합니다.

```mermaid
flowchart TD
    user["사용자"] --> chat["채팅 앱 UI"]
    chat --> botA["조사 봇"]
    chat --> botB["코딩 봇"]
    chat --> botC["운영 봇"]
    botA --> modelA["모델·성격·기억"]
    botB --> modelB["모델·성격·기억"]
    botC --> modelC["모델·성격·기억"]
    botA --> computerA["컴퓨터·앱 권한"]
    botB --> computerB["컴퓨터·앱 권한"]
    botC --> computerC["컴퓨터·앱 권한"]
    classDef userTone fill:#c5dcef,stroke:#6b9ac4,color:#333
    classDef botTone fill:#c0ecd3,stroke:#6aaa84,color:#333
    classDef detailTone fill:#fde8c0,stroke:#c99b42,color:#333
    class user,chat userTone
    class botA,botB,botC botTone
    class modelA,modelB,modelC,computerA,computerB,computerC detailTone
```

이 방식은 “한 모델에게 모든 역할을 기대”하는 대신 역할·모델·권한을 분리할 수 있다는 장점이 있습니다. 반대로 봇이 많아질수록 채널 구성, 승인 정책, 연결 앱의 책임 범위를 명확히 정해야 합니다.

## 로컬 우선 하네스 구조

OpenMausBot의 작은 하네스 서버는 기본적으로 `127.0.0.1`에서 에이전트 프로세스를 관리합니다. README에 따르면 대화 기록·키·이벤트는 사용자의 `~/.openmausbot`에 저장되며, 클라우드 프록시를 거치지 않고 기존 CLI 로그인과 구독을 활용합니다.

지원 드라이버는 Claude·Codex·Grok CLI와 클라우드 컴퓨터 에이전트입니다. 서버는 봇·턴·승인·모델 카탈로그·컴퓨터 수명주기·커넥터 설정을 HTTP와 SSE로 제공하고, React 기반 앱은 서버가 보내는 이벤트를 하나의 상태로 렌더링합니다.

```mermaid
flowchart TD
    ui["React 채팅 앱"] -->|HTTP 명령| api["하네스 API"]
    api --> bus["SSE 이벤트 버스"]
    api --> registry["에이전트 레지스트리"]
    registry --> claude["Claude CLI"]
    registry --> codex["Codex CLI"]
    registry --> grok["Grok CLI"]
    api --> broker["권한 브로커"]
    broker --> cards["Allow / Deny / 질문 카드"]
    api --> boat["Boat 클라우드 컴퓨터"]
    api --> apps["Composio 연결 앱"]
    classDef uiTone fill:#c5dcef,stroke:#6b9ac4,color:#333
    classDef coreTone fill:#c0ecd3,stroke:#6aaa84,color:#333
    classDef agentTone fill:#e0c8ef,stroke:#956eb0,color:#333
    classDef riskTone fill:#ffc8c4,stroke:#c76b65,color:#333
    class ui uiTone
    class api,bus,registry coreTone
    class claude,codex,grok,boat,apps agentTone
    class broker,cards riskTone
```

이 구조에서 클라이언트는 직접 프로세스를 띄우지 않고 서버 이벤트를 구독합니다. 드라이버를 알 수 없거나 사용할 수 없을 때도 전체 에이전트 팀이 중단되지 않고 해당 드라이버만 “unavailable” 상태로 격하된다는 설계가 README에 설명되어 있습니다.

## 컴퓨터 사용과 승인 브로커

각 봇은 클라우드 Linux 데스크톱, 격리된 Local VM, 또는 플랫폼별 안전 경계가 인증된 경우 사용자의 컴퓨터를 선택할 수 있습니다. 셸 명령·파일 수정·추가 질문은 채팅 안의 카드로 노출되고, 사용자가 Allow·Deny·응답을 선택하는 권한 브로커를 통과합니다.

이 승인은 단순한 UX 요소가 아니라 에이전트의 실행 경계입니다. 특히 “현재 컴퓨터”를 선택하면 문서·터미널·브라우저와 같은 개인 리소스에 닿을 수 있으므로, 자동 승인을 기본값으로 두지 않는 편이 안전합니다.

```mermaid
sequenceDiagram
    participant U as 사용자
    participant B as 에이전트 봇
    participant H as 하네스
    participant P as 권한 브로커
    participant C as 컴퓨터·파일 시스템
    U->>B: 작업 요청
    B->>H: 명령 계획
    H->>P: 위험 작업 승인 요청
    P-->>U: Allow / Deny / 질문 카드
    alt 승인
        U->>P: Allow
        P->>C: 제한된 작업 실행
        C-->>H: 결과·로그
        H-->>B: 도구 결과
        B-->>U: 진행 상황·완료 보고
    else 거부 또는 보류
        U->>P: Deny 또는 답변
        P-->>B: 중단·추가 맥락
    end
    classDef userTone fill:#c5dcef,stroke:#6b9ac4,color:#333
    classDef agentTone fill:#e0c8ef,stroke:#956eb0,color:#333
    classDef guardTone fill:#ffc8c4,stroke:#c76b65,color:#333
    classDef systemTone fill:#c0ecd3,stroke:#6aaa84,color:#333
```

플랫폼별 차이도 확인해야 합니다. macOS와 Windows는 로컬 컴퓨터 제어가 지원되며, Ubuntu Xorg는 명시적 opt-in이 필요한 베타 기능입니다. Ubuntu Wayland에서는 안전 게이트가 해결될 때까지 로컬 제어가 비활성화되어 있습니다.

## 채널·모델·연결 앱을 분리하는 방법

Work·Personal·프로젝트별 채널은 봇을 복제하지 않고도 서로 다른 컨텍스트를 유지합니다. 각 채널에는 별도 transcript, 공유 지시, 작업 폴더, 응답 규칙, 봇 목록이 있습니다. 모델 선택기는 봇마다 Claude와 Codex 계열 모델을 바꾸도록 하고, 연결 앱은 Composio Sessions를 통해 Gmail·Slack·GitHub·Notion·Linear 등으로 확장됩니다.

```mermaid
flowchart TD
    workspace["작업 공간"] --> work["Work 채널"]
    workspace --> personal["Personal 채널"]
    workspace --> project["프로젝트 채널"]
    work --> contextW["작업 폴더·지시·봇 목록"]
    personal --> contextP["개인 폴더·지시·봇 목록"]
    project --> contextR["프로젝트 폴더·지시·봇 목록"]
    contextW --> connectors["Composio OAuth 연결"]
    contextP --> connectors
    contextR --> connectors
    connectors --> services["Gmail·Slack·GitHub·Notion·Linear"]
    classDef workspaceTone fill:#c5dcef,stroke:#6b9ac4,color:#333
    classDef channelTone fill:#c0ecd3,stroke:#6aaa84,color:#333
    classDef contextTone fill:#fde8c0,stroke:#c99b42,color:#333
    classDef serviceTone fill:#e0c8ef,stroke:#956eb0,color:#333
    class workspace workspaceTone
    class work,personal,project channelTone
    class contextW,contextP,contextR,connectors contextTone
    class services serviceTone
```

연결 자격 증명은 선택 사항이며 로컬 채팅만 사용할 때는 필요하지 않습니다. Composio와 Boat는 별도 계정과 약관이 있고, Boat 클라우드 컴퓨터는 체험 이후 비용이 발생할 수 있으므로 “오픈소스 앱”과 “외부 서비스 비용”을 분리해서 계산해야 합니다.

## Markdown으로 팀을 설치하고 공유하기

OpenMausBot은 YAML frontmatter가 포함된 Markdown 파일을 팀 패키지로 읽습니다. 앱은 설치 전 검토 화면을 열고 봇·Chief of Staff·채널·플레이북·연결 체크리스트·추천 루틴을 보여줍니다. 연결은 사용자가 승인하기 전까지 꺼져 있고, 루틴은 일시정지 상태로 들어옵니다.

공유 패키지에는 봇의 지시·스킬·이미지·그룹 채팅·루틴 정의가 포함될 수 있지만, 자격 증명·대화 기록·권한·메모리·컴퓨터 접근은 포함되지 않는다고 README가 설명합니다. 따라서 팀 템플릿을 공개 저장소에 올려도 비밀키를 함께 배포하는 구조는 아닙니다. 그래도 내부 지시문과 파일 경로에 민감한 정보가 없는지 게시 전 검토해야 합니다.

## MCP와 헤드리스 CLI

OpenMausBot은 Claude Desktop과 Cursor 같은 외부 클라이언트를 위한 stdio MCP 서버를 제공합니다. MCP 도구는 봇·채널 조회, 간결한 transcript 검색, 봇·채널·작업 생성·설정, 작업 전송, 완료 대기, 모델 변경, 턴 중단을 노출합니다.

반대로 승인 허가, 삭제, 임의 설정, 자격 증명, 컴퓨터 수명주기는 MCP에 노출하지 않는 제한된 제어면입니다. 이 경계는 “에이전트가 팀을 조율할 수 있지만, 위험한 권한을 스스로 확대하지 못하게 한다”는 설계로 해석할 수 있습니다.

```mermaid
flowchart TD
    client["Claude Desktop·Cursor"] --> mcp["stdio MCP 서버"]
    mcp --> allowed["조회·검색·생성·작업 전송·대기·모델 전환·중단"]
    mcp -. 차단 .-> blocked["승인 허가·삭제·자격 증명·컴퓨터 수명주기"]
    allowed --> harness["OpenMausBot 하네스"]
    harness --> team["봇·채널·작업"]
    classDef clientTone fill:#c5dcef,stroke:#6b9ac4,color:#333
    classDef protocolTone fill:#fde8c0,stroke:#c99b42,color:#333
    classDef allowTone fill:#c0ecd3,stroke:#6aaa84,color:#333
    classDef denyTone fill:#ffc8c4,stroke:#c76b65,color:#333
    class client clientTone
    class mcp protocolTone
    class allowed,harness,team allowTone
    class blocked denyTone
```

화면 없이 스크립트와 CI에서 실행하는 `openmausbot` CLI도 제공합니다. 팀 파일을 적용한 뒤 특정 봇에게 작업을 보내고 결과를 내보내는 흐름을 JSON과 종료 코드로 자동화할 수 있어, 반복 작업·배치 평가·릴리스 리허설에 적합합니다.

## 설치와 운영 시 주의점

공식 릴리스는 macOS Apple Silicon·Intel, Windows x64, Ubuntu 24.04 x64, Fedora x64 패키지를 제공합니다. 소스에서 실행하려면 Node 24+, pnpm, macOS·Windows·Ubuntu 24.04 x64 환경과 최소 하나의 로그인된 `claude`, `codex`, `grok` CLI가 필요합니다.

앱은 Apache-2.0 라이선스입니다. Windows 설치 프로그램은 아직 코드 서명이 되지 않아 SmartScreen에서 알 수 없는 게시자 경고가 표시될 수 있고, Ubuntu Linux 빌드는 베타 상태입니다. 패키지를 받을 때는 공식 Releases와 해시·서명 정보를 우선 사용하고, 임의의 재배포 파일은 피해야 합니다.

```mermaid
flowchart TD
    release["공식 Release 확인"] --> platform{ "운영체제" }
    platform --> mac["macOS DMG"]
    platform --> win["Windows 설치 프로그램"]
    platform --> linux["Ubuntu·Fedora 패키지"]
    platform --> source["소스 + Node 24 + pnpm"]
    mac --> verify["서명·출처·권한 확인"]
    win --> verify
    linux --> verify
    source --> verify
    verify --> configure["Agent CLI·API 키·연결 앱 설정"]
    configure --> least["최소 권한·승인 정책으로 운영"]
    classDef releaseTone fill:#c5dcef,stroke:#6b9ac4,color:#333
    classDef platformTone fill:#fde8c0,stroke:#c99b42,color:#333
    classDef verifyTone fill:#c0ecd3,stroke:#6aaa84,color:#333
    classDef securityTone fill:#ffc8c4,stroke:#c76b65,color:#333
    class release releaseTone
    class platform,mac,win,linux,source platformTone
    class verify,configure verifyTone
    class least securityTone
```

## 핵심 요약

- OpenMausBot은 채팅 UI를 에이전트 팀의 운영 화면으로 바꾸는 Apache-2.0 오픈소스 프로젝트입니다.
- Claude·Codex·Grok CLI를 로컬 하네스에서 실행하고, 봇마다 모델·성격·채널·컴퓨터·앱 연결을 분리합니다.
- 셸·파일 수정·질문은 승인 브로커와 카드 UI를 거치며, 컴퓨터 제어는 운영체제별 안전 경계가 다릅니다.
- Composio로 외부 앱을 연결하고, Boat 클라우드 컴퓨터·Local VM·로컬 컴퓨터를 사용 사례에 맞게 선택할 수 있습니다.
- Markdown 팀 패키지, MCP 서버, 헤드리스 CLI로 팀 정의·외부 조율·CI 자동화를 지원합니다.
- 오픈소스 코드와 외부 서비스는 별개입니다. API 키·OAuth·컴퓨터 접근·유료 클라우드 사용량을 최소 권한으로 관리해야 합니다.

## 결론

OpenMausBot의 차별점은 모델 하나를 더 붙이는 데 있지 않습니다. **에이전트를 사람처럼 조직하고, 각자의 도구와 컴퓨터를 분리하며, 위험한 행동은 승인 가능한 이벤트로 바꾸는 것**이 핵심입니다. 먼저 로컬 CLI와 읽기 중심 채널로 작은 팀을 만든 뒤, MCP·Composio·컴퓨터 제어를 단계적으로 추가하는 방식이 안전한 도입 순서입니다.
