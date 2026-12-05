---
title: "TradingAgents: 트레이딩 팀을 다중 에이전트로 재현하는 오픈소스 프레임워크"
date: 2026-12-04T00:00:00+09:00
draft: false
categories:
  - AI
tags:
  - ai
  - agents
  - python
description: "TradingAgents의 전문 에이전트 구조와 데이터·리서치 흐름을 살펴보고, 백테스트와 실거래 사이의 안전한 경계를 정리합니다."
---

X에서 `@foodloss_otoko`가 “트레이드 팀 전체를 AI로 재현한 무료 오픈소스”라며 **TradingAgents**를 소개했습니다. 흥미로운 표현이지만, 게시물 자체는 성과를 검증하는 실험 설계나 실거래 기록을 제공하지 않습니다. 이 글에서는 원문을 출발점으로 [TauricResearch/TradingAgents 공식 저장소](https://github.com/TauricResearch/TradingAgents)와 [arXiv 논문](https://arxiv.org/abs/2412.20138)을 확인해, 실제로 어떤 문제를 풀고 어디까지 사용할 수 있는지 분리해 보겠습니다.

<!--more-->

## Sources

- [X 원문: TradingAgents 소개](https://x.com/foodloss_otoko/status/2128544487215714768)
- [인용된 X 아티클: 완전 방치로 연 12% EA를 만들었다는 글](https://x.com/i/article/2116375410560905216) — 작성자의 자기 보고이며 독립 검증 자료가 아닙니다.
- [공식 GitHub 저장소](https://github.com/TauricResearch/TradingAgents)
- [TradingAgents 논문, arXiv:2412.20138](https://arxiv.org/abs/2412.20138)

## 먼저 확인할 것: “트레이딩 회사 복제”의 의미

원문에서 말하는 복제는 주문소, 브로커, 사람의 의사결정을 그대로 자동화한다는 뜻이 아닙니다. 논문은 펀더멘털·감성·기술 분석가, 강세·약세 연구원, 트레이더, 리스크 팀을 **LLM 기반 역할**로 나누고, 각 역할의 결과를 다음 단계에 넘기는 연구 프레임워크로 설명합니다.

반면 현재 저장소 README는 “TradingAgents researches and answers; it does not place trades”라고 선을 긋습니다. 즉 프로젝트의 중심은 근거를 모아 분석 보고서와 결정을 제안하는 것이며, 증권사 계좌에 주문을 넣는 실행기는 아닙니다.

```mermaid
flowchart TD
    src[시장·공시·뉴스·가격 데이터] --> analysts[전문 분석 에이전트]
    analysts --> debate[강세·약세 연구 토론]
    debate --> trader[트레이더 에이전트의 제안]
    trader --> risk[리스크 분석과 포트폴리오 검토]
    risk --> report[근거가 붙은 연구 보고서]
    report --> human[사람의 검토·별도 실행]

    classDef inputTone fill:#c5dcef,stroke:#6d9dc5,color:#333;
    classDef processTone fill:#c0ecd3,stroke:#6fa884,color:#333;
    classDef gateTone fill:#fde8c0,stroke:#c79c50,color:#333;
    classDef outputTone fill:#e0c8ef,stroke:#9871b7,color:#333;
    class src inputTone;
    class analysts,debate,trader processTone;
    class risk gateTone;
    class report,human outputTone;
```

## 핵심 구조는 “역할 분리 + 토론 + 검토”

공식 README의 최신 문서 기준으로는 메인 에이전트가 질문을 계획하고, 필요한 데이터를 읽고, 계산 도구를 사용합니다. 깊은 분석이 필요하면 다음 전문 에이전트를 별도 컨텍스트로 호출합니다.

- **Equity Research**: 재무제표, 공시, 추정치, 밸류에이션, 소유구조, 뉴스
- **Macro Strategy**: 성장률, 인플레이션, 금리, 수익률 곡선, 신용, 섹터·자산 간 흐름
- **Quant Research**: 수익률, 변동성, 낙폭, 상관관계, 베타, 기술 지표
- **Risk Analysis**: 포지션이 손실을 보는 조건과 조기 경보 신호

논문의 초기 구조에는 강세(Bull)·약세(Bear) 연구원과 리스크 관리 팀의 토론 단계도 포함됩니다. 이 구조의 장점은 “한 모델에게 모든 판단을 시키는 것” 대신 서로 다른 질문과 반론을 명시적으로 남긴다는 점입니다. 다만 토론이 있다고 해서 정보가 참이 되거나 예측력이 자동으로 생기는 것은 아닙니다.

```mermaid
flowchart TD
    q[사용자 질문] --> plan[메인 에이전트가 조사 계획 작성]
    plan --> eq[주식·공시 분석]
    plan --> macro[거시 환경 분석]
    plan --> quant[정량 지표 계산]
    plan --> riskA[손실 요인 점검]
    eq --> bull[강세 논거]
    macro --> bull
    quant --> bear[약세 논거]
    riskA --> bear
    bull --> synth[트레이더·매니저의 종합]
    bear --> synth
    synth --> answer[출처가 연결된 답변·보고서]

    classDef questionTone fill:#c5dcef,stroke:#6d9dc5,color:#333;
    classDef agentTone fill:#c0ecd3,stroke:#6fa884,color:#333;
    classDef debateTone fill:#ffc8c4,stroke:#c47b78,color:#333;
    classDef resultTone fill:#e0c8ef,stroke:#9871b7,color:#333;
    class q questionTone;
    class plan,eq,macro,quant,riskA agentTone;
    class bull,bear,synth debateTone;
    class answer resultTone;
```

## 데이터가 먼저다: LLM보다 중요한 시간축

금융 분석에서 가장 위험한 오류는 모델이 틀린 문장을 만드는 것만이 아닙니다. 당시에는 공개되지 않았던 정보를 과거 시점의 의사결정에 섞는 **look-ahead bias**도 치명적입니다.

저장소는 미국 기업 공시에 대해 SEC EDGAR의 제출일을 사용하고, 과거 날짜의 실행에서는 그 시점 이후에 제출된 수치나 나중에 수정된 수치를 숨기는 방식을 설명합니다. 반대로 Yahoo Finance처럼 회계기간을 중심으로 날짜를 제공하는 데이터는 과거 공개 시점을 보장할 수 없으므로 과거 실행에서 제한될 수 있습니다.

```mermaid
flowchart TD
    asof[분석 기준일 T] --> filter{T 이전에 공개된 정보인가?}
    filter -->|예| usable[분석 입력으로 사용]
    filter -->|아니오| reject[입력에서 제외]
    usable --> decision[에이전트 판단]
    reject --> audit[누락 사유를 기록]
    decision --> test[후속 기간의 결과 측정]

    classDef timeTone fill:#c5dcef,stroke:#6d9dc5,color:#333;
    classDef gateTone fill:#fde8c0,stroke:#c79c50,color:#333;
    classDef goodTone fill:#c0ecd3,stroke:#6fa884,color:#333;
    classDef badTone fill:#ffc8c4,stroke:#c47b78,color:#333;
    class asof timeTone;
    class filter gateTone;
    class usable,decision,test goodTone;
    class reject,audit badTone;
```

이 시간축 규칙은 백테스트의 최소 조건일 뿐입니다. 수수료, 슬리피지, 체결 지연, 거래 가능 수량, 생존자 편향, 학습·검증·테스트 구간 분리까지 함께 기록해야 결과를 재현할 수 있습니다. “논문에서 기준선보다 좋았다”는 문장은 특정 데이터셋과 기간, 실험 설정 안에서의 결과이지 미래 수익의 보증이 아닙니다.

## 설치보다 먼저 정해야 할 운영 경계

공식 저장소는 API 키를 준비한 뒤 설치 스크립트나 npm 패키지로 CLI를 실행하는 빠른 시작 경로를 제공합니다. 여러 LLM 제공자와 자체 호스팅 모델을 연결할 수 있고, 세션을 재개하거나 결과를 Markdown·PDF로 내보내는 기능도 문서화되어 있습니다.

그러나 금융 시스템에서는 “실행된다”와 “운영해도 된다” 사이에 큰 간격이 있습니다.

1. **연구 모드**: 한 종목과 한 기준일로 데이터·출처·프롬프트를 고정합니다.
2. **재현 모드**: 동일한 설정으로 여러 번 실행하고, 모델·온도·도구 응답·비용을 저장합니다.
3. **워크포워드 검증**: 과거 구간에서 설계한 규칙을 보지 않은 후속 구간에 적용합니다.
4. **페이퍼 트레이딩**: 실제 주문 없이 예상 체결가와 지연을 기록합니다.
5. **사람 승인**: 포지션 한도, 손실 한도, 킬 스위치를 코드로 고정한 뒤 사람이 최종 승인합니다.

```mermaid
flowchart TD
    research[연구 실행] --> reproduce[설정·출처·비용 저장]
    reproduce --> walk[워크포워드 검증]
    walk --> paper[페이퍼 트레이딩]
    paper --> guard{한도·손실·데이터 품질 통과?}
    guard -->|아니오| stop[중단·원인 조사]
    guard -->|예| approve[사람 승인]
    approve --> live[별도 실행 시스템에서 제한적으로 실행]
    live --> monitor[로그·알림·킬 스위치]

    classDef studyTone fill:#c5dcef,stroke:#6d9dc5,color:#333;
    classDef verifyTone fill:#c0ecd3,stroke:#6fa884,color:#333;
    classDef gateTone fill:#fde8c0,stroke:#c79c50,color:#333;
    classDef stopTone fill:#ffc8c4,stroke:#c47b78,color:#333;
    class research,reproduce studyTone;
    class walk,paper,approve,live,monitor verifyTone;
    class guard gateTone;
    class stop stopTone;
```

## 오픈소스 코드에서 확인할 체크리스트

TradingAgents를 직접 살펴볼 때는 별의 개수보다 다음 항목을 먼저 확인하는 편이 좋습니다.

- **입력의 시간 기준**: 과거 실행에서 미래 공시·뉴스가 차단되는가?
- **출처 추적성**: 숫자와 문장마다 원문 링크가 남는가?
- **결정 로그**: 각 에이전트의 관찰, 반론, 최종 판단이 분리되어 저장되는가?
- **비용과 재시도**: 모델 호출 실패·재시도·토큰 비용이 기록되는가?
- **실행 분리**: 연구 보고서 생성과 브로커 주문 API가 분리되어 있는가?
- **중단 장치**: 최대 포지션, 일일 손실, 데이터 이상 시 자동 중단하는가?
- **재현성**: 버전, 모델, 프롬프트, 데이터 스냅샷을 다시 고정할 수 있는가?

공식 README는 현재 프로젝트를 “연구하고 답하지만 거래를 실행하지 않는” 도구로 설명합니다. 따라서 주문 기능이 필요하다면 별도의 실행 계층을 추가해야 하며, 그 계층은 LLM의 자연어 판단을 그대로 신뢰하지 말고 구조화된 신호·검증·한도 검사만 받아야 합니다.

## 원문 주장과 검증 결과를 분리해서 읽기

이번 X 게시물의 핵심 문장인 “대형 트레이딩 회사의 팀을 AI로 재현했다”는 표현은 프로젝트의 역할 구조를 쉽게 설명한 요약에 가깝습니다. 공식 저장소와 논문은 전문 역할, 토론, 리스크 검토라는 설계를 뒷받침하지만, 게시물만으로 실제 운용 수익이나 안정적인 연 수익률을 확인할 수는 없습니다.

특히 인용된 X 아티클의 “연 12% EA” 제목은 작성자의 자기 보고입니다. 독립된 감사 보고서, 거래 원장, 수수료·슬리피지를 포함한 장기 워크포워드 결과가 없으므로 그대로 성과 약속으로 해석하면 안 됩니다.

## 핵심 요약

- TradingAgents의 본질은 주문 봇이 아니라 **전문 역할을 나눈 금융 리서치 워크플로**입니다.
- 강세·약세 토론과 리스크 검토는 판단 과정을 드러내지만, 토론 자체가 정확성을 보장하지는 않습니다.
- 과거 공개 시점에 맞춘 데이터와 출처 추적이 백테스트의 출발점입니다.
- 공식 README는 현재 사용 범위를 연구·답변으로 제한하며, 거래 실행은 별도 계층의 책임입니다.
- 수익률 주장은 기간, 데이터, 비용, 슬리피지, 기준선과 함께 재현할 때만 의미가 있습니다.

## 결론

TradingAgents가 흥미로운 이유는 LLM 한 개를 “천재 트레이더”로 포장하지 않고, 조사·반론·리스크 검토를 여러 에이전트의 협업으로 모델링하기 때문입니다. 이 접근은 금융뿐 아니라 복잡한 의사결정 시스템의 설계 패턴으로도 참고할 만합니다.

다만 실제 돈이 걸리는 순간 우선순위는 달라집니다. 더 많은 에이전트보다 **시간축이 맞는 데이터, 재현 가능한 로그, 보수적인 백테스트, 사람 승인과 강제 중단 장치**가 먼저입니다. 이 경계를 지킬 때 TradingAgents는 “자동 수익 기계”가 아니라, 검증 가능한 가설을 만드는 연구 도구로 가장 안전하게 활용할 수 있습니다.
