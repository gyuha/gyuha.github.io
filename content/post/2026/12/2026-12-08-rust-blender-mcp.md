---
title: "Rust Blender MCP: PyO3 브리지와 21개 타입 도구로 Blender 제어를 가속한 Rust MCP 서버"
date: 2026-12-08T19:20:00+09:00
draft: false
categories:
  - Developer Tools
tags:
  - mcp
  - agents
  - claude-code
description: "X에서 20배 빠른 Rust 기반 Blender MCP로 소개된 EL4CTEO/rust-blender-mcp의 실제 아키텍처, v0.5.0 기준 21개 타입 도구, 트랜잭션 롤백, 자체 벤치마크 조건과 보안 옵션을 분석합니다."
---

X의 `@cnemalek` 게시물은 한 개발자가 Blender MCP 서버를 **Rust** 로 재작성해 기존 Python 서버보다 최대 20배 빨라졌으며, 26개 도구로 모델링·재질·UV·애니메이션·렌더링·시각 검사·실행 취소를 지원한다고 소개합니다. 실제 공식 저장소인 [EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp)를 확인해 보면 핵심 방향은 사실이지만, 버전이 빠르게 올라가면서 도구 수와 성능 표기가 달라졌습니다.

2026년 12월 3일 첫 공개 릴리스(`v0.2.0`)에서는 26개 도구와 저장소 설명의 "20x faster" 표기가 맞았으나, 12월 7일 공개된 **`v0.5.0`** 에서는 중복 도구를 통합해 **21개 타입 도구** 로 정리하고 공식 README 기준 "**30x faster tool calls**"로 수치를 갱신했습니다. 단순히 언어만 바꾼 것이 아니라 **PyO3 네이티브 브리지, 트랜잭션 기반 자동 롤백, 배치 실행, 다각도 시각 피드백** 을 결합한 설계가 이 프로젝트의 핵심입니다.

<!--more-->

## Sources

- [X 원문: @cnemalek Rust Blender MCP 소개](https://x.com/cnemalek/status/2129899017085837545) — `api.fxtwitter.com` JSON 추출
- [GitHub 공식 저장소: EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp) — 저장소 메타데이터·README·`Cargo.toml` 확인
- [GitHub 릴리스 노트: v0.2.0 ~ v0.5.0](https://github.com/EL4CTEO/rust-blender-mcp/releases) — 도구 통합(26→27→21) 및 이벤트 루프 최적화 이력 확인
- [벤치마크 차트 스크립트: docs/speed_chart.py](https://github.com/EL4CTEO/rust-blender-mcp/blob/main/docs/speed_chart.py) — 측정 환경 및 항목별 비교 수치 확인
- [비교 대상 저장소: ahujasid/mcp-for-blender](https://github.com/ahujasid/mcp-for-blender) — README 벤치마크 비교 기준(`2.4.1`) 확인

---

## 1. X 게시물의 "20배·26개 도구"와 최신 `v0.5.0`의 차이

SNS에서 화제가 된 수치와 공식 저장소의 최신 상태를 나란히 대조해 두면 혼선을 줄일 수 있습니다.

- **도구 수 변화 (26개 → 27개 → 21개)**:
  - `v0.2.0`(2026-12-03) 첫 공개 당시에는 `docs`, `mesh_get`, `mesh_set`, `check`, `export`, `import` 등이 모두 개별 도구로 분리된 **26개 도구** 였습니다.
  - `v0.5.0`(2026-12-07)에서는 LLM의 도구 선택 부담과 스키마 토큰을 줄이기 위해 관련 기능을 액션 파라미터로 통합했습니다. 예를 들어 `docs`와 `mesh_get`은 `inspect`로, `check`는 `measure`로, `export`/`import`는 `file`로, `mesh_set`은 `mesh_edit`의 `op=set_geometry`로 합쳐져 **21개 타입 도구** 가 되었습니다. 기존 도구 이름을 쓰는 `batch` 스텝은 하위 호환을 유지합니다.
- **속도 표기 변화 (20x → 30x)**:
  - 저장소 상단 GitHub description에는 여전히 `"Blender MCP, in Rust. 20x faster tool calls."`가 남아 있고, 최신 README 배너는 `"30x faster tool calls."`로 갱신되어 있습니다. 이는 특정 단일 배수가 아니라 항목별 측정 결과(8.5배~212배)를 요약한 대표 표기입니다.

---

## 2. 왜 빠른가: 4개 크레이트와 PyO3 네이티브 브리지 구조

`Cargo.toml`을 확인하면 `rust-blender-mcp`는 단일 스크립트가 아니라 4개의 Rust 워크스페이스 크레이트(`proto`, `geom`, `bridge`, `server`)로 구성된 시스템입니다.

```mermaid
flowchart TD
    client["AI 에이전트<br>(Claude Code · Cursor 등 MCP 클라이언트)"] --> server["crates/server<br>(Rust MCP stdio 바이너리)"]
    server --> proto["crates/proto<br>(rmp-serde / JSON 프레이밍)"]
    proto --> ipc["로컬 소켓 IPC<br>(interprocess · 선택적 TCP+토큰)"]
    ipc --> bridge["crates/bridge (bmcp_bridge)<br>(PyO3 0.30 abi3-py311 cdylib)"]
    bridge --> geom["crates/geom<br>(메시·기하 연산 보조)"]
    bridge --> blender["Blender 4.2+ 프로세스<br>(bpy API · 오프스크린 뷰포트)"]

    classDef clientTone fill:#c5dcef,stroke:#6d9dc5,color:#333;
    classDef rustTone fill:#c0ecd3,stroke:#6fa884,color:#333;
    classDef protoTone fill:#fde8c0,stroke:#c79c50,color:#333;
    classDef blenderTone fill:#e0c8ef,stroke:#9871b7,color:#333;
    class client clientTone;
    class server,bridge,geom rustTone;
    class proto,ipc protoTone;
    class blender blenderTone;
```

속도 차이가 발생하는 구조적 원인은 크게 네 가지입니다.

1. **네이티브 바이너리 기동**: Python 기반 MCP 서버(`uvx` 실행)는 매 세션마다 인터프리터와 의존성 부트스트랩에 약 1초가 걸리지만, 컴파일된 Rust 바이너리(`rust-blender-mcp`)는 19ms 수준으로 도구 목록 응답까지 도달합니다.
2. **PyO3 인프로세스 브리지(`bmcp-bridge`)**: Blender 내부에 설치되는 확장 모듈이 순수 Python 소켓 루프가 아니라 Rust `cdylib` (`pyo3` `abi3-py311`, `crossbeam-channel`, `bytemuck`)로 동작합니다.
3. **이벤트 루프 대기 제거 (`v0.2.1`)**: 요청 사이에 Blender의 타이머/이벤트 루프 틱을 기다리지 않도록 개선하면서, 씬 읽기 지연이 5.7ms에서 0.3ms(최신 측정 0.25ms)로, 한 줄 Python 실행이 6.7ms에서 2.6ms(최신 측정 1.25ms)로 줄었습니다.
4. **오프스크린 렌더링과 JPEG 패스스루**: `look` 도구가 솔리드·와이어프레임·X-ray 뷰를 오프스크린으로 렌더링하고(250개 오브젝트 4뷰 기준 2.0초 → 0.18초), Blender에서 나온 JPEG를 재인코딩 없이 그대로 전달합니다.

기존 Python 방식과 Rust 브리지 방식의 호출 흐름을 수직으로 비교하면 병목이 어디서 사라지는지 분명해집니다.

```mermaid
flowchart TD
    p1["기존 Python MCP 서버 (uvx 기동 약 1.0초)"] --> p2["Python 직렬화 & 소켓 송신"]
    p2 --> p3["Blender Python 애드온 타이머 폴링 대기"]
    p3 --> p4["임의 Python 스크립트 문자열 파싱·실행"]
    p4 --> p5["결과 재인코딩 후 응답 (씬 읽기 약 53ms)"]

    classDef pyTone fill:#ffc8c4,stroke:#c47b78,color:#333;
    class p1,p2,p3,p4,p5 pyTone;
```

```mermaid
flowchart TD
    r1["Rust MCP 서버 (네이티브 기동 약 19ms)"] --> r2["MessagePack/JSON 경량 프레이밍 (interprocess)"]
    r2 --> r3["PyO3 cdylib 브리지 즉시 디스패치"]
    r3 --> r4["21개 타입 도구 또는 최대 200개 batch 트랜잭션 실행"]
    r4 --> r5["씬 diff + JPEG 패스스루 응답 (씬 읽기 약 0.25ms)"]

    classDef rustTone fill:#c0ecd3,stroke:#6fa884,color:#333;
    class r1,r2,r3,r4,r5 rustTone;
```

---

## 3. 자체 벤치마크 수치와 해석 시 주의점

공식 저장소의 `docs/speed_chart.py`와 README에 기록된 비교 수치(비교 대상: `ahujasid/mcp-for-blender` 2.4.1, 환경: Windows 11 · Blender 5.3)는 다음과 같습니다.

- **서버 시작 ~ 도구 목록 응답**: `19 ms` vs `1.0 s` (약 53배)
- **Python 한 줄 실행**: `1.3 ms` (`1.25 ms`) vs `53 ms` (약 42배)
- **씬 상태 읽기**: `0.25 ms` vs `53 ms` (약 212배)
- **뷰포트 스크린샷**: `50 ms` vs `424 ms` (약 8.5배)
- **오브젝트 100개 생성(개별 호출 합계)**: `440 ms` vs `5.5 s` (약 12배)
- **큐브 100개 생성(`batch` 1회 vs 타입 호출 100회)**: `246 ms` vs `540 ms` (약 2.2배)

다만 이 수치를 읽을 때는 저장소가 직접 밝힌 조건을 함께 봐야 합니다.

- 제작자가 작성한 자체 벤치마크(`docs/bench.mjs`)이며, 단일 환경(Windows 11, Blender 5.3)에서 3회 실행 중앙값을 기준으로 합니다.
- 최신 릴리스에서 기동·스크립트·씬 읽기·오브젝트 생성 항목은 **헤드리스 Blender** 에서 재측정되었고, 스크린샷과 Python 서버 항목은 이전 `0.2.1` 실행 수치를 유지했습니다.
- 실제 Blender 작업에서 Cycles 최종 패스 트레이싱 렌더링이나 고폴리곤 시뮬레이션 시간 자체는 Blender 엔진이 결정하므로, **Rust MCP가 줄여주는 것은 렌더 엔진 연산이 아니라 MCP 호출·상태 조회·반복 편집 왕복 오버헤드** 입니다.

---

## 4. 21개 타입 도구, 트랜잭션 롤백, 시각 피드백(`look`)

에이전트가 Blender를 다룰 때 가장 자주 실패하는 지점은 매번 `bpy` Python 코드를 즉석에서 짜다가 문법 오류나 컨텍스트 오염으로 씬을 망가뜨리는 경우입니다. `rust-blender-mcp`는 이 문제를 **좁은 타입 도구 + 트랜잭션 + 시각 검증** 조합으로 풉니다.

### 1) 6개 영역의 21개 타입 도구

- **관찰(See)**: `scene`, `inspect`(데이터블록·Blender API·메시 데이터), `look`, `measure`(거리·레이캐스트·단면·메시 검사)
- **모델링(Build)**: `object`, `modifier`, `mesh_edit`(원시 지오메트리 포함), `set`
- **재질·텍스처(Shade)**: `material`, `nodes`, `uv`, `bake`, `assets`(Poly Haven 연동)
- **애니메이션·렌더(Animate & Render)**: `animate`, `stage`, `render`(다중 패스·다중 카메라·백그라운드 진행률 및 취소·출력 검증)
- **파일·세션(Files & Sessions)**: `file`(열기·저장·내보내기·가져오기·검증), `undo`, `session`
- **확장·일괄(Anything else)**: `exec`(트랜잭션으로 감싼 Python 실행), `batch`(최대 200개 호출을 1회 왕복·1개 실행 취소 단위로 원자 실행)

여기에 4개 프롬프트(`game_asset`, `product_render`, `print_ready`, `review_scene`)와 3개 리소스(`blender://scene`, `blender://file`, `blender://instances`)를 함께 제공합니다.

### 2) 트랜잭션 기반 안전장치와 시각 진단 루프

모든 변경 도구는 하나의 트랜잭션으로 감싸집니다. 호출이 성공하면 단일 실행 취소(Undo) 스텝이 기록되고 응답에 **씬 diff** 가 포함되어 에이전트가 실제로 무엇이 바뀌었는지 즉시 확인할 수 있습니다. 반대로 `batch` 중간이나 `exec` 도중 오류가 발생하면 전체 변경을 자동으로 롤백합니다.

```mermaid
flowchart TD
    call["에이전트 도구 호출<br>(타입 도구 또는 batch 최대 200스텝)"] --> tx["트랜잭션 시작<br>(단일 Undo 스텝 생성)"]
    tx --> execOp["Blender 씬 변경 실행"]
    execOp --> ok{"실행 성공 여부"}
    ok -->|성공| diff["씬 Diff 반환"]
    ok -->|실패| rb["자동 롤백<br>(씬 원상 복구 + 에러 반환)"]
    diff --> look["look 시각 진단<br>(다각도 라벨 시트 · 와이어프레임 · 클레이 · UV · 이미지 Diff)"]
    look --> done["검증 완료 또는 다음 수정 루프"]

    classDef inTone fill:#c5dcef,stroke:#6d9dc5,color:#333;
    classDef txTone fill:#fde8c0,stroke:#c79c50,color:#333;
    classDef okTone fill:#c0ecd3,stroke:#6fa884,color:#333;
    classDef failTone fill:#ffc8c4,stroke:#c47b78,color:#333;
    classDef visTone fill:#e0c8ef,stroke:#9871b7,color:#333;
    class call inTone;
    class tx,execOp,ok txTone;
    class diff,done okTone;
    class rb failTone;
    class look visTone;
```

특히 `look` 도구는 단순 스크린샷을 넘어 **라벨이 붙은 다각도 시트, 카메라 뷰, 와이어프레임, 클레이, 면 방향(face orientation), 재질·UV 진단, 확대 크롭, 두 이미지 간 차이(diff)** 까지 한 장의 이미지로 반환해 멀티모달 에이전트가 스스로 형상 오류를 잡아낼 수 있게 합니다.

---

## 5. 보안 옵션과 원격 Blender 연결

임의 Python 코드 실행(`exec`)은 강력한 만큼 보안 위험도 큽니다. `rust-blender-mcp`는 기본값부터 보수적인 실행 정책을 제공합니다.

- **`--exec off|guarded|full` (`BMCP_EXEC`)**: 기본값은 `guarded`이며, `--exec off`로 임의 스크립트 실행을 완전히 끌 수 있습니다.
- **`--read-only` (`BMCP_READ_ONLY`)**: 씬을 변경하거나 파일을 쓰는 모든 호출을 차단합니다. `v0.5.0`부터는 `exec`에 `read_only` 플래그를 주더라도 `--read-only` 서버에서는 무조건 거부되도록 강화되었습니다.
- **원격 렌더링 머신 연결**: 기본 브리지는 로컬 소켓만 열지만, Blender를 `BMCP_TCP_LISTEN=127.0.0.1:19876 blender`처럼 시작하면 토큰 핸드셰이크를 사용하는 TCP 연결을 허용합니다. 다만 토큰이 평문으로 전송되므로 공식 README는 반드시 **루프백 주소(`127.0.0.1`)에만 바인딩하고 SSH 터널(`ssh -N -L`)을 통해 접속** 하라고 명시합니다.

```mermaid
flowchart TD
    localClient["로컬 MCP 클라이언트<br>(rust-blender-mcp --connect 127.0.0.1:19876 --token ...)"] --> ssh["SSH 포트 포워딩 터널<br>(ssh -N -L 19876:127.0.0.1:19876 render-box)"]
    ssh --> remoteLoop["원격 렌더 서버 루프백<br>(BMCP_TCP_LISTEN=127.0.0.1:19876)"]
    remoteLoop --> remoteBridge["원격 Blender + bmcp_bridge<br>(토큰 핸드셰이크 검증 후 실행)"]

    classDef localTone fill:#c5dcef,stroke:#6d9dc5,color:#333;
    classDef secTone fill:#fde8c0,stroke:#c79c50,color:#333;
    classDef remoteTone fill:#c0ecd3,stroke:#6fa884,color:#333;
    class localClient localTone;
    class ssh,remoteLoop secTone;
    class remoteBridge remoteTone;
```

---

## 실전 적용 포인트

1. **설치와 체인 점검은 4줄로 끝내기**:
   ```sh
   npm install -g @el4cteo/rust-blender-mcp   # 또는 cargo install rust-blender-mcp
   rust-blender-mcp install                   # Blender 확장 자동 설치
   claude mcp add --scope user blender -- rust-blender-mcp
   rust-blender-mcp doctor                    # 전체 연결 체인 진단
   ```
2. **작업 성격에 맞는 보안 플래그 적용**: 씬 분석·리뷰 전용 에이전트에는 `--read-only`를, 모델링 자동화 에이전트에는 기본 `guarded` 또는 `--exec off`를 걸어 예상치 못한 파일 시스템 접근을 차단하는 편이 안전합니다.
3. **반복 생성 작업은 `batch`로 묶기**: 100개 오브젝트 생성 벤치마크에서 확인되듯, 개별 도구 호출 100회(`540 ms`)보다 `batch` 1회(`246 ms`)가 빠를 뿐 아니라 실행 취소 스텝도 하나로 묶여 롤백 관리가 훨씬 깔끔합니다.
4. **기존 Python Blender MCP 프롬프트 이전 시 주의**: `v0.5.0`에서 도구 이름이 21개로 통합되었으므로, 과거 `v0.2.0` 기준(26개) allowlist나 프롬프트에서 `docs`, `mesh_get`, `export`, `import`, `check`, `mesh_set`을 직접 지정했다면 `inspect`, `file`, `measure`, `mesh_edit`으로 갱신해야 합니다.
5. **Apache-2.0 라이선스**: GPL 계열과 달리 Apache-2.0 라이선스이므로 사내 파이프라인이나 상용 제작 자동화 도구에 통합할 때 라이선스 부담이 적습니다.

---

## 핵심 요약

- `EL4CTEO/rust-blender-mcp`는 X 게시물에서 소개된 "20배 빠른 26개 도구" 버전(`v0.2.0`)에서 발전해, `v0.5.0` 기준 **21개 타입 도구·4개 프롬프트·3개 리소스** 와 공식 README 기준 **30배 빠른 도구 호출** 을 내세우는 오픈소스(Apache-2.0) Rust Blender MCP 서버입니다.
- 성능 향상의 핵심은 Rust 네이티브 바이너리 기동, **PyO3 `cdylib` 브리지(`bmcp-bridge`)**, Blender 이벤트 루프 대기 제거, 오프스크린 렌더링 및 JPEG 패스스루에 있습니다.
- 모든 변경 작업은 단일 Undo 스텝과 씬 diff, 실패 시 자동 롤백을 포함하는 **트랜잭션** 으로 실행되며, 최대 200개 호출을 묶는 `batch`와 다각도 시각 진단 도구 `look`을 제공합니다.
- `--exec off|guarded|full`, `--read-only` 정책으로 스크립트 실행 위험을 통제할 수 있으며, 원격 Blender 제어 시에는 루프백 바인딩과 SSH 터널 조합이 필수입니다.

---

## 결론

`rust-blender-mcp`가 보여주는 가치는 단순히 "Python을 Rust로 옮겨 빨라졌다"는 데 머물지 않습니다. AI 에이전트가 Blender처럼 상태가 복잡한 3D 도구를 안정적으로 다루려면 **빠른 호출 왕복, 좁고 명확한 타입 도구, 실패 시 자동 롤백되는 트랜잭션, 그리고 에이전트가 결과를 직접 눈으로 검증하는 시각 피드백 루프** 가 모두 맞물려야 합니다.

Blender 4.2 이상 환경에서 Claude Code나 MCP 클라이언트로 3D 에셋 제작·검증·렌더링 파이프라인을 자동화하려 한다면, 기존 Python 기반 브리지 대신 `rust-blender-mcp`를 우선 검토해 볼 만한 완성도를 갖추고 있습니다.
