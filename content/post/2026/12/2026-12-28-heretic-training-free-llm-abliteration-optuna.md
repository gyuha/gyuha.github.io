---
title: "Heretic 심층 분석: 재학습 없이 Optuna·ARA로 로컬 LLM의 거절·아부·슬롭을 제어하는 오픈소스"
date: 2026-12-28T08:00:00+09:00
draft: false
categories:
  - AI
tags:
  - llm
  - ai
  - python
description: "유튜브 쇼츠(성공지식백과)와 GitHub 공식 저장소(p-e-w/heretic, ★50.1k)를 바탕으로 재학습 없이 로컬 LLM의 과도한 거절·아부(sycophancy)·AI 상투어(slop)를 제어하는 Heretic의 ARA·Abliteration·Optuna TPE 최적화 원리, 프리셋 설정, Heretic Grimoire 재현성, 그리고 2026년 11월 아카이브 현황을 정리합니다."
---

로컬 LLM을 사용하다 보면 무해한 질문에도 과도하게 답변을 거절하거나, 사용자 말에 무조건 맞장구치는 아부(sycophancy)와 뻔한 AI 상투어(slop) 때문에 답답함을 겪는 경우가 많습니다. 그동안 이런 모델 성향을 바꾸려면 막대한 GPU 자원으로 재학습(파인튜닝)을 돌리거나, 복잡한 수동 Abliteration 스크립트를 직접 튜닝해야 했습니다. 유튜브 채널 **성공지식백과** 가 소개한 오픈소스 **Heretic**(`p-e-w/heretic`, 2026년 12월 기준 GitHub 스타 **50,107개**)은 명령어 한 줄과 일반 PC 한 대로 별도 학습 없이 모델 내부 방향을 자동 최적화해 주는 도구입니다. 영상의 핵심 내용과 공식 GitHub 저장소의 기술 문서를 교차 검증해 정리했습니다.

<!--more-->

## Sources

- **원본 YouTube Shorts**: https://youtube.com/shorts/-AmSXN2nibk?si=ERLEfttH5kzE7Xh2 (채널: `성공지식백과`, 제목: *"명령어 한 줄로 AI 완전탈옥시키는 미친 오픈소스.. ㄷㄷ"*, 45초, 2026-12-08 — 추출 방식: `youtube_transcript_api` 자동 한국어 자막 + YouTube oEmbed/메타데이터)
- **영상 설명란 연결 풀영상**: https://youtu.be/AqdUs3JGC3U
- **공식 GitHub 저장소**: https://github.com/p-e-w/heretic (추출 방식: GitHub REST API — 2026-12-28 기준 ★50,107 / Fork 11,453 / Python / AGPL-3.0 / 2026-11-28 아카이브)
- **저장소 아카이브 공지 (Issue #601)**: https://github.com/p-e-w/heretic/issues/601 (*"Farewell"*, Philipp Emanuel Weidmann, 2026-11-28)

---

## 1. Heretic이란 무엇인가: 파인튜닝 없이 로컬 LLM 성향을 수술하는 도구

영상은 Heretic을 "**AI가 거절하는 기능을 통째로 지워 주는 무료 오픈소스**" 로 소개하며([0s](https://youtu.be/-AmSXN2nibk?t=0)), 별도의 모델 학습 과정 없이 개인 PC 한 대만으로 실행할 수 있다는 점을 핵심 장점으로 꼽습니다([11s](https://youtu.be/-AmSXN2nibk?t=11)).

공식 README에 따르면 Heretic의 정확한 정체성은 **Training-free language model modification(재학습 없는 언어 모델 수정 도구)** 입니다. 대규모 데이터셋으로 가중치를 다시 학습하는 대신, 대조되는 예시 프롬프트 쌍(contrasting example prompts)과 스코어러(scorer)를 활용해 모델 내부 활성화 공간에서 특정 행동 방향을 수학적으로 추출·조정합니다.

특히 단일 Dense 모델뿐 아니라 **다수의 멀티모달 모델, 여러 MoE(Mixture of Experts) 아키텍처, 최신 하이브리드 모델** 까지 폭넓게 지원하며, `bitsandbytes` 기반 온더플라이 4-bit 양자화(`quantization = "bnb_4bit"`)를 켜면 일반 양자화 모델을 추론할 때와 비슷한 수준의 VRAM만으로도 모델을 수정할 수 있습니다.

### 기존 방식: 재학습 또는 수동 단일 설정 Abliteration

```mermaid
flowchart TD
    O1["모델 성향 수정 필요<br>(과도한 거절 · 아부 · 상투어)"] --> O2["대규모 파인튜닝(고비용 GPU) 또는<br>고정 파라미터 수동 Abliteration"]
    O2 --> O3["거절은 줄었지만 지능 저하(모델 손상) 발생<br>또는 적정 강도 탐색에 수작업 반복"]

    classDef inTone fill:#c5dcef,stroke:#6b9bc3,color:#333
    classDef warnTone fill:#fde8c0,stroke:#c99a49,color:#333
    classDef failTone fill:#ffc8c4,stroke:#c96b65,color:#333

    class O1 inTone
    class O2 warnTone
    class O3 failTone
```

### Heretic 방식: 플러그인 모디파이어 + Optuna 다목적 자동 최적화

```mermaid
flowchart TD
    H1["명령어 한 줄 실행<br>heretic <모델명> (로컬 PC · 재학습 없음)"] --> H2["Optuna TPE 최적화<br>설정 조합을 약 100회 자동 탐색"]
    H2 --> H3["목표 지표(거절률 등) ↓ +<br>KL Divergence(원본 지능 손상) ↓ 동시 최소화"]
    H3 --> H4["파레토 결과표에서 원하는 균형점 1개 선택<br>저장 · 채팅 테스트 · 벤치마크 · HF 업로드"]

    classDef inTone fill:#c5dcef,stroke:#6b9bc3,color:#333
    classDef procTone fill:#e0c8ef,stroke:#936bb0,color:#333
    classDef optTone fill:#fde8c0,stroke:#c99a49,color:#333
    classDef okTone fill:#c0ecd3,stroke:#5ca378,color:#333

    class H1 inTone
    class H2 procTone
    class H3 optTone
    class H4 okTone
```

---

## 2. 내부 동작 원리: ARA·Abliteration 모디파이어와 Optuna TPE 다목적 최적화

영상에서는 Heretic이 "**설정을 100번 바꿔 가면서 모델 안에서 거절하는 방향을 지워 주고, 거절은 줄이면서 원래 똑똑함은 남기는 지점을 알아서 찾아 준다**" 고 설명합니다([14s](https://youtu.be/-AmSXN2nibk?t=14)). 그리고 실제 사례로 **Gemma 모델에서 100개 중 97개를 거절하던 것이 3개로 줄었으면서도, 모델을 건드린 정도는 다른 방법의 1/3 수준에 불과했다** 고 전합니다([26s](https://youtu.be/-AmSXN2nibk?t=26)).

공식 저장소 문서를 통해 이 메커니즘을 기술적으로 분해해 보면 두 가지 축이 결합되어 있습니다.

### 1) 플러그인형 모디파이어 (Modifier) 2종
- **Arbitrary-Rank Ablation (ARA, 기본값)**: Heretic을 위해 전용 개발된 기법(`src/heretic/modifiers/ara.py`)으로, 단일 방향(rank-1) 제거에 국한되지 않고 임의 랭크(arbitrary-rank) 공간에서 보다 정밀하게 행동 방향을 억제합니다.
- **Directional Ablation ("Abliteration")**: Arditi et al.(2024)에서 정립된 고전적 거절 방향 제거 기법(`src/heretic/modifiers/abliteration.py`)입니다. Heretic은 레이어별 유연한 가중치 커널과 함께 **Projected Abliteration** 및 **Norm Preservation(MPOA)** 를 지원해 가중치 노름 붕괴를 억제합니다.

### 2) Optuna TPE 기반 다목적 스코어 최적화 (Scorer Plugins)
Heretic은 [Optuna](https://optuna.org/)의 TPE(Tree-structured Parzen Estimator) 옵티마이저로 모디파이어 파라미터를 반복 탐색하면서 복수의 스코어러를 동시에 최적화합니다.
- **기본 스코어러 1 — 거절률 (`keyword_rate.py`)**: 목표 행동(예: 거절 표현)의 발생 빈도를 최소화합니다.
- **기본 스코어러 2 — KL 발산 (`kl_divergence.py`)**: 원본 모델의 토큰 확률 분포와 수정된 모델의 확률 분포 간 차이(KL Divergence)를 최소화해, **원래의 추론·지식 능력 손상을 최소화** 합니다.
- **확장성**: `Scorer` 추상 클래스를 상속해 사용자 정의 플러그인을 작성하고 `path/to/plugin.py:MyScorerClass` 형태로 지정하면 패키지 코드를 건드리지 않고도 원하는 행동 지표를 최적화할 수 있습니다.

실제 커뮤니티의 독립 벤치마크(`Qwen2.5-7B` 3자 비교, `Gemma 4 E4B` 23종 Abliteration 비교)에서도 Heretic은 MMLU·GSM8K 등 표준 지표 보존 측면에서 *"가장 외과적이고 효과적(most surgical and most effective)"*, *"종합 1위(Best overall)"* 로 평가받았습니다.

```mermaid
flowchart TD
    Start["원본 로컬 LLM + 대조 프롬프트 쌍"] --> Mod["모디파이어 적용<br>(기본: ARA / 선택: Directional Ablation + MPOA)"]
    Mod --> S1["스코어러 1: 거절률 / 목표 행동 측정<br>(keyword_rate.py 등)"]
    Mod --> S2["스코어러 2: 원본 대비 KL Divergence 측정<br>(kl_divergence.py)"]
    S1 --> Opt["Optuna TPE 다목적 옵티마이저<br>(약 100회 트라이얼 반복 탐색)"]
    S2 --> Opt
    Opt -->|"다음 파라미터 조합 제안"| Mod
    Opt -->|"탐색 완료"| Table["최종 파레토 결과표 출력<br>(사용자가 거절률 vs 지능 보존 균형점 선택)"]

    classDef inTone fill:#c5dcef,stroke:#6b9bc3,color:#333
    classDef modTone fill:#e0c8ef,stroke:#936bb0,color:#333
    classDef evalTone fill:#fde8c0,stroke:#c99a49,color:#333
    classDef okTone fill:#c0ecd3,stroke:#5ca378,color:#333

    class Start inTone
    class Mod,Opt modTone
    class S1,S2 evalTone
    class Table okTone
```

---

## 3. 설치, 실행, 그리고 6가지 프리셋 설정 파일 활용법

영상 설명란과 공식 README에 안내된 실행 절차는 매우 단순합니다([6s](https://youtu.be/-AmSXN2nibk?t=6)). Python 3.10 이상과 하드웨어에 맞는 PyTorch 2.6 이상 환경만 준비되면 두 줄로 시작할 수 있습니다.

```bash
# 1. Heretic 설치 (Python 3.10+, PyTorch 2.6+)
pip install -U heretic-llm

# 2. 원하는 Hugging Face 모델 지정 실행 (기본 동작: 거절 완화)
heretic Qwen/Qwen3-4B-Instruct-2507
```

실행이 시작되면 Heretic은 먼저 시스템 하드웨어를 벤치마크해 **최적 배치 크기(batch size)** 를 자동 결정합니다. 공식 README 기준 **RTX 3090에서 `Qwen3-4B-Instruct-2507` 기본 처리에 약 30~40분** 이 소요됩니다. 작업이 끝나면 결과표에서 원하는 후보를 고른 뒤 **로컬 저장, Hugging Face 업로드, 즉시 채팅 테스트, 표준 벤치마크 실행** 을 조합해 진행할 수 있습니다([22s](https://youtu.be/-AmSXN2nibk?t=22)).

### 거절 제거를 넘어선 6가지 공식 프리셋 설정 파일

영상에서 언급한 4종([35s](https://youtu.be/-AmSXN2nibk?t=35))을 포함해 공식 저장소에는 목적별 `.toml` 설정 파일이 총 6종 제공됩니다. 작업 디렉터리의 `config.toml` 로 두거나 `HERETIC_CONFIG_FILE` 환경 변수로 지정해 사용합니다.

| 설정 파일 | 적용 목적 | 활용 시나리오 |
|---|---|---|
| `config.default.toml` | 과도한 거절 억제 / 검열 완화 (기본값) | 무해한 기술·창작·보안 연구 질문에 과민 거절하는 모델 개선 |
| `config.nosyco.toml` | 아부·맞장구 줄이기 (Sycophancy 감소) | 사용자 의견에 무조건 동조하지 않는 객관적 피드백 모델 구성 |
| `config.noslop.toml` | 뻔한 AI 상투어 줄이기 (Slop 억제) | 글쓰기·번역에서 특유의 기계적 표현과 클리셰 제거 |
| `config.nohumor.toml` | 불필요한 농담 제거 | 건조하고 사무적인 비즈니스·기술 문서 응답 유지 |
| `config.terse.toml` | 응답 길이 축소 | 장황한 서론·결론 없이 핵심만 짧게 답하는 CLI/에이전트용 모델 |
| `config.emotions.toml` | 감정 정렬 조정 (공식 README 추가) | 특정 어조나 감정적 반응 강도 조절 |

> **버전 호환 주의**: 공식 문서에 따르면 **Heretic 1.x용으로 작성된 설정 파일은 Heretic 2.x와 호환되지 않으므로** 기존 설정을 옮길 때는 `docs/migration_v1_to_v2.md` 를 참고해 마이그레이션해야 합니다.

---

## 4. 재현성 매니페스트(Heretic Grimoire)와 2026년 11월 저장소 아카이브 현황

### 1) 9KB 매니페스트로 몇 분 만에 재현: Heretic Grimoire

수십 분~수 시간 걸려 최적화한 모델을 거대한 가중치 파일로 매번 배포하지 않아도, Heretic은 모델 생성에 쓰인 환경과 파라미터를 담은 **약 9KB 크기의 `reproduce.json` 매니페스트** 를 함께 내보낼 수 있습니다.

```bash
# 매니페스트만으로 원본과 동일한 모델 재현 및 가중치 해시 검증 (수 분 소요)
heretic --reproduce path/to/reproduce.json

# Hugging Face의 공개 Heretic 매니페스트 전체를 로컬에 추가 전용(append-only) 백업
heretic --collect-reproducibles path/to/target/folder/
```

이렇게 수집된 분산 매니페스트 라이브러리를 **Heretic Grimoire** 라고 부르며, 원본 모델이 Hugging Face에서 내려가더라도 로컬 백업된 매니페스트와 베이스 모델만 있으면 재현할 수 있도록 설계되었습니다.

### 2) 2026년 11월 28일 GitHub 저장소 아카이브 안내

영상(2026-12-08)에서는 언급되지 않았지만, 공식 GitHub 저장소를 확인해 보면 중요한 최신 변경 사항이 있습니다. 원작자 Philipp Emanuel Weidmann은 **2026년 11월 28일 Issue #601(*"Farewell"*)** 을 통해 개인적인 여정 종료를 알리며, 저장소를 현재의 높은 품질 상태로 보존하고 이슈·PR 스팸을 방지하기 위해 **`p-e-w/heretic` 저장소를 읽기 전용 아카이브(Archived)** 로 전환했습니다.

- **현재 상태**: 패키지(`heretic-llm`) 설치, 아카이브된 GitHub 및 Codeberg 미러(`codeberg.org/p-e-w/heretic`) 코드 열람, AGPL-3.0 라이선스 기반 포크·사용은 모두 가능합니다.
- **향후 유지보수**: 원작자가 특정 후계자를 지명하지 않았으므로, 향후 새 모델 아키텍처 대응이나 버그 수정은 Discord·Matrix 커뮤니티 주도의 포크 동향을 함께 확인해야 합니다.
- **안전·윤리적 유의사항**: 거절 완화(Abliteration)는 오탐 거절 해소, 아부·상투어 제거, AI 안전성·정렬 연구에 유용하지만, 안전 가드레일이 약화된 모델을 외부 서비스에 그대로 노출하면 유해 출력 리스크가 커지므로 로컬 연구·검증 목적과 적절한 출력 필터링 경계 안에서 활용해야 합니다.

```mermaid
flowchart TD
    Dev["최초 실행자<br>(RTX 3090에서 30~40분 최적화)"] --> Man["reproduce.json 생성<br>(약 9KB · 환경 · 파라미터 · 해시 기록)"]
    Man --> Grim["Heretic Grimoire<br>(HF 공개 라이브러리 + 로컬 append-only 백업)"]
    Grim --> Rep["다른 사용자: heretic --reproduce<br>(재탐색 없이 수 분 내 동일 모델 재현 · 해시 검증)"]

    classDef devTone fill:#c5dcef,stroke:#6b9bc3,color:#333
    classDef manTone fill:#fde8c0,stroke:#c99a49,color:#333
    classDef outTone fill:#c0ecd3,stroke:#5ca378,color:#333

    class Dev devTone
    class Man,Grim manTone
    class Rep outTone
```

---

## 핵심 요약

- **재학습 없는 로컬 LLM 성향 수정**: Heretic은 `pip install -U heretic-llm` 과 `heretic <모델명>` 명령만으로 개인 PC에서 Dense·멀티모달·MoE 모델의 거절·아부·상투어 성향을 조정합니다.
- **ARA + Optuna TPE 다목적 최적화**: 약 100회 트라이얼 동안 거절률(또는 목표 스코어)과 원본 대비 KL Divergence를 동시에 최소화해, Gemma 사례 기준 거절을 97/100 → 3/100으로 줄이면서도 모델 변형을 기존 방식의 1/3 수준으로 억제했습니다.
- **6종 프리셋과 확장형 플러그인**: `config.default.toml`, `config.nosyco.toml`, `config.noslop.toml`, `config.nohumor.toml`, `config.terse.toml`, `config.emotions.toml` 프리셋과 사용자 정의 `Scorer` 플러그인, `bnb_4bit` 저VRAM 옵션을 지원합니다.
- **9KB 재현성(Heretic Grimoire)과 아카이브 현황**: `reproduce.json` 으로 수 분 만에 모델을 재현할 수 있으며, 원작 저장소는 2026년 11월 28일 읽기 전용 아카이브로 전환되었으므로 향후 최신 모델 지원 시 커뮤니티 포크 동향을 확인하는 것이 좋습니다.

---

## 결론

Heretic이 5만 개가 넘는 GitHub 스타를 모은 이유는 단순히 "거절을 없앤다" 는 자극적인 키워드 때문만이 아닙니다. **파인튜닝 없이도 `ARA + Optuna 다목적 최적화` 로 원본 지능(KL Divergence)을 최대한 보존하면서, 아부·상투어·응답 길이 같은 실무적인 모델 버릇까지 정밀하게 다듬을 수 있는 도구** 를 일반 PC 환경으로 내려놓았기 때문입니다. 로컬 LLM의 과민 거절이나 장황한 AI 말투를 개선하고 싶다면, 우선 `config.nosyco.toml` 이나 `config.noslop.toml` 같은 프리셋부터 작은 모델(`4B~7B`)에 시험해 보며 파레토 결과표의 트레이드오프를 직접 확인해 보시기 바랍니다.
