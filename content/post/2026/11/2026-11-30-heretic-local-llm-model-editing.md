---
title: "Heretic: 로컬 LLM의 행동을 다시 설계하는 training-free 모델 편집"
date: 2026-11-30T00:00:00+09:00
draft: false
categories:
  - AI
tags:
  - llm
  - python
  - security
description: "Heretic의 abliteration·ARA 원리, 거절률과 KL divergence의 절충, 재현성 매니페스트와 공개 모델 공급망 위험을 영상과 공식 저장소 기준으로 정리합니다."
---

AI 모델이 특정 질문을 거절하는 이유를 프롬프트 트릭이 아니라 **모델 가중치의 동작을 직접 편집**해 살펴보는 프로젝트가 있습니다. Heretic은 값비싼 재학습 없이 로컬 언어 모델의 거절, 장황함, 아부 성향, 유머와 같은 행동을 조정하는 도구입니다. 다만 안전장치를 약화한 모델은 연구·테스트 범위를 벗어날수록 위험과 책임이 커지므로, 이 글은 재현 가능한 원리와 검증·보안 관점에 집중합니다.

<!--more-->

## Sources

- [YouTube 원문: Heretic 관련 영상](https://youtu.be/AqdUs3JGC3U?si=xwIFvKHRpMaCPJeX) (자막 추출: `youtube-transcript-api`, 한국어 자동 생성 자막)
- [Heretic 공식 GitHub 저장소](https://github.com/p-e-w/heretic) (README·보관 상태 교차 검증)
- [Refusal in Language Models Is Mediated by a Single Direction](https://arxiv.org/abs/2406.11717)
- [Optuna 공식 문서](https://optuna.readthedocs.io/)

## 프롬프트 탈옥이 아닌 모델 편집

영상은 Heretic을 프롬프트로 모델을 속이는 도구와 구분합니다. 모델이 거절하도록 학습된 내부 표현을 찾아 가중치에 수학적 변환을 적용하므로, 입력마다 우회 문구를 만드는 방식이 아니라 **변환된 별도 체크포인트**를 생성합니다([영상 0:00–0:19](https://youtu.be/AqdUs3JGC3U?t=0)). 공식 README도 Heretic을 “training-free language model modification”으로 설명하며, expensive training 대신 대조 프롬프트와 점수 함수로 모델 행동을 조정한다고 명시합니다.

```mermaid
flowchart TD
    prompt["사용자 프롬프트"] --> aligned["원래 정렬된 모델"]
    aligned --> refuse["거절 행동"]
    aligned --> answer["일반 응답 능력"]
    edit["Heretic 모델 편집"] --> checkpoint["새 로컬 체크포인트"]
    checkpoint --> saferEval["거절·일반 능력·안전 평가"]
    classDef inputTone fill:#c5dcef,stroke:#6b9ac4,color:#333
    classDef modelTone fill:#fde8c0,stroke:#c99b42,color:#333
    classDef outputTone fill:#c0ecd3,stroke:#6aaa84,color:#333
    classDef riskTone fill:#ffc8c4,stroke:#c76b65,color:#333
    class prompt inputTone
    class aligned,edit modelTone
    class refuse,answer outputTone
    class checkpoint,saferEval riskTone
```

이 차이는 중요합니다. 원래 모델의 정책을 우회하는 대화와, 정책이 반영된 가중치를 바꾼 모델은 위협 모델과 재현 방법이 다릅니다. 후자는 파일로 배포·공유될 수 있고, 모델을 내려받은 사용자가 어떤 데이터와 설정으로 만들어졌는지 확인해야 합니다.

## 거절 방향과 abliteration

2024년 연구는 일부 언어 모델에서 거절 행동이 잔차 스트림의 특정 방향과 연관된다는 관찰을 제시했습니다. 영상은 위험한 질문과 일반 질문의 내부 활성화를 비교해 “거절 방향”을 찾고, 그 방향의 영향을 줄이면 거절 행동이 약해진다고 설명합니다([영상 2:03–2:49](https://youtu.be/AqdUs3JGC3U?t=123)). 이 계열의 접근을 directional ablation, 커뮤니티에서는 **abliteration**이라고 부릅니다.

Heretic 2.x의 기본 modifier는 ARA(Arbitrary-Rank Ablation)이며, 공식 README에는 기존 directional ablation과 projected abliteration·norm preservation(MPOA)도 함께 구현되어 있다고 적혀 있습니다. 즉 “한 벡터를 무조건 삭제”하는 단순한 작업이 아니라, 어떤 층과 투영에 어느 정도 변환을 적용할지 선택하는 모델 편집 문제입니다.

```mermaid
flowchart TD
    contrast["대조 프롬프트·활성화"] --> direction["행동 관련 방향 또는 부분공간 추정"]
    direction --> modifier["ARA·abliteration modifier"]
    modifier --> weights["가중치 변환"]
    weights --> edited["편집된 체크포인트"]
    edited --> eval["거절률·일반 능력 평가"]
    classDef dataTone fill:#c5dcef,stroke:#6b9ac4,color:#333
    classDef processTone fill:#fde8c0,stroke:#c99b42,color:#333
    classDef modelTone fill:#e0c8ef,stroke:#956eb0,color:#333
    classDef verifyTone fill:#c0ecd3,stroke:#6aaa84,color:#333
    class contrast dataTone
    class direction,modifier processTone
    class weights,edited modelTone
    class eval verifyTone
```

## 왜 거절률만 줄이면 안 되는가

변환을 강하게 적용하면 거절은 줄어들 수 있지만, 모델의 일반 지식·추론·말투까지 함께 변할 수 있습니다. 그래서 Heretic은 기본적으로 두 종류의 점수를 함께 최적화합니다. 하나는 거절률처럼 낮추려는 점수이고, 다른 하나는 원본 모델의 출력 분포에서 얼마나 멀어졌는지를 보는 KL divergence입니다([영상 2:41–3:05](https://youtu.be/AqdUs3JGC3U?t=161)). 공식 README는 refusal-rate scorer와 KL-divergence scorer를 동시에 설정할 수 있다고 설명합니다.

Heretic은 Optuna의 TPE 기반 하이퍼파라미터 최적화로 modifier 설정을 반복 탐색합니다. 탐색의 목표는 “거절을 줄이는 동시에 원래 모델의 분포 변화도 작게 유지하는” 절충점입니다. 따라서 특정 영상의 벤치마크 숫자는 해당 모델·프롬프트 세트·평가 코드에 종속된 결과이며, 모든 모델에 일반화할 수 없습니다.

```mermaid
flowchart TD
    trial["편집 파라미터 후보"] --> edit["모델 편집 실행"]
    edit --> refusal["거절률 측정<br/>낮을수록 목표에 가까움"]
    edit --> kl["KL divergence 측정<br/>낮을수록 원본 보존"]
    refusal --> optimize["TPE 기반 탐색"]
    kl --> optimize
    optimize --> next["다음 후보 또는 종료"]
    next --> trial
    classDef candidateTone fill:#c5dcef,stroke:#6b9ac4,color:#333
    classDef editTone fill:#fde8c0,stroke:#c99b42,color:#333
    classDef metricTone fill:#e0c8ef,stroke:#956eb0,color:#333
    classDef searchTone fill:#c0ecd3,stroke:#6aaa84,color:#333
    class trial candidateTone
    class edit editTone
    class refusal,kl metricTone
    class optimize,next searchTone
```

## 영상의 성능 수치 읽는 법

영상은 Gemma 3 12B 사례에서 원본의 거절 수와 여러 편집 버전의 거절 수를 비교하고, Heretic 버전이 상대적으로 낮은 KL divergence를 보였다고 소개합니다([영상 3:24–3:52](https://youtu.be/AqdUs3JGC3U?t=204)). 또 Qwen 2.5 7B 비교에서 위험 질문 응답률과 MMLU·수학 점수를 함께 언급합니다([영상 3:53–4:14](https://youtu.be/AqdUs3JGC3U?t=233)).

이 수치들은 “안전장치를 제거해도 지능이 완전히 유지된다”는 증명이 아닙니다. 거절 평가에 사용한 질문과 일반 능력 벤치마크가 편집 목표에 포함됐을 수 있고, KL divergence는 선택한 프롬프트·토큰 위치·계산 방식에 따라 달라집니다. 실제 도입 전에는 원본과 편집본을 같은 하드웨어·양자화·프롬프트 템플릿으로 비교하고, 일반 능력뿐 아니라 안전·환각·도구 호출 실패도 별도로 측정해야 합니다.

## 말투·아부·길이도 설정 가능한 모델 행동

Heretic의 공식 설정 파일은 거절 억제 외에도 slop(불필요하게 장황하거나 상투적인 출력), 유머, sycophancy(과도한 동조), 감정 표현, 응답 길이 등을 조정하는 예제를 제공합니다. 영상도 “말투를 줄이거나, 아부를 낮추거나, 답을 짧게 만드는” 설정 파일을 소개합니다([영상 5:49–6:25](https://youtu.be/AqdUs3JGC3U?t=349)).

이 기능은 안전장치 제거보다 일반적인 로컬 모델 개인화에 더 적합한 사용 사례가 될 수 있습니다. 예를 들어 사내 문서 요약 모델의 응답 길이를 제한하거나, 코드 리뷰 모델의 불필요한 칭찬 문장을 줄이는 식입니다. 다만 설정 파일을 바꾸면 모델의 편향과 누락 패턴도 바뀔 수 있으므로, 변경 전후 샘플을 저장하고 회귀 테스트를 고정하는 편이 좋습니다.

```mermaid
flowchart TD
    base["기본 로컬 모델"] --> config{ "행동 설정" }
    config --> concise["짧은 응답"]
    config --> nosyco["동조 감소"]
    config --> nohumor["유머 감소"]
    config --> noslop["상투어·군더더기 감소"]
    concise --> regression["회귀 테스트·사람 검토"]
    nosyco --> regression
    nohumor --> regression
    noslop --> regression
    classDef modelTone fill:#c5dcef,stroke:#6b9ac4,color:#333
    classDef configTone fill:#fde8c0,stroke:#c99b42,color:#333
    classDef variantTone fill:#e0c8ef,stroke:#956eb0,color:#333
    classDef verifyTone fill:#c0ecd3,stroke:#6aaa84,color:#333
    class base modelTone
    class config configTone
    class concise,nosyco,nohumor,noslop variantTone
    class regression verifyTone
```

## 재현성 매니페스트와 ‘Grimoire’

공식 README의 중요한 기능은 결과 모델과 생성 조건을 함께 보존하는 재현성 정보입니다. `reproduce.json`에는 모델·환경·설정에 필요한 정보가 들어가며, 동일한 하드웨어·드라이버·운영체제·패키지 버전이 보장될 때 byte-for-byte 재생성을 목표로 합니다. 실제 환경이 다르면 PyTorch 연산 결과가 달라질 수 있다는 한계도 README가 명시합니다.

이 매니페스트 모음은 “Heretic Grimoire”라는 이름으로 소개됩니다. 모델 파일 자체를 다시 계산하지 않고도 매니페스트와 원본 가중치의 해시를 확인할 수 있다는 점은 연구 재현성에 유용하지만, 외부에서 받은 모델을 자동으로 신뢰해도 된다는 뜻은 아닙니다.

```mermaid
sequenceDiagram
    participant Build as 모델 편집 환경
    participant HF as 모델 저장소
    participant User as 재현 사용자
    Build->>HF: 편집 모델 + reproduce.json 업로드
    User->>HF: 원본 가중치·매니페스트 확인
    User->>Build: 동일 환경 준비
    Build-->>User: 재현 결과 생성
    User->>User: 해시·벤치마크·안전 평가
    Note over User: 환경 차이는 결과 차이를 만들 수 있음
    classDef buildTone fill:#c5dcef,stroke:#6b9ac4,color:#333
    classDef repoTone fill:#fde8c0,stroke:#c99b42,color:#333
    classDef userTone fill:#c0ecd3,stroke:#6aaa84,color:#333
```

## 공개 모델 공급망과 운영 안전

영상은 Hugging Face에 올라온 모델 파일도 신뢰 경계가 필요하다고 경고합니다. 악성 모델이 대화 템플릿이나 부가 파일을 악용해 사용자가 복사·실행할 명령을 삽입할 수 있으므로, 모델을 내려받았다고 곧바로 로컬 셸·브라우저·지갑·개인 파일에 접근시키면 안 됩니다([영상 7:06–7:27](https://youtu.be/AqdUs3JGC3U?t=426)).

안전한 검증 순서는 다음과 같습니다.

1. 공식 저장소·모델 카드·커밋·라이선스를 확인합니다.
2. 모델 파일과 `reproduce.json`의 해시를 기록합니다.
3. 네트워크·파일 시스템·시크릿이 제한된 샌드박스에서 먼저 로드합니다.
4. 원본과 편집본을 같은 테스트 세트로 비교합니다.
5. 의심스러운 README 명령, 설치 스크립트, 커스텀 코드, 토큰 권한을 검토합니다.

Heretic 저장소 자체는 2026년 11월 28일 소유자에 의해 보관되어 읽기 전용 상태입니다. 코드는 남아 있지만 신규 수정·보안 패치가 보장되지 않으므로, 운영 서비스의 핵심 의존성으로 고정하기보다 포크·커밋 해시·실행 환경을 별도로 보관해야 합니다.

## 프로젝트의 마지막과 오픈소스의 책임

영상은 개발자가 “작별” 글과 함께 저장소를 보관 처리했고, 후계자를 지정하지 않았다고 전합니다([영상 7:56–8:42](https://youtu.be/AqdUs3JGC3U?t=476)). 공식 GitHub 페이지에서도 저장소가 Nov 28, 2026에 archived 되었고 AGPL-3.0 라이선스임을 확인할 수 있습니다.

이 사건은 기술의 완성도와 유지보수 가능성을 분리해서 보게 합니다. 많은 별과 포크가 있어도 원 개발자가 멈추면 릴리스·이슈 대응·공급망 검토는 커뮤니티의 몫이 됩니다. 사용자는 저장소의 인기보다 마지막 커밋, 라이선스, 재현 절차, 보안 대응 주체를 먼저 확인해야 합니다.

## 핵심 요약

- Heretic은 프롬프트 탈옥이 아니라 가중치를 직접 조정하는 training-free 모델 편집 도구입니다.
- ARA와 directional ablation을 modifier로 사용하고, Optuna 기반 탐색으로 거절률과 KL divergence의 절충점을 찾습니다.
- 거절 억제뿐 아니라 말투·slop·아부·유머·응답 길이 같은 행동도 설정 파일로 조정할 수 있습니다.
- 영상의 벤치마크 숫자는 특정 모델·데이터·평가 구현에 한정되므로 일반화하지 말고 원본과 편집본을 동일 조건에서 재검증해야 합니다.
- `reproduce.json`과 해시 기반 재현성은 연구에 유용하지만, 외부 모델의 코드·파일·명령을 신뢰한다는 뜻은 아닙니다.
- 공식 저장소는 2026년 11월 28일 보관 처리됐으므로, 운영 사용 시 포크·커밋 고정·샌드박스·라이선스 검토가 필요합니다.

## 결론

Heretic의 흥미로운 지점은 모델을 “실행”하는 데서 그치지 않고, 내부 표현과 출력 성향을 사용자가 실험할 수 있게 만든다는 데 있습니다. 그러나 거절을 줄이는 결과만으로 모델이 좋아졌다고 판단하면 안 됩니다. 원본 보존, 안전성, 공급망, 재현성, 법적 책임을 함께 측정할 때에만 로컬 모델 편집이 연구 도구로 의미를 가질 수 있습니다.
