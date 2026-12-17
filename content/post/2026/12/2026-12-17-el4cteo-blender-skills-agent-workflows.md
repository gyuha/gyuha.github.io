---
title: "blender-skills 심층 분석: Blender 5.3용 28개 에이전트 스킬과 45개 헤드리스 검증 도구 아키텍처"
date: 2026-12-17T01:00:00+09:00
draft: false
categories:
  - Developer Tools
tags:
  - agents
  - skills
  - python
description: "Claude Code, Codex, Gemini CLI, Cursor, Hermes Agent에서 Blender 5.2 LTS/5.3 3D 파이프라인을 자동화·검증하는 오픈소스 EL4CTEO/blender-skills의 28개 전문 스킬, 45개 헤드리스 도구, JSON 실행·합격 계약 및 애니메이션 익스포트 검증 구조를 분석합니다."
---

LLM 에이전트에게 Blender Python(`bpy`) 스크립트를 작성하게 하면 단순한 도형은 금방 만들지만, 실제 프로덕션 수준의 하드서페이스 모델링, 리토폴로지·UV 패킹, 리깅, 게임 엔진용 GLB/FBX 익스포트 검증 단계로 넘어가면 사소한 축 변환이나 스키닝 오류를 놓치기 쉽습니다. **EL4CTEO/blender-skills** (GitHub ★6,511, MIT 라이선스)는 **Blender 5.2 LTS 및 5.3** 전문 워크플로를 **28개의 Agent Skills** 와 **45개의 헤드리스(Headless) 도구** 로 패키징해, Claude Code·Codex·Gemini CLI·Cursor·Copilot·Hermes Agent가 3D 씬 제작부터 렌더링, 재임포트 기반 QA 검증까지 일관된 계약 아래 수행하도록 설계된 오픈소스 프로젝트입니다.

<!--more-->

## Sources

- **원본 GitHub 저장소**: https://github.com/EL4CTEO/blender-skills (추출 방식: GitHub REST API — 메타데이터, `README.md`, `AGENTS.md`, `skills/` 디렉터리 구조, 2026-12-17 기준 ★6,511 / Fork 580 / Python / MIT)
- **스킬 적용 전·후 비교 데모 페이지**: https://el4cteo.github.io/blender-skills/comparison/
- **교차 참조한 저장소 내부 문서**:
  - https://github.com/EL4CTEO/blender-skills/blob/main/AGENTS.md
  - https://github.com/EL4CTEO/blender-skills/blob/main/docs/install.md

---

## 1. 왜 일반 `bpy` 스크립팅보다 스킬 + 헤드리스 도구인가

저장소 README는 스킬 유무의 차이를 검증하기 위해 **6개 과제(카메라·헤드폰·라디오·데스크 램프·담요·RTS 메딕), 12개 독립 세션** 으로 통제 비교 실험(Claude Code + Sonnet 5.5 + Blender 5.3.1, 추가 후속 지시 및 서브에이전트 없음)을 공개했습니다. 일반 Blender Python만 쓸 때와 `blender-skills` 를 적용했을 때의 가장 큰 차이는 **"만들기"와 "기계적·시각적 검증"이 하나의 닫힌 루프로 결합된다는 점** 입니다.

- **빈 씬에서 프로시저럴 씬 생성**: "언덕 위 소나무 숲을 만들고 밀도와 시드를 조절할 수 있게 해 줘" → 편집 가능한 Geometry Nodes 셋업 + 조명 적용 프리뷰 산출
- **움직이는 제품 카메라 프레이밍**: "헤드라인을 넣을 오른쪽 여백을 남기고 48프레임 전체를 점검해 줘" → 새 카메라, 저장본, 각 가장자리에 가장 가까운 프레임 보고
- **하이폴리 게임 에셋 최적화**: "실루엣을 유지하며 삼각형 5,000개 이하로 줄이고 GLB로 익스포트한 뒤 다시 열어 확인해 줘" → 재임포트된 삼각형 수, UV, 실제 치수 검증 결과 제공
- **캐릭터 리깅 변형 추적**: "익스포트된 팔꿈치가 원본과 달라지기 시작하는 첫 프레임을 찾아 줘" → 애니메이션 전 구간 평가 메시(evaluated mesh) 비교

---

## 2. 이중 실행 아키텍처: 헤드리스 러너 vs 라이브 브리지

`AGENTS.md` 의 실행 계약을 보면 `blender-skills` 는 작업 성격에 따라 **재현 가능한 헤드리스 백그라운드 실행** 과 **열려 있는 Blender 라이브 세션 연결** 두 가지 경로를 명확히 분리합니다.

### 1) 헤드리스 러너 (`run_in_blender.py`)와 `ok` / `pass` 분리 계약

재현성이 필요한 작업은 `skills/blender-core/scripts/run_in_blender.py` 러너를 통해 **호출 1회당 독립된 새 Blender 프로세스** 로 실행됩니다(`--empty` 로 빈 씬 시작, `--blend input.blend` 로 기존 파일 로드, `--save` 로 작업본을 저장해 다음 단계에 경로 전달).

특히 눈에 띄는 설계는 JSON 결과와 종료 코드에서 **실행 성공(`ok`)과 품질 합격(`pass`)을 엄격히 분리** 한다는 점입니다.

| 종료 코드 | 의미 |
|---|---|
| `0` | 명령 실행 완료 (`--require-pass` 미사용 시 JSON의 `pass` 필드 확인 필요) |
| `1` | 스크립트 또는 Blender 실행 실패, 혹은 필수 결과 누락 |
| `2` | 러너가 요청을 해석하지 못했거나 Blender 실행 실패 |
| `3` | `--require-pass` 지정 상태에서 최종 레코드의 `pass=true` 조건 미충족 |

### 2) 라이브 브리지(Live Bridge) 안전 원칙

사용자가 아직 저장하지 않은 편집 작업이 열려 있는 Blender 창을 다룰 때는 라이브 브리지로 연결해 현재 씬·모드·선택 객체·단위·타깃을 먼저 조회합니다. 이때 **"깨끗한 컨텍스트를 얻겠다고 사용자의 라이브 세션을 절대 리셋하지 말 것"** 이라는 안전 규칙이 `AGENTS.md` 에 명시되어 있습니다.

```mermaid
flowchart TD
    Agent["AI 코딩 에이전트<br>Claude Code · Codex · Cursor · Gemini CLI · Hermes"] --> Core["blender-core (진입점)<br>빌드 점검 · 도구 조회 · 멀티 스테이지 계획"]
    Core --> Mode{"작업 환경 판단"}
    Mode -->|"미저장 편집본 존재"| Live["Live Blender Bridge<br>현재 씬·선택·단위 조회 (세션 리셋 금지)"]
    Mode -->|"재현 가능한 배치·QA 작업"| Headless["run_in_blender.py (45개 헤드리스 도구)<br>호출당 독립 프로세스 · --save 작업본 체이닝"]
    Headless --> Contract{"JSON 계약 판정<br>ok(실행) vs pass(합격)"}
    Contract -->|"Exit 3 (--require-pass 실패)"| Fix["에이전트 수정 후 재검증"]
    Contract -->|"Exit 0 & pass=true"| QA["blender-asset-qa + 시각 프리뷰<br>blender-export-pipelines 재임포트 검증"]
```

---

## 3. 28개 전문 스킬 파이프라인 총정리

28개 스킬은 모두 온디맨드(on-demand)로 필요한 레퍼런스만 로드하도록 모듈화되어 있으며, 3D 프로덕션 흐름에 따라 6개 영역으로 구분됩니다.

| 영역 | 포함 스킬 (총 28개) | 주요 역할 |
|---|---|---|
| **코어·씬·자동화 (4)** | `blender-core`, `blender-scene-setup`, `blender-pipeline-automation`, `blender-addon-development` | 빌드·도구 실행, 트랜스폼/단위/컬렉션 감사, 폴더 단위 JSON 배치 변환, 애드온 등록·해제 검증 |
| **모델링·프로시저럴·3D 스캔 (5)** | `blender-hardsurface-modeling`, `blender-sculpting`, `blender-retopology-uv`, `blender-geometry-nodes`, `blender-gaussian-splats` | 베벨·불리언·노멀 스택, 멀티레졸루션 스컬프팅, 리토포·UV·텍셀 밀도, JSON 기반 지오메트리 노드, **Blender 5.3 네이티브 PLY/SPZ 가우시안 스플랫** |
| **재질·베이킹·NPR (3)** | `blender-pbr-materials`, `blender-texture-baking`, `blender-stylized-npr` | Principled PBR·웨더링·데칼, 노멀/AO/곡률/ID/패킹 맵 베이크, 셀 셰이딩·Grease Pencil Line Art |
| **캐릭터·리깅·애니메이션 (5)** | `blender-character-rigging`, `blender-facial-shapekeys`, `blender-animation`, `blender-clothing`, `blender-hair-grooming` | Rigify 리깅·관절 변형 테스트, 표정/비젬(viseme) 셰이프키 실제 변형 검사, 모션 리타기팅·루프 경계 테스트, 의상 관통(penetration) 검사, 헤어 그루밍·게임 카드 |
| **환경·시뮬·카메라·렌더·영상 (8)** | `blender-environment-kits`, `blender-weather-fx`, `blender-simulation`, `blender-camera-framing`, `blender-lighting-lookdev`, `blender-rendering`, `blender-compositing`, `blender-video-editing` | 지형·스캐터·모듈러 심 테스트, 하늘·안개·강수·번개, 강체/천/유체 시뮬레이션, 비대칭 세이프 에어리어 다중 프레임 프레이밍, HDRI·턴테이블, EEVEE/Cycles/Workbench 렌더, 컴포지팅·VSE |
| **게임 최적화·익스포트·QA (3)** | `blender-game-optimization`, `blender-export-pipelines`, `blender-asset-qa` | 지오메트리·텍스처 예산 측정 및 LOD 비교, FBX/GLB/USD 익스포트 후 재임포트 검증, 토폴로지·UV·웨이트·누락 텍스처·다각도 프리뷰 QA |

---

## 4. 백미: 애니메이션 익스포트 재임포트 검증 (`check_export`)

게임 엔진(Unity, Unreal Engine, Godot, Roblox 등)으로 캐릭터 에셋을 넘길 때 가장 골치 아픈 버그는 **정지 자세(Rest Pose)에서는 멀쩡해 보이지만 애니메이션을 재생하면 관절이 뒤틀리는 스키닝 오류** 입니다.

`blender-skills` 의 `check_export` 도구는 익스포트된 GLB/FBX/USD 파일을 실제로 다시 임포트해 프레임별 평가 메시 정점을 추적합니다.

```bash
python skills/blender-core/scripts/run_in_blender.py \
  --blend character.blend \
  --tool check_export \
  --require-pass -- \
  --file //character.glb \
  --source-objects Body \
  --require skin animation \
  --frames 1-25 \
  --track-vertices \
  --position-tol 0.0001
```

README에 공개된 테스트 씬 사례에서 **관절 할당이 뒤바뀐 버그가 Rest-Pose 검사는 통과했지만, 1~25프레임 모션 샘플링에서는 25프레임 중 23프레임에서 오류를 즉시 적발** 했습니다. 에이전트는 결과 JSON의 `positions.worst_frame` 과 `positions.max_error_m` 값을 읽어 어느 포즈에서 문제가 가장 심각한지 정확히 짚어 낼 수 있습니다.

```mermaid
flowchart LR
    Src["원본 character.blend<br>(Body 메시 · 프레임 1~25)"] --> Exp["GLB / FBX / USD 익스포트"]
    Exp --> ReImp["check_export 재임포트<br>--track-vertices --position-tol 0.0001"]
    ReImp --> Compare["프레임별 평가 메시 정점 비교"]
    Compare -->|"Rest-Pose 통과했으나<br>23/25 프레임 오차 적발"| Report["JSON 리포트 출력<br>worst_frame · max_error_m · Exit 3"]
```

---

## 5. 설치 방법과 저장소 자체 검증 파이프라인

`blender-skills` 는 주요 AI 코딩 에이전트별 네이티브 플러그인과 선택형 npm 설치를 모두 지원합니다(백그라운드 러너 실행에는 Python 3.9+ 및 Blender 필요, 네이티브 가우시안 스플랫은 Blender 5.3 필요).

```bash
# 1) Claude Code (내부 명령)
/plugin marketplace add EL4CTEO/blender-skills
/plugin install blender-agent-skills@blender-agent-skills

# 2) OpenAI Codex (터미널)
codex plugin marketplace add EL4CTEO/blender-skills
codex plugin add blender-agent-skills@blender-agent-skills

# 3) npm (Cursor 등 프로젝트별 선택 스킬 설치, Node.js 18+)
npx @el4cteo/blender-skills --project . --agent cursor --skills blender-core,blender-asset-qa
```

이 외에도 저장소 루트에 `.hermes-plugin` 과 `docs/install.md` 를 통해 OpenCode, Gemini CLI, Copilot, Hermes Agent 설치 가이드를 제공합니다. 설치 후에는 아래 명령으로 환경과 기본 큐브 QA를 즉시 점검할 수 있습니다.

```bash
python skills/blender-core/scripts/run_in_blender.py --list
python skills/blender-core/scripts/run_in_blender.py --tool env_report -- --limit 5
python skills/blender-core/scripts/run_in_blender.py --tool qa_check --require-pass -- --objects Cube
```

개발·유지보수 측면에서도 공유 헬퍼(`shared/_bpyx.py`) 동기화 검사(`sync_shared.py --check`), 엄격한 스킬 스키마 검증(`validate_skills.py --strict`), 어휘 라우팅 회귀 테스트(`trigger_check.py`), 실제 Blender 씬 테스트(`run_tests.py`), 임시 프로젝트에서 저장본·렌더 PNG·재임포트 GLB를 검증하는 `smoke_agent.py` 까지 탄탄한 CI 검증 체계를 갖추고 있습니다.

---

## 핵심 요약

- **28개 전문 스킬 + 45개 헤드리스 도구**: Blender 5.2 LTS 및 5.3(네이티브 가우시안 스플랫 포함)의 모델링·UV·PBR·리깅·애니메이션·렌더링·게임 최적화·익스포트 전 과정을 에이전트가 단계별로 수행할 수 있도록 구조화했습니다.
- **실행(`ok`)과 합격(`pass`)을 분리한 검증 하네스**: `run_in_blender.py` 가 호출당 독립 프로세스, JSON 인자 스키마(`--help`), 종료 코드 `3`(`--require-pass` 실패)을 제공해 에이전트가 스스로 실패를 감지하고 고칠 수 있습니다.
- **재임포트 기반 애니메이션·에셋 QA**: `check_export` 가 Rest-Pose 검사에서 놓치는 스키닝 오류를 프레임별 정점 추적(`worst_frame`, `max_error_m`)으로 잡아내며, 라이브 브리지 사용 시 사용자 미저장 세션을 보호하는 안전 계약도 내장했습니다.
- **멀티 에이전트 생태계 호환**: Claude Code, Codex, Cursor, Gemini CLI, Copilot, OpenCode, Hermes Agent 전반을 지원하며 플러그인 또는 npm으로 필요한 스킬만 선택 설치할 수 있습니다.

## 결론

AI 에이전트로 3D 에셋을 만들 때 진짜 병목은 "스크립트를 한 번 생성하는 것"이 아니라 **"토폴로지·UV·프레이밍·스키닝·게임 엔진 임포트까지 깨지지 않았음을 자동으로 증명하는 것"** 입니다. `EL4CTEO/blender-skills` 는 Blender 작업 지식을 스킬로 나누고 45개의 헤드리스 검증 도구를 JSON 계약으로 묶어 이 문제를 정면으로 해결한 모범적인 도메인 하네스 사례입니다. Blender 5.2/5.3 환경에서 Claude Code나 Codex로 3D 파이프라인을 자동화하고 싶다면 `blender-core` 와 `blender-asset-qa` 부터 바로 붙여 테스트해 보시길 권합니다.
