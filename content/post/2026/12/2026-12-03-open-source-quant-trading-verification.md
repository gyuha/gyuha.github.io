---
title: "공개 퀀트 전략을 믿기 전에 검증하는 법: 백테스트에서 페이퍼 트레이딩까지"
date: 2026-12-03T00:00:00+09:00
draft: false
categories:
  - Data
tags:
  - python
  - testing
  - automation
description: "X에서 확산된 오픈소스 퀀트 전략 주장과 공식 Python 도구를 바탕으로, 성과 지표를 재현하고 자동매매를 안전하게 검증하는 파이프라인을 정리합니다."
---

X 게시물 하나가 “SpaceXAI 엔지니어가 수년치 실데이터로 백테스트한 퀀트 전략과 Python 소스를 모두 공개했다”고 소개했습니다. 게시물에는 누적 수익률, CAGR, 샤프 비율, 최대 낙폭, 승률 같은 지표와 Grok Bot을 이용한 24시간 자동화가 언급됩니다.

하지만 원문에는 공식 저장소나 검증 가능한 전략 코드 링크가 없습니다. 이 글은 해당 주장을 투자 추천으로 받아들이지 않고, **공개된 전략을 어떻게 재현하고 반박 가능하게 검증할지**를 설명합니다. 금융상품 매매를 권유하는 글이 아니며, 실제 주문은 별도의 법률·리스크 검토가 필요합니다.

<!--more-->

## Sources

- [X 원문: GaoShanZkk의 공개 퀀트 전략 소개](https://x.com/GaoShanZkk/status/2128305509338120573?a=R7ZCEuTwtuMdUtClwAI&s=35) (추출 방법: X `tweet-result` 구조화 API)
- [VectorBT 공식 저장소](https://github.com/polakowo/vectorbt) (백테스트·포트폴리오 시뮬레이션)
- [QuantStats 공식 저장소](https://github.com/ranaroussi/quantstats) (수익률·위험 지표 분석)
- [yfinance 공식 저장소](https://github.com/ranaroussi/yfinance) (시장 데이터 수집, 연구·교육 목적)
- [CCXT 공식 저장소](https://github.com/ccxt/ccxt) (거래소 통합 API와 선택적 MCP/CLI)

## X 게시물의 주장과 확인 가능한 사실을 분리하기

X 원문은 2026년 12월 3일 작성된 중국어 게시물로, “SpaceXAI 엔지니어”, “완전한 Python 소스”, “7×24시간 Grok Bot 자동화”를 한 문단에서 주장합니다. 구조화 API에서 확인되는 것은 게시물의 텍스트와 24초 영상 첨부뿐이며, 전략 저장소·백테스트 데이터·거래소 계정·실거래 원장은 확인되지 않습니다.

따라서 다음 두 문장을 구분해야 합니다.

- **확인된 사실**: 게시물이 특정 지표와 자동화 가능성을 홍보했다.
- **확인되지 않은 주장**: 전략이 실제로 공개됐는지, 수년치 데이터가 생존자 편향 없이 사용됐는지, 실거래에서도 수익이 났는지.

```mermaid
flowchart TD
    post["X 게시물"] --> claims["수익률·CAGR·Sharpe·MDD·승률 주장"]
    claims --> evidence{ "재현 가능한 근거가 있는가?" }
    evidence -->|저장소·데이터·거래 원장| verified["검증 가능한 주장"]
    evidence -->|링크·원시 결과 없음| unverified["홍보성·미검증 주장"]
    verified --> reproduce["동일 조건 재실행"]
    unverified --> caution["투자 판단에 사용하지 않음"]
    classDef sourceTone fill:#c5dcef,stroke:#6b9ac4,color:#333
    classDef claimTone fill:#fde8c0,stroke:#c99b42,color:#333
    classDef verifyTone fill:#c0ecd3,stroke:#6aaa84,color:#333
    classDef riskTone fill:#ffc8c4,stroke:#c76b65,color:#333
    class post sourceTone
    class claims claimTone
    class evidence,verified,reproduce verifyTone
    class unverified,caution riskTone
```

## 지표 이름만으로 전략 품질을 판단할 수 없는 이유

게시물이 나열한 지표는 전략 분석에서 유용하지만, 각각 계산 조건이 필요합니다.

- **누적 수익률**: 시작·종료 시점과 재투자 여부가 필요합니다.
- **CAGR**: 기간을 연 단위로 환산한 복리 성장률이므로 기간이 짧으면 크게 왜곡될 수 있습니다.
- **샤프 비율**: 무위험 수익률, 관측 주기, 변동성 추정 방식에 따라 값이 달라집니다.
- **최대 낙폭(MDD)**: 고점에서 저점까지의 손실이지만, 평가 기간과 고점 회복 여부를 함께 봐야 합니다.
- **승률**: 수익 거래 또는 수익 기간의 비율일 뿐, 손익비와 수수료를 대체하지 않습니다.

QuantStats는 수익률 시계열을 분석해 Sharpe·Sortino·변동성·VaR·drawdown·win rate 등을 계산하는 Python 라이브러리입니다. 다만 공식 README가 강조하듯 QuantStats의 승률은 개별 체결 거래가 아니라 **양(+)의 수익률을 보인 기간의 비율**입니다. X 게시물의 “승률”이 어떤 정의인지 확인하지 않으면 숫자만 비교할 수 없습니다.

```mermaid
flowchart TD
    returns["수익률 시계열"] --> stats["통계 계산"]
    stats --> cagr["CAGR"]
    stats --> sharpe["Sharpe / Sortino"]
    stats --> drawdown["최대 낙폭"]
    stats --> winrate["양의 기간 비율"]
    trades["개별 체결 기록"] --> tradeMetrics["거래별 승률·손익비·수수료"]
    cagr --> report["분석 보고서"]
    sharpe --> report
    drawdown --> report
    winrate --> report
    tradeMetrics --> report
    classDef inputTone fill:#c5dcef,stroke:#6b9ac4,color:#333
    classDef calcTone fill:#fde8c0,stroke:#c99b42,color:#333
    classDef metricTone fill:#e0c8ef,stroke:#956eb0,color:#333
    classDef outputTone fill:#c0ecd3,stroke:#6aaa84,color:#333
    class returns,trades inputTone
    class stats,tradeMetrics calcTone
    class cagr,sharpe,drawdown,winrate metricTone
    class report outputTone
```

## 재현 가능한 백테스트의 최소 조건

VectorBT는 pandas·NumPy·Numba 기반으로 여러 전략 신호를 빠르게 시뮬레이션하고, 체결·수수료·낙폭·포트폴리오 성과를 확인할 수 있는 연구 도구입니다. 이런 도구를 쓸 때 중요한 것은 “빠른 실행”보다 **동일한 입력과 가정으로 다시 실행되는가**입니다.

최소한 다음 항목을 저장해야 합니다.

1. 데이터 제공자, 심볼, 시간대, 캔들 주기, 다운로드 시각
2. 분할·배당·결측치·상장폐지 종목 처리 규칙
3. 진입·청산 신호가 계산되는 시점과 실제 체결 시점
4. 수수료·슬리피지·호가 단위·최소 주문 금액
5. 초기 자본·레버리지·포지션 크기·동시 보유 한도
6. 코드 커밋, Python 패키지 버전, 난수 시드

특히 신호가 종가를 보고 같은 종가에 체결된 것으로 처리하면 미래 정보를 사용한 룩어헤드 편향이 생깁니다. VectorBT 공식 예제도 신호를 다음 행의 체결로 이동해, 관측 시점에 알 수 없던 종가를 사용하지 않도록 설명합니다.

```mermaid
flowchart TD
    data["원시 시장 데이터"] --> clean["정제·기업행사·결측 처리"]
    clean --> split["시간 순서 분할"]
    split --> train["개발·튜닝 구간"]
    split --> test["미사용 평가 구간"]
    train --> signal["신호 계산"]
    signal --> nextbar["다음 바 체결 가정"]
    nextbar --> costs["수수료·슬리피지 반영"]
    costs --> metrics["성과·위험 지표"]
    test --> outsample["Out-of-sample 검증"]
    metrics --> outsample
    classDef dataTone fill:#c5dcef,stroke:#6b9ac4,color:#333
    classDef splitTone fill:#fde8c0,stroke:#c99b42,color:#333
    classDef testTone fill:#c0ecd3,stroke:#6aaa84,color:#333
    classDef riskTone fill:#ffc8c4,stroke:#c76b65,color:#333
    class data,clean dataTone
    class split,train,signal,nextbar,costs splitTone
    class test,metrics,outsample testTone
```

## 데이터 소스의 한계까지 기록하기

yfinance는 Yahoo Finance의 공개 API를 사용하는 Python 도구지만, 공식 README는 Yahoo와 제휴·보증·검증된 도구가 아니며 데이터 사용 약관을 확인해야 한다고 명시합니다. 따라서 무료 데이터로 만든 백테스트를 기관용 실시간 데이터와 동일하게 취급해서는 안 됩니다.

데이터 품질 검사는 다음과 같이 분리할 수 있습니다.

- 시간대가 일관적인가?
- 중복·누락 캔들이 있는가?
- 거래 정지·상장폐지·선물 롤오버가 반영됐는가?
- 실제 체결 가능한 거래량과 스프레드를 반영했는가?
- 학습·튜닝 데이터와 평가 데이터가 겹치지 않는가?

이 검사를 통과하지 않은 CAGR이나 샤프 비율은 정밀한 숫자처럼 보여도 신뢰할 수 없습니다.

## 자동매매는 백테스트와 별개의 시스템이다

CCXT는 여러 암호화폐 거래소의 공통 API를 제공하고, 공개 API로 시세·호가·거래 이력을 읽거나 개인 API로 주문을 다룰 수 있습니다. 공식 저장소는 개인 API 사용에는 거래소에서 발급한 키가 필요하다고 설명하고, 최근에는 AI 에이전트가 사용할 수 있는 MCP 서버와 CLI도 제공합니다.

그러나 시장 데이터 조회와 주문 제출은 위험도가 다릅니다. AI 에이전트가 전략을 설명하거나 백테스트를 실행하는 것과, 실제 API 키로 주문을 제출하는 것은 서로 다른 권한 영역으로 격리해야 합니다.

```mermaid
flowchart TD
    research["전략 연구 에이전트"] --> backtest["백테스트·보고서"]
    backtest --> paper["페이퍼 트레이딩"]
    paper --> gate{ "성능·리스크 게이트 통과?" }
    gate -->|아니오| reject["폐기·수정·재검증"]
    gate -->|예| approval["사람의 명시적 승인"]
    approval --> risk["주문 서비스의 한도·킬 스위치"]
    risk --> broker["거래소 개인 API"]
    broker --> audit["주문·체결·수수료 감사 로그"]
    classDef researchTone fill:#c5dcef,stroke:#6b9ac4,color:#333
    classDef testTone fill:#fde8c0,stroke:#c99b42,color:#333
    classDef gateTone fill:#c0ecd3,stroke:#6aaa84,color:#333
    classDef dangerTone fill:#ffc8c4,stroke:#c76b65,color:#333
    class research,backtest researchTone
    class paper,gate,approval testTone
    class risk,audit gateTone
    class reject,broker dangerTone
```

실전 전환 전에 필요한 보호 장치는 다음과 같습니다.

1. 처음부터 실계좌가 아닌 페이퍼·샌드박스 모드로 실행합니다.
2. API 키는 출금 권한을 제거하고, IP 제한·최소 주문 한도·일일 손실 한도를 설정합니다.
3. 주문 제출 서비스는 연구 에이전트와 분리하고, 사람 승인 또는 별도 정책 엔진을 거칩니다.
4. 타임아웃·중복 주문·부분 체결·거래소 장애를 처리합니다.
5. 모든 신호·주문·응답·체결·수수료를 UTC 기준으로 기록합니다.
6. 비정상 낙폭·데이터 지연·키 오류가 발생하면 즉시 주문을 중지하는 킬 스위치를 둡니다.

## “7×24 자동화”를 운영 시스템으로 바꾸기

24시간 실행은 단순히 cron으로 Python 스크립트를 반복하는 문제가 아닙니다. 데이터 수집, 신호 계산, 리스크 검사, 주문 상태 확인, 장애 복구, 아침 보고서가 각각 관측 가능해야 합니다.

```mermaid
flowchart TD
    schedule["스케줄러"] --> ingest["시장 데이터 수집"]
    ingest --> freshness["신선도·결측 검사"]
    freshness --> strategy["전략 신호 계산"]
    strategy --> riskcheck["포지션·손실·유동성 검사"]
    riskcheck -->|통과| order["페이퍼 또는 승인된 주문"]
    riskcheck -->|실패| alert["경보·주문 중지"]
    order --> reconcile["주문 상태·체결 대조"]
    reconcile --> report["수익·낙폭·수수료 보고"]
    report --> monitor["모니터링·다음 실행"]
    classDef scheduleTone fill:#c5dcef,stroke:#6b9ac4,color:#333
    classDef processTone fill:#fde8c0,stroke:#c99b42,color:#333
    classDef riskTone fill:#ffc8c4,stroke:#c76b65,color:#333
    classDef outputTone fill:#c0ecd3,stroke:#6aaa84,color:#333
    class schedule,ingest,freshness scheduleTone
    class strategy,reconcile,report,monitor processTone
    class riskcheck,alert riskTone
    class order outputTone
```

“Grok Bot이 전략을 7×24시간 실행한다”는 문장은 이 전체 파이프라인 중 일부만 설명합니다. 모델이 주문을 제안할 수 있어도 시장 데이터 지연·거래소 오류·포지션 불일치·비용 누락을 자동으로 해결해 주지는 않습니다. 에이전트는 연구·요약·알림에 우선 배치하고, 주문 권한은 좁은 서비스 계정에만 부여하는 것이 안전합니다.

## 핵심 요약

- X 게시물은 공개 퀀트 전략과 Grok Bot 자동화를 주장하지만, 원문만으로는 저장소·실거래·수익률을 검증할 수 없습니다.
- CAGR·Sharpe·MDD·승률은 계산 정의와 데이터·수수료·슬리피지 가정이 함께 공개되어야 의미가 있습니다.
- VectorBT 같은 백테스트 도구는 신호 시점과 체결 시점을 분리하고, 시간 순서 분할·아웃오브샘플 검증을 지원하는 데 유용합니다.
- QuantStats의 승률은 기본적으로 수익 기간 비율이므로, 거래별 승률과 혼동하면 안 됩니다.
- yfinance 같은 무료 데이터는 연구용 한계와 이용 약관이 있으므로 실거래 성과의 증거로 사용할 수 없습니다.
- CCXT 등으로 주문을 연결할 수 있지만, 연구 에이전트·리스크 엔진·주문 서비스·감사 로그를 분리해야 합니다.
- 자동화의 첫 단계는 실거래가 아니라 페이퍼 트레이딩, 손실 한도, 킬 스위치, 장애 복구 검증입니다.

## 결론

오픈소스 전략의 가치는 “높은 수익률을 약속한다”는 홍보 문구가 아니라, **데이터·코드·가정·실행 기록을 다른 사람이 다시 검증할 수 있는가**에 있습니다. X 게시물을 본 뒤 바로 Grok Bot에 주문 권한을 주기보다, 저장소와 데이터 출처를 확인하고, 백테스트를 재현하고, 페이퍼 트레이딩과 리스크 게이트를 통과시키는 순서를 지켜야 합니다.
