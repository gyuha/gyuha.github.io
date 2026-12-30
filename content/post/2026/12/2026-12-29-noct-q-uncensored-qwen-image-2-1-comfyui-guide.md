---
title: "Noct-Q-Uncensored-Qwen-Image-2.1 기술 정리: 8~12GB VRAM에서 ComfyUI로 돌리는 INT8 실사 이미지 모델"
date: 2026-12-29T13:24:00+09:00
draft: false
categories:
  - AI
tags:
  - ai
  - prompt-engineering
  - workflow
description: "X(@Linwzot)와 Hugging Face 모델 저장소(Noctaluna/Noct-Q-Uncensored-Qwen-Image-2.1, 다운로드 33.5만 회)를 바탕으로 Qwen-Image-2.1 기반 커뮤니티 파생 모델 Noct Q V4의 INT8 convrot 7.3GB 사양, ComfyUI 3종 필수 파일 구성, CFG 3 vs CFG 1 트레이드오프, 자연어 프롬프트 방식 및 비상업적 라이선스 조건을 정리합니다."
---

로컬 환경에서 최신 오픈웨이트 이미지 생성 모델을 구동할 때 가장 큰 장벽은 VRAM 용량과 복잡한 LoRA·커스텀 노드 조합입니다. X의 `@Linwzot` 이 소개한 **Noct-Q-Uncensored-Qwen-Image-2.1**(Noct Q)은 `Qwen/Qwen-Image-2.1` 의 트랜스포머 가중치를 수정·병합한 커뮤니티 파생 모델로, **INT8(`convrot`) 양자화 기준 7.3GB** 용량에 맞춰 **8~12GB VRAM GPU** 와 **ComfyUI 0.37+ 코어 노드** 만으로 실사 사진·일러스트 생성 및 이미지 편집을 수행할 수 있도록 구성되었습니다. 단, 이 모델은 **성인 대상(`not-for-all-audiences`) 및 비상업적 용도 전용(Qwen Research License)** 으로 배포되므로, 원문 트윗과 Hugging Face 공식 모델 카드의 기술 사양·디렉터리 구성·라이선스 조건을 객관적으로 정리합니다.

<!--more-->

## Sources

- **원본 X 포스트**: https://x.com/Linwzot/status/2137462305470259304 (작성자: `搬砖阿灿` `@Linwzot`, 2026-12-28 — 추출 방식: FxTwitter API)
- **Hugging Face 모델 저장소**: https://huggingface.co/Noctaluna/Noct-Q-Uncensored-Qwen-Image-2.1 (추출 방식: Hugging Face Model API & README — 2026-12-29 기준 누적 다운로드 335,425회 / 좋아요 984개 / `Qwen Research License Agreement` 비상업적 전용 / 성인 대상 표시)

---

## 1. 모델 개요: Qwen-Image-2.1 파생 구조와 V4 핵심 특징

`Noct-Q-Uncensored-Qwen-Image-2.1` 은 `Qwen/Qwen-Image-2.1` 을 베이스로 트랜스포머 가중치를 수정·병합(merge)한 단일 파일 확산 모델(`diffusion-single-file`)입니다. 트윗과 공식 모델 카드가 강조하는 기술적 특징은 네 가지입니다.

1. **별도 LoRA 없는 내장 표현력**: 특정 스타일이나 무검열 실사 표현을 위해 외부 LoRA를 덧붙일 필요 없이 베이스 가중치에 직접 반영되어 있으며, **트리거 워드(trigger word)** 도 요구하지 않습니다.
2. **8~12GB VRAM 대응 INT8 (`convrot`) 양자화**: `NoctQ_V4_int8_convrot.safetensors` 파일 크기는 약 **7.3GB** 로, 중급 소비자용 GPU에서도 ComfyUI 0.37 이상 코어 노드만으로 구동할 수 있습니다. (더 다양한 정밀도인 `int4`, `fp8`, `bf16`, `fp16` 파일은 제작자의 Civitai 페이지에 별도 제공됩니다.)
3. **V4의 지시 반영률 및 다목적 생성**: 제작자 설명에 따르면 V4는 이전 버전(V3) 대비 복합 인물 장면 지시 반영률이 약 3배 향상되었으며, 주광·플래시·야간 조명 기반 실사 표현뿐 아니라 **간판·라벨의 가독성 있는 텍스트 렌더링**, **애니메이션·페인팅 일러스트**, 그리고 ComfyUI의 Qwen Image 2.1 **이미지 편집 템플릿** 까지 동일 파일로 지원합니다.
4. **연령 제한 및 비상업적 라이선스**: 원문 트윗과 모델 카드 모두 **미성년자 이용 불가(`not-for-all-audiences`)** 와 **Qwen Research License Agreement에 따른 비상업적 용도 제한** 을 명시하고 있습니다.

---

## 2. ComfyUI 필수 구성 요소 3종과 디렉터리 배치

트윗에서 가장 주의해야 할 점으로 짚은 부분은 "**7.3GB 파일은 확산 모델 가중치(Diffusion Model)만 포함하고 있어 Text Encoder와 VAE를 반드시 별도로 준비해야 한다**" 는 것입니다. Hugging Face 공식 README 기준 ComfyUI에 배치해야 할 3개 핵심 파일과 경로는 다음과 같습니다.

| 구성 요소 | 파일명 | 배치 경로 (ComfyUI 기준) | 비고 |
|---|---|---|---|
| **Diffusion Model (V4)** | `NoctQ_V4_int8_convrot.safetensors` (7.3 GB) | `models/diffusion_models/` | 8~12GB VRAM, ComfyUI 0.37+ 코어 노드 전용 |
| **Text Encoder** | `qwen3vl_8b_int8_convrot.safetensors` | `models/text_encoders/` | `Comfy-Org/Qwen-Image-2.1` 저장소에서 별도 다운로드 |
| **VAE** | `qwen_image_2.1_vae_bf16.safetensors` | `models/vae/` | `Comfy-Org/Qwen-Image-2.1` 저장소에서 별도 다운로드 |
| **Workflow** | `NoctQ_V4_workflow.json` | ComfyUI 캔버스에 드래그 앤 드롭 | 권장 샘플러·스텝·네거티브 프롬프트 사전 설정 포함 |

```mermaid
flowchart TD
    P["자연어 문장 프롬프트 입력"] --> TE["Text Encoder<br>qwen3vl_8b_int8_convrot.safetensors<br>(models/text_encoders/)"]
    TE --> DM["Diffusion Model (7.3 GB)<br>NoctQ_V4_int8_convrot.safetensors<br>(models/diffusion_models/)"]
    WF["NoctQ_V4_workflow.json<br>(25 steps · euler · simple · cfg 3)"] --> DM
    DM --> VAE["VAE 디코더<br>qwen_image_2.1_vae_bf16.safetensors<br>(models/vae/)"]
    VAE --> IMG["최종 이미지 출력<br>(권장 예시: 1024x1536 포트레이트)"]

    classDef inTone fill:#c5dcef,stroke:#6b9bc3,color:#333
    classDef compTone fill:#e0c8ef,stroke:#936bb0,color:#333
    classDef cfgTone fill:#fde8c0,stroke:#c99a49,color:#333
    classDef outTone fill:#c0ecd3,stroke:#5ca378,color:#333

    class P inTone
    class TE,DM,VAE compTone
    class WF cfgTone
    class IMG outTone
```

---

## 3. 권장 추론 파라미터와 CFG 3 vs CFG 1 트레이드오프

공식 모델 카드와 내장 `NoctQ_V4_workflow.json` 이 제시하는 기본 추론 설정은 다음과 같습니다.
- **스텝 / 샘플러 / 스케줄러**: `25 steps`, `euler`, `simple`
- **권장 해상도 예시**: `1024x1536` (세로 포트레이트)
- **CFG 선택**: 기본 권장값은 `cfg 3` 이며, 속도 우선 테스트 시 `cfg 1` 을 선택할 수 있습니다.

### CFG 3 모드 (품질·제어 우선, 기본 권장)

```mermaid
flowchart TD
    C3A["CFG = 3 + 네거티브 프롬프트 활성"] --> C3B["조건부 + 비조건부 2회 추론 패스"]
    C3B --> C3C["원치 않는 아티팩트 억제 · 프롬프트 충실도 확보"]

    classDef cfgTone fill:#c5dcef,stroke:#6b9bc3,color:#333
    classDef procTone fill:#e0c8ef,stroke:#936bb0,color:#333
    classDef okTone fill:#c0ecd3,stroke:#5ca378,color:#333

    class C3A cfgTone
    class C3B procTone
    class C3C okTone
```

### CFG 1 모드 (속도 우선, 네거티브 프롬프트 무시)

```mermaid
flowchart TD
    C1A["CFG = 1 설정"] --> C1B["단일 패스 추론 → 생성 속도 약 2배 향상"]
    C1B --> C1C["네거티브 프롬프트는 무시됨<br>(빠른 구도 탐색 · 프리뷰 용도에 적합)"]

    classDef cfgTone fill:#fde8c0,stroke:#c99a49,color:#333
    classDef fastTone fill:#c5dcef,stroke:#6b9bc3,color:#333
    classDef warnTone fill:#ffc8c4,stroke:#c96b65,color:#333

    class C1A cfgTone
    class C1B fastTone
    class C1C warnTone
```

---

## 4. Qwen-Image-2.1 문장형 프롬프트 작성법과 라이선스 유의사항

### 태그 나열이 아닌 '사진 캡션형 자연어 문장' 작성

`Qwen-Image-2.1` 은 `qwen3vl_8b` 비전-언어 텍스트 인코더를 사용하기 때문에 구세대 확산 모델처럼 쉼표로 끊긴 태그 리스트(`masterpiece, best quality, ...`)보다 **완성된 사진을 묘사하는 자연어 산문(prose)** 을 훨씬 정확하게 해석합니다. 공식 README가 권장하는 문장 구조는 다음 순서를 따릅니다.

1. **샷 종류 (Shot type)**: 예 — 클로즈업, 미디엄 샷, 풀바디 포트레이트
2. **피사체 (Subject)**: 성인 연령대 명시(예: `"a woman in her twenties"`)
3. **행동 (Action)**: 피사체가 무엇을 하고 있는지
4. **장소 (Setting)**: 구체적인 실내·실외 배경과 소품
5. **조명과 프레이밍 (Lighting & Framing)**: 주광·플래시·야간 조명과 카메라 구도

```mermaid
flowchart TD
    S1["1. 샷 종류<br>(포트레이트 · 와이드 샷)"] --> S2["2. 피사체 명시<br>(성인 연령대 · 외형 묘사)"]
    S2 --> S3["3. 행동 & 장소<br>(동작 · 구체적 공간 배경)"]
    S3 --> S4["4. 조명 & 프레이밍<br>(주광/플래시/야간 · 카메라 구도)"]

    classDef stepTone fill:#c5dcef,stroke:#6b9bc3,color:#333
    classDef outTone fill:#c0ecd3,stroke:#5ca378,color:#333

    class S1,S2,S3 stepTone
    class S4 outTone
```

### 라이선스 및 책임 있는 사용 조건

- **비상업적 용도 한정**: 베이스 모델인 `Qwen/Qwen-Image-2.1` 의 **Qwen Research License Agreement** 를 승계하므로 상업적 서비스·유료 제품 제작에 사용할 수 없습니다.
- **성인 대상 및 법적·윤리적 경계**: `not-for-all-audiences` 태그가 지정된 무검열 파생 모델이므로 미성년자 접근을 차단해야 하며, 실존 인물 초상권 침해나 불법적·비동의 합성물 생성에 악용되지 않도록 로컬 연구·테스트 범위 내에서 책임 있게 다뤄야 합니다.

---

## 핵심 요약

- **8~12GB VRAM 대응 7.3GB INT8 모델**: `NoctQ_V4_int8_convrot.safetensors` 는 `Qwen/Qwen-Image-2.1` 기반 커뮤니티 병합 모델로, ComfyUI 0.37+ 코어 노드만으로 별도 LoRA 없이 구동됩니다.
- **3종 파일 분리 준비 필수**: 7.3GB 모델 가중치(`models/diffusion_models/`) 외에 `qwen3vl_8b_int8_convrot.safetensors`(`models/text_encoders/`)와 `qwen_image_2.1_vae_bf16.safetensors`(`models/vae/`)를 함께 받아야 합니다.
- **권장 설정과 속도 옵션**: 기본 `25 steps / euler / simple / cfg 3` (1024×1536)이 권장되며, `cfg 1` 은 약 2배 빠르지만 네거티브 프롬프트를 무시합니다.
- **자연어 캡션 프롬프트 & 비상업 라이선스**: 트리거 워드 없이 완성된 사진 캡션처럼 문장으로 작성해야 하며, **Qwen Research License(비상업적 전용)** 및 **성인 대상(`not-for-all-audiences`)** 조건을 반드시 준수해야 합니다.

---

## 결론

`Noct-Q-Uncensored-Qwen-Image-2.1` 은 최신 Qwen-Image-2.1 계열 아키텍처를 `int8_convrot` 양자화로 7.3GB까지 압축해 일반 소비자용 GPU(8~12GB VRAM)와 ComfyUI 표준 노드 환경에 안착시킨 사례입니다. 별도 LoRA 체인 없이 문장형 프롬프트와 텍스트 렌더링, 이미지 편집까지 한 번에 다룰 수 있다는 점은 로컬 이미지 생성 워크플로우 관점에서 참고할 만하며, 실제 테스트 시에는 Text Encoder·VAE 3종 구성과 비상업·연령 제한 라이선스 조건을 먼저 확인하는 것이 안전합니다.
