---
title: "fframes: Remotion 대비 30배 빠른 Rust 기반 AI 영상 바이브 코딩 프레임워크"
date: 2026-12-09T07:55:00+09:00
draft: false
categories:
  - Developer Tools
tags:
  - vibe-coding
  - agents
  - skills
description: "Threads에서 Remotion 대비 30배 이상 빠른 AI 영상 바이브 코딩 프레임워크로 소개된 dmtrKovalenko/fframes의 Rust·SVG·Skia GPU 아키텍처, 네이티브 실시간 프리뷰, 4K 벤치마크 조건과 도입 시 주의점을 분석합니다."
---

Threads의 `@feelfree_ai` 게시물은 AI 에이전트로 영상을 바이브 코딩할 수 있는 프레임워크 **fframes** 가 제작자 기준 Remotion 대비 30배 이상 빠른 렌더링 속도를 보여주며, Rust 기반 설계와 실시간 프리뷰로 AI 에이전트의 빠른 반복 수정에 최적화되어 있다고 소개합니다.

공식 저장소인 [dmtrKovalenko/fframes](https://github.com/dmtrKovalenko/fframes)(MIT 라이선스, GitHub ⭐ 6,400+)를 확인해 보면 이 프레임워크는 단순한 영상 인코더 래퍼가 아닙니다. 헤드리스 브라우저와 DOM 레이아웃을 완전히 제거하고, **Rust 함수가 반환하는 SVG 트리(`svgr!`) → Skia GPU 래스터화(Metal/Vulkan) → 정적 링크된 FFmpeg 인코딩** 으로 파이프라인을 재설계한 프로그래매틱 영상 엔진입니다.

<!--more-->

## Sources

- [Threads 원문: @feelfree_ai fframes 소개](https://www.threads.com/share/BCBvwX_-XF) — 리다이렉트 원문([@feelfree_ai/post/DgpK_gakrOd](https://www.threads.com/@feelfree_ai/post/DgpK_gakrOd)), HTTP OG 메타데이터 및 Jina Reader 추출
- [GitHub 공식 저장소: dmtrKovalenko/fframes](https://github.com/dmtrKovalenko/fframes) — 저장소 메타데이터·README·`Cargo.toml` 확인
- [공식 벤치마크 문서: render-bench/vs-remotion/README.md](https://github.com/dmtrKovalenko/fframes/blob/main/render-bench/vs-remotion/README.md) — Remotion 비교 조건, 4개 파이프라인 실측 수치 및 한계 조건 확인
- [공식 웹사이트: fframes.studio](https://fframes.studio/) — 에이전트 스킬(`npx skills add https://fframes.studio`) 배포 경로 확인

---

## 1. 왜 브라우저를 버리고 Rust + SVG + Skia를 택했는가

React 기반의 Remotion은 웹 개발자에게 친숙하지만, 프레임을 뽑아내기 위해 헤드리스 Chromium 탭 여러 개를 띄워 React 렌더링·DOM 레이아웃·브라우저 래스터화·스크린샷 캡처 과정을 거쳐야 합니다. AI 에이전트가 영상을 수정하고 결과를 확인하는 반복 루프에서는 이 브라우저 오버헤드가 그대로 대기 시간으로 쌓입니다.

`fframes`는 워크스페이스 `Cargo.toml` 기준으로 `svgr-macro`, `fframes-skia-renderer`, `fframes-native-player`, `fframes-three-d`, `fframes-media`(`ffmpeg-sys-fframes` 9.0.0) 등 전용 Rust 크레이트로 렌더링 전 과정을 네이티브화했습니다.

```mermaid
flowchart TD
    code["Rust Video 구현<br>(svgr! 매크로 + timeline! 보간)"] --> svg["프레임별 SVG 트리 생성<br>(svgr / usvgr 0.51)"]
    svg --> extra["확장 레이어 합성<br>(SkSL·Shadertoy GPU 셰이더 / fframes-three-d / Lottie / WebVTT 자막)"]
    extra --> backend{"렌더링 백엔드 선택"}
    backend -->|GPU 기본| skia["fframes-skia-renderer<br>(Skia on Metal / Vulkan)"]
    backend -->|CPU 전용| tiny["tiny-skia<br>(멀티코어 소프트웨어 래스터화)"]
    skia --> encode["ffmpeg-sys-fframes (libav 정적 링크)<br>(VideoToolbox / x264 / x265 / VPX / Opus)"]
    tiny --> encode
    encode --> mp4["최종 MP4 영상 출력"]

    classDef codeTone fill:#c5dcef,stroke:#6d9dc5,color:#333;
    classDef midTone fill:#fde8c0,stroke:#c79c50,color:#333;
    classDef gpuTone fill:#c0ecd3,stroke:#6fa884,color:#333;
    classDef outTone fill:#e0c8ef,stroke:#9871b7,color:#333;
    class code,svg codeTone;
    class extra,backend midTone;
    class skia,tiny,encode gpuTone;
    class mp4 outTone;
```

두 아키텍처의 프레임 생성 경로를 수직으로 비교하면 병목이 어디서 줄어드는지 명확하게 드러납니다.

```mermaid
flowchart TD
    r1["Remotion: React 컴포넌트 상태 계산"] --> r2["헤드리스 Chrome 다중 탭 (예: 8~18탭) 구동"]
    r2 --> r3["DOM 레이아웃·CSS 계산 및 브라우저 래스터화"]
    r3 --> r4["프레임 캡처 후 FFmpeg / MediaBunny 전달"]

    classDef remotionTone fill:#ffc8c4,stroke:#c47b78,color:#333;
    class r1,r2,r3,r4 remotionTone;
```

```mermaid
flowchart TD
    f1["fframes: Rust render_frame() 호출"] --> f2["svgr! SVG 트리 + 텍스트/지오메트리 캐시 조회"]
    f2 --> f3["Skia GPU (Metal/Vulkan) 직접 래스터화"]
    f3 --> f4["인프로세스 libav (FFmpeg 9.0) 하드웨어 인코딩"]

    classDef fframesTone fill:#c0ecd3,stroke:#6fa884,color:#333;
    class f1,f2,f3,f4 fframesTone;
```

---

## 2. "30배 이상 빠르다"는 벤치마크 수치의 정확한 조건

공식 저장소의 `render-bench/vs-remotion/README.md`는 "30배"라는 숫자가 어떤 조건에서 측정되었는지 투명하게 공개하고 있습니다.

### 측정 과제와 설정
- **테스트 씬**: 겹쳐진 원 99,000개와 20개 패널에서 매 프레임 변하는 DM Sans 숫자 1,000개(원 중 10,000개는 반지름이 16~28 SVG 단위로 애니메이션). 1000×1000 viewBox를 **4K(3840×2160)** 로 확대, 필터 없음.
- **출력 규격**: 3프레임 워밍업 후 오디오 없는 **300프레임(10초) H.264 MP4** (30fps, 8 Mbps 목표, GOP 30, 4:2:0).
- **포함 범위**: 렌더링, 변환, 인코더 설정, 인코딩, 드레이닝, 먹싱, 파일 쓰기까지 포함(빌드·브라우저 기동·번들링·워밍업 제외).

### 파이프라인별 실측 결과
공식 표는 M5 Max(각 1회 실행)와 M4 Max(`fframes + Skia GPU` fast shapes / `usvgr 0.46.1` 적용, 1회 실행) 결과를 함께 기록합니다.

- **fframes + Skia GPU (M4 Max)**: `4.074 s`
- **fframes CPU (tiny-skia, M5 Max)**: `69.740 s` (GPU가 17.12배 빠름 / M4 Max 기준 `81.141 s`)
- **Remotion + FFmpeg 18탭 (M5 Max)**: `109.227 s` (GPU가 26.81배 빠름 / 8탭 측정 시 `98.759 s`·24.24배 / M4 Max 기준 `118.680 s`·약 29.1배)
- **Remotion + MediaBunny (M5 Max)**: `121.132 s` (GPU가 29.73배 빠름 / M4 Max 기준 `131.637 s`·약 32.3배)

### 해석 시 반드시 짚어야 할 한계
- 벤치마크 README 스스로 "**이것은 SVG 오버드로우 스트레스 테스트이며, 모든 Remotion 영상에 대한 일반화된 주장이 아니다**"라고 명시합니다.
- `fframes` 두 백엔드는 모두 10만 엔트리 텍스트 캐시를 사용하며, Skia GPU는 세대당 51.2MB 예산의 10만 지오메트리 캐시를 사용합니다.
- 반대로 HTML/CSS 레이아웃, 웹 폰트 렌더링, 기존 React UI 컴포넌트 라이브러리나 캔버스 생태계를 그대로 영상에 재사용해야 하는 프로젝트라면 Remotion 쪽이 구현 생산성에서 유리할 수 있습니다.

---

## 3. AI 에이전트 바이브 코딩과 실시간 네이티브 프리뷰

`fframes`가 강조하는 또 하나의 축은 **에이전트 워크플로** 입니다. 공식 README는 사람이 수천 줄의 모션 그래픽 코드를 직접 짜지 않는다는 전제 아래, 첫 시작 명령으로 에이전트 스킬 설치를 제시합니다.

```sh
npx skills add https://fframes.studio
```

에이전트가 `Video` 트레이트를 구현한 Rust 코드를 작성하면, 사용자는 네이티브 프리뷰 플레이어(`fframes-native-player`)로 즉시 결과를 검증하고 수정 지시를 반복할 수 있습니다.

```mermaid
flowchart TD
    skill["1. 에이전트 스킬 장착<br>(npx skills add https://fframes.studio)"] --> gen["2. AI 에이전트 코드 생성<br>(svgr! + timeline! + 셰이더/자막)"]
    gen --> preview["3. 네이티브 실시간 프리뷰<br>(cargo run --release -- preview)"]
    preview --> scrub["4. 타임라인 스크러빙 및 프레임 점검<br>(최대 4개 씬 트리 버퍼 · 픽셀 버퍼 재사용)"]
    scrub -->|수정 요청| gen
    scrub -->|확정| export["5. Skia GPU + FFmpeg 최종 MP4 렌더링"]

    classDef skillTone fill:#c5dcef,stroke:#6d9dc5,color:#333;
    classDef editTone fill:#fde8c0,stroke:#c79c50,color:#333;
    classDef viewTone fill:#e0c8ef,stroke:#9871b7,color:#333;
    classDef doneTone fill:#c0ecd3,stroke:#6fa884,color:#333;
    class skill skillTone;
    class gen editTone;
    class preview,scrub viewTone;
    class export doneTone;
```

네이티브 프리뷰의 주요 구현 디테일은 다음과 같습니다.

- **인터랙티브 타임라인**: 가로/정사각형 영상은 하단, 세로 영상은 좌측에 필름스트립 타임라인을 배치합니다. `[`와 `]`로 씬 단위 이동, `,`와 `.`로 1프레임 스텝, `Space`로 재생/일시정지, `T`로 타임라인 숨김을 지원합니다.
- **메모리·디코더 최적화**: GPU 프리뷰는 Skia로 윈도우 drawable/swapchain에 직접 렌더링합니다. 기본 버퍼는 최대 4개의 준비된 씬 트리를 유지하고, 타임라인을 드래그할 때는 포인터 아래 프레임만 준비하며 더 이상 참조되지 않는 픽셀 버퍼를 재사용합니다.
- **하드웨어 디코딩 폴백**: macOS에서는 VideoToolbox 하드웨어 디코딩을 우선 시도하고 미지원 포맷은 소프트웨어로 자동 전환합니다(`--software-decode` 강제 옵션 지원).
- **경량 CPU 모드**: `--backend cpu`로 생성한 프로젝트는 Skia 의존성과 `preview` 창을 생략하는 대신 `cargo run --release -- frame 1s`처럼 특정 시점 프레임을 이미지로 뽑아 에이전트나 사람이 검사할 수 있습니다.

---

## 4. 코드 구조와 표현 범위: SVG를 넘어 3D·셰이더·Lottie까지

`fframes`의 기본 작성 단위는 `Video` 트레이트와 `svgr!` 매크로입니다. 프레임 인덱스와 타임라인 보간(`timeline!`, `Easing`)으로 선언형 SVG를 반환합니다.

```rust
impl Video for HelloWorldVideo<'_> {
    const FPS: usize = 30;
    const WIDTH: usize = 1920;
    const HEIGHT: usize = 1080;

    fn duration(&self) -> fframes::Duration<'_> {
        fframes::Duration::Seconds(30.)
    }

    fn audio(&self) -> AudioMap<'_> {
        AudioMap::none()
    }

    fn render_frame(&self, frame: Frame, ctx: &FFramesContext) -> fframes::Svgr<'_> {
        fframes::svgr!(
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1920 1080"
                 width={ctx.current_video_size.width} height={ctx.current_video_size.height}>
                <rect x="400" y="400" width="200" height="200" fill="blue"
                    transform={frame.animate(fframes::timeline!(
                        at 0., animate Transform::translate(0, 0) => Transform::translate(200, 480), Easing::Linear,
                        at 2. => 6.0, animate Transform::translate(200, 480) => Transform::translate(750, -400), Easing::Linear,
                    ))} />
            </svg>
        )
    }
}
```

단순 도형뿐 아니라 저장소의 공식 예제를 보면 표현 범위가 꽤 넓습니다.

- **GPU 셰이더**: `examples/shaders`, `examples/shader-mode`에서 SkSL 배경과 Shadertoy 레이마처, 18개 GPU 셰이더 프로그램을 Skia(Metal/Vulkan) 위에서 SVG와 합성합니다.
- **3D + SVG 중첩**: `fframes-three-d`와 `examples/svg-in-3d`는 회전하는 3D 모니터 화면에 `svgr` UI를 띄우고 그 안에 또 3D 큐브를 넣는 4단계 중첩을 GPU 메모리 안에서 처리합니다.
- **Lottie·자막·오디오 시각화**: Lottie 애니메이션(`examples/lottie`), WebVTT 기반 단어 하이라이트 자막(`examples/captions`), 팟캐스트·틱톡 세로형 오디오 파형(`examples/podcast`, `examples/tiktok`), 컨퍼런스 세션별 스플래시 배치 렌더링(`examples/conference-splash-screen`)을 지원합니다.

---

## 실전 적용 포인트

1. **시작 명령과 프로젝트 생성**:
   ```sh
   # AI 에이전트 스킬 먼저 설치
   npx skills add https://fframes.studio

   # CLI 설치 및 새 프로젝트 생성
   cargo install --locked cargo-fframes
   cargo fframes new my-video --template multi-scene --format landscape --fps 30
   cd my-video && cargo run --release -- preview
   ```
2. **시스템 의존성과 첫 빌드 시간 확인**:
   - macOS(`brew install pkg-config ffmpeg x264 x265 opus nasm ninja`)와 Linux(arm64·x86_64)는 사전 빌드된 Skia·FFmpeg 바이너리를 내려받아 첫 빌드가 빠른 머신 기준 1분 이내에 끝납니다.
   - 지원되지 않는 타깃이나 특수 코덱 조합은 소스 빌드로 폴백되어 최대 약 20분이 걸릴 수 있습니다.
   - Windows는 소스 빌드를 지원하지 않으며 사전 빌드된 **FFmpeg 9.0** 공유 빌드(`FFMPEG_DIR`)와 LLVM(`LIBCLANG_PATH`) 설정이 필요합니다.
3. **CI 캐싱 시 `build-portable` 피처 고려**: 네이티브 리눅스/macOS CI에서 FFmpeg 소스 빌드 캐시를 다른 CPU 러너에 복원하면 `-march=native` 때문에 `SIGILL`이 발생할 수 있으므로, 배포·캐시 환경에서는 `fframes`의 `build-portable` 피처를 켜는 것이 안전합니다.
4. **폰트 누락 점검**: 렌더링된 텍스트 폰트가 다를 때는 `inspect` 경고를 확인하고, 폰트 파일을 프로젝트의 `media/` 폴더에 넣은 뒤 정확한 패밀리 이름으로 지정해야 합니다.

---

## 핵심 요약

- `dmtrKovalenko/fframes`는 헤드리스 브라우저 없이 **Rust(`svgr!`) + Skia GPU(Metal/Vulkan) + FFmpeg(libav 정적 링크)** 로 영상을 코드로 렌더링하는 MIT 라이선스 프레임워크입니다.
- 공식 4K SVG 오버드로우 벤치마크(원 99,000개 + 숫자 1,000개, 300프레임 H.264)에서 `fframes + Skia GPU`는 `4.074 s`를 기록해 Remotion + FFmpeg(109.2~118.7 s) 대비 약 26.8~29.1배, Remotion + MediaBunny(121.1~131.6 s) 대비 약 29.7~32.3배 빨랐습니다.
- 다만 이 수치는 SVG 대량 오버드로우 스트레스 테스트 기준이며, 기존 React/CSS 웹 UI를 그대로 영상에 재활용해야 하는 워크플로와는 비교 축이 다릅니다.
- `npx skills add https://fframes.studio`로 에이전트 스킬을 바로 연결하고, `fframes-native-player` 실시간 프리뷰로 씬 스크러빙과 빠른 반복 수정을 수행할 수 있습니다.

---

## 결론

`fframes`는 "AI 에이전트가 영상을 코드로 반복 생성할 때 가장 큰 병목이 무엇인가"라는 질문에 **브라우저 제거와 네이티브 실시간 프리뷰** 로 답한 프로젝트입니다.

React/CSS 생태계를 그대로 써야 한다면 여전히 Remotion이 편하지만, 모션 그래픽·데이터 시각화·자막·배치 렌더링처럼 **반복 생성 속도와 4K 렌더링 처리량** 이 중요한 AI 영상 파이프라인이라면 `fframes`는 확실히 테스트해 볼 가치가 있는 선택지입니다.
