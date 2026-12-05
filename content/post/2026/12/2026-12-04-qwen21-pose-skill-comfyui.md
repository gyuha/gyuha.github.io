---
title: "Qwen-Image 2.1 포즈 스킬을 ComfyUI 파이프라인으로 읽는 법"
date: 2026-12-04T00:00:00+09:00
draft: false
categories:
  - Developer Tools
tags:
  - ai
  - workflow
  - python
description: "qwen21-nsfw-pose-skill의 3D 포즈 제어, ComfyUI 라우트, 의존성과 라이선스, 안전한 사용 경계를 정리합니다."
---

X의 `@shenxiankk` 게시물은 **qwen21-nsfw-pose-skill**이라는 오픈소스를 소개하며, Qwen-Image 2.1과 ComfyUI를 조합해 136개의 3D 포즈를 선택할 수 있다고 설명합니다. 이 저장소는 단순한 프롬프트 모음이 아니라 모델·LoRA·VNCCS 포즈 노드·실행 스크립트를 묶은 로컬 파이프라인입니다. 다만 성인용 출력이 가능한 도구인 만큼, 이 글은 생성 결과보다 구조와 운영 조건을 설명하고, 실제 인물의 이미지·미성년자·비동의 합성은 명확히 배제합니다.

<!--more-->

## Sources

- [X 원문: qwen21-nsfw-pose-skill 소개](https://x.com/shenxiankk/status/2128313521171824952) — X syndication `tweet-result` 추출
- [qwen21-nsfw-pose-skill 공식 저장소](https://github.com/Arekejoker/qwen21-nsfw-pose-skill) — 공식 GitHub 검색 결과 및 README 확인
- [공식 README 영문판](https://github.com/Arekejoker/qwen21-nsfw-pose-skill/blob/main/README.en.md) — GitHub 원문 확인
- [공식 SKILL.md](https://github.com/Arekejoker/qwen21-nsfw-pose-skill/blob/main/SKILL.md) — GitHub 원문 확인
- [ComfyUI용 설치 안내](https://github.com/Arekejoker/qwen21-nsfw-pose-skill/blob/main/install/setup.md) — GitHub 원문 확인
- [Qwen-Image 공식 저장소](https://github.com/QwenLM/Qwen-Image) — 공식 저장소 검색 결과 확인

## 136개 포즈의 정체

게시물의 “136가지 포즈”는 모델이 텍스트만으로 136개 동작을 완벽히 기억한다는 뜻이 아닙니다. 저장소는 MakeHuman 메시와 three.js로 렌더링한 **질감 없는 3D 마네킹**의 뼈 회전 JSON을 VNCCS PoseStudio에 공급합니다. 공개 포즈 저장소에서 모은 항목과 프로젝트가 직접 선별한 로컬 포즈를 합쳐 136개를 구성하며, 각 포즈는 사람 사진이 아니라 구조화된 골격 데이터입니다.

```mermaid
flowchart TD
    request[사용자가 원하는 장면·포즈] --> catalog[포즈 카탈로그 검색]
    catalog --> bone[뼈 회전 JSON 선택]
    bone --> mannequin[3D 마네킹 렌더링]
    mannequin --> comfy[ComfyUI Qwen-Image 2.1 워크플로]
    comfy --> result[새 이미지 출력]

    classDef inputTone fill:#c5dcef,stroke:#6d9dc5,color:#333;
    classDef dataTone fill:#fde8c0,stroke:#c79c50,color:#333;
    classDef processTone fill:#c0ecd3,stroke:#6fa884,color:#333;
    classDef outputTone fill:#e0c8ef,stroke:#9871b7,color:#333;
    class request inputTone;
    class catalog,bone dataTone;
    class mannequin,comfy processTone;
    class result outputTone;
```

이 방식이 중요한 이유는 사진을 포즈 참조로 넣었을 때 생기는 혼동을 줄이기 때문입니다. 저장소 문서도 사람 사진이나 일러스트를 포즈 참조로 사용하지 말고, 텍스처가 없는 3D 마네킹 렌더를 사용하라고 안내합니다. 사진을 넣으면 모델이 참조 인물을 두 번째 인물로 합성하거나, 참조 인물 자체를 다시 그릴 수 있습니다.

## 네 가지 실행 라우트

저장소는 목적에 따라 네 가지 경로를 나눕니다.

1. **T2I**: 텍스트에서 새 이미지를 생성합니다. 기본 NSFW LoRA가 포함된 레시피를 사용합니다.
2. **Edit**: 기존 캐릭터 이미지의 포즈를 바꾸는 편집 경로입니다.
3. **스크립트 포즈 전송**: 3D 마네킹 렌더를 참조로 사용하며 브라우저 없이 실행합니다.
4. **VNCCS PoseStudio**: 포즈 라이브러리에서 정확한 포즈를 선택하고 브라우저 자동화로 ComfyUI를 조작합니다.

```mermaid
flowchart TD
    goal{목표는 무엇인가?} -->|새 장면| t2i[T2I + LoRA]
    goal -->|캐릭터 포즈 변경| edit[Edit 경로]
    goal -->|마네킹 참조| transfer[스크립트 포즈 전송]
    goal -->|카탈로그의 정확한 포즈| studio[VNCCS PoseStudio]
    t2i --> output[ComfyUI 출력]
    edit --> output
    transfer --> output
    studio --> output

    classDef decisionTone fill:#fde8c0,stroke:#c79c50,color:#333;
    classDef routeTone fill:#c0ecd3,stroke:#6fa884,color:#333;
    classDef outputTone fill:#e0c8ef,stroke:#9871b7,color:#333;
    class goal decisionTone;
    class t2i,edit,transfer,studio routeTone;
    class output outputTone;
```

각 라우트의 책임을 분리하면 디버깅이 쉬워집니다. 포즈만 잘못되었는지, LoRA가 해부학적 표현을 바꾸었는지, 프롬프트가 장면을 망가뜨렸는지를 한 번에 추측하지 않고 단계별로 확인할 수 있습니다.

## ComfyUI 쪽에 필요한 것

저장소 자체에는 스크립트와 워크플로 JSON이 들어 있지만, 모델 가중치와 일부 노드는 별도로 설치해야 합니다. 설치 안내는 Qwen-Image 2.1의 diffusion model·텍스트 인코더·VAE 세 파일을 기본으로 요구하며, 목적에 따라 NSFW LoRA, VNCCS PoseStudio LoRA, `ComfyUI_VNCCS_Utils` 커스텀 노드와 포즈 저장소를 추가합니다.

```mermaid
flowchart TD
    base[Qwen-Image 2.1<br>diffusion + text encoder + VAE] --> comfy[ComfyUI]
    lora[선택한 LoRA] --> comfy
    node[VNCCS_Utils 커스텀 노드] --> comfy
    poses[원격 포즈 저장소 + 로컬 포즈] --> comfy
    browser[Playwright / CDP 브라우저<br>Route ④에서만 필요] --> comfy
    comfy --> check[doctor.py와 포즈 수·노드 상태 점검]

    classDef dependencyTone fill:#c5dcef,stroke:#6d9dc5,color:#333;
    classDef runtimeTone fill:#c0ecd3,stroke:#6fa884,color:#333;
    classDef verifyTone fill:#fde8c0,stroke:#c79c50,color:#333;
    class base,lora,node,poses,browser dependencyTone;
    class comfy runtimeTone;
    class check verifyTone;
```

공식 문서는 `doctor.py`를 먼저 실행해 ComfyUI 연결, 모델·LoRA, VNCCS 노드, 포즈 라이브러리, 브라우저 백엔드를 읽기 전용으로 점검하도록 합니다. Route ④는 CDP 브라우저까지 필요하므로, 단순히 모델 파일만 내려받는다고 바로 동작하지 않습니다. 또한 기본 모델 파일만 약 16GB이며, 저장소는 24GB VRAM과 32–64GB RAM을 권장합니다. 이 수치는 프로젝트의 참고 요구사항이지 모든 하드웨어에서 보장되는 성능은 아닙니다.

## 라이선스와 데이터 출처를 따로 관리하기

원본 코드와 문서는 Apache-2.0으로 배포되지만, 모델·LoRA·샘플 이미지·포즈 라이브러리의 권리는 각각 다릅니다. README는 Civitai, Hugging Face, MIUProject, Totemistyk 등 제3자 자산이 Apache-2.0의 적용 대상이 아니며, 원 저작자의 조건을 따라야 한다고 명시합니다.

따라서 다음을 하나의 “오픈소스”라는 말로 뭉뚱그리면 안 됩니다.

- **코드 라이선스**: 스크립트·워크플로·문서의 사용·수정 조건
- **모델 라이선스**: Qwen-Image 2.1 가중치의 사용 조건
- **LoRA 라이선스**: Civitai나 Hugging Face에 게시된 각 파일의 조건
- **참조 이미지 라이선스**: 상업적 사용·재배포·캐시 저장 가능 여부
- **출력물 책임**: 실존 인물의 초상권, 동의, 플랫폼 정책

```mermaid
flowchart TD
    asset[다운로드할 자산] --> code{코드·문서인가?}
    asset --> model{모델·LoRA인가?}
    asset --> ref{포즈·참조 이미지인가?}
    code --> apache[Apache-2.0 확인]
    model --> vendor[각 제공자의 모델 약관 확인]
    ref --> source[원 저작자·상업/재배포 조건 확인]
    apache --> record[라이선스와 버전을 기록]
    vendor --> record
    source --> record
    record --> use[허용 범위 안에서만 사용]

    classDef assetTone fill:#c5dcef,stroke:#6d9dc5,color:#333;
    classDef checkTone fill:#fde8c0,stroke:#c79c50,color:#333;
    classDef recordTone fill:#c0ecd3,stroke:#6fa884,color:#333;
    classDef resultTone fill:#e0c8ef,stroke:#9871b7,color:#333;
    class asset assetTone;
    class code,model,ref,apache,vendor,source checkTone;
    class record recordTone;
    class use resultTone;
```

## 성인용 이미지 파이프라인의 안전 경계

이 저장소는 성인용 LoRA와 성적 표현을 포함할 수 있습니다. 기술적으로 가능하다는 이유만으로 모든 사용이 허용되는 것은 아닙니다. 특히 실제 인물의 사진을 동의 없이 성적 이미지로 변환하거나, 미성년자로 해석될 수 있는 캐릭터를 만들거나, 생성물을 사칭·협박·유포에 사용하는 행위는 피해야 합니다.

안전한 실험을 위해서는 입력과 출력 모두를 통제해야 합니다.

1. 성인임이 분명한 **가상 캐릭터** 또는 직접 제작한 3D 마네킹만 사용합니다.
2. 실제 인물의 얼굴·사진·이름을 포즈 참조로 넣지 않습니다.
3. 모델과 LoRA의 라이선스, 플랫폼의 성인 콘텐츠 정책을 확인합니다.
4. 출력 폴더와 캐시를 비공개로 유지하고, 공유 전 메타데이터와 출처를 점검합니다.
5. 자동화 에이전트가 생성·게시까지 이어지지 않도록 승인 단계를 둡니다.

## 핵심 요약

- `qwen21-nsfw-pose-skill`은 Qwen-Image 2.1과 ComfyUI를 묶은 로컬 이미지 파이프라인입니다.
- 136개 포즈는 텍스트 기억이 아니라 3D 마네킹의 뼈 회전 데이터와 VNCCS 워크플로로 구현됩니다.
- T2I, Edit, 스크립트 포즈 전송, VNCCS PoseStudio의 네 라우트가 목적별로 나뉩니다.
- 모델·LoRA·참조 포즈의 라이선스는 서로 다르므로 자산별로 확인해야 합니다.
- 성인용 기능은 가상·성인 캐릭터, 동의, 초상권, 비공개 보관을 전제로 다뤄야 합니다.

## 결론

이 프로젝트의 핵심은 “NSFW 이미지를 한 번에 생성하는 프롬프트”보다 **포즈를 구조화하고 ComfyUI 그래프로 재현하는 방법**에 있습니다. 3D 마네킹과 포즈 JSON을 중간 표현으로 두면 포즈 선택, 캐릭터 일관성, 워크플로 디버깅을 분리할 수 있습니다.

다만 오픈소스 코드가 있다고 해서 모델·LoRA·샘플까지 자유롭게 재배포할 수 있는 것은 아닙니다. 성인용 생성 기능을 시험한다면 먼저 라이선스와 동의 조건을 확인하고, 실제 인물과 미성년자 관련 입력을 차단한 뒤, 로컬·비공개 환경에서 단계별로 검증하는 것이 안전한 사용 순서입니다.
