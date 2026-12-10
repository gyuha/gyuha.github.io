---
title: "구글, 앤드류 응, YC, 앤트로픽까지: 2026년 12월 첫째 주 GitHub 트렌딩 TOP 12 총정리"
date: 2026-12-10T07:50:00+09:00
draft: false
categories:
  - AI
tags:
  - agents
  - mcp
  - skills
description: "유튜브 채널 AI학과 민둥이가 정리한 2026년 12월 5~6일 기준 GitHub 일간·주간 트렌딩 TOP 12(Chrome DevTools MCP, OpenWorker, OpenUI, qm, AFFiNE, Stitch Skills, diagram-design, awesome-design-md, last30days, AutoClip, Heretic, formal-math)를 공식 저장소와 타임스탬프 근거로 총정리합니다."
---

유튜브 채널 **AI학과 민둥이 | 요즘 AI 사용법** 이 2026년 12월 5일 일간 트렌딩 3개와 12월 1~6일 주간 트렌딩 9개를 묶어 **GitHub 트렌딩 TOP 12** 를 정리했습니다([00:00](https://youtu.be/O_mDRjTkVoY?t=0)). 이번 주 목록에는 구글 크롬 팀의 브라우저 MCP, 앤드류 응(Andrew Ng)과 Y콤비네이터(YC)가 각각 공개한 무료 AI 비서·팀 하네스, 바이브 코딩의 고질적 약점인 UI·다이어그램 디자인을 해결하는 스킬 3종, 그리고 클로드가 Lean으로 형식 검증한 수학 난제 증명 저장소까지 굵직한 프로젝트가 한꺼번에 모였습니다.

영상 자막의 타임스탬프 근거와 12개 공식 GitHub 저장소 메타데이터를 교차 검증해 4개 기술 축으로 정리합니다.

<!--more-->

## Sources

- [YouTube 원문: AI학과 민둥이 — 구글, 앤드류 응, YC까지... 이번주 깃허브 트렌드 TOP12](https://youtu.be/O_mDRjTkVoY)
- [1. ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) (⭐ 62,900+)
- [2. andrewyng/openworker](https://github.com/andrewyng/openworker) (⭐ 22,500+)
- [3. thesysdev/openui](https://github.com/thesysdev/openui) (⭐ 22,000+)
- [4. yc-software/qm](https://github.com/yc-software/qm) (⭐ 16,500+)
- [5. toeverything/AFFiNE](https://github.com/toeverything/AFFiNE) (⭐ 82,600+)
- [6. google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) (⭐ 17,500+)
- [7. cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) (⭐ 81,000+)
- [8. VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) (⭐ 138,100+)
- [9. mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) (⭐ 82,800+)
- [10. zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) (⭐ 23,500+)
- [11. p-e-w/heretic](https://github.com/p-e-w/heretic) (⭐ 46,500+, Archived)
- [12. anthropics/formal-math](https://github.com/anthropics/formal-math) (⭐ 2,300+)

---

## 1. 12개 트렌딩 프로젝트의 4대 기술 축

이번 주 트렌딩 12개는 단발성 데모가 아니라 **에이전트 런타임(실행·관찰), 로컬/셀프호스팅 워크스페이스, 바이브코딩 디자인 자동화, 리서치·미디어·형식 검증** 의 4개 영역으로 뚜렷하게 나뉩니다.

```mermaid
flowchart TD
    root["2026년 12월 첫째 주 GitHub 트렌딩 TOP 12"] --> g1["1. 코딩 에이전트 관찰 & 생성형 UI<br>(Chrome DevTools MCP · OpenUI)"]
    root --> g2["2. 로컬·셀프호스팅 AI 직원 & 워크스페이스<br>(OpenWorker · qm · AFFiNE)"]
    root --> g3["3. 바이브코딩 디자인 & 다이어그램 스킬<br>(Stitch Skills · diagram-design · awesome-design-md)"]
    root --> g4["4. 리서치·영상 자동화·모델 제어·수학 증명<br>(last30days · AutoClip · Heretic · formal-math)"]

    classDef rootTone fill:#c5dcef,stroke:#6d9dc5,color:#333;
    classDef g1Tone fill:#c0ecd3,stroke:#6fa884,color:#333;
    classDef g2Tone fill:#fde8c0,stroke:#c79c50,color:#333;
    classDef g3Tone fill:#e0c8ef,stroke:#9871b7,color:#333;
    classDef g4Tone fill:#ffc8c4,stroke:#c47b78,color:#333;
    class root rootTone;
    class g1 g1Tone;
    class g2 g2Tone;
    class g3 g3Tone;
    class g4 g4Tone;
```

---

## 2. 코딩 에이전트의 눈과 화면: Chrome DevTools MCP & OpenUI

### 1) Chrome DevTools MCP (`ChromeDevTools/chrome-devtools-mcp`) — [00:29](https://youtu.be/O_mDRjTkVoY?t=29)
- **핵심 문제**: 기존 코딩 AI는 자기가 작성한 프론트엔드 코드가 실제 브라우저에서 어떻게 렌더링되고 실패하는지 보지 못한 채 코드만 추측해서 수정해야 했습니다.
- **작동 방식**: 구글 크롬 팀이 만든 MCP 서버를 연결하면 AI가 크롬을 직접 제어해 버튼을 클릭하고 콘솔 에러·네트워크 요청·성능 트레이스를 확인한 뒤 코드를 고칩니다. 매번 새 브라우저를 띄우지 않고 이미 로그인해 둔 크롬 창에 바로 붙을 수 있습니다.
- **최근 업데이트와 주의점**: 최근 업데이트로 **서버 응답 모킹(가짜 응답 주입)** 기능이 추가되어, 결제 서버 오류 같은 엣지 케이스까지 AI가 직접 재현하며 화면 대응을 검증할 수 있습니다([01:08](https://youtu.be/O_mDRjTkVoY?t=68)). 다만 열린 브라우저 화면 내용이 AI에 그대로 전달되므로 은행·개인정보 탭이 열려 있을 때는 주의가 필요합니다([01:21](https://youtu.be/O_mDRjTkVoY?t=81)).

### 2) OpenUI (`thesysdev/openui`) — [02:56](https://youtu.be/O_mDRjTkVoY?t=176)
- **핵심 개념**: 텍스트로 몇 번씩 문답을 주고받는 대신, AI가 상황에 맞는 **인터랙티브 화면(생성형 UI)** 자체를 응답으로 그려 주는 오픈 표준입니다. 호텔 추천은 카드로, 여행 일정은 지도 위 날짜별 코스로, F1 드라이버 조회는 순위표·차트·후속 질문 버튼으로 바로 렌더링합니다([03:13](https://youtu.be/O_mDRjTkVoY?t=193), [04:14](https://youtu.be/O_mDRjTkVoY?t=254)).
- **Google A2UI와 비교**: Thesys가 공개한 벤치마크에 따르면 OpenUI는 간결한 스트리밍 문법 덕분에 한 줄씩 받아오며 실시간으로 표·차트를 그릴 수 있고, 같은 화면을 구성할 때 **구글 A2UI 대비 약 절반 수준의 토큰** 만 사용했습니다([03:46](https://youtu.be/O_mDRjTkVoY?t=226)). 반대로 화면 정확도 측면에서는 A2UI가 더 높게 나왔으며, 구글 역시 A2UI 개선 과정에서 OpenUI 문법을 참고했다고 밝혔습니다([04:04](https://youtu.be/O_mDRjTkVoY?t=244)).
- **지원 프레임워크**: React, Vue, Svelte, Angular에 더해 12월 5일 업데이트로 iOS용 **SwiftUI** 까지 지원합니다([04:28](https://youtu.be/O_mDRjTkVoY?t=268)).

```mermaid
flowchart TD
    q["사용자 요청<br>('마이애미 F1 최속 랩 드라이버 5명 보여줘')"] --> llm["LLM 스트리밍 출력<br>(OpenUI 간결 문법 · A2UI 대비 약 절반 토큰)"]
    llm --> stream["라인 단위 실시간 파싱"]
    stream --> ui["즉시 렌더링<br>(순위표 · 차트 · 데이터 조회 근거 · 후속 질문 버튼)"]
    ui --> targets["멀티 플랫폼 출력<br>(React · Vue · Svelte · Angular · SwiftUI)"]

    classDef inTone fill:#c5dcef,stroke:#6d9dc5,color:#333;
    classDef midTone fill:#fde8c0,stroke:#c79c50,color:#333;
    classDef outTone fill:#c0ecd3,stroke:#6fa884,color:#333;
    class q inTone;
    class llm,stream midTone;
    class ui,targets outTone;
```

---

## 3. 로컬·셀프호스팅 AI 직원과 워크스페이스: OpenWorker, qm, AFFiNE

### 3) OpenWorker (`andrewyng/openworker`) — [01:31](https://youtu.be/O_mDRjTkVoY?t=91)
- **개발 배경**: 앤드류 응(Andrew Ng)이 기존 상용 AI 비서의 데이터 보관·관리 신뢰성 문제 때문에 민감한 업무에 쓰기 어렵다며 직접 만들어 무료로 공개한 데스크톱 AI 비서입니다([01:36](https://youtu.be/O_mDRjTkVoY?t=96)).
- **주요 기능**: 회의 메모를 1페이지 문서로 요약하고, 고객사 미팅 전 관련 자료를 수집해 미팅 계획을 수립합니다. GitHub, Slack, Notion, Google Calendar 등 **25개 이상의 외부 도구** 를 연결해 Slack에서 업무 지시, 아침 브리핑·주간 리포트 자동 수신을 지원합니다([01:50](https://youtu.be/O_mDRjTkVoY?t=110)).
- **로컬 실행 & 모델 자유도**: 클라우드 전용 비서와 달리 Apple Silicon Mac과 Windows에서 로컬로 실행되며, OpenAI·Anthropic·Gemini뿐 아니라 **Ollama 로컬 모델** 도 선택할 수 있습니다. 영상은 앤드류 응이 보안 점검 작업이 중단되자 다른 모델(Kimi 계열, GLM 5.2 등)로 교체해 작업을 끝낸 사례와 함께, OpenWorker의 내부 구조를 **하네스 빌더 스킬** 로 공개해 같은 아키텍처로 자체 AI 비서를 만들 수 있다고 소개합니다([02:11](https://youtu.be/O_mDRjTkVoY?t=131)).

### 4) qm (`yc-software/qm`) — [05:04](https://youtu.be/O_mDRjTkVoY?t=304)
- **핵심 개념**: Y콤비네이터(YC)가 사내 회계·법무·행사 운영 및 `qm` 자체 개발에 실제로 쓰는 **멀티플레이어 팀용 AI 직원 하네스** 를 통째로 오픈소스로 공개한 프로젝트입니다([05:04](https://youtu.be/O_mDRjTkVoY?t=304), [05:54](https://youtu.be/O_mDRjTkVoY?t=354)).
- **격리·24시간 상주·셀프호스팅**: Slack이나 웹에서 호출하되 개인·프로젝트별로 기억·파일·권한·작업 공간을 엄격히 분리했습니다(12월 2일 개인 DM 내용이 팀 채널로 유출되지 않도록 보안 업데이트 반영). 24시간 상주하며 과거 메일로 말투를 익혀 받은 편지함 분류 및 답장 초안을 자동 작성할 수 있고, 12월 4일부터 Ollama 로컬 모델 연동도 지원합니다([05:18](https://youtu.be/O_mDRjTkVoY?t=318), [05:45](https://youtu.be/O_mDRjTkVoY?t=345)). 다만 서버와 DB를 직접 운영해야 해 개인보다 **팀·기업 환경** 에 적합합니다([06:05](https://youtu.be/O_mDRjTkVoY?t=365)).

### 5) AFFiNE (`toeverything/AFFiNE`) — [06:17](https://youtu.be/O_mDRjTkVoY?t=377)
- **핵심 개념**: Notion 스타일의 문서 편집과 Miro 스타일의 화이트보드를 한 화면에서 자유롭게 오가며, 모든 데이터를 로컬 PC(또는 셀프호스팅 서버)에 보관할 수 있는 오픈소스 워크스페이스(⭐ 82,600+)입니다([06:17](https://youtu.be/O_mDRjTkVoY?t=377)).
- **AI & MCP 연동**: 작성한 글을 마인드맵이나 슬라이드로 변환하는 내장 AI 기능과 더불어, **MCP를 통해 Cursor 같은 코딩 AI가 로컬 문서를 직접 읽을 수 있습니다**. 로컬 워크스페이스는 무제한 무료이며, 클라우드 동기화도 10GB·멤버 3명까지 무료 지원합니다([06:57](https://youtu.be/O_mDRjTkVoY?t=417)).

```mermaid
flowchart TD
    need{"어떤 AI 작업 환경이 필요한가?"}
    need -->|개인 데스크톱 비서 · 빠른 시작| ow["OpenWorker<br>(Mac/Windows 로컬 앱 · 25+ 연동 · Ollama 지원)"]
    need -->|팀/사내 멀티테넌트 24시간 직원| qm["qm (Y Combinator)<br>(셀프호스팅 서버+DB · 개인/팀 권한 격리 · Slack/웹)"]
    need -->|로컬 문서 + 화이트보드 + MCP 지식베이스| af["AFFiNE<br>(Notion+Miro 결합 · 로컬 우선 · Cursor MCP 연동)"]

    classDef qTone fill:#c5dcef,stroke:#6d9dc5,color:#333;
    classDef owTone fill:#c0ecd3,stroke:#6fa884,color:#333;
    classDef qmTone fill:#fde8c0,stroke:#c79c50,color:#333;
    classDef afTone fill:#e0c8ef,stroke:#9871b7,color:#333;
    class need qTone;
    class ow owTone;
    class qm qmTone;
    class af afTone;
```

---

## 4. 바이브코딩 디자인 3종 세트: Stitch Skills, diagram-design, awesome-design-md

### 6) Stitch Skills (`google-labs-code/stitch-skills`) — [07:33](https://youtu.be/O_mDRjTkVoY?t=453)
- **역할**: 구글의 AI UI 디자인 도구 **Stitch** 를 Claude Code나 Codex에서 직접 제어하게 해 주는 **16개 스킬 모음**(12월 1일 신규 추가)입니다.
- **핵심 워크플로**: 기존 앱 코드를 Stitch 디자인으로 옮기는 `code-to-design`, 참고 웹사이트 URL에서 색상·폰트 규칙을 뽑아내는 `extract-design-md`, Stitch 화면을 React 컴포넌트로 가져오거나 Remotion 앱 소개 영상까지 생성하는 스킬을 포함합니다. 12월 3일부터는 Stitch 화면 위 팀 댓글·이메일 알림도 추가됐습니다. 사용하려면 **Stitch API 키와 MCP 연결** 이 필요합니다([07:54](https://youtu.be/O_mDRjTkVoY?t=474), [08:38](https://youtu.be/O_mDRjTkVoY?t=518)).

### 7) diagram-design (`cathrynlavery/diagram-design`) — [08:46](https://youtu.be/O_mDRjTkVoY?t=526)
- **개발 배경**: BestSelf 창업자 Cathryn Lavery가 AI의 투박한 박스-화살표 도표와 Figma 수작업(30분) 사이의 간극을 줄이기 위해 "강조색 1개, 그림자 제거, 일정한 간격과 넉넉한 여백" 같은 **편집 디자인 규칙** 을 스킬로 옮긴 저장소(⭐ 81,000+)입니다([08:53](https://youtu.be/O_mDRjTkVoY?t=533)).
- **기능과 트레이드오프**: 시스템 구조도·순서도·시퀀스 등 **54가지 다이어그램 유형** 을 지원하며, 내 사이트 URL을 넣으면 브랜드 색상·글꼴에 맞춰 HTML(PNG/PDF 내보내기 가능)로 출력하고 기존 Mermaid/draw.io 그림도 리디자인합니다. 최근 MCP 서버도 추가됐습니다. 다만 제작자 본인도 **개발 중 수시로 고치는 문서 도표는 기존 Mermaid가 낫고, 블로그·발표 자료·포트폴리오용 대외 도표에 쓰는 것이 적합하다** 고 선을 그었습니다([09:46](https://youtu.be/O_mDRjTkVoY?t=586)).

### 8) awesome-design-md (`VoltAgent/awesome-design-md`) — [10:16](https://youtu.be/O_mDRjTkVoY?t=616)
- **역할**: 구글이 4월 공개한 `DESIGN.md` 형식에 맞춰 Anthropic, OpenAI, Gemini, GitHub, Midjourney 등 유명 서비스 **134개**(12월 2일 하루에만 50개 추가)의 디자인 규칙을 정리해 둔 저장소(⭐ 138,100+)입니다([10:28](https://youtu.be/O_mDRjTkVoY?t=628), [11:10](https://youtu.be/O_mDRjTkVoY?t=670)).
- **사용법과 주의점**: 예를 들어 Anthropic 파일에는 아이보리 배경, 제목 80px·본문 17px·버튼 높이 36px과 Do/Don't 규칙이 구체적으로 적혀 있어 프로젝트 루트에 복사해 두기만 하면 됩니다. 단, 각 기업이 공식 배포한 디자인 시스템이 아니라 실제 화면을 분석해 작성한 파일이라는 점을 염두에 두어야 합니다([10:45](https://youtu.be/O_mDRjTkVoY?t=645), [11:24](https://youtu.be/O_mDRjTkVoY?t=684)).

```mermaid
flowchart TD
    src["참고 사이트 또는 브랜드 선택"] --> dmd["DESIGN.md 확보<br>(awesome-design-md 134종 복사 또는 Stitch extract-design-md)"]
    dmd --> ui["UI 생성 · 변환<br>(Stitch Skills 16종: React 컴포넌트 · Remotion 영상)"]
    dmd --> diag["대외 발표·블로그 도표 제작<br>(diagram-design: 54종 HTML/PNG/PDF)"]

    classDef srcTone fill:#c5dcef,stroke:#6d9dc5,color:#333;
    classDef dmdTone fill:#fde8c0,stroke:#c79c50,color:#333;
    classDef outTone fill:#c0ecd3,stroke:#6fa884,color:#333;
    class src srcTone;
    class dmd dmdTone;
    class ui,diag outTone;
```

---

## 5. 리서치·쇼츠 자동화·모델 제어·수학 증명: last30days, AutoClip, Heretic, formal-math

### 9) last30days (`mvanhorn/last30days-skill`) — [11:40](https://youtu.be/O_mDRjTkVoY?t=700)
- **역할**: Matt Van Horn이 만든 에이전트 리서치 스킬(⭐ 82,800+)로, 주제 하나를 주면 Reddit, X, YouTube, TikTok, Hacker News, Polymarket 등에서 **최근 30일간의 실제 반응** 을 추천수·조회수·베팅 점수로 가중치 매겨 하나의 브리프로 정리합니다([12:03](https://youtu.be/O_mDRjTkVoY?t=723)).
- **최근 업데이트**: Reddit, Hacker News, Polymarket, GitHub은 API 키 없이 동작하며(X·YouTube는 별도 토큰/도구 필요), 11월 22일부터 TikTok·Instagram 무키 조회, 12월 2일부터 최신 뉴스 기사 동시 검색까지 추가됐습니다([12:24](https://youtu.be/O_mDRjTkVoY?t=744)).

### 10) AutoClip (`zhouxiaoka/autoclip`) — [12:50](https://youtu.be/O_mDRjTkVoY?t=770)
- **역할**: 월 약 2만 원대 유료 서비스 OpusClip의 무료 오픈소스·로컬 우선 대안(⭐ 23,500+). 영상 파일이나 유튜브 링크를 넣으면 하이라이트 추출, 세로 영상 변환, 자막·썸네일·게시글 문구까지 자동 생성합니다([13:06](https://youtu.be/O_mDRjTkVoY?t=786)).
- **압도적 비용 구조**: 영상 처리는 로컬 PC에서 수행하고 AI에는 추출된 대화 텍스트만 보내기 때문에, **1시간 43분 영상에서 쇼츠 10개를 뽑는 데 7분 30초·AI 비용 20원 미만** 이 들었습니다. Ollama + Whisper 조합 시 완전 오프라인 실행이 가능하며, MCP 서버 지원과 36개 템플릿·타 영상 편집 스타일 모방 기능(11월 24일 업데이트)도 갖췄습니다([12:50](https://youtu.be/O_mDRjTkVoY?t=770), [13:16](https://youtu.be/O_mDRjTkVoY?t=796)).

### 11) Heretic (`p-e-w/heretic`) — [13:51](https://youtu.be/O_mDRjTkVoY?t=831)
- **역할**: Qwen, Gemma 같은 공개 가중치 모델의 내부를 분석해 기존 성능은 최대한 유지하면서 검열·응답 거부(abliteration)를 자동으로 제거하는 오픈소스 도구(⭐ 46,500+)입니다. 상용 API 모델(ChatGPT·Claude)에는 적용할 수 없으며, Hugging Face에 수천 개의 파생 모델이 올라와 있습니다([13:53](https://youtu.be/O_mDRjTkVoY?t=833)).
- **저장소 보관 및 부고**: 11월 28일 개발자 Philipp Weidmann이 작별 글을 남기고 저장소를 보관(`archived`) 처리한 직후, 다음 날 인도 자택에서 숨진 채 발견됐다는 안타까운 소식이 전해졌습니다([14:17](https://youtu.be/O_mDRjTkVoY?t=857)).

### 12) formal-math (`anthropics/formal-math`) — [14:40](https://youtu.be/O_mDRjTkVoY?t=880)
- **역할**: 이번 주 1위를 차지한 Anthropic 공식 저장소로, 클로드가 풀어낸 수학 난제와 증명 과정을 공개합니다. 10월 계산 복잡도 관련 증명, 11월 P vs NP 관련 수학 문제 증명에 이어, **12월 2일에는 오랜 난제인 불변 부분 공간 문제(Invariant Subspace Problem)의 반례** 를 사람 저자 없이 클로드 단독 명의로 공개했습니다([14:55](https://youtu.be/O_mDRjTkVoY?t=895)).
- **기계 검증의 의미**: 단순히 자연어 논문을 출력한 것이 아니라 형식 증명 언어 **Lean** 으로 증명 코드를 작성해 컴퓨터가 증명의 논리적 오류 유무를 직접 검증할 수 있게 했습니다([15:20](https://youtu.be/O_mDRjTkVoY?t=920)).

---

## 핵심 요약

- **에이전트 개발·UI**: `Chrome DevTools MCP`(브라우저 실조작·응답 모킹)와 `OpenUI`(토큰 절반 수준의 스트리밍 생성형 UI, SwiftUI 지원)가 코딩 에이전트의 관찰과 출력 레이어를 확장하고 있습니다.
- **로컬·팀 AI 비서**: 개인용 로컬 비서는 앤드류 응의 `OpenWorker`, 팀·기업용 권한 격리 셀프호스팅 하네스는 YC의 `qm`, 로컬 문서+화이트보드+MCP 지식베이스는 `AFFiNE`로 역할이 갈립니다.
- **바이브코딩 디자인**: `awesome-design-md`(134개 브랜드 `DESIGN.md`)로 규칙을 잡고, `Stitch Skills`(16개 UI 변환 스킬)와 `diagram-design`(54종 편집급 도표)으로 시각 완성도를 끌어올리는 흐름이 뚜렷합니다.
- **리서치·미디어·검증**: `last30days`(최근 30일 커뮤니티·SNS·뉴스 브리핑), `AutoClip`(로컬 우선 쇼츠 자동 생성, 20원 미만 비용), 그리고 `formal-math`(Lean 기계 검증을 거친 클로드의 수학 난제 증명)가 이번 주 가장 큰 주목을 받았습니다.

---

## 결론

이번 주 GitHub 트렌딩 TOP 12를 관통하는 키워드는 **로컬 제어권(OpenWorker, qm, AFFiNE, AutoClip)** 과 **에이전트 전용 규격화(MCP, OpenUI, DESIGN.md, Lean 형식 증명)** 입니다.

12개를 한꺼번에 설치하기보다는 당장 병목이 큰 지점부터 선택해 보는 편이 실용적입니다. 프론트엔드 디버깅이라면 `Chrome DevTools MCP`, 바이브코딩 UI 품질이라면 `awesome-design-md` + `diagram-design`, 트렌드 조사나 영상 재가공이라면 `last30days`와 `AutoClip`이 가장 적은 설정 비용으로 바로 체감 효과를 낼 수 있습니다.
