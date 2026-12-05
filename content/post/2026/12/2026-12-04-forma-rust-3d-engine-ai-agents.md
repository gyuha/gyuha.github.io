---
title: "Forma: Blender 전체가 아니라 AI 에이전트용으로 다시 설계한 Rust 3D 엔진"
date: 2026-12-04T00:00:00+09:00
draft: false
categories:
  - Developer Tools
tags:
  - ai
  - agents
  - mcp
description: "Forma의 순수 Rust 모델링 커널, MCP·CLI 인터페이스, 토큰 절감 구조와 Blender 비교 벤치마크를 검토합니다."
---

X의 `@SantiTorAI` 게시물은 “Blender를 Rust로 다시 써서 1.1MB로 줄였고 77배 빨라졌다”고 소개합니다. 실제 프로젝트인 [Forma](https://github.com/wrong-nebula/forma)의 README를 확인하면 표현을 조금 고쳐 읽어야 합니다. Forma는 Blender 전체를 대체하는 완전한 3D 제작 스위트가 아니라, **AI 에이전트가 헤드리스 환경에서 절차적 모델링을 수행하도록 좁혀 설계한 순수 Rust 엔진**입니다.

<!--more-->

## Sources

- [X 원문: Forma 소개](https://x.com/SantiTorAI/status/2128505857046646900) — X syndication `tweet-result` 추출
- [원 개발자 게시물](https://x.com/WrongNebula/status/2128203228391395390) — 원 프로젝트 설명과 수치의 출처
- [Forma 공식 저장소](https://github.com/wrong-nebula/forma) — 공식 GitHub README·Cargo 설정 확인
- [Forma README 원문](https://github.com/wrong-nebula/forma/blob/main/README.md) — 기능·설치·벤치마크 확인
- [Blender 공식 사이트](https://www.blender.org/) — 비교 대상인 Blender의 범위 확인

## “Blender 재작성”이라는 표현을 다시 정의하기

Blender는 모델링뿐 아니라 애니메이션, 리깅, 시뮬레이션, 렌더링, 합성, 비디오 편집까지 포함하는 대형 제작 도구입니다. 반면 Forma가 목표로 삼는 것은 `blender --background --python`처럼 에이전트가 백그라운드에서 반복 실행하는 **모델링·메시 불리언·검증·내보내기 루프**입니다.

그래서 Forma를 Blender의 축소판이라고 보기보다, Blender의 특정 자동화 경로를 에이전트 친화적인 인터페이스로 재구성한 것으로 이해하는 편이 정확합니다. 렌더링과 애니메이션이 필요한 작업은 여전히 Blender나 별도 엔진이 필요합니다.

```mermaid
flowchart TD
    blender[Blender 전체 스위트<br>모델링·애니메이션·렌더링·합성] --> human[사람 중심의 데스크톱 워크플로]
    forma[Forma<br>모델링·불리언·검증·내보내기] --> agent[AI 에이전트 중심의 헤드리스 워크플로]
    agent --> bridge[필요할 때 Blender·렌더러와 연동]

    classDef broadTone fill:#c5dcef,stroke:#6d9dc5,color:#333;
    classDef focusedTone fill:#c0ecd3,stroke:#6fa884,color:#333;
    classDef userTone fill:#fde8c0,stroke:#c79c50,color:#333;
    class blender broadTone;
    class forma focusedTone;
    class human,agent,bridge userTone;
```

## 작은 바이너리보다 중요한 설계: 에이전트가 실패하기 어렵게 만들기

Forma README가 내세우는 핵심은 용량 자체가 아니라 **에이전트가 호출할 표면적을 줄이는 것**입니다. `Forma-Pipe`라는 선언형 언어로 `box | bevel | shell | cut`처럼 연산을 연결하고, 정수 버텍스 인덱스 대신 `vertical`, `top_rim`, `outer_rim` 같은 의미 기반 선택자를 사용합니다.

이 방식은 LLM이 매번 긴 `bpy` 스크립트를 작성하고, 내부 상태와 인덱스를 추적하고, 예외 메시지를 다시 해석해야 하는 비용을 줄입니다. 연산 결과는 트랜잭션 스냅샷으로 관리되며, 오류가 나면 이전 상태로 되돌릴 수 있습니다.

```mermaid
flowchart TD
    prompt[에이전트의 형상 요구] --> pipe[짧은 Forma-Pipe 스크립트]
    pipe --> eval[Forma eval]
    eval --> snapshot[트랜잭션 스냅샷]
    snapshot --> check[매니폴드·치수·간격 검사]
    check -->|통과| export[GLB·OBJ·STL·STEP·PNG·SVG 출력]
    check -->|실패| rollback[이전 스냅샷으로 롤백]
    rollback --> fix[작은 수정 후 재시도]

    classDef inputTone fill:#c5dcef,stroke:#6d9dc5,color:#333;
    classDef processTone fill:#c0ecd3,stroke:#6fa884,color:#333;
    classDef verifyTone fill:#fde8c0,stroke:#c79c50,color:#333;
    classDef failTone fill:#ffc8c4,stroke:#c47b78,color:#333;
    classDef outputTone fill:#e0c8ef,stroke:#9871b7,color:#333;
    class prompt,pipe inputTone;
    class eval,snapshot processTone;
    class check verifyTone;
    class rollback,fix failTone;
    class export outputTone;
```

## MCP·CLI·WASM으로 같은 커널을 노출한다

Forma는 네 가지 MCP 도구(`eval`, `inspect`, `tx`, `export`)를 제공하고, 같은 기능을 CLI와 npm의 WASM 패키지로도 노출합니다. 따라서 Claude Code·Codex·Cursor 같은 MCP 클라이언트에서는 서버를 연결하고, 샌드박스나 브라우저에서는 `forma-3d` WASM을 실행하는 식으로 배치할 수 있습니다.

공식 README는 MCP 스키마를 약 900 `o200k` 토큰으로 설명하고, `eval`과 출력 요청을 한 번에 묶는 방식을 제공합니다. 이것은 모델의 “생각 능력”을 높이는 기능이 아니라, 도구 설명과 왕복 횟수를 줄이는 **컨텍스트 엔지니어링**입니다.

```mermaid
flowchart TD
    client[AI 에이전트] --> mcp[MCP: eval / inspect / tx / export]
    client --> cli[CLI: forma eval / lint / render]
    client --> wasm[npm·브라우저 WASM]
    mcp --> core[공통 Rust 커널]
    cli --> core
    wasm --> core
    core --> artifacts[GLB·PNG·SVG·STEP 등 산출물]

    classDef clientTone fill:#c5dcef,stroke:#6d9dc5,color:#333;
    classDef interfaceTone fill:#fde8c0,stroke:#c79c50,color:#333;
    classDef coreTone fill:#c0ecd3,stroke:#6fa884,color:#333;
    classDef outputTone fill:#e0c8ef,stroke:#9871b7,color:#333;
    class client clientTone;
    class mcp,cli,wasm interfaceTone;
    class core coreTone;
    class artifacts outputTone;
```

## 1.1MB·77배라는 숫자를 어떻게 읽을까

공식 README의 현재 표기는 네이티브 바이너리 약 1.7–1.8MB, WASM 약 0.8–0.99MB입니다. X 게시물의 1.1MB는 특정 빌드나 시점의 수치로 보이며, 모든 플랫폼과 기능에 적용되는 고정값으로 읽어서는 안 됩니다.

속도·메모리·토큰 수치도 저장소가 제시한 자체 비교 결과입니다. README는 Blender 5.3 `bpy`와 Forma를 6개 형상 과제로 비교하고, 독립 검증에 `trimesh`와 `scipy`를 사용했다고 설명합니다. 표에는 콜드 스타트와 GLB 내보내기, 피크 RSS, 모델 완성 토큰, Pass@1/Pass@3 등이 포함됩니다.

```mermaid
flowchart TD
    suite[6개 고정 형상 과제] --> blenderTest[Blender 5.3 bpy 실행]
    suite --> formaTest[Forma 실행]
    blenderTest --> metrics[동일 지표 계산]
    formaTest --> metrics
    metrics --> geometry[IoU·Chamfer·Hausdorff·매니폴드]
    metrics --> systems[시간·메모리·토큰·통과율]
    geometry --> report[비교 보고서]
    systems --> report

    classDef setupTone fill:#c5dcef,stroke:#6d9dc5,color:#333;
    classDef runTone fill:#c0ecd3,stroke:#6fa884,color:#333;
    classDef metricTone fill:#fde8c0,stroke:#c79c50,color:#333;
    classDef resultTone fill:#e0c8ef,stroke:#9871b7,color:#333;
    class suite setupTone;
    class blenderTest,formaTest runTone;
    class metrics,geometry,systems metricTone;
    class report resultTone;
```

이 수치는 “Forma가 Blender의 모든 작업에서 77배 빠르다”는 뜻이 아닙니다. 헤드리스 모델링의 특정 과제, 특정 모델, 특정 빌드, 특정 하드웨어에서 나온 결과입니다. 다른 형상·복잡한 재질·애니메이션·최종 렌더링에서는 비교 대상과 병목이 달라집니다. 재현하려면 커밋, 컴파일 옵션, 모델 버전, 입력 스크립트, 측정 장비를 함께 고정해야 합니다.

## 형상 검증을 커널 안으로 가져온 이유

AI 에이전트가 만든 3D 모델은 화면에서 그럴듯해 보여도 비매니폴드, 자기 교차, 잘못된 치수, 조립 간격 오류를 포함할 수 있습니다. Forma는 각 결과를 검사해 watertight 여부, Euler genus, 부피, 바운딩 박스, 단면과 부품 사이의 clearance를 보고합니다. `forma lint`와 MCP `inspect({ lint: true })`는 이런 검사를 모델 호출 전에 실행하는 장치입니다.

다만 “검증 통과”는 제조 가능성이나 미적 품질의 보증이 아닙니다. 검사 항목과 허용 오차가 실제 목적에 맞는지 사람이 확인해야 하며, 복잡한 곡면·재질·리깅은 별도 도구의 검증이 필요합니다.

## 라이선스와 도입 체크리스트

현재 저장소의 `Cargo.toml`과 README는 프로젝트 코드를 **GPL-3.0-or-later**로 표시합니다. npm 패키지, WASM, MCP 서버를 제품에 포함하려면 코드와 배포 방식이 GPL 의무와 호환되는지 먼저 검토해야 합니다. “작은 바이너리”라는 장점만 보고 상용 제품에 바로 임베드하면 안 됩니다.

도입 순서는 다음처럼 잡는 편이 안전합니다.

1. 작은 형상 2~3개로 `eval --strict`와 `lint`를 재현합니다.
2. Blender와 동일 입력을 넣어 치수·매니폴드·내보내기 결과를 비교합니다.
3. MCP 연결 전 CLI에서 스냅샷·롤백·출력 파일을 확인합니다.
4. 에이전트가 생성한 스크립트와 커널 버전을 로그로 남깁니다.
5. 애니메이션·최종 렌더링·복잡한 편집은 Blender 등 기존 도구에 위임합니다.

## 핵심 요약

- Forma는 Blender 전체의 Rust 재작성이라기보다, 헤드리스 절차적 모델링을 위한 순수 Rust 엔진입니다.
- 선언형 `Forma-Pipe`, 의미 기반 선택자, 트랜잭션 롤백이 에이전트의 재시도 비용을 줄입니다.
- CLI·MCP·WASM이 공통 커널을 공유해 에이전트 VM부터 브라우저·엣지 환경까지 배치할 수 있습니다.
- 1.1MB·77배·15.5배 같은 숫자는 빌드와 벤치마크 조건에 종속된 자기 보고 결과입니다.
- 현재 저장소는 GPL-3.0-or-later를 표시하므로 상용 임베드 전 라이선스 검토가 필요합니다.

## 결론

Forma의 진짜 아이디어는 Blender를 작게 복제했다는 데 있지 않습니다. 사람이 직접 다루는 거대한 애플리케이션을 그대로 에이전트에게 노출하는 대신, **작은 언어·좁은 도구 표면·검증 가능한 형상 커널**로 다시 설계했다는 데 있습니다.

이 접근은 3D 모델링뿐 아니라 CAD, 데이터 변환, 테스트 자동화에도 적용할 수 있습니다. 다만 성능 수치는 좁은 작업군에서 측정한 결과로 보고, Blender가 제공하는 전체 기능과 동등하다고 가정하지 않는 것이 정확한 도입 출발점입니다.
