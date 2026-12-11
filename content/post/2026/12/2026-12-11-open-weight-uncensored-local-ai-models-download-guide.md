---
title: "미국 TRACE Act 발의와 로컬 AI 대비: 고성능 오픈웨이트·무검열 모델 및 실행 도구 총정리"
date: 2026-12-11T05:50:00+09:00
draft: false
categories:
  - AI
tags:
  - llm
  - ai
  - security
description: "2026년 12월 미국 하원 TRACE Act 발의를 계기로 다시 주목받는 독립 로컬 AI 실행 환경을 정리합니다. @dubidubabap가 정리한 고성능 무검열·공식 오픈웨이트 모델, VRAM/RAM별 선택 기준, GGUF 양자화 가이드, 8대 로컬 실행 도구와 장기 보관 체크리스트를 다룹니다."
---

2026년 12월 9일, 미국 하원에서 **TRACE Act** 가 초당적으로 발의되면서 오픈웨이트 AI 모델 배포 플랫폼 규제 논의가 본격화됐습니다. 아직 법안이 통과된 상태는 아니지만, 특정 클라우드 기업의 가격·답변 정책이나 규제 변화에 휘둘리지 않고 **독립적인 로컬 AI 실행 환경** 을 확보하려는 움직임이 빠르게 커지고 있습니다.

X의 ByungJun Ahn(`@dubidubabap`)이 2026년 12월 11일 기준으로 정리한 **고성능 오픈웨이트·무검열(Uncensored/Abliterated) 모델 다운로드 가이드** 와 로컬 실행 스택, 사양별 선택 기준을 TRACE Act 배경과 함께 체계적으로 정리합니다.

<!--more-->

## Sources

- [X 원문: @dubidubabap — 고성능 오픈웨이트 AI 모델 및 무검열 모델 다운로드 총정리 (2026.12.11)](https://x.com/dubidubabap/status/2131054340744118714) — `api.fxtwitter.com` JSON 추출
- [미국 하원 TRACE Act 보도 배경: Josh Gottheimer · John Moolenaar 초당적 법안 발의](https://www.androidheadlines.com/) — Hugging Face·GitHub 대상 KYC 신원 확인 의무화 법안 발의(2026년 12월, 위원회 회부 단계) 교차 확인

---

## 1. 배경: 미국 하원 TRACE Act와 독립 로컬 AI의 필요성

2026년 12월 미국 하원 조시 고트하이머(Josh Gottheimer, 민) 의원과 존 물리나(John Moolenaar, 공) 의원이 초당적으로 발의한 **TRACE Act** 는 Hugging Face와 GitHub 같은 모델·코드 배포 플랫폼을 직접 지목해 **KYC(신원 확인)** 의무를 부과하는 내용을 담고 있습니다.

- **핵심 골자**: 중국·이란·북한 등 미국이 우려국(Countries of Concern)으로 분류한 국가에서 개발된 고성능 오픈웨이트 AI 모델이나 상무부 기준을 넘는 프론티어 모델·자율 에이전트 도구를 업로드하거나 다운로드할 때 이용자 실명 신원을 확인하도록 요구합니다.
- **벌칙 조항 및 현재 상태**: 미이행 플랫폼에 최대 5만 달러, 우회 이용자 개인에게 최대 1만 달러의 벌금을 부과하는 안이 포함됐으며, 2026년 12월 현재 하원 발의 및 위원회 회부 단계로 아직 입법이 완료되지는 않았습니다.
- **로컬 AI 대비의 의미**: 클라우드 AI는 기업의 가격 정책·사용량 제한·검열 정책·서비스 종료·규제 변화에 직접 노출됩니다. 반면 로컬 AI는 모델 가중치와 실행 환경을 확보해 두면 인터넷 연결 없이도 내부 문서와 개인정보를 외부 서버로 보내지 않고 독립적으로 운용할 수 있습니다.

```mermaid
flowchart TD
    bill["미국 하원 TRACE Act 발의 (2026.12)<br>(Hugging Face · GitHub 업로드/다운로드 KYC 논의)"] --> risk["클라우드·플랫폼 의존 리스크 확대<br>(정책 변경 · 접근 제한 · 가격/검열 변동)"]
    risk --> local["독립 로컬 AI 스택 확보"]
    local --> weights["1. 모델 가중치 확보<br>(공식 원본 Safetensors + 무검열 GGUF)"]
    local --> runtime["2. 로컬 추론 런타임<br>(LM Studio · Ollama · llama.cpp · vLLM)"]
    local --> backup["3. 오프라인 백업 아카이브<br>(토크나이저 · 설정 · 라이선스 · 1~8TB 저장장치)"]

    classDef lawTone fill:#ffc8c4,stroke:#c47b78,color:#333;
    classDef midTone fill:#fde8c0,stroke:#c79c50,color:#333;
    classDef locTone fill:#c5dcef,stroke:#6d9dc5,color:#333;
    classDef stepTone fill:#c0ecd3,stroke:#6fa884,color:#333;
    class bill,risk lawTone;
    class local locTone;
    class weights,runtime,backup stepTone;
```

---

## 2. 고성능 무검열(Uncensored / Abliterated) 로컬 모델 5선

커뮤니티에서 `Uncensored`, `Abliterated`, `Heretic` 키워드로 배포되는 파생 모델은 기존 모델의 과도한 답변 거부 성향을 줄인 버전입니다. 다만 가중치 수정 과정에서 추론 정확성이나 안정성이 일부 저하될 수 있으므로, 원문은 **공식 원본 모델도 함께 확보할 것** 을 권장합니다.

1. **Qwen4-35B-A3B Uncensored Heretic V2** ([Hugging Face](https://huggingface.co/OS-Software/Qwen4-35B-A3B-Uncensored-Heretic-v2-GGUF))
   - **용도**: 범용 추론, 코딩, 에이전트, 다국어
   - **특징**: MoE(Mixture of Experts) 아키텍처. Q4 기준 약 25GB(추가 파일 포함 약 36GB)로 최신 범용 로컬 AI 주력 후보입니다.
2. **Qwen3.8-27B Abliterated** ([Hugging Face](https://huggingface.co/huihui-ai/Huihui-Qwen3.8-27B-abliterated-GGUF))
   - **용도**: 한국어, 글쓰기, 웹소설, 리서치, 코딩
   - **특징**: 27B Dense 모델. Q4 기준 약 17GB로 일반 소비자용 고성능 PC에서 균형 있게 쓰기 좋습니다.
3. **Qwen3-Coder-Next 80B Uncensored Heretic** ([Hugging Face](https://huggingface.co/llmfan46/Qwen3-Coder-Next-Uncensored-Heretic-GGUF))
   - **용도**: 코딩 및 소프트웨어 개발 특화
   - **특징**: 전체 80B 파라미터 중 토큰당 약 3B만 활성화되는 희소 구조. Q4 기준 약 45~50GB이며 GPU VRAM과 시스템 RAM을 함께 쓰는 오프로딩 방식으로 구동할 수 있습니다.
4. **Ornith 1.5 9B Uncensored** ([Hugging Face](https://huggingface.co/mradermacher/Ornith-1.5-9B-uncensored-GGUF))
   - **용도**: 경량 범용 AI
   - **특징**: Q4 기준 약 5.7GB, Q8 기준 약 9.6GB로 일반 게이밍 GPU에서도 쾌적하게 돌아갑니다.
5. **Qwen3.8-Flash-Next Abliterated** ([Hugging Face](https://huggingface.co/SC117/Qwen3.8-Flash-Next-GSQ-RCO-abliterated-GGUF))
   - **용도**: 복잡한 추론 및 대형 개발 업무
   - **특징**: IQ3 양자화 기준 약 76~84GB로 대용량 시스템 RAM 또는 Apple Silicon 통합 메모리 환경에 적합합니다.

---

## 3. 장기 보존 가치가 높은 공식 오픈웨이트 모델 9선 & 전문 저장소

무검열 여부와 무관하게 성능과 장기 보존 가치 측면에서 확보해 둘 만한 공식 원본 모델 목록입니다. 초대형 모델은 수백 GB~TB 단위 저장공간이 필요하므로 개인 사용자는 9B~35B급부터 시작하는 것이 현실적입니다.

- **Kimi K3.1 Pro**: [moonshotai/Kimi-K3.1-Pro](https://huggingface.co/moonshotai/Kimi-K3.1-Pro)
- **DeepSeek V4.1 Flash**: [deepseek-ai/DeepSeek-V4.1-Flash-1017](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017)
- **GLM-5.3 Flash**: [zai-org/GLM-5.3-Flash](https://huggingface.co/zai-org/GLM-5.3-Flash)
- **Qwen3.8 Flash Next**: [Qwen/Qwen3.8-Flash-Next](https://huggingface.co/Qwen/Qwen3.8-Flash-Next)
- **Qwen4-35B-A3B**: [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)
- **Qwen3.8-27B**: [Qwen/Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B)
- **Qwen3-Coder-Next**: [Qwen/Qwen3-Coder-Next](https://huggingface.co/Qwen/Qwen3-Coder-Next)
- **OpenAI GPT-OSS 120B**: [openai/gpt-oss-120b](https://huggingface.co/openai/gpt-oss-120b)
- **OpenAI GPT-OSS 20B**: [openai/gpt-oss-20b](https://huggingface.co/openai/gpt-oss-20b)

### 신뢰할 만한 양자화·무검열 커뮤니티 저장소
새 공식 모델이 나오면 빠르게 GGUF 양자화 및 Abliterated 파생 버전을 올리는 주요 저장소들입니다.

- [Huihui AI](https://huggingface.co/huihui-ai) / [OS-Software](https://huggingface.co/OS-Software) / [DavidAU](https://huggingface.co/DavidAU)
- [HauhauCS](https://huggingface.co/HauhauCS) / [mradermacher](https://huggingface.co/mradermacher) / [Unsloth](https://huggingface.co/unsloth)
- [Hugging Face Abliterated 인기순 검색](https://huggingface.co/models?other=abliterated&sort=downloads)

---

## 4. PC 사양별 모델 크기와 GGUF 양자화 선택 기준

로컬 실행 시 가장 먼저 부딪히는 질문은 "내 PC에서 몇 B 모델의 어떤 양자화 파일을 받아야 하는가"입니다. GPU VRAM과 시스템 RAM 병행을 전제로 한 대략적 기준은 다음과 같습니다(실제 속도는 모델 구조·메모리 대역폭·컨텍스트 길이에 따라 달라집니다).

```mermaid
flowchart TD
    hw["보유 하드웨어 메모리 확인"] --> tier1["VRAM 8~12GB<br>7B–14B급 (예: Ornith 1.5 9B Q4/Q8)"]
    hw --> tier2["VRAM 16~32GB<br>14B–35B급 (예: Qwen3.8-27B Q4 · Qwen4-35B-A3B Q4)"]
    hw --> tier3["RAM 64~128GB (오프로딩/통합 메모리)<br>70B–120B급 Q4/IQ3 (예: Qwen3-Coder-Next 80B · GPT-OSS 120B)"]
    hw --> tier4["통합 메모리 256GB 이상<br>초대형 프론티어 모델 일부 구동"]

    classDef rootTone fill:#c5dcef,stroke:#6d9dc5,color:#333;
    classDef t1Tone fill:#c0ecd3,stroke:#6fa884,color:#333;
    classDef t2Tone fill:#fde8c0,stroke:#c79c50,color:#333;
    classDef t3Tone fill:#e0c8ef,stroke:#9871b7,color:#333;
    classDef t4Tone fill:#ffc8c4,stroke:#c47b78,color:#333;
    class hw rootTone;
    class tier1 t1Tone;
    class tier2 t2Tone;
    class tier3 t3Tone;
    class tier4 t4Tone;
```

### GGUF 양자화 정밀도 선택 가이드
개인 PC에서 로컬 추론을 할 때는 **GGUF** 형식이 가장 편리합니다.

- **BF16**: 원본에 가까운 정밀도(장기 보존·재양자화·파인튜닝용)
- **Q8 / Q6**: 높은 품질 우선
- **Q5**: 성능과 용량의 균형
- **Q4 (`Q4_K_M` 권장)**: 일반 사용자가 처음 테스트하기 가장 좋은 표준 선택지
- **Q3 / Q2**: 극단적 메모리 절약용(품질 저하 감수)

장기 보존 목적이라면 GGUF뿐 아니라 **원본 Safetensors 가중치, 토크나이저, 설정 파일(`config.json`), 라이선스 파일** 까지 한 세트로 보관하는 것이 안전합니다.

---

## 5. 목적별 로컬 AI 실행 프로그램 8선

모델 파일만 받아두는 것보다 실제 작업 흐름에 맞는 실행 프로그램과 인터페이스를 함께 갖춰야 로컬 AI를 실무에 쓸 수 있습니다.

```mermaid
flowchart TD
    use{"사용 목적 선택"}
    use -->|GUI 입문 · 빠른 테스트| gui["LM Studio / Ollama + Open WebUI"]
    use -->|세부 튜닝 · 경량 엔진| eng["llama.cpp"]
    use -->|로컬 코딩 에이전트| code["OpenCode"]
    use -->|웹소설 · 캐릭터 창작| creative["SillyTavern"]
    use -->|고성능 멀티유저 API 서빙| srv["vLLM / SGLang"]

    classDef uTone fill:#c5dcef,stroke:#6d9dc5,color:#333;
    classDef gTone fill:#c0ecd3,stroke:#6fa884,color:#333;
    classDef cTone fill:#fde8c0,stroke:#c79c50,color:#333;
    classDef sTone fill:#e0c8ef,stroke:#9871b7,color:#333;
    class use uTone;
    class gui,eng gTone;
    class code,creative cTone;
    class srv sTone;
```

1. **LM Studio** ([lmstudio.ai](https://lmstudio.ai/)) — 초보자 추천, GUI 기반 모델 검색·다운로드·실행
2. **Ollama** ([ollama.com](https://ollama.com/)) — CLI 한 줄 실행 및 OpenAI 호환 로컬 API 제공
3. **llama.cpp** ([ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp)) — GGUF 표준 엔진, 세부 파라미터 튜닝과 고효율 추론
4. **Open WebUI** ([open-webui/open-webui](https://github.com/open-webui/open-webui)) — ChatGPT와 유사한 셀프호스팅 웹 인터페이스
5. **OpenCode** ([anomalyco/opencode](https://github.com/anomalyco/opencode)) — 로컬 모델과 연동 가능한 AI 코딩 에이전트
6. **SillyTavern** ([SillyTavern/SillyTavern](https://github.com/SillyTavern/SillyTavern)) — 웹소설, 롤플레잉, 캐릭터 창작 특화 프론트엔드
7. **vLLM** ([vllm-project/vllm](https://github.com/vllm-project/vllm)) — 높은 처리량을 제공하는 프로덕션 추론 서버
8. **SGLang** ([sgl-project/sglang](https://github.com/sgl-project/sglang)) — 구조화 출력·프리픽스 캐싱에 강한 고성능 추론 프레임워크

---

## 실전 적용 포인트

1. **하드웨어부터 사지 말고 기존 PC로 9B~27B 모델부터 테스트하기**: `LM Studio`나 `Ollama`를 설치하고 `Ornith 1.5 9B` 또는 `Qwen3.8-27B`(`Q4_K_M`)를 먼저 돌려보며 체감 속도와 품질을 확인하는 것이 가장 경제적입니다.
2. **장기 아카이브 체크리스트 구성**: 단순 모델 파일 하나만 받으면 나중에 추론기나 포맷이 바뀔 때 재현이 어려울 수 있습니다. 아래 8가지를 한 폴더에 묶어 두는 것이 좋습니다.
   - 공식 원본 가중치(Safetensors) + 무검열 파생 모델 + GGUF 양자화 파일
   - 토크나이저 및 설정 파일, 모델 라이선스 및 기술 문서
   - 추론 프로그램(`llama.cpp`, `Ollama`, `LM Studio`) 설치 파일 및 양자화·파인튜닝 도구
3. **저장장치 용량 계획**: 개인용 주력 모델 몇 종만 확보한다면 **1~2TB 외장 SSD/HDD** 로 충분하며, 대형 MoE 모델과 원본 Safetensors까지 체계적으로 보관하려면 **8TB 이상** 의 별도 오프라인 백업 드라이브를 고려할 만합니다.

---

## 핵심 요약

- 2026년 12월 미국 하원에 Hugging Face·GitHub 이용자 신원 확인(KYC)을 요구하는 **TRACE Act** 가 발의되면서(아직 미통과), 클라우드 의존도를 낮춘 독립 로컬 AI 환경의 중요성이 부각되고 있습니다.
- 실전 로컬 주력 모델로는 `Qwen4-35B-A3B`(MoE), `Qwen3.8-27B`(Dense), `Qwen3-Coder-Next 80B`(코딩 특화), `Ornith 1.5 9B`(경량) 등의 무검열 GGUF 파생 모델과 함께 Kimi K3.1 Pro, DeepSeek V4.1 Flash, GLM-5.3 Flash, GPT-OSS 같은 공식 원본 모델이 꼽힙니다.
- 입문 단계에서는 **`Q4_K_M` GGUF + LM Studio/Ollama** 조합으로 시작하고, 장기 보존 시에는 원본 Safetensors·토크나이저·라이선스·실행기 바이너리를 1~2TB(대형 수집 시 8TB+) 오프라인 저장장치에 함께 보관하는 것이 안전합니다.

---

## 결론

AI가 일상과 업무의 핵심 인프라로 자리 잡을수록 "AI를 얼마나 잘 쓰는가"만큼 **"외부 플랫폼 정책이나 규제 변화와 무관하게 내 손 안에서 독립적으로 AI를 실행할 수 있는가"** 가 중요한 경쟁력이 됩니다.

고가의 GPU 워크스테이션을 당장 장만할 필요는 없습니다. 지금 쓰고 있는 PC에서 내 메모리 사양에 맞는 9B~35B급 오픈웨이트 모델 한두 개를 직접 내려받아 오프라인으로 돌려보는 것만으로도, 클라우드 AI에 대한 실질적인 백업 플랜을 갖추기 시작할 수 있습니다.
