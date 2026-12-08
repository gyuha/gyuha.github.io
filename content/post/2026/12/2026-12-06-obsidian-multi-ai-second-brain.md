---
title: "옵시디언 세컨드 브레인: 여러 AI가 같은 회사 기억을 쓰게 만드는 설계"
date: 2026-12-06T00:00:00+09:00
draft: false
categories:
  - Productivity
tags:
  - productivity
  - workflow
  - agents
description: "Art Gourmet의 옵시디언 세컨드 브레인 가이드를 바탕으로 여러 AI가 공유하는 Markdown 작업 기억, 웹 클리핑, LLM 위키 운영법을 정리합니다."
---

AI 창을 새로 열 때마다 회사의 배경과 어제의 결정을 다시 설명하고 있다면, 문제는 모델의 기억력이 아니라 **공유되는 작업 기록이 없는 것**일 수 있습니다. [Art Gourmet의 옵시디언 세컨드 브레인 가이드](https://artgourmet.cloud/guides/obsidian-second-brain)는 Claude·Codex·Gemini가 같은 Obsidian 볼트를 읽고 쓰도록 폴더, 읽기 규칙, 밤 정리 프롬프트를 설계합니다.

이 글은 그 가이드를 그대로 복사하는 대신, 왜 이 구조가 여러 AI를 함께 운영할 때 유용한지, 어디까지 자동화하고 어디서 사람이 검토해야 하는지를 공식 Obsidian 문서와 함께 설명합니다.

<!--more-->

## Sources

- [Art Gourmet: 옵시디언 세컨드 브레인](https://artgourmet.cloud/guides/obsidian-second-brain) — `scrapling-get`으로 본문 추출
- [Obsidian 데이터 저장 방식](https://obsidian.md/help/data-storage) — 공식 문서 확인
- [Obsidian Web Clipper 도움말](https://obsidian.md/help/web-clipper) — 공식 문서 확인
- [Obsidian Web Clipper 소개](https://obsidian.md/clipper) — 공식 제품 페이지 확인
- [Obsidian 가격 정책](https://obsidian.md/pricing) — 공식 정책 확인

## 핵심 전제: 기억을 모델이 아니라 파일에 둔다

Obsidian의 볼트는 로컬 폴더이며, 노트는 Markdown 일반 텍스트 파일로 저장됩니다. 따라서 특정 AI 서비스의 대화 메모리에 종속되지 않고, 파일을 읽을 수 있는 여러 도구가 같은 기록을 참조할 수 있습니다. 공식 문서도 볼트를 “로컬 파일 시스템의 폴더”로 설명하고, 다른 편집기나 파일 관리자로 Markdown을 관리할 수 있다고 안내합니다.

이 구조에서 AI는 장기 기억을 소유하지 않습니다. 대신 다음 세 가지를 반복합니다.

1. 작업 시작 전에 공유 인덱스와 최근 일지를 읽습니다.
2. 작업 중 결정과 결과를 정해진 출력 폴더에 씁니다.
3. 하루가 끝나면 당일 대화와 다음 할 일을 일지로 남깁니다.

```mermaid
flowchart TD
    start[새 AI 작업 시작] --> index[Wiki 인덱스·오답노트 읽기]
    index --> daily[어제의 AI 일지 읽기]
    daily --> inbox[Agent Inbox 확인]
    inbox --> work[작업 수행]
    work --> outbox[완료 보고서·승인 대기 출력]
    outbox --> nightly[밤 정리로 일지 갱신]
    nightly --> next[다음 AI가 같은 기록을 읽음]

    classDef inputTone fill:#c5dcef,stroke:#6d9dc5,color:#333;
    classDef readTone fill:#fde8c0,stroke:#c79c50,color:#333;
    classDef workTone fill:#c0ecd3,stroke:#6fa884,color:#333;
    classDef outputTone fill:#e0c8ef,stroke:#9871b7,color:#333;
    class start,next inputTone;
    class index,daily,inbox readTone;
    class work workTone;
    class outbox,nightly outputTone;
```

## 폴더는 “읽기 순서와 쓰기 권한”을 표현한다

가이드가 제안하는 뼈대는 AI가 읽어도 되는 정보와 사람이 보관하는 정보를 분리합니다.

```text
볼트/
├─ 00_읽는법.md
├─ 1_System_Brain/<AI이름>_Daily/YYYY/MM/
├─ 2_Human_Story/<AI이름>_Daily/YYYY/MM/
├─ 02_Tasks/Agent_Inbox/
├─ 03_Outputs/Agent_Outbox/
├─ 03_Outputs/Pending_Approval/
├─ Wiki/team_memory/
├─ Skills/
└─ Private/
```

- `1_System_Brain/`: 목표, 결정 이유, 결과, 남은 일을 짧게 기록합니다.
- `2_Human_Story/`: 대화 흐름을 보존하는 기록입니다. 읽기는 사람의 요청이 있을 때만 허용합니다.
- `Agent_Inbox/`: 다른 AI나 사람이 맡긴 작업입니다.
- `Agent_Outbox/`: AI가 끝낸 작업의 보고서입니다.
- `Pending_Approval/`: 사람의 확인 없이는 진행하면 안 되는 산출물입니다.
- `Wiki/`: 여러 원본 노트에서 합성한 주제별 지식입니다.
- `Private/`: AI가 열거나 쓰지 않도록 명시한 공간입니다.

```mermaid
flowchart TD
    human[사람] --> inbox[Agent Inbox]
    ai[AI 도구들] --> brain[System Brain 일지]
    ai --> out[Agent Outbox]
    ai --> pending[Pending Approval]
    human --> pending
    clips[웹 클리핑·원본 노트] --> wiki[Wiki 주제 페이지]
    private[Private] -. 읽기 금지 .-> ai

    classDef humanTone fill:#c5dcef,stroke:#6d9dc5,color:#333;
    classDef aiTone fill:#c0ecd3,stroke:#6fa884,color:#333;
    classDef approvalTone fill:#fde8c0,stroke:#c79c50,color:#333;
    classDef sourceTone fill:#e0c8ef,stroke:#9871b7,color:#333;
    class human humanTone;
    class ai,brain,out aiTone;
    class inbox,pending,private approvalTone;
    class clips,wiki sourceTone;
```

핵심은 폴더 이름보다 **읽기 규칙**입니다. 볼트 루트의 `00_읽는법.md`에는 “작업 전에 인덱스·오답노트·어제 일지·Inbox를 읽는다”, “Private와 Human Story는 열지 않는다”, “모르는 내용은 지어내지 않는다”를 적습니다. Claude Code용 `CLAUDE.md`, Codex용 `AGENTS.md`, Gemini용 규칙 파일에는 이 읽기 순서를 한 줄로 연결할 수 있습니다.

## 밤 정리는 자동 기억이 아니라 명시적 기록이다

가이드의 밤 정리 프롬프트는 당일 대화에서 다음 내용을 추출하도록 요구합니다.

- 오늘의 목표와 결정, 결정한 이유
- 실행 결과와 만든 파일
- 문제와 해결 방법
- 배운 점과 남은 일
- 다음에 바로 할 하나의 작업

대화 원문을 보존하는 `Human_Story`와 요약된 시스템 일지를 분리하는 점이 중요합니다. 요약은 다음 작업에 유용하지만, 조건이나 발화자를 잃을 수 있기 때문입니다. API 키·토큰·비밀번호·쿠키는 원문을 저장할 때도 가림 처리해야 합니다.

```mermaid
sequenceDiagram
    participant U as 사용자
    participant A as 오늘의 AI
    participant V as Obsidian 볼트
    U->>A: 작업 요청
    A->>V: 결과·결정·출력 파일 기록
    U->>A: 밤 정리 요청
    A->>V: System Brain 일지 작성
    A->>V: Human Story 원문 기록
    V-->>A: 다음 날 최근 기록 제공
```

예약 작업으로 새 AI 창을 열어 밤 정리를 시도하면 그 창에는 오늘의 대화가 없을 수 있습니다. 따라서 대화가 살아 있는 창에서 정리 프롬프트를 실행하거나, 별도의 로컬 대화 로그 수집기를 구축해야 합니다.

## Web Clipper는 수집 계층이다

Obsidian Web Clipper는 브라우저에서 페이지와 하이라이트를 볼트에 저장하는 무료 확장입니다. 공식 문서에 따르면 클리핑한 콘텐츠는 로컬 볼트에 저장되고, 내구성 있는 Markdown 파일로 남습니다. 템플릿으로 제목·URL·날짜·태그를 자동으로 넣을 수 있어, 이후 AI가 원문을 추적하기 쉽습니다.

가이드의 흐름은 다음과 같습니다.

1. 공식 브라우저 확장을 설치합니다.
2. Web Clipper 설정에서 정확한 볼트 이름과 `Clippings/` 저장 폴더를 지정합니다.
3. 기사에서 클리퍼를 실행하고 미리보기를 확인한 뒤 저장합니다.
4. 저장된 노트의 원문 URL과 날짜를 확인합니다.

```mermaid
flowchart TD
    page[읽은 웹 페이지] --> clipper[Obsidian Web Clipper]
    clipper --> template[템플릿: 제목·URL·날짜·태그]
    template --> clipping[Clippings/ 원본 Markdown]
    clipping --> review[사람의 빠른 확인]
    review --> wiki[LLM 위키 합성]

    classDef sourceTone fill:#c5dcef,stroke:#6d9dc5,color:#333;
    classDef toolTone fill:#fde8c0,stroke:#c79c50,color:#333;
    classDef fileTone fill:#c0ecd3,stroke:#6fa884,color:#333;
    classDef outputTone fill:#e0c8ef,stroke:#9871b7,color:#333;
    class page sourceTone;
    class clipper,template toolTone;
    class clipping,review fileTone;
    class wiki outputTone;
```

원문 URL을 남기는 이유는 AI 요약의 정확도를 검토하기 위해서입니다. 공식 Web Clipper도 하이라이트, 템플릿, Markdown 저장을 지원하지만, 저장된 내용이 자동으로 사실 검증되는 것은 아닙니다.

## 폴더 정리와 LLM 위키는 다르다

폴더 정리는 노트를 어디에 둘지 결정할 뿐입니다. 반면 LLM 위키는 여러 원본을 읽어 하나의 주제 페이지로 합칩니다. 가이드는 `Wiki/CLAUDE.md`에 다음 규칙을 두도록 제안합니다.

- 한 주제는 한 페이지로 유지합니다.
- 새 페이지를 만들기 전에 목차에서 기존 페이지를 찾습니다.
- 출처 없는 문장을 쓰지 않고 원본 링크를 남깁니다.
- 숫자에는 측정 조건과 기간을 함께 적습니다.
- 자료가 충돌하면 한쪽을 덮지 말고 `엇갈림`으로 함께 기록합니다.
- `Clippings/` 원본은 수정하지 않습니다.

```mermaid
flowchart TD
    originals[Clippings·메모·일지] --> extract[주장·숫자·조건 추출]
    extract --> compare[출처·발화자·날짜 비교]
    compare --> conflict{서로 충돌하는가?}
    conflict -->|아니오| page[주제별 Wiki 페이지]
    conflict -->|예| caveat[엇갈림·불확실성 기록]
    caveat --> page
    page --> index[Wiki 목차·링크 갱신]
    originals -. 원본 보존 .-> archive[읽기 전용 원본]

    classDef sourceTone fill:#c5dcef,stroke:#6d9dc5,color:#333;
    classDef processTone fill:#c0ecd3,stroke:#6fa884,color:#333;
    classDef decisionTone fill:#fde8c0,stroke:#c79c50,color:#333;
    classDef outputTone fill:#e0c8ef,stroke:#9871b7,color:#333;
    class originals,archive sourceTone;
    class extract,compare processTone;
    class conflict,caveat decisionTone;
    class page,index outputTone;
```

가이드가 지적하는 대표적인 실패는 문장에서 조건이 빠지는 경우입니다. “시장이 낙관적일 때 다시 팔 계획이지만 지금은 아니다”가 “다시 팔 계획”으로만 요약되면 현재 매도 의사처럼 읽힐 수 있습니다. 또 기자의 해석을 원저자의 주장으로 바꾸는 오류도 생깁니다. 그러므로 위키에 넣은 뒤에는 원문과 문장 단위로 대조하는 검수 단계가 필요합니다.

## 그래프와 프라이버시는 운영 문제다

그래프를 검정·골드로 꾸미는 CSS와 JSON 설정은 시각적 탐색을 돕지만, 지식 관리의 본질은 아닙니다. `.obsidian` 폴더를 수정하기 전에는 백업하고, 설정 파일을 적용한 뒤 Obsidian 앱이 다시 덮어쓰지 않도록 앱 재로드 순서를 지켜야 합니다.

더 중요한 것은 공유 범위입니다. Obsidian은 기본적으로 데이터를 로컬에 저장하지만, Sync나 Publish를 사용하면 별도의 서비스 경계가 생깁니다. 회사의 비밀, 개인정보, 고객 자료를 AI가 읽는 볼트에 섞지 말고 `Private/`를 실제 접근 통제와 함께 운영해야 합니다. 폴더 이름만으로 권한이 차단되는 것은 아니므로, 각 AI 도구의 파일 접근 권한도 별도로 제한해야 합니다.

## 비용과 로컬 모델의 현실적인 선택

Obsidian 공식 가격 정책은 앱을 개인·상업·비영리 용도로 무료로 사용할 수 있다고 안내하며, Sync와 Publish는 선택형 유료 서비스입니다. Web Clipper도 무료이고 로컬 Markdown을 사용합니다.

LLM 위키 작성은 별도의 모델 비용이 발생합니다. 가이드는 로컬 모델로 기사 한 편을 요약하는 실험도 소개하지만, 속도와 누락 유형은 모델·하드웨어에 따라 달라집니다. 로컬 모델은 자료가 컴퓨터 밖으로 나가지 않는 장점이 있고, 클라우드 모델은 긴 문맥과 품질에서 유리할 수 있습니다. 어느 쪽이든 원문 대조를 생략하면 안 됩니다.

## 핵심 요약

- Obsidian의 강점은 특정 AI의 메모리가 아니라, 여러 도구가 읽을 수 있는 로컬 Markdown 파일입니다.
- `System Brain`, `Human Story`, `Inbox`, `Outbox`, `Pending Approval`, `Wiki`, `Private`를 역할별로 나누면 읽기·쓰기 경계가 선명해집니다.
- 밤 정리는 현재 대화가 있는 창에서 명시적으로 실행해야 하며, API 키와 개인정보는 가림 처리해야 합니다.
- Web Clipper는 원문 URL과 날짜를 포함한 Markdown 수집 계층으로 사용합니다.
- LLM 위키는 원본을 덮어쓰지 않고 출처·조건·발화자·충돌을 보존해야 합니다.
- 그래프 꾸미기보다 파일 접근 권한, 원본 보존, 사람 승인 절차가 더 중요합니다.

## 결론

세컨드 브레인은 “AI가 모든 것을 기억하는 마법”이 아니라, **다음 작업자가 읽을 수 있는 기록을 매일 남기는 운영 시스템**입니다. Obsidian은 그 기록을 평범한 Markdown 파일로 보관하고, Web Clipper는 자료를 모으고, LLM 위키는 흩어진 자료를 주제별로 연결합니다.

가장 안전한 시작은 작은 볼트 하나와 한 명의 AI부터입니다. 읽기 규칙을 정하고, 원본과 요약을 분리하고, 사람이 승인해야 하는 폴더를 만든 뒤, 여러 AI를 차례로 연결하세요. 그렇게 해야 세컨드 브레인이 지식 창고가 아니라 재현 가능한 회사 작업 기억으로 작동합니다.
