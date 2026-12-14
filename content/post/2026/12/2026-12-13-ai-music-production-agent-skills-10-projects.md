---
title: "AI 음악 제작 에이전트 스킬 10선: 작곡·DAW 제어·DSP 믹싱부터 청취 평가 하네스까지"
date: 2026-12-13T09:15:00+09:00
draft: false
categories:
  - AI
tags:
  - agents
  - skills
  - mcp
description: "Claude Code와 Codex 등 AI 코딩 에이전트에 작곡법, 화성학, DAW 제어, DSP 믹싱, 오디오 청취 평가 능력을 부여하는 오픈소스 GitHub 프로젝트 10선과 멀티 에이전트 음악 제작 하네스 아키텍처를 분석합니다."
---

Suno나 Udio처럼 프롬프트 한 줄로 완성된 오디오 파형을 생성하는 블랙박스 방식과 달리, 최근에는 **Claude Code** 나 **OpenAI Codex** 같은 범용 AI 에이전트에 **스킬(Skill)** 과 **MCP(Model Context Protocol)** 를 결합해 음표(MIDI), 악기 편성, DAW 트랙, DSP 믹싱 파라미터를 코드처럼 직접 제어하고 수정하는 "**에이전트 기반 음악 제작 하네스**" 접근이 빠르게 주목받고 있습니다. Threads의 `@miniminim71` 님이 자신의 AI 음악 제작 하네스를 개발하며 참고하고 있다고 공유한 10개의 오픈소스 GitHub 프로젝트를 중심으로, 작곡·검증·DAW 자동화·믹싱·청취 평가까지 이어지는 전체 파이프라인과 각 프로젝트의 기술적 구조를 정리했습니다.

<!--more-->

## Sources

- **원본 Threads 공유 링크**: https://www.threads.com/share/GKnYsTDWG (정규화 URL: https://www.threads.com/@miniminim71/post/Dg2ppBwmK5y — 추출 방식: `agent-browser`, `insane-search` 타임아웃 및 `jina-reader` 첫 포스트 단독 수집 후 전체 스레드 답글 추출용 폴백)
- **GitHub 저장소 10선 (GitHub REST API 메타데이터 및 README 교차 검증, 2026-12-13 기준)**:
  1. [jtydhr88/music-composition-skills](https://github.com/jtydhr88/music-composition-skills)
  2. [SJY051/music-composition](https://github.com/SJY051/music-composition)
  3. [the0cp/beatflow-skill](https://github.com/the0cp/beatflow-skill)
  4. [kennethreitz/pytheory-skill](https://github.com/kennethreitz/pytheory-skill)
  5. [tomascabralh/prod-skills](https://github.com/tomascabralh/prod-skills)
  6. [glincker/ableton-skills](https://github.com/glincker/ableton-skills)
  7. [owoevan-dev/music-skill](https://github.com/owoevan-dev/music-skill)
  8. [T-Rzeznik/reaper-composer](https://github.com/T-Rzeznik/reaper-composer)
  9. [cseti007/music-studio-agent](https://github.com/cseti007/music-studio-agent)
  10. [sellemain/galdr](https://github.com/sellemain/galdr)

---

## AI 음악 제작 패러다임의 전환: 오디오 생성에서 에이전트 하네스로

기존 생성형 AI 음악 도구는 텍스트 프롬프트를 입력하면 곧바로 완성된 MP3/WAV 오디오를 출력하는 엔드투엔드(End-to-End) 오디오 생성 모델에 의존해 왔습니다. 이 방식은 빠른 프로토타이핑에는 유리하지만, "**3번째 마디의 베이스 음정만 반음 낮추고 킥과의 충돌을 피해 달라**"거나 "**브릿지 구간의 현악기 성부 진행(Voice-leading)만 수정해 달라**"는 식의 세밀한 편집이 구조적으로 어렵습니다.

원본 스레드 작성자(`@miniminim71`)는 이를 소프트웨어 개발의 바이브코딩(Vibe Coding)에 비유하며, 음표 하나하나를 수정할 수 있는 음악 제작 시스템을 **역할 분담형 멀티 에이전트 하네스** 로 설계할 수 있다고 설명합니다. 핵심은 AI 에이전트에게 다음 4가지 역할을 나누어 부여하고, 각 단계의 산출물을 텍스트 명세·파이썬 DSL·MIDI·DAW 프로젝트·DSP 스크립트·청취 분석 로그로 구조화하는 것입니다.

1. **작곡가 AI**: 멜로디, 코드 진행, 화성 구조를 설계
2. **편곡가 AI**: 악기 구성, 마디별 등장·퇴장, 곡의 전체 구조와 에너지 곡선을 결정
3. **엔지니어 AI**: DAW(Ableton Live, REAPER) 제어, 샘플러/신스 렌더링, DSP 믹싱·마스터링을 수행
4. **평가자 AI**: 생성된 MIDI와 렌더링된 오디오 신호를 분석해 구조적·음향적 문제를 찾고 수정을 요청

```mermaid
flowchart TD
    Brief["사용자 음악 요청 (장르·분위기·BPM)"] --> Composer["1. 작곡가 AI<br>멜로디·화성·코드 진행 설계"]
    Composer --> Arranger["2. 편곡가 AI<br>악기 편성·섹션 구조·에너지 곡선 설계"]
    Arranger --> Engineer["3. 엔지니어 AI<br>MIDI/DAW 제어·샘플 렌더링·DSP 믹싱"]
    Engineer --> Evaluator["4. 평가자 AI<br>MIDI 규칙 검증 및 오디오 신호 청취 분석"]
    Evaluator -->|"문제 발견: 수정 지시"| Composer
    Evaluator -->|"품질 기준 충족"| Output["최종 산출물<br>WAV · MIDI · 스템 · DAW 프로젝트"]
```

기존 블랙박스 오디오 생성 방식과 에이전트 스킬 기반 하네스 방식의 구조적 차이는 다음과 같습니다.

### 기존 방식: 엔드투엔드 오디오 생성 모델

```mermaid
flowchart LR
    P1["텍스트 프롬프트"] --> M1["블랙박스 오디오 생성 모델"]
    M1 --> A1["완성된 단일 오디오 파일"]
    A1 -.->|"세부 음표·믹스 수정 불가<br>전체 재생성 필요"| P1
```

### 새로운 방식: 스킬 + MCP 기반 에이전트 하네스

```mermaid
flowchart LR
    P2["음악 브리프"] --> S2["명세·코드·MIDI 생성<br>(Skills / Python DSL)"]
    S2 --> D2["DAW 제어·DSP 처리<br>(MCP / Pedalboard)"]
    D2 --> E2["결정론적 검증·청취 분석<br>(Diagnostics / Galdr)"]
    E2 -->|"특정 마디·트랙·파라미터만<br>정밀 수정"| S2
```

---

## 1단계: 작곡·화성학·구조 설계 스킬 (1~4번 프로젝트)

음악 제작 하네스의 첫 번째 축은 LLM이 막연한 형용사("좀 더 어두운 느낌", "후렴이 터지게")를 구체적인 음악 이론과 검증 가능한 데이터로 번역하도록 가르치는 **작곡·편곡 지식 및 코드 검증 스킬** 입니다.

### 1. music-composition-skills (`jtydhr88/music-composition-skills`)

- **개요**: Claude Code와 OpenAI Codex 모두에서 공용으로 동작하는 **29개 대중음악 작곡·편곡 전문 스킬** 모음(GitHub ★270, MIT 라이선스)입니다.
- **지식 기반**: 관현악법, 화성학, 형식론, 대위법, 믹싱, 스타일 실무에 관한 **음악 전문서적 50권** 과 **멀티트랙 음원 62곡의 편곡 측정 데이터** 를 증류해 스킬로 구조화했습니다.
- **핵심 메커니즘 (`ARR-SPEC`)**: 이 프로젝트는 오디오나 저작 곡을 직접 배포하지 않고 **ARR-SPEC(편곡 명세서)** 이라는 단일 구조화 문서를 산출합니다. 명세서에는 조성(Key), 템포, 마디 단위의 정확한 섹션 맵, 코드 기호와 로마 숫자 분석, 악기별 진입·퇴장 시점, 에너지 곡선, 보컬 표현 방식, 믹스 의도가 담깁니다.
- **설계 철학 ("One artifact, four uses")**: 작성된 ARR-SPEC 문서는 ① 작업자 간 핸드오프, ② 통제된 A/B 비교, ③ Suno 프롬프트·YuE2 스코어·음악 소프트웨어용 노트 파일로의 컴파일 소스, ④ 결과물 검수 기준선이라는 4가지 역할을 동시에 수행합니다.
- **트레이드오프**: README에서 명시하듯 "시간을 품질과 교환(trade time for quality)"하는 구조입니다. 에이전트가 기준을 읽고 명세를 채우고 체크리스트를 통과하는 전 과정을 거치기 때문에 한 곡의 전문적인 명세를 뽑는 데 20분 이상 소요될 수 있습니다.

### 2. music-composition (`SJY051/music-composition`)

- **개요**: **24개 이상의 장르별 작곡 지식** 을 모듈화해 제공하는 오픈 Agent Skills 표준(`SKILL.md` + YAML frontmatter) 기반 스킬(GitHub ★115, 문서 CC BY 4.0 / 코드 MIT)입니다.
- **핵심 역할**: "후렴에 임팩트를 더해줘", "다크한 K-pop 브릿지를 만들어줘", "재즈풍으로 리하모니제이션하되 너무 빽빽하지 않게 해줘" 같은 모호한 창작 요청을 구체적인 코드 진행, 멜로디 윤곽(melody shapes), 그루브, 곡 형식, 편곡 기법, 진단 피드백으로 변환합니다.
- **설치 및 호환성**: Node.js 기반 `skills` CLI로 간편하게 설치할 수 있으며, Claude Code·Claude Agent SDK·OpenAI 스킬 호환 하네스 전반에서 동작합니다.

```bash
npx skills add SJY051/music-composition
```

### 3. beatflow-skill (`the0cp/beatflow-skill`)

- **개요**: Python DSL로 곡을 작성하고 하드 규칙을 코드로 검증한 뒤 **결정론적(Deterministic) 멀티트랙 Standard MIDI** 를 렌더링하는 스킬(GitHub ★28, Python 3.10+, GPL-3.0)입니다.
- **경량 런타임**: 무거운 `music21` 의존성 없이 `Pydantic` 과 `Mido` 만으로 동작합니다.
- **핵심 메커니즘**: 타이밍, 악기 역할, 프레이즈, 편곡, 성부(voices), 테마를 숨겨진 모델 상태가 아닌 명시적인 파이썬 데이터로 관리합니다. 렌더러와 분석기가 동일한 실현 스코어(`RealizedScore`)를 소비하며, 길이(duration), 프레이즈, 도달점(arrivals), 침묵(silence), 역할 간 상호작용, 대위법 등의 명시적 계약을 코드로 검증합니다.

```mermaid
flowchart TD
    A["음악 브리프"] --> B["에이전트가 Python build() 스크립트 작성"]
    B --> C["Composition 1.2 데이터 모델"]
    C --> D["하드 계약 검증<br>(길이·프레이즈·역할 상호작용·대위법)"]
    D -->|"위반 발견"| B
    D -->|"검증 통과"| E["RealizedScore<br>(정확한 음표 + 소스 식별자)"]
    E --> F["선언된 의도 기반 권고 점검"]
    F --> G["결정론적 Standard MIDI 출력"]
```

### 4. pytheory-skill (`kennethreitz/pytheory-skill`)

- **개요**: Python 화성학 라이브러리 **PyTheory** 를 Claude Code에서 대화형으로 사용할 수 있게 패키징한 공식 플러그인 마켓플레이스(GitHub ★5, MIT)입니다.
- **핵심 기능**: 별도의 DAW나 샘플, VST 플러그인 없이 순수 Python만으로 코드 진행, 음계, 화음 구성, 보이스 리딩을 계산하고 **MIDI, WAV, 악보(Lead sheet)** 까지 바로 내보냅니다.
- **구성**: 단일 플러그인(`composing-with-pytheory@pytheory`) 안에 6개의 세부 스킬이 포함되어 있으며, 전체 편곡(`composing-with-pytheory`)뿐만 아니라 약 20종 현악기의 프렛보드 운지법·코드 셰이프·변칙 튜닝(DADGAD 등)을 다루는 기타 스킬(`playing-guitar-with-pytheory`)까지 지원합니다.

```bash
# Claude Code 플러그인 등록 및 설치
/plugin marketplace add kennethreitz/pytheory-skill
/plugin install composing-with-pytheory@pytheory

# PyTheory 런타임 설치
uv pip install pytheory
```

---

## 2단계: 리듬·그루브·DAW 연동 및 로컬 렌더링 스킬 (5~8번 프로젝트)

작곡과 화성 설계가 끝났다면 실제 악기 연주감(그루브·휴머나이즈)을 입히고, Ableton Live나 REAPER 같은 상용·전문 DAW 또는 로컬 샘플러 엔진으로 음원을 구현할 차례입니다. 5~8번 프로젝트는 "**MCP는 손이고, 스킬은 장인정신(craft)**"이라는 역할 분리를 명확히 보여줍니다.

### 5. prod-skills (`tomascabralh/prod-skills`)

- **개요**: Ableton MCP 서버가 연결된 LLM 에이전트를 일렉트로닉 뮤직 공동 프로듀서로 전환해 주는 스킬 팩(MIT)입니다.
- **핵심 설계 원칙 4가지**:
  1. **장르 중립적 크래프트와 데이터 분리("Craft once, genres as data")**: 그루브, 리듬, 편곡, 셀프 리뷰 로직은 장르와 무관하게 한 번만 작성하고, 개별 장르는 BPM·그리드 아키타입·스윙 비율·베이스 스타일·에너지 곡선을 담은 약 50줄짜리 파라미터 팩으로 정의합니다.
  2. **형용사 대신 수치("Numbers, not adjectives")**: "킥을 일정하게 만들어" 대신 "**벨로시티 100~112, 편차 8 이하, 온그리드**", "**고스트 노트는 메인 히트의 40~50% 강도**", "**스윙은 8분음표 쌍의 두 번째 16분음표만 이동**", "**베이스는 다음 킥 0.05박자 전에 종료**"처럼 Roger Linn과 마이크로타이밍 연구, Sound On Sound 등에서 근거를 가져온 정량 수치를 지시합니다.
  3. **에이전트의 청각 부재 자각("The agent knows it is deaf")**: 에이전트가 "완료"라고 답하기 전에 자신이 작성한 MIDI를 다시 읽어 벨로시티 편차, 킥/베이스 충돌, 프레이즈 경계 이벤트를 스스로 감사(audit)한 뒤, "마음에 드시나요?" 대신 구체적인 타깃 질문 3가지를 사용자에게 던집니다.
  4. **자가 평가 체계**: 모든 스킬에 검증 가능한 단언(assertion)이 포함된 테스트 프롬프트(`tests/prompts.md`)를 제공해 스킬 버전을 정량 관리합니다.

### 6. ableton-skills (`glincker/ableton-skills`)

- **개요**: Ableton Live 11+ 프로듀서를 위한 **12개 전문 스킬과 4개 슬래시 커맨드** 모음(GitHub ★60, MIT)입니다. Claude Code, Cursor, Codex, Gemini CLI를 모두 지원합니다.
- **MCP 연동 구조**: `uisato/ableton-mcp-extended` 나 `ahujasid/ableton-mcp` 같은 오픈소스 Ableton MCP 서버와 함께 사용합니다. MCP 서버가 Live와 통신하는 배관(plumbing)을 제공한다면, `ableton-skills` 는 "패드(Pad)의 먹먹함을 제거하기 위해 100 Hz 하이패스 필터를 걸어라", "현악기 앙상블의 보이스 리딩을 정리하라" 같은 실제 프로듀서의 판단 기준을 주입합니다.
- **지원 영역**: 신시사이저 음색 설계, 보컬 프로세싱, 드럼 제작, 믹싱 문제 진단까지 Ableton 워크플로 전반을 커버합니다.

### 7. music-skill (`owoevan-dev/music-skill`)

- **개요**: 10개 프로젝트 중 가장 높은 관심도(GitHub ★351, Python 3.10+, MIT)를 기록 중인 로컬 완결형 음악 제작 에이전트 스킬입니다. 슬로건은 "**Don't generate it. Compose it.**" 입니다.
- **핵심 특징**: Suno 같은 오디오 생성 모델을 전혀 사용하지 않고, 에이전트가 모든 음표를 직접 작곡·검수한 뒤 **무료 CC0 샘플 악기와 신시사이저(FluidSynth/SoundFont 등)** 로 연주·렌더링·믹싱·마스터링까지 한 번에 수행합니다.
- **산출물과 활용성**: 최종 마스터 WAV뿐만 아니라 MIDI 파일, 악기별 분리 스템(Stems), 편집 가능한 프로젝트 파일 전체를 출력합니다. 특정 음표가 마음에 들지 않으면 그 음표만 고쳐 다시 렌더링할 수 있으며, 게임용 루프 BGM이나 오케스트라·칩튠(Chiptune) 제작에 특히 강점을 보입니다.

### 8. reaper-composer (`T-Rzeznik/reaper-composer`)

- **개요**: 자연어 한 줄(예: `/reaper-composer:compose deep house, late-night rooftop vibe, ~124 BPM`)로 **REAPER DAW** 내부에 완성된 곡 프로젝트를 생성하는 Claude Code 플러그인(Python)입니다.
- **두뇌와 손의 분리**: 약 55개의 REAPER 제어 도구를 노출하는 동반 MCP 서버 **[reaper-mcp](https://github.com/t-rzeznik/reaper-mcp)** 가 "손"을 담당하고, `reaper-composer` 가 음악 지식과 에이전트 오케스트레이션을 담당하는 "두뇌" 역할을 합니다.
- **단계별 멀티 에이전트 오케스트레이션**: 사용자가 스킬을 직접 고를 필요 없이 각 단계에 필요한 지식이 자동으로 로드됩니다.

```mermaid
sequenceDiagram
    actor User as 사용자
    participant Disc as 0. Discovery
    participant Arr as 1. Arranger
    participant VST as 2. VST Setup
    participant Comp as 3. Composer
    participant DAW as REAPER (reaper-mcp ~55 tools)

    User->>Disc: /reaper-composer:compose [장르·분위기]
    Disc->>Arr: 구체화된 크리에이티브 브리프 전달
    Arr->>User: 섹션별 구조·조성·템포·악기 편성안 승인 요청
    User-->>Arr: 승인
    Arr->>VST: 편곡 계획 전달
    VST->>DAW: 트랙 생성·명명, 신스/FX 로드, 라우팅 설정
    VST->>Comp: 세션 준비 완료
    Comp->>DAW: 섹션별 MIDI 작성·FX·오토메이션 기록
    DAW-->>User: 편집 가능한 REAPER 프로젝트 및 오디션 결과 제공
```

---

## 3단계: 믹싱·마스터링 DSP와 AI 청취·평가 피드백 루프 (9~10번 프로젝트)

MIDI와 악기 트랙이 오디오 스템으로 렌더링된 이후에는 실제 디지털 신호 처리(DSP)를 통한 믹싱·마스터링과, "**귀가 없는 LLM이 자신이 만든 음원을 어떻게 객관적으로 평가하고 고칠 것인가**"라는 난제를 풀어야 합니다. 9번과 10번 프로젝트가 바로 이 마지막 퍼즐을 채웁니다.

### 9. music-studio-agent (`cseti007/music-studio-agent`)

- **개요**: LLM 에이전트와 Python DSP CLI 도구를 결합한 멀티트랙 믹싱·마스터링 파이프라인(GitHub ★6, Python 3.11+, MIT)입니다. Claude Code(`CLAUDE.md` 자동 로드)뿐만 아니라 ChatGPT, Gemini, Ollama 로컬 모델 등 어떤 LLM과도 연동할 수 있습니다(`AGENTS.md` 진입점 제공).
- **DSP 기술 스택**: Spotify의 `pedalboard>=0.9.25` (트루 피크 브릭월 리미터 포함), `librosa`, `pyloudnorm` 을 기반으로 EQ, 컴프레션, 게이팅, 리버브, 새추레이션, 딜레이, 트랜지언트 셰이핑, 앰프 시뮬레이션을 수행합니다. 선택적으로 피치 보정용 `psola`, Pro Tools `.ptx` 파싱용 `ptftool`, 코덱 검증용 `ffmpeg` 도 연동할 수 있습니다.
- **인간 중심 거버넌스(Human-in-the-Loop)**: 에이전트가 제안하고 사용자가 승인하는 구조를 강제합니다. 특히 모든 렌더링 오디오는 초안(draft)으로 취급하며, `prepare_audition.py` 로 음량을 맞춘(matched loudness) 비교 구간을 생성하고, `review_delivery.py` 를 통해 인간의 실제 청취 승인이 기록되었는지 확인하기 전에는 납품 완료로 처리하지 않습니다. "헬스 체크나 스타일 점수는 결코 음악적 품질을 보증하지 않는다"는 원칙을 시스템에 내장한 점이 돋보입니다.

### 10. Galdr (`sellemain/galdr`)

- **개요**: 원본 스레드에서 작성자가 "**개인적으로 상당히 흥미로운 프로젝트**"로 꼽은 **AI 음악 지각(Perception) 프레임워크**(GitHub ★8, Python, MIT)입니다. 핵심 슬로건은 "**Deterministic listening tools for AI agents. Audio in, listener-state traces out.**" 입니다.
- **왜 중요한가**: 텍스트 기반 LLM은 오디오 파형을 직접 들을 수 없기 때문에 자신이 만든 곡의 에너지가 언제 처지는지, 반복 패턴이 언제 깨지는지, 배음 구조가 어떻게 변하는지 알지 못합니다. **Galdr** 는 오디오에 결정론적 신호 분석을 먼저 수행해 기본 **0.5초(half-second hop)** 간격의 시간축 스트림으로 변환하고, LLM이 읽고 추론할 수 있는 구조화된 청취 증거로 패키징합니다.
- **추출하는 신호 기반 지표**:
  - **청취 상태 스트림(Listener-state streams)**: 주의력(attention), 음압 변화(heard-pressure motion), 표면 밸런스(surface balance/evidence), 화성(harmony), 멜로디(melody), 움직임(motion)의 시계열 프록시 지표
  - **구조적 이벤트**: 패턴 단절(pattern breaks), 침묵 및 재진입(silence/re-entry) 후보, 압력 변화 지점, 트랙 단위 템포 안정성(pulse stability), 분리된 화성·멜로디·배음(overtone) 특성
  - **에이전트용 프롬프트 패킷(ARC prompt)**: Codex, Claude Code, Cursor 같은 셸 실행 가능 에이전트가 즉시 분석 결과를 읽고 근거 기반으로 비평·수정할 수 있도록 조합된 프롬프트 패킷을 생성합니다.

```mermaid
flowchart TD
    Stem["멀티트랙 오디오 스템"] --> DSP["music-studio-agent<br>(pedalboard · librosa · pyloudnorm)"]
    DSP --> Draft["초안 믹스/마스터 오디오"]
    Draft --> Galdr["Galdr 신호 분석 엔진<br>(기본 0.5초 홉 시계열 스트림)"]
    Galdr --> Packet["ARC 프롬프트 패킷<br>(패턴 단절·배음·화성·압력 변화·침묵 재진입)"]
    Packet --> Eval["평가자 AI<br>문제 진단 및 DSP/편곡 수정안 도출"]
    Eval -->|"파라미터·음표 수정"| DSP
    Draft --> Audition["prepare_audition.py<br>(동일 음량 A/B 비교 구간 생성)"]
    Audition --> Human["사용자 청취 승인<br>(review_delivery.py 게이트)"]
```

---

## 10개 프로젝트 한눈에 비교하기

| 번호 | 프로젝트 | 핵심 역할 | 주요 메커니즘 / 스택 | DAW·MCP 연동 | 라이선스 (★) |
|---|---|---|---|---|---|
| 1 | `jtydhr88/music-composition-skills` | 작곡·편곡 명세 | 전문서적 50권·62곡 분석 기반 29개 스킬, `ARR-SPEC` 산출 | 독립형 (Suno/YuE2/노트 컴파일) | MIT (★270) |
| 2 | `SJY051/music-composition` | 장르별 작곡 지식 | 24+ 장르 모듈형 `SKILL.md`, `npx skills add` | 독립형 (범용 Agent Skills) | CC BY 4.0 / MIT (★115) |
| 3 | `the0cp/beatflow-skill` | 코드 기반 작곡·검증 | Python DSL(`Pydantic`+`Mido`), 하드 계약 검증, 결정론적 MIDI | 독립형 (Standard MIDI 출력) | GPL-3.0 (★28) |
| 4 | `kennethreitz/pytheory-skill` | 화성학·악보·MIDI | PyTheory 기반 6개 스킬, 현악기 운지·화성 계산·WAV/악보 출력 | 독립형 (Claude Code 플러그인) | MIT (★5) |
| 5 | `tomascabralh/prod-skills` | 리듬·그루브·MIDI 감사 | 장르 파라미터 팩, 정량 수치 규칙, 킥/베이스 충돌 자가 감사 | Ableton MCP 연동 | MIT (★0) |
| 6 | `glincker/ableton-skills` | Ableton 프로덕션 | 12개 전문 스킬 + 4개 슬래시 커맨드 (신스·보컬·드럼·믹싱) | Ableton MCP 연동 | MIT (★60) |
| 7 | `owoevan-dev/music-skill` | 로컬 완결형 작곡·렌더 | 오디오 모델 없이 CC0 샘플러·신스(FluidSynth)로 WAV/MIDI/스템 생성 | 독립형 (로컬 파이프라인) | MIT (★351) |
| 8 | `T-Rzeznik/reaper-composer` | REAPER 멀티에이전트 | Arranger·VST Setup·Composer 역할 분담 오케스트레이션 | `reaper-mcp` (~55개 도구) | 미지정 (★0) |
| 9 | `cseti007/music-studio-agent` | DSP 믹싱·마스터링 | `pedalboard`·`librosa`·`pyloudnorm` CLI + 인간 청취 승인 게이트 | 독립형 (선택적 `.ptx`/`ffmpeg`) | MIT (★6) |
| 10 | `sellemain/galdr` | AI 오디오 청취·평가 | 0.5초 홉 시계열 지각 스트림(화성·배음·패턴) + ARC 프롬프트 패킷 | 독립형 (모든 셸 에이전트) | MIT (★8) |

---

## 핵심 요약

- **편집 가능한 AI 음악 제작으로의 이동**: Suno 같은 블랙박스 오디오 생성 모델과 달리, 스킬과 MCP를 조합하면 음표·트랙·악기·DSP 파라미터 단위로 수정하고 재현할 수 있는 음악 제작 하네스를 구축할 수 있습니다.
- **지식(Skills)과 실행(MCP/DSP)의 명확한 분리**: `music-composition-skills`, `SJY051/music-composition`, `prod-skills`, `ableton-skills` 는 LLM에게 음악 이론과 프로듀서의 정량 기준을 주입하고, `ableton-mcp`, `reaper-mcp`, `music-skill`, `music-studio-agent` 는 실제 MIDI·DAW·오디오 신호 처리를 실행합니다.
- **검증과 청취 피드백 루프가 품질을 결정**: LLM은 본질적으로 오디오를 직접 듣지 못하기 때문에, `beatflow-skill` 의 코드 기반 MIDI 구조 검증, `prod-skills` 의 리듬 충돌 자가 감사, `Galdr` 의 결정론적 오디오 지각 스트림, 그리고 `music-studio-agent` 의 동일 음량 A/B 인간 청취 승인 게이트가 완성도를 가르는 핵심 장치로 작동합니다.
- **실전 적용 조합 추천**:
  - DAW 없이 가볍게 시작하려면: `SJY051/music-composition` + `owoevan-dev/music-skill` (또는 `beatflow-skill` / `pytheory-skill`)
  - Ableton Live 기반 프로덕션 자동화라면: `ableton-mcp-extended` + `glincker/ableton-skills` + `tomascabralh/prod-skills`
  - REAPER 기반 풀 송 생성 및 믹싱·자체 평가 하네스를 구축한다면: `T-Rzeznik/reaper-composer` + `cseti007/music-studio-agent` + `sellemain/galdr`

## 결론

AI 음악 제작 생태계는 이제 "프롬프트로 운 좋게 좋은 음원 하나를 뽑는 단계"를 넘어, 소프트웨어 엔지니어링의 설계 명세(`ARR-SPEC`), 정적 분석(`BeatFlow`), 자동화 툴링(`MCP`), 단위 테스트(`prod-skills`), 관측성(`Galdr`) 개념을 음악 프로덕션에 그대로 이식하는 단계로 진화하고 있습니다. Claude Code나 Codex로 나만의 음악 제작 하네스를 실험해 보고 싶다면, 먼저 가벼운 로컬 파이프라인(`music-skill` 이나 `pytheory-skill`)으로 음표 단위 제어를 경험한 뒤 DAW MCP와 `Galdr` 기반 평가 루프를 단계적으로 붙여 나가는 접근이 가장 실용적입니다.
