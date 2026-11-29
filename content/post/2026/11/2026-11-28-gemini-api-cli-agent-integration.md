---
title: "gemini-api-cli: Claude Code와 Codex 안에서 Gemini를 호출하는 방법"
date: 2026-11-28T00:00:00+09:00
draft: false
categories:
  - Developer Tools
tags:
  - gemini
  - claude-code
  - agents
description: "Google의 실험적 gemini-api CLI를 기존 코딩 에이전트에 연결해 텍스트·이미지·음성·영상·파일 분석과 관리형 에이전트를 셸 명령으로 사용하는 방법을 정리합니다."
---

AI 코딩 도구를 바꿀 때 가장 큰 비용은 모델 자체보다 작업 흐름을 다시 익히는 일입니다. Threads에서 소개된 Google의 **gemini-api-cli** 는 Claude Code, Codex, Antigravity, Cursor 같은 에이전트를 그대로 사용하면서 필요한 순간에 Gemini API를 호출하는 셸 도구입니다. 즉 에이전트를 교체하는 제품이 아니라, 현재 에이전트가 Gemini의 모델과 미디어 기능을 사용할 수 있도록 연결하는 얇은 실행 계층입니다.

<!--more-->

## Sources

- 원문 Threads: [Gemini API CLI 소개](https://www.threads.com/share/BAR97E3mzn)
- Google 공식 저장소: [google-gemini/gemini-api-cli](https://github.com/google-gemini/gemini-api-cli)
- Gemini API 공식 문서: [ai.google.dev/gemini-api/docs](https://ai.google.dev/gemini-api/docs)

원문 Threads 공개 미리보기를 Jina Reader로 추출했습니다(`jina-reader`, Threads 직접 요청은 CAPTCHA 챌린지). 설치 명령·지원 에이전트·명령 체계·API 키 처리·베타 상태는 Google 공식 저장소 README를 기준으로 확인했습니다.

## 에이전트를 바꾸지 않고 모델을 추가하는 구조

원문은 “Gemini 하나를 쓰겠다고 도구를 갈아타지 않아도 된다”는 점을 강조합니다. 공식 저장소도 `gemini-api`를 Codex·Claude Code·Antigravity·OpenClaw·Hermes 등 셸을 실행할 수 있는 에이전트에 연결하는 CLI로 설명합니다. 에이전트가 계획과 파일 수정을 담당하고, Gemini는 텍스트·미디어 생성이나 별도 분석이 필요한 단계에서 호출됩니다. [원문 Threads](https://www.threads.com/share/BAR97E3mzn) · [공식 저장소 개요](https://github.com/google-gemini/gemini-api-cli#gemini-api-cli-gemini-api)

이 구조에서 중요한 것은 “모델을 한 화면에서 번갈아 선택한다”가 아니라 **프로세스 간 계약을 셸 명령과 파일 경로로 고정한다**는 점입니다. Gemini가 만든 이미지나 음성은 프로젝트의 파일로 저장되고, 호스트 에이전트는 반환된 경로를 다음 작업의 입력으로 사용합니다.

```mermaid
flowchart TD
    A[사용자 작업 요청] --> B[호스트 에이전트<br>Claude Code·Codex·Cursor]
    B --> C[계획·코드 수정·검증]
    B --> D[gemini-api 셸 호출]
    D --> E[Gemini 텍스트·멀티모달 모델]
    D --> F[이미지·음성·영상 생성]
    D --> G[파일 분석·관리형 에이전트]
    E --> H[텍스트·JSON 반환]
    F --> I[프로젝트 파일 경로 반환]
    G --> J[interaction ID·분석 결과 반환]
    H --> B
    I --> B
    J --> B
    classDef agentTone fill:#c5dcef,stroke:#6d9dc4,color:#333;
    classDef cliTone fill:#fde8c0,stroke:#c49a3a,color:#333;
    classDef modelTone fill:#e0c8ef,stroke:#9475ad,color:#333;
    classDef resultTone fill:#c0ecd3,stroke:#6ca67d,color:#333;
    class A,B,C agentTone;
    class D cliTone;
    class E,F,G modelTone;
    class H,I,J resultTone;
```

## 설치와 API 키 설정

Google 공식 저장소는 macOS·Linux에서 설치 스크립트를, Windows PowerShell에서 설치 스크립트를 제공합니다. Go가 설치되어 있다면 `go install`로 최신 릴리스 바이너리를 받을 수도 있습니다. [공식 설치 안내](https://github.com/google-gemini/gemini-api-cli#installation)

```bash
# macOS / Linux
curl -fsSL https://raw.githubusercontent.com/google-gemini/gemini-api-cli/main/scripts/install.sh | bash

# Go로 설치
go install github.com/google-gemini/gemini-api-cli/cmd/gemini-api@latest
```

API 키는 Google AI Studio에서 발급하고 `GEMINI_API_KEY` 환경 변수로 전달하거나, `gemini-api configure --api-key`로 macOS Keychain·Linux Secret Service·Windows Credential Manager 또는 설정 파일에 저장할 수 있습니다. 키가 실제로 전송되는지 확인하기 전에 `--dry-run`을 사용하면 네트워크 요청 없이 입력과 요청 본문을 검증할 수 있습니다. [공식 Quick Start](https://github.com/google-gemini/gemini-api-cli#quick-start)

```mermaid
flowchart TD
    A[Google AI Studio API 키] --> B{자격 증명 저장 방식}
    B -->|환경 변수| C[GEMINI_API_KEY]
    B -->|로컬 설정| D[gemini-api configure]
    C --> E[gemini-api whoami]
    D --> E
    E --> F[gemini-api generate --dry-run]
    F --> G{입력·요청 검증}
    G -->|통과| H[실제 API 호출]
    G -->|실패| I[모델·프롬프트·권한 수정]
    I --> F
    classDef keyTone fill:#c5dcef,stroke:#6d9dc4,color:#333;
    classDef configTone fill:#fde8c0,stroke:#c49a3a,color:#333;
    classDef checkTone fill:#e0c8ef,stroke:#9475ad,color:#333;
    classDef doneTone fill:#c0ecd3,stroke:#6ca67d,color:#333;
    class A,B,C,D keyTone;
    class E,F,G checkTone;
    class H doneTone;
    class I configTone;
```

## 기존 에이전트에 스킬 설치하기

`gemini-api` 바이너리에는 에이전트가 명령을 발견할 수 있도록 하는 스킬 설치 기능이 포함되어 있습니다. `gemini-api install-skill`은 프로젝트 또는 전역 범위에 설치할 에이전트를 선택하게 하고, 스크립트에서는 `--agent claude-code --global`처럼 대화형 질문 없이 지정할 수 있습니다. [공식 스킬 설치 안내](https://github.com/google-gemini/gemini-api-cli#quick-start)

```bash
# Claude Code에 전역 설치
gemini-api install-skill --agent claude-code --global

# Codex와 Cursor에 현재 프로젝트 범위로 설치하는 예
gemini-api install-skill --agent codex --agent cursor

# 실제 변경 없이 설치 계획만 확인
gemini-api install-skill --agent claude-code --dry-run
```

스킬이 자동으로 로드되지 않는 에이전트라면 `AGENTS.md`, `CLAUDE.md`, `.cursorrules` 또는 도구 설정에 셸에서 `gemini-api`를 사용할 수 있다는 지침을 추가할 수 있습니다. 중요한 원칙은 에이전트가 먼저 `--help`, `--usage`, `--schema`를 확인하고, 호출 전 `--dry-run`으로 검증하며, 미디어 파일 경로와 관리형 작업의 interaction ID를 후속 단계에 전달하는 것입니다.

## 명령 체계: 텍스트를 넘어 미디어와 관리형 에이전트까지

공식 명령 개요에 따르면 `generate`는 텍스트·멀티모달 생성, `image`는 이미지 생성·편집, `tts`는 단일·다중 화자 음성, `music`은 음악, `video`는 영상 생성·편집을 담당합니다. `analyze`는 PDF·이미지·오디오·비디오·CSV·YouTube URL을 분석하고, `transcribe`는 미디어를 Markdown·텍스트·JSON·SRT로 변환합니다. [공식 명령 개요](https://github.com/google-gemini/gemini-api-cli#command-overview)

```mermaid
flowchart TD
    A[gemini-api] --> B[generate]
    A --> C[image]
    A --> D[tts]
    A --> E[music·video]
    A --> F[analyze·transcribe]
    A --> G[agent]
    A --> H[files·models·configure]
    B --> I[텍스트·JSON]
    C --> J[로컬 이미지 파일]
    D --> K[WAV 음성 파일]
    E --> L[음악·영상 파일]
    F --> M[분석·자막]
    G --> N[interaction ID]
    H --> O[자격 증명·파일·모델 관리]
    classDef cliTone fill:#c5dcef,stroke:#6d9dc4,color:#333;
    classDef commandTone fill:#fde8c0,stroke:#c49a3a,color:#333;
    classDef outputTone fill:#c0ecd3,stroke:#6ca67d,color:#333;
    class A cliTone;
    class B,C,D,E,F,G,H commandTone;
    class I,J,K,L,M,N,O outputTone;
```

예를 들어 Claude Code가 랜딩 페이지를 만드는 동안 `gemini-api image`로 마스코트를 생성하고, `gemini-api tts`로 환영 음성을 만들며, `gemini-api analyze`로 PDF 기획서를 읽게 할 수 있습니다. 공식 README의 예시는 미디어 명령이 파일을 로컬에 저장하고 stdout에 경로만 출력하도록 구성되어 있어, 에이전트가 다음 도구 호출에서 그 경로를 안정적으로 사용할 수 있습니다. [공식 워크플로 예시](https://github.com/google-gemini/gemini-api-cli#agent-workflows)

```bash
# 이미지 파일 생성
gemini-api image "개발자 도구용 친근한 로봇 마스코트" --out ./assets/

# 기존 이미지 편집
gemini-api image "겨울 목도리와 눈 내리는 배경 추가" \
  --input ./assets/mascot.jpg --out ./assets/mascot-winter.jpg

# 다중 화자 음성
gemini-api tts "Alice: 안녕하세요! Bob: 시작해 볼까요?" \
  --multi-speaker "Alice=Kore,Bob=Puck" --out ./assets/dialogue.wav
```

## 파일 분석과 대용량 입력

`analyze`는 여러 이미지를 동시에 입력해 전후 디자인 차이를 요약하거나, PDF에서 구현 우선순위를 찾는 데 사용할 수 있습니다. 큰 미디어는 먼저 `files upload --wait`로 업로드하고 반환된 `files/<id>` URI를 재사용하는 방식이 권장됩니다. 공식 README는 원시 파일 약 14MB 또는 base64 약 20MB를 넘는 경우 이 업로드 흐름을 사용하라고 안내합니다. [공식 파일 처리 안내](https://github.com/google-gemini/gemini-api-cli#agent-workflows)

파일 API의 보존 기간과 프로젝트 정책도 확인해야 합니다. 업로드된 파일이 로컬 파일과 같다고 생각하면 안 되며, 민감한 문서·고객 데이터는 조직의 데이터 처리 정책과 Google API 조건을 먼저 검토해야 합니다.

## 장시간 작업은 interaction ID로 이어가기

관리형 에이전트 작업은 `gemini-api agent run --background`로 시작하면 즉시 interaction ID를 받을 수 있습니다. 이후 `agent status`로 상태를 조회하고, 완료되면 결과를 호스트 에이전트의 작업 흐름에 합칩니다. 이 방식은 긴 연구나 별도 코딩 작업을 현재 터미널을 막지 않고 실행할 때 유용합니다. [공식 관리형 에이전트 예시](https://github.com/google-gemini/gemini-api-cli#launch-and-poll-a-background-managed-agent)

```mermaid
sequenceDiagram
    participant H as 호스트 에이전트
    participant C as gemini-api
    participant M as Gemini 관리형 에이전트
    H->>C: agent run --background
    C->>M: 장시간 작업 시작
    M-->>C: interaction ID
    C-->>H: ID 즉시 반환
    loop 상태 확인
        H->>C: agent status ID
        C->>M: 진행 상태 조회
        M-->>C: 이벤트·결과
        C-->>H: 구조화된 상태
    end
    H->>C: 완료 결과 수집
    C-->>H: 보고서·파일·다음 작업 입력
```

CLI는 로컬 대화 상태를 저장하지 않고, 서버 측 interaction과 업로드 파일이 자체 보존 정책을 따릅니다. 따라서 프로젝트 문서나 CI 로그에는 API 키 대신 interaction ID, 모델 이름, 요청 시각, 결과 파일의 해시만 남기는 것이 안전합니다.

## 자동화에서 지켜야 할 안전 규칙

공식 저장소는 `gemini-api`를 베타 상태로 표시하며, 릴리스 사이에 호환성이 바뀔 수 있으므로 CI와 자동화에서는 특정 릴리스 버전을 고정하라고 권장합니다. 또한 API 키는 저장소나 프롬프트에 직접 적지 말고 환경 변수·OS 키체인·CI 시크릿으로 주입해야 합니다. [공식 베타 고지](https://github.com/google-gemini/gemini-api-cli#status-feedback-and-contributions)

에이전트가 셸을 통해 파일을 생성·분석하므로 `--dry-run`, `--output-format json`, `--jq`를 사용해 입력과 반환 형식을 제한하고, 출력 경로를 프로젝트 디렉터리 아래로 고정하는 것이 좋습니다. 미디어 생성 결과와 업로드 파일은 저작권·개인정보·보존 기간을 별도로 확인해야 합니다.

```mermaid
flowchart TD
    A[자동화 작업 정의] --> B[모델·명령 고정]
    B --> C[API 키를 시크릿으로 주입]
    C --> D[--dry-run 입력 검증]
    D --> E[--output-format json 구조화]
    E --> F[출력 경로·파일 형식 검사]
    F --> G[저작권·개인정보 검토]
    G --> H[CI·에이전트 작업 실행]
    H --> I[interaction ID·파일 해시 기록]
    classDef planTone fill:#c5dcef,stroke:#6d9dc4,color:#333;
    classDef securityTone fill:#ffc8c4,stroke:#b86f6b,color:#333;
    classDef validateTone fill:#fde8c0,stroke:#c49a3a,color:#333;
    classDef doneTone fill:#c0ecd3,stroke:#6ca67d,color:#333;
    class A,B planTone;
    class C,G securityTone;
    class D,E,F validateTone;
    class H,I doneTone;
```

## 핵심 요약

- `gemini-api-cli`는 Claude Code·Codex·Cursor·Antigravity 같은 기존 에이전트에 Gemini API 기능을 추가하는 실험적 CLI입니다.
- 설치 후 `GEMINI_API_KEY` 또는 OS 키체인으로 인증하고, `gemini-api install-skill`로 에이전트가 명령을 발견하게 할 수 있습니다.
- `generate`, `image`, `tts`, `music`, `video`, `analyze`, `transcribe`로 텍스트·미디어·파일 작업을 셸에서 호출합니다.
- 미디어 명령은 로컬 파일 경로를 반환하고, 장시간 관리형 에이전트는 interaction ID로 상태를 추적합니다.
- `--dry-run`, `--schema`, `--usage`, 구조화된 JSON 출력을 사용하면 에이전트 자동화의 불확실성을 줄일 수 있습니다.
- 베타 CLI이므로 릴리스를 고정하고 API 키·업로드 파일·생성물의 보안과 권리를 별도로 관리해야 합니다.

## 결론

gemini-api-cli의 가치는 “또 하나의 코딩 에이전트”가 아니라 **지금 쓰는 에이전트에 Gemini를 셸 도구로 추가하는 조합성**에 있습니다. Claude Code가 코드와 검증을 맡고 Gemini가 이미지·음성·문서 분석을 맡는 식으로 역할을 나누면, 하나의 앱 안에서 모든 모델을 바꾸는 것보다 작업 흐름을 덜 흔들면서 기능을 확장할 수 있습니다. 다만 실험적 CLI와 API 과금·보존 정책을 고려해, 먼저 `--dry-run`과 작은 샘플 파일로 파이프라인을 검증한 뒤 팀 자동화에 도입하는 것이 안전합니다.
