---
title: "Claude Code로 코드 기반 영상을 만드는 프롬프트 워크플로"
date: 2026-12-02T00:00:00+09:00
draft: false
categories:
  - AI
tags:
  - claude-code
  - agents
  - prompt-engineering
description: "Claude Code와 GitHub 기반 영상 스킬, 샷 우선순위, 서브에이전트 비평 루프를 활용해 코드로 영상을 제작하는 방법을 영상과 공식 문서 기준으로 정리합니다."
---

“좋은 영상은 전용 영상 생성 모델로만 만든다”는 생각이 흔들리고 있습니다. 원카AI 영상은 Claude Code에 GitHub 프로젝트 링크와 장면 요구사항을 전달하고, 에이전트가 코드를 이해·수정·실행·검증하는 방식으로 종이 공예, 증기기관차, 타이타닉, 붓질 애니메이션을 만드는 과정을 보여줍니다.

<!--more-->

## Sources

- [YouTube 원문: 왜 내가 쓰면 그 퀄리티가 안 나올까?](https://youtu.be/LWTM_oi2YPA?si=5vZ8yvqnAoLckXxs) (자막 추출: `youtube-transcript-api`, 한국어 자동 생성 자막)
- [Claude Code가 작동하는 방식](https://code.claude.com/docs/en/how-claude-code-works)
- [Claude Code 공식 개요](https://code.claude.com/docs/en/overview)
- [Anthropic 프롬프트 엔지니어링: 서브에이전트 오케스트레이션](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/prompt-templates-and-variables)
- [Anthropic Agent Skills 저장소](https://github.com/anthropics/skills)

## Claude와 Claude Code의 차이

영상은 일반 Claude를 “방법을 알려주는 친구”, Claude Code를 “컴퓨터에서 직접 요리하는 친구”에 비유합니다([영상 2:46–3:28](https://youtu.be/LWTM_oi2YPA?t=166)). Claude Code는 프로젝트 파일을 읽고, 필요한 패키지를 설치하고, 코드를 실행하며, 생성된 영상 파일을 확인하는 도구 호출 루프를 수행합니다.

공식 문서도 Claude Code가 파일 작업·검색·셸 실행·Git·웹 조회를 수행하고, 각 도구 호출 결과를 다음 판단에 사용한다고 설명합니다. 즉 프롬프트의 역할은 “영상을 그려라” 한 문장으로 끝나는 것이 아니라, **무엇을 만들지·어떤 도구를 쓸지·어떻게 검증할지**를 에이전트가 실행 가능한 계획으로 바꾸게 하는 것입니다.

```mermaid
flowchart TD
    request["장면·스타일·길이 요구"] --> plan["Claude Code 계획"]
    plan --> inspect["GitHub 프로젝트·스킬·파일 조사"]
    inspect --> implement["코드·셰이더·애니메이션 수정"]
    implement --> run["로컬 실행·렌더링"]
    run --> inspectResult["프레임·영상·로그 확인"]
    inspectResult --> refine["피드백 반영·재실행"]
    refine --> output["최종 영상 파일"]
    classDef inputTone fill:#c5dcef,stroke:#6b9ac4,color:#333
    classDef processTone fill:#fde8c0,stroke:#c99b42,color:#333
    classDef verifyTone fill:#c0ecd3,stroke:#6aaa84,color:#333
    classDef outputTone fill:#e0c8ef,stroke:#956eb0,color:#333
    class request inputTone
    class plan,inspect,implement processTone
    class run,inspectResult,refine verifyTone
    class output outputTone
```

## GitHub 링크는 ‘영상 레시피’로 사용한다

첫 번째 사례에서 제작자는 여행 밴이 지나갈 때 주변의 산·나무·동물이 종이 공예처럼 일어나는 영상을 만들어 달라고 GitHub 주소와 함께 요청합니다([영상 3:43–4:26](https://youtu.be/LWTM_oi2YPA?t=223)). Claude Code는 저장소의 스킬과 API를 확인한 뒤 기존 구현의 스타일을 유지하면서 장면 내용을 바꿉니다.

영상은 이미 잘 만들어진 GitHub 프로젝트를 라면 스프에 비유합니다([영상 4:48–5:27](https://youtu.be/LWTM_oi2YPA?t=288)). 핵심은 저장소를 무작정 복사하는 것이 아니라, 코드에 들어 있는 카메라·조명·재질·애니메이션·렌더링 설정을 **검증된 기본값**으로 활용하고, 프롬프트에서는 장면·길이·주제만 교체하는 것입니다.

```mermaid
flowchart TD
    repo["GitHub 영상 프로젝트"] --> skill["스킬·API·렌더 설정"]
    skill --> style["카메라·조명·재질·타이밍"]
    brief["새 장면·대상·길이"] --> compose["기존 스타일 + 새 요구"]
    style --> compose
    compose --> render["코드 실행·렌더링"]
    render --> result["스타일 일관성 있는 영상"]
    classDef sourceTone fill:#c5dcef,stroke:#6b9ac4,color:#333
    classDef recipeTone fill:#fde8c0,stroke:#c99b42,color:#333
    classDef inputTone fill:#e0c8ef,stroke:#956eb0,color:#333
    classDef outputTone fill:#c0ecd3,stroke:#6aaa84,color:#333
    class repo sourceTone
    class skill,style recipeTone
    class brief,compose inputTone
    class render,result outputTone
```

다만 저장소의 라이선스·의존성·실행 스크립트·외부 네트워크 호출을 먼저 확인해야 합니다. GitHub 링크를 프롬프트에 넣는 행위가 코드를 안전하게 만든다는 의미는 아니며, 실행 전 파일과 명령을 검토하는 절차가 필요합니다.

## 한 번 만든 장면을 대화로 변주하기

증기기관차 시뮬레이터 사례에서도 제작자는 GitHub 링크와 “증기기관차 골드라인을 실행해 달라”는 요구를 함께 전달합니다([영상 5:57–7:29](https://youtu.be/LWTM_oi2YPA?t=357)). 이후 같은 대화창에서 홍콩 피크트램처럼 다른 대상을 요청하고, 결과가 원본보다 덜 정교하면 추가 대화로 외형·카메라·재질을 보완합니다([영상 8:20–8:50](https://youtu.be/LWTM_oi2YPA?t=500)).

이 방식은 매번 새 프로젝트를 만드는 것보다 빠르지만, “대화 맥락이 유지된다”는 사실만으로 디테일이 자동 보존되지는 않습니다. 새 대상의 형태·실제 참고 이미지·카메라 경로·프레임 수·출력 해상도를 명시해야 원하는 결과에 가까워집니다.

## 빈 프로젝트에서 3D 시네마틱을 설계하는 법

영상은 기존 저장소가 없어도 장면을 역으로 분석해 만들 수 있다고 설명합니다. 예시로 타이타닉 빙산 충돌 장면을 들며, HD(또는 목표 해상도), 영상 길이, 핵심 장면의 우선순위와 기술 구성·실행 방식을 프롬프트에 넣습니다([영상 9:00–10:13](https://youtu.be/LWTM_oi2YPA?t=540)).

여기서 중요한 것은 **중심 자산을 먼저 만들고 주변 디테일을 나중에 추가하는 순서**입니다. 영상에서는 선체를 먼저 만들고 내부 디테일을 뒤로 미루면 렌더링 비용을 관리할 수 있다고 설명합니다([영상 9:36–10:04](https://youtu.be/LWTM_oi2YPA?t=576)). 에이전트에게 모든 샷을 한 번에 맡길 수도 있지만, 장면별 우선순위를 명시하면 수정 범위와 비용을 예측하기 쉬워집니다.

```mermaid
flowchart TD
    brief["시네마틱 브리프"] --> hero["핵심 자산·주요 샷"]
    hero --> camera["카메라·구도·시간축"]
    camera --> secondary["배경·소품·표면 디테일"]
    secondary --> audio["대사·음악·효과음"]
    audio --> review["프레임·연속성·렌더 비용 검토"]
    review --> revise["문제 샷만 재작업"]
    classDef briefTone fill:#c5dcef,stroke:#6b9ac4,color:#333
    classDef coreTone fill:#fde8c0,stroke:#c99b42,color:#333
    classDef detailTone fill:#e0c8ef,stroke:#956eb0,color:#333
    classDef verifyTone fill:#c0ecd3,stroke:#6aaa84,color:#333
    class brief briefTone
    class hero,camera coreTone
    class secondary,audio detailTone
    class review,revise verifyTone
```

## 붓질을 시간축으로 바꾸는 이미지 애니메이션

세 번째 사례는 고흐풍 사이프러스와 밀밭을 붓질 하나씩 다시 그린 뒤, 완성된 그림을 바람에 흔들리게 하는 영상입니다([영상 12:04–12:35](https://youtu.be/LWTM_oi2YPA?t=724)). 프롬프트는 이미지 도구를 찾거나 없으면 직접 만들고, 붓질 과정을 프레임으로 기록하라고 요청합니다([영상 12:23–12:55](https://youtu.be/LWTM_oi2YPA?t=743)).

완성된 그림을 움직일 때는 원경·중경·근경을 분리해 서로 다른 속도로 움직이도록 지시합니다([영상 13:18–13:32](https://youtu.be/LWTM_oi2YPA?t=798)). 이는 2D 이미지에 깊이감을 부여하는 간단한 레이어 애니메이션 패턴으로, “그림 생성”과 “시간에 따른 변형”을 별도 단계로 나누는 것이 핵심입니다.

## 서브에이전트를 감독관으로 배치하기

영상에서 가장 중요한 프롬프트 패턴은 작업을 수행하는 에이전트와 결과를 비평하는 **서브에이전트**를 분리하는 것입니다([영상 13:54–15:20](https://youtu.be/LWTM_oi2YPA?t=834)). 감독관은 렌더된 스크린샷을 실제 참고 이미지와 비교하고, 가짜처럼 보이는 지점·프레임 문제·동작 오류를 찾아 수행 에이전트에 수정 피드백을 보냅니다.

Claude Code 공식 문서도 서브에이전트가 별도 컨텍스트에서 작업하고, 메인 에이전트에는 요약 결과를 반환한다고 설명합니다. 따라서 수행 에이전트의 작업 기록을 그대로 따라가는 대신, 독립적인 평가 컨텍스트를 만들어 제3자 검토처럼 사용할 수 있습니다.

```mermaid
sequenceDiagram
    participant Lead as 수행 에이전트
    participant Render as 렌더러
    participant Critic as 감독관 서브에이전트
    participant User as 사용자
    Lead->>Render: 장면 코드 작성·실행
    Render-->>Critic: 프레임·스크린샷 전달
    Critic->>Critic: 참고 이미지·체크리스트와 비교
    alt 문제 발견
        Critic-->>Lead: 구체적 수정 지시
        Lead->>Render: 코드 수정·재렌더링
    else 기준 통과
        Critic-->>Lead: 승인 요약
        Lead-->>User: 결과물·검증 근거 보고
    end
    classDef leadTone fill:#c5dcef,stroke:#6b9ac4,color:#333
    classDef renderTone fill:#fde8c0,stroke:#c99b42,color:#333
    classDef criticTone fill:#e0c8ef,stroke:#956eb0,color:#333
    classDef userTone fill:#c0ecd3,stroke:#6aaa84,color:#333
```

서브에이전트의 평가 기준은 “더 예쁘게”가 아니라 측정 가능한 체크리스트여야 합니다. 예를 들면 피사체가 모든 프레임에서 유지되는지, 카메라가 의도한 방향으로 움직이는지, 그림의 원경·중경·근경이 서로 다른 속도로 움직이는지, 오디오가 영상 길이와 맞는지 등입니다.

Claude와 Codex를 교차 검토자로 사용하는 패턴도 소개되지만, 영상의 사례는 개인 경험에 기반한 팁입니다([영상 15:20–16:48](https://youtu.be/LWTM_oi2YPA?t=920)). 여러 모델을 호출하면 품질 검토가 늘어날 수 있는 반면 비용·지연·서로 다른 평가 기준도 늘어납니다. 영상은 감독 루프를 무한히 돌리기보다 대략 한 번에서 다섯 번 정도로 제한하라고 권합니다([영상 16:49–17:08](https://youtu.be/LWTM_oi2YPA?t=1009)). 실제 한도는 영상 길이·모델·렌더 비용에 맞춰 조정해야 합니다.

## 실행 가능한 프롬프트의 구성

영상 사례를 일반화하면 다음 순서로 프롬프트를 구성할 수 있습니다.

1. **역할**: “3D 그래픽 엔지니어이자 역사 다큐멘터리 감독”처럼 결과를 평가할 관점을 지정합니다([영상 1:39–1:58](https://youtu.be/LWTM_oi2YPA?t=99)).
2. **참고 구현**: GitHub 프로젝트 URL과 재사용할 스킬·API를 제공합니다.
3. **장면 목표**: 피사체, 카메라, 재질, 움직임, 분위기, 길이를 적습니다.
4. **작업 순서**: 핵심 자산→카메라→배경·디테일→오디오 순으로 우선순위를 둡니다.
5. **검증 기준**: 스크린샷·프레임 비교, 연속성 검사, 실제 참고 이미지 대조를 요구합니다.
6. **수정 루프**: 감독관이 문제를 지적하면 수행 에이전트가 수정하고 다시 렌더링합니다.
7. **종료 조건**: 체크리스트 통과, 비용 한도, 최대 반복 횟수를 함께 지정합니다.

```mermaid
flowchart TD
    role["역할·관점"] --> reference["GitHub 참고 구현"]
    reference --> scene["장면·카메라·길이"]
    scene --> priority["제작 우선순위"]
    priority --> criteria["검증 체크리스트"]
    criteria --> loop["감독관 피드백 루프"]
    loop --> stop{ "종료 조건 충족?" }
    stop -->|아니오| scene
    stop -->|예| deliver["영상·소스·검증 로그 전달"]
    classDef roleTone fill:#c5dcef,stroke:#6b9ac4,color:#333
    classDef sceneTone fill:#fde8c0,stroke:#c99b42,color:#333
    classDef checkTone fill:#c0ecd3,stroke:#6aaa84,color:#333
    classDef outputTone fill:#e0c8ef,stroke:#956eb0,color:#333
    class role,reference roleTone
    class scene,priority sceneTone
    class criteria,loop,stop checkTone
    class deliver outputTone
```

## 안전한 실행과 비용 관리

Claude Code는 터미널·파일 시스템·Git에 접근할 수 있으므로, 외부 저장소를 참고할 때는 먼저 읽기·분석만 허용하고 실행 명령은 승인하도록 설정하는 편이 좋습니다. 공식 문서는 체크포인트와 권한 제어를 안전장치로 설명하며, 컴퓨터 사용 기능은 로컬 파일·키·네트워크에 접근할 수 있다는 점을 전제로 합니다.

또한 영상 렌더링·모델 호출·서브에이전트 검수는 모두 비용과 시간이 듭니다. 첫 실행에서는 짧은 길이·낮은 해상도·핵심 샷 하나로 확인하고, 기준을 통과한 뒤 해상도·프레임 수·음향을 단계적으로 높이는 것이 효율적입니다.

## 핵심 요약

- Claude Code는 대화형 답변을 넘어 파일·터미널·Git·렌더러를 직접 조작하는 실행형 에이전트입니다.
- 검증된 GitHub 영상 프로젝트를 스타일·카메라·재질·애니메이션 레시피로 재사용하면 새 장면 제작의 시행착오를 줄일 수 있습니다.
- 기존 프로젝트가 없어도 중심 자산과 샷 우선순위를 먼저 정해 코드 기반 시네마틱을 설계할 수 있습니다.
- 붓질 기록, 레이어 분리, 시간축 애니메이션을 조합하면 2D 그림에도 깊이와 움직임을 부여할 수 있습니다.
- 수행 에이전트와 독립적인 감독관 서브에이전트를 분리하면 프레임·연속성·참고 이미지 검수를 자동화할 수 있습니다.
- 반복 횟수·해상도·렌더 비용·권한 범위를 명시해야 품질과 비용을 함께 관리할 수 있습니다.

## 결론

코드 기반 영상 제작의 핵심은 한 번에 완벽한 프롬프트를 쓰는 것이 아니라, **검증된 구현을 가져오고, 장면을 작은 우선순위로 나누고, 독립적인 비평 루프를 돌리는 것**입니다. Claude Code를 실행자로만 쓰지 말고 감독관·렌더러·검증 체크리스트까지 포함한 작은 제작 파이프라인으로 설계하면, 영상 생성 도구의 크레딧과 모델 성능에 덜 의존하면서 반복 가능한 결과를 만들 수 있습니다.
