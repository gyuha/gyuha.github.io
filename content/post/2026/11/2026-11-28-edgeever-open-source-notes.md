---
title: "EdgeEver: Cloudflare 무료 한도로 만드는 AI 네이티브 오픈소스 노트앱"
date: 2026-11-28T00:00:00+09:00
draft: false
categories:
  - Productivity
tags:
  - ai
  - mcp
  - agents
description: "EdgeEver의 Cloudflare·Docker 배포 구조, 멀티플랫폼 동기화, 웹 클리퍼, BYOK AI, MCP·ACP 에이전트 연동을 공식 저장소 기준으로 정리합니다."
---

Obsidian Sync나 Evernote의 동기화·AI 부가 요금이 부담스럽다면, **EdgeEver** 는 다른 선택지를 제시합니다. AGPL-3.0 오픈소스 노트앱을 Cloudflare 또는 Docker에 직접 배포해 노트와 첨부파일을 관리하고, AI 모델과 에이전트를 내 작업 공간에 연결하는 방식입니다.

<!--more-->

## Sources

- [Threads 원문: think.5x의 EdgeEver 소개](https://www.threads.com/share/BAPXpRClsb) (추출 방법: `scrapling-fetch`)
- [EdgeEver 공식 GitHub 저장소](https://github.com/tianma-if/edgeever) (추출 방법: `scrapling-get`)
- [Cloudflare R2 무료 요금제](https://developers.cloudflare.com/r2/pricing/)
- [EdgeEver Cloudflare 배포 가이드](https://github.com/tianma-if/edgeever/blob/main/docs/deploy-cloudflare-button.md)
- [EdgeEver MCP 가이드](https://github.com/tianma-if/edgeever/blob/main/docs/mcp-guide.md)

## EdgeEver가 해결하려는 문제

Threads 원문은 EdgeEver를 “Obsidian Sync와 Evernote의 유료 플랜을 대체할 수 있는 노트 서버”로 소개합니다. 공식 README도 이를 AI 네이티브 노트·지식 베이스이자 Evernote/Obsidian 대안으로 설명하지만, **무료** 는 서비스 사업자의 무조건적인 보장이 아니라 사용자가 자신의 Cloudflare 무료 쿼터나 Docker 호스트를 이용한다는 뜻으로 이해해야 합니다.

```mermaid
flowchart TD
    user["사용자"] --> clients["Web·Desktop·Mobile 클라이언트"]
    clients --> sync["EdgeEver API·증분 동기화"]
    sync --> cf["Cloudflare Workers·D1·R2"]
    sync --> docker["Docker·SQLite·로컬 파일 또는 S3"]
    cf --> free["사용량·무료 쿼터를 직접 관리"]
    docker --> host["VPS·NAS·홈 서버를 직접 관리"]
    classDef actor fill:#c5dcef,stroke:#6b9ac4,color:#333
    classDef process fill:#c0ecd3,stroke:#6aaa84,color:#333
    classDef infra fill:#fde8c0,stroke:#c99b42,color:#333
    classDef caution fill:#ffc8c4,stroke:#c76b65,color:#333
    class user actor
    class clients,sync process
    class cf,docker infra
    class free,host caution
```

## Cloudflare 무료 배포와 Docker 배포

공식 저장소는 Cloudflare를 “서버를 별도로 구매하거나 VPS를 유지하지 않는” 권장 경로로 제시합니다. 배포에는 D1 데이터베이스와 R2 버킷이 사용되며, README는 짧은 노트 약 15만 개와 이미지 약 5만 장을 Cloudflare 무료 한도 안에서 운영할 수 있다고 설명합니다. 이 수치는 계정·지역·요금제·실제 요청량에 따라 달라질 수 있으므로 **보장된 저장 한도** 로 받아들이면 안 됩니다.

R2는 무료 저장 allowance가 있더라도 활성화 과정에서 결제수단 등록이 필요하다고 안내되어 있습니다. 따라서 “구독료 0원”이라는 표현과 “결제수단이 전혀 필요 없음”은 같은 말이 아닙니다.

```mermaid
flowchart TD
    fork["GitHub 저장소 Fork"] --> resources["D1 edgeever 생성<br/>R2 edgeever-resources 생성"]
    resources --> worker["Cloudflare Worker 생성"]
    worker --> secret["관리자 시크릿 설정"]
    secret --> action["GitHub Actions 배포 실행"]
    action --> health["/api/health·로그인 검증"]
    health --> ready["운영 시작"]
    classDef inputTone fill:#c5dcef,stroke:#6b9ac4,color:#333
    classDef setupTone fill:#fde8c0,stroke:#c99b42,color:#333
    classDef verifyTone fill:#c0ecd3,stroke:#6aaa84,color:#333
    class fork inputTone
    class resources,worker,secret,action setupTone
    class health,ready verifyTone
```

VPS·NAS·홈 서버를 선호한다면 같은 애플리케이션을 Docker로 실행할 수 있습니다. README에 따르면 Docker 경로는 프런트엔드, API, 인증, MCP, 마이그레이션을 Cloudflare 경로와 공유하고, SQLite와 로컬 파일 또는 S3 호환 첨부 저장소를 사용합니다. `amd64`와 `arm64`도 지원하므로 서버 아키텍처를 먼저 확인하는 것이 좋습니다.

## 여섯 가지 클라이언트와 웹 클리퍼

공식 저장소는 Web, macOS, Windows, Linux 프리뷰, iOS, Android 클라이언트를 나열합니다. iOS 앱은 중국 본토 밖의 Apple ID가 필요하다는 제한도 README에 명시되어 있습니다.

웹 클리퍼는 Chrome·Edge·Firefox 확장으로 제공되며, X·Threads·Reddit·YouTube 등 20개가 넘는 플랫폼의 본문을 Markdown으로 가져오는 구조입니다. 이 기능은 링크만 저장하는 북마크가 아니라, 원문을 노트 데이터로 변환해 검색·AI 처리·내보내기에 활용하려는 접근입니다.

```mermaid
flowchart TD
    page["웹 페이지·소셜 게시물·영상"] --> clip["EdgeEver Web Clipper"]
    clip --> markdown["본문·메타데이터를 Markdown으로 추출"]
    markdown --> note["노트·첨부·태그로 저장"]
    note --> sync["증분 동기화"]
    sync --> devices["Web / macOS / Windows / Linux / iOS / Android"]
    classDef sourceTone fill:#c5dcef,stroke:#6b9ac4,color:#333
    classDef transformTone fill:#fde8c0,stroke:#c99b42,color:#333
    classDef storeTone fill:#c0ecd3,stroke:#6aaa84,color:#333
    class page sourceTone
    class clip,markdown transformTone
    class note,sync,devices storeTone
```

Evernote, Obsidian, Notion, SiYuan, flomo, Joplin과 일반 Markdown 파일·폴더를 가져오는 경로도 README에 포함되어 있습니다. 다만 실제 마이그레이션 품질은 원본 앱의 첨부파일·권한·서식에 따라 달라지므로, 전체 가져오기 전에 복사본과 소수의 샘플로 검증해야 합니다.

## BYOK AI와 풍부한 노트 형식

EdgeEver의 AI 기능은 특정 모델 구독에 고정되지 않습니다. 공식 README는 OpenAI, Anthropic, Gemini, 사용자 지정 엔드포인트를 직접 연결하는 BYOK(Bring Your Own Key) 방식을 설명합니다. 요약·교정·번역·장문 이어쓰기뿐 아니라 대화형 테이블, 마인드맵, Mermaid 플로차트·시퀀스·아키텍처 다이어그램, 인포그래픽 생성을 지원한다고 명시합니다.

이 구조의 장점은 노트앱의 UI와 모델 비용을 분리할 수 있다는 점입니다. 반대로 API 키가 사용자의 계정에서 과금되므로, 모델별 한도·로그 보존·키 노출 경로를 직접 관리해야 합니다.

```mermaid
flowchart TD
    prompt["노트 안의 자연어 요청"] --> assistant["EdgeEver AI Assistant"]
    assistant --> provider{ "BYOK 제공자" }
    provider --> openai["OpenAI"]
    provider --> anthropic["Anthropic"]
    provider --> gemini["Gemini"]
    provider --> custom["호환 사용자 엔드포인트"]
    openai --> artifact["요약·번역·표·다이어그램·장문"]
    anthropic --> artifact
    gemini --> artifact
    custom --> artifact
    classDef inputKind fill:#c5dcef,stroke:#6b9ac4,color:#333
    classDef decisionKind fill:#fde8c0,stroke:#c99b42,color:#333
    classDef providerKind fill:#e0c8ef,stroke:#956eb0,color:#333
    classDef outputKind fill:#c0ecd3,stroke:#6aaa84,color:#333
    class prompt,assistant inputKind
    class provider decisionKind
    class openai,anthropic,gemini,custom providerKind
    class artifact outputKind
```

## MCP·ACP로 에이전트와 노트 연결하기

EdgeEver는 Remote MCP를 통해 Claude Code, Codex, Antigravity 같은 에이전트가 노트와 첨부파일을 다루도록 합니다. 저장소 설명에 따르면 API/MCP 토큰을 만들 때 전체 작업 공간 또는 노트북별 읽기·쓰기 권한을 선택할 수 있고, 에이전트는 노트 CRUD뿐 아니라 계층·태그·첨부파일·개정 이력·템플릿까지 관리할 수 있습니다.

데스크톱 ACP는 로컬 에이전트를 앱 안에서 구동하는 연결점입니다. 이때 “업무 노트북은 읽기·쓰기 허용, 개인 노트북은 읽기만 허용”처럼 권한을 분리하면 에이전트가 필요한 맥락만 사용하도록 제한할 수 있습니다.

```mermaid
sequenceDiagram
    participant U as 사용자
    participant A as Codex·Claude Code
    participant M as EdgeEver Remote MCP
    participant N as 노트북 권한 경계
    participant D as 노트·첨부 데이터
    U->>A: 작업 요청
    A->>M: 토큰과 도구 호출
    M->>N: 노트북별 권한 검사
    alt 권한 허용
        N->>D: 읽기·쓰기 수행
        D-->>M: 결과 반환
        M-->>A: 구조화된 결과
        A-->>U: 작업 완료 보고
    else 권한 거부
        N-->>M: 거부
        M-->>A: 오류와 필요한 권한 안내
    end
    classDef actorTone fill:#c5dcef,stroke:#6b9ac4,color:#333
    classDef serviceTone fill:#e0c8ef,stroke:#956eb0,color:#333
    classDef guardTone fill:#ffc8c4,stroke:#c76b65,color:#333
    classDef dataTone fill:#c0ecd3,stroke:#6aaa84,color:#333
```

## 데이터·보안·운영에서 확인할 것

1. **API 키와 MCP 토큰**: BYOK 키와 MCP 토큰은 브라우저·환경변수·배포 시크릿에 평문으로 남기지 말고, 최소 권한과 회전 정책을 적용합니다.
2. **무료 쿼터 모니터링**: D1 요청, R2 저장·다운로드, Worker 실행량을 확인합니다. 무료 한도를 넘으면 비용이 발생하거나 동작이 제한될 수 있습니다.
3. **백업과 복구**: EdgeEver는 데스크톱 예약 백업, 다중 스냅샷, 선택적 암호화, WebDAV 오프사이트 동기화를 제공합니다. 그래도 운영 전 복구 테스트를 별도로 수행해야 합니다.
4. **배포 브랜치 분리**: 공식 README는 GitHub Fork의 `main`을 배포 전용으로 유지하고, 기능 개발은 별도 브랜치에서 하도록 권장합니다.
5. **라이선스 확인**: 프로젝트는 AGPL-3.0입니다. 소스 수정·네트워크 서비스 제공·재배포 시 의무를 법무·조직 정책에 맞게 검토해야 합니다.

```mermaid
flowchart TD
    change["설정·코드 변경"] --> review["권한·비용·라이선스 검토"]
    review --> backup["백업과 복구 테스트"]
    backup --> deploy["Cloudflare 또는 Docker 배포"]
    deploy --> monitor["쿼터·로그·헬스 엔드포인트 모니터링"]
    monitor --> incident{ "문제 발생?" }
    incident -->|아니오| operate["정기 업데이트·키 회전"]
    incident -->|예| restore["롤백·복구·토큰 폐기"]
    restore --> operate
    classDef changeTone fill:#c5dcef,stroke:#6b9ac4,color:#333
    classDef checkTone fill:#fde8c0,stroke:#c99b42,color:#333
    classDef deployTone fill:#c0ecd3,stroke:#6aaa84,color:#333
    classDef riskTone fill:#ffc8c4,stroke:#c76b65,color:#333
    class change changeTone
    class review,backup checkTone
    class deploy,monitor,operate deployTone
    class incident,restore riskTone
```

## 핵심 요약

- EdgeEver는 노트·지식 베이스, 웹 클리퍼, AI, 에이전트 연결을 한 프로젝트로 묶은 AGPL-3.0 오픈소스입니다.
- Cloudflare Workers·D1·R2로 서버리스 배포하거나, Docker로 VPS·NAS·홈 서버에 같은 코드베이스를 올릴 수 있습니다.
- Web·macOS·Windows·Linux 프리뷰·iOS·Android 클라이언트와 20개 이상 플랫폼용 Markdown 클리퍼를 제공합니다.
- OpenAI·Anthropic·Gemini·사용자 지정 엔드포인트를 BYOK로 연결하고, MCP·ACP로 Codex·Claude Code 등의 에이전트에 노트 권한을 위임할 수 있습니다.
- 무료 운영은 쿼터와 호스팅 환경을 직접 관리한다는 뜻입니다. R2 결제수단 등록, API 비용, 백업, 토큰 권한, AGPL 의무를 배포 전에 확인해야 합니다.

## 결론

EdgeEver의 핵심은 “유료 노트앱을 그대로 복제”하는 것이 아니라, **노트 데이터의 저장 위치·AI 모델·에이전트 권한을 사용자가 선택하는 구조**에 있습니다. 먼저 Docker로 작은 작업 공간을 시험하거나 Cloudflare 배포 가이드대로 별도 계정에 검증 환경을 만든 뒤, 마이그레이션 샘플과 MCP 권한 정책을 확인하는 순서가 안전합니다.
