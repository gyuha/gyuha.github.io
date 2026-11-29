---
title: "Concat: CapCut을 대체하는 로컬 우선 오픈소스 동영상 편집기"
date: 2026-11-28T00:00:00+09:00
draft: false
categories:
  - Developer Tools
tags:
  - automation
  - mcp
  - video
description: "Concat의 로컬 우선 편집 구조, 자동 자막·음성 처리·키프레임·4K 출력과 MCP·JSON-RPC 자동화 기능, AGPL 라이선스를 정리합니다."
---

동영상 편집 도구를 고를 때 기능만큼 중요한 기준은 파일이 어디에서 처리되는가입니다. Threads에서 소개된 **Concat** 은 macOS·Windows·Linux·Android에서 동작하는 무료 오픈소스 편집기로, 영상 파일과 AI 모델을 로컬에 두고 자동 자막·음성 분리·텍스트 음성 변환·배경 제거·키프레임 편집을 한 앱에서 제공합니다. 더 나아가 MCP 서버와 JSON-RPC API를 내장해 AI 에이전트나 스크립트가 편집 작업을 수행할 수 있습니다.

<!--more-->

## Sources

- 원문 Threads: [Concat 다운로드 안내](https://www.threads.com/share/BADiQ0vZBd)
- 공식 저장소: [jub0t/Concat](https://github.com/jub0t/Concat)
- 공식 사이트: [concatapp.com](https://concatapp.com/)

원문은 Threads 공개 미리보기를 Jina Reader로 추출했으며(`jina-reader`, Threads 직접 요청은 CAPTCHA 챌린지), 기능·플랫폼·라이선스·자동화 API는 Concat 공식 README를 교차 검증했습니다.

## Concat의 기본 방향: 로컬 우선 편집

공식 README는 Concat을 무료 오픈소스 크로스플랫폼 동영상 편집기로 소개합니다. 자동 자막, 음성 분리, 텍스트 음성 변환, 배경 제거, 애니메이션·키프레임, 효과·타이틀, 멀티트랙 편집과 4K 출력까지 제공하며, 워터마크·계정·구독 없이 사용할 수 있다고 설명합니다. [공식 기능 개요](https://github.com/jub0t/Concat#concat)

편집 영상과 AI 모델은 컴퓨터에서 처리됩니다. 캡션·음성·오려내기 모델은 설정에서 한 번 내려받은 뒤 오프라인으로 사용할 수 있고, 영상이 외부 서버로 업로드되지 않는 구조입니다. 단, 모델 다운로드와 앱 업데이트, 외부 플러그인 사용 여부는 별도의 네트워크 동작이므로 “인터넷이 전혀 필요 없다”와 “편집 데이터가 업로드되지 않는다”를 구분해야 합니다. [공식 로컬 처리 설명](https://github.com/jub0t/Concat#concat)

```mermaid
flowchart TD
    A[영상·음성 파일] --> B[Concat 데스크톱 앱]
    B --> C[로컬 편집 타임라인]
    B --> D[로컬 AI 모델]
    D --> E[자막·음성 분리·TTS·배경 제거]
    C --> F[효과·키프레임·멀티트랙]
    E --> F
    F --> G[로컬 인코더로 내보내기]
    H[외부 업로드 없음] -.-> B
    classDef inputTone fill:#c5dcef,stroke:#6d9dc4,color:#333;
    classDef appTone fill:#fde8c0,stroke:#c49a3a,color:#333;
    classDef aiTone fill:#e0c8ef,stroke:#9475ad,color:#333;
    classDef outputTone fill:#c0ecd3,stroke:#6ca67d,color:#333;
    class A inputTone;
    class B,C,F appTone;
    class D,E aiTone;
    class G,H outputTone;
```

## 쇼츠 제작에 필요한 편집 기능

공식 기능 목록에는 자동 자막, 음성 격리, 몇 초 녹음으로 만드는 로컬 음성 복제, 배경 제거·크로마키·마스크, 100개 이상의 효과와 전환, 키프레임 곡선 편집, 속도 램프, 흔들림 보정, 멀티트랙 타임라인이 포함됩니다. 따라서 TikTok·Reels·Shorts뿐 아니라 YouTube 영상, 튜토리얼, 화면 녹화와 팟캐스트 클립에도 사용할 수 있습니다. [공식 하이라이트](https://github.com/jub0t/Concat#highlights)

타임라인의 컷·트림·리플 편집과 자막·오버레이 연결은 미리보기와 최종 출력에서 프레임 단위로 일치하도록 설계되어 있습니다. H.264·HEVC·AV1 인코더와 최대 4K 60fps·10비트 색상 출력도 지원하지만, 실제 가능 해상도와 속도는 운영체제·GPU·인코더에 따라 달라집니다. [공식 출력 기능](https://github.com/jub0t/Concat#highlights)

```mermaid
flowchart TD
    A[원본 영상 가져오기] --> B[컷·트림·리플 편집]
    B --> C[자동 자막·음성 정리]
    C --> D[배경 제거·효과·타이틀]
    D --> E[키프레임·속도 곡선]
    E --> F[멀티트랙·오디오 믹싱]
    F --> G[H.264·HEVC·AV1 출력]
    classDef sourceTone fill:#c5dcef,stroke:#6d9dc4,color:#333;
    classDef editTone fill:#fde8c0,stroke:#c49a3a,color:#333;
    classDef aiTone fill:#e0c8ef,stroke:#9475ad,color:#333;
    classDef outputTone fill:#c0ecd3,stroke:#6ca67d,color:#333;
    class A sourceTone;
    class B,E,F editTone;
    class C,D aiTone;
    class G outputTone;
```

## AI 에이전트와 MCP로 편집 자동화

Concat은 일반적인 GUI 편집기에서 더 나아가 내장 MCP 서버와 JSON-RPC API를 제공합니다. 공식 README는 `concat --mcp`로 AI 에이전트가 편집 작업을 수행할 수 있고, JSON-RPC로 스크립트와 서비스가 타임라인을 조작할 수 있다고 설명합니다. [공식 자동화 안내](https://github.com/jub0t/Concat#concat)

이 구조를 사용하면 “최근 촬영분에서 침묵을 제거하고, 자막을 만들고, 세로형 쇼츠로 내보내라”와 같은 작업을 사람이 여러 번 클릭하는 대신, 에이전트가 파일 선택·컷 편집·자막 생성·내보내기 API를 순서대로 호출하도록 만들 수 있습니다. 다만 자동화가 실제로 수행할 수 있는 명령과 파일 접근 범위는 MCP 설정과 앱 버전에 따라 확인해야 하며, 최종 영상은 사람이 검수하는 편이 안전합니다.

```mermaid
sequenceDiagram
    participant U as 사용자
    participant A as AI 에이전트
    participant M as Concat MCP
    participant T as Concat 타임라인
    participant E as 로컬 인코더
    U->>A: 쇼츠 편집 요청
    A->>M: 파일·컷·자막 명령
    M->>T: JSON-RPC 작업 실행
    T-->>M: 타임라인 상태·미리보기
    M-->>A: 결과 반환
    A->>M: 출력 포맷·경로 지정
    M->>E: 로컬 렌더링
    E-->>U: 완성 영상
```

## 설치와 지원 플랫폼

공식 저장소는 다운로드 페이지에서 운영체제에 맞는 빌드를 선택하거나 GitHub Releases에서 설치 파일·패키지·체크섬을 받을 수 있다고 안내합니다. Windows x86_64, macOS Intel·Apple Silicon, Linux x86_64·ARM, Android를 지원하며, ARM Windows 빌드는 일시 중지된 상태입니다. [공식 다운로드 안내](https://github.com/jub0t/Concat#download)

현재 Concat은 베타 소프트웨어로 표시되어 있습니다. macOS와 Windows의 서명되지 않은 빌드는 운영체제 보안 경고가 발생할 수 있고, Linux는 배포판에 맞춰 deb·rpm·AppImage·Arch 패키지 중 하나를 선택해야 합니다. 설치 전 릴리스 노트와 체크섬을 확인하고, 업무용 장비에서는 별도 테스트 계정이나 샘플 프로젝트로 먼저 검증하는 것이 좋습니다.

```mermaid
flowchart TD
    A[Concat 설치] --> B{운영체제}
    B -->|Windows x86_64| C[설치 프로그램·MSI]
    B -->|macOS| D[Intel·Apple Silicon 앱]
    B -->|Linux| E[deb·rpm·AppImage·Arch]
    B -->|Android| F[모바일 앱]
    C --> G[릴리스 체크섬 확인]
    D --> G
    E --> G
    F --> G
    G --> H[샘플 프로젝트로 기능 검증]
    classDef platformTone fill:#c5dcef,stroke:#6d9dc4,color:#333;
    classDef packageTone fill:#fde8c0,stroke:#c49a3a,color:#333;
    classDef checkTone fill:#c0ecd3,stroke:#6ca67d,color:#333;
    class A,B platformTone;
    class C,D,E,F packageTone;
    class G,H checkTone;
```

## 빌드와 소스 설치

소스에서 직접 빌드하려면 Rust 1.93 이상, FFmpeg 7 이상 개발 라이브러리, CMake와 C++ 컴파일러가 필요합니다. 저장소 README는 `src` 디렉터리에서 `cargo run -p concat`으로 앱을 실행하고, `cargo test`, `cargo fmt --check`, `cargo clippy`로 검사를 수행하는 절차를 제공합니다. [공식 빌드 안내](https://github.com/jub0t/Concat#build-from-source)

소스 빌드는 최신 기능을 시험하거나 기여하려는 개발자에게 적합하지만, 일반 사용자는 릴리스 바이너리를 먼저 사용하는 편이 안정적입니다. 특히 FFmpeg 버전과 GPU 가속 설정은 운영체제별로 다르므로, 빌드 성공과 실제 영상 내보내기 성공을 별도로 확인해야 합니다.

## 라이선스와 상업적 사용

Concat은 AGPL-3.0-or-later 자유 소프트웨어이며, 공식 저장소는 폐쇄 소스 상업 사용을 위한 별도 상업 라이선스가 있다고 안내합니다. 앱을 단순히 내려받아 사용하는 것과, Concat 코드를 포함한 서비스를 수정·배포하는 것은 의무가 다를 수 있으므로 제품에 통합하기 전 라이선스와 `LICENSING.md`를 검토해야 합니다. [공식 라이선스 안내](https://github.com/jub0t/Concat#licence)

음성 복제와 배경 제거 같은 AI 기능도 저작권·초상권·개인정보 문제에서 자유롭지 않습니다. 다른 사람의 목소리나 영상을 자동 처리할 때는 사용 권한을 확보하고, 자동 생성 자막과 음성 결과를 공개 전에 검수해야 합니다.

```mermaid
flowchart TD
    A[Concat 코드·바이너리 사용] --> B{사용 형태}
    B -->|개인 편집| C[로컬 앱 사용]
    B -->|소스 수정·배포| D[AGPL 의무 검토]
    B -->|폐쇄형 상업 통합| E[상업 라이선스 문의]
    C --> F[미디어 권리·AI 동의 확인]
    D --> F
    E --> F
    F --> G[배포 전 법무·보안 검수]
    classDef useTone fill:#c5dcef,stroke:#6d9dc4,color:#333;
    classDef licenseTone fill:#fde8c0,stroke:#c49a3a,color:#333;
    classDef riskTone fill:#ffc8c4,stroke:#b86f6b,color:#333;
    classDef doneTone fill:#c0ecd3,stroke:#6ca67d,color:#333;
    class A,B useTone;
    class C,D,E licenseTone;
    class F riskTone;
    class G doneTone;
```

## 핵심 요약

- Concat은 macOS·Windows·Linux·Android에서 동작하는 로컬 우선 오픈소스 동영상 편집기입니다.
- 자동 자막, 음성 분리, TTS·음성 복제, 배경 제거, 키프레임, 효과·전환, 멀티트랙과 4K 출력을 제공합니다.
- AI 모델과 영상은 로컬에서 처리되며, 모델을 한 번 내려받으면 오프라인 편집이 가능합니다.
- `concat --mcp`와 JSON-RPC API로 Claude 같은 에이전트나 스크립트가 편집을 자동화할 수 있습니다.
- 현재 베타이며, 플랫폼별 패키지·서명·GPU·FFmpeg 조건을 확인해야 합니다.
- AGPL-3.0-or-later가 적용되며, 폐쇄형 상업 통합에는 별도 상업 라이선스 검토가 필요합니다.

## 결론

Concat의 차별점은 무료 편집 기능 자체보다 **로컬 AI 편집과 에이전트 자동화를 한 앱 안에 결합했다는 점**입니다. 영상이 외부로 업로드되지 않는 편집 환경을 유지하면서 자막·음성·컷 편집을 API로 연결할 수 있어, 반복적인 쇼츠 제작 파이프라인에 특히 잘 맞습니다. 다만 베타 소프트웨어와 AGPL 라이선스라는 조건이 있으므로, 먼저 샘플 프로젝트와 릴리스 버전으로 품질을 확인한 뒤 자동화와 상업 배포 범위를 단계적으로 넓히는 것이 안전합니다.
