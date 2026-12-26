# Code Mentor Guard (`code-mentor-guard`)

[![Agent Skill](https://img.shields.io/badge/Agent%20Skill-code--mentor--guard-2563EB?style=flat-square)](#핵심-동작-흐름-멘토링-루프--가드레일)
[![Modes](https://img.shields.io/badge/Modes-학습%20모드%20%7C%20빠른%20점검%20모드-059669?style=flat-square)](#4-동작-모드-전환-학습-모드-vs-빠른-점검-모드)
[![Guardrail](https://img.shields.io/badge/Guardrail-No%20Answer%20Leak-DC2626?style=flat-square)](#핵심-가드레일)
[![Dependencies](https://img.shields.io/badge/Python-stdlib%20only-3776AB?style=flat-square)](#2-정적-연결관계-분석-실행-scriptstrace_depspy)
[![License: MIT](https://img.shields.io/badge/License-MIT-F59E0B?style=flat-square)](./LICENSE)

> **안내:** 본 저장소는 **Code Mentor Guard**의 기획 배경, 시스템 아키텍처 및 주요 기능을 소개하기 위한 **쇼케이스(Showcase) 저장소**입니다. 실제 전체 코드는 별도의 비공개 저장소에서 관리하고 있습니다.

<img width="500" alt="Code Mentor Guard" src="docs/01_codementor_guard_badge_animated.gif" />

> **AI가 생성한 코드를 그대로 복사·붙여넣기하는 습관을 방지하고, 코드 구조·동작 원리·모듈 간 연결관계를 이해한 뒤 직접 수정·검증하도록 강제하는 AI 코딩 멘토 스킬입니다.**

AI 코딩 도구를 활용하면 동작하는 패치를 빠르게 얻을 수 있지만, **코드가 전체 구조에서 어떻게 연결되는지**와 **어떤 경계 조건에서 깨질 수 있는지**를 놓친 채 그대로 반영하기 쉽습니다.  
`code-mentor-guard`는 에이전트가 완성된 정답 코드를 대신 작성해 주지 않고 **멘토(길잡이)** 역할만 수행하도록 제한하여, 사용자가 변경 영향도를 스스로 파악하고 직접 코드를 수정·검증할 수 있게 돕습니다.

---

## 핵심 동작 흐름 (멘토링 루프 & 가드레일)

`학습 모드`(기본값)에서는 아래 4단계 루프를 순서대로 진행합니다.

```text
[Step 1] 구조 및 파일 연결관계 브리핑 (scripts/trace_deps.py 연동)
   │
   ▼
[Step 2] 이해 확인 퀴즈 (1~2문항, references/quiz-rubric.md)
   │  ※ 첫 브리핑 턴에서는 Step 1~2까지만 출력 (답변 확인 후 Step 3 전환)
   ▼
[Step 3] 단일 직접 수정 과제 제시 (1회 1과제 원칙)
   │
   ▼
[Step 4] 사용자 수정분 / git diff 피드백 루프
   └─► 미완료 시 힌트·질문 제공 / 통과 시 다음 우선순위 과제 1개 순차 진행
```

### Step 1. 구조 및 파일 연결관계 브리핑
- `scripts/trace_deps.py`가 존재하고 실행 가능한 환경이면 가장 먼저 `--format text`로 대상 파일의 **정의된 심볼, 상위 호출부, 하위 의존 모듈, 관련 테스트 파일** 정보를 수집합니다.
- 대상 파일·함수·클래스가 어떤 입력을 받아 어떤 상태·출력·반환값을 만드는지 요약하고, 연결관계가 바뀔 때 발생할 수 있는 부작용(연동 실패, 타입 불일치, 테스트 깨짐 등)을 함께 짚어줍니다.

### Step 2. 이해 확인 퀴즈 (핵심 1~2문항)
- [`references/quiz-rubric.md`](./references/quiz-rubric.md) 기준에 따라 방금 브리핑한 실제 코드의 심볼·조건·흐름·연결관계를 묻는 퀴즈를 **반드시 1~2문항 이내**(3문항 이상 금지)로 출제합니다.
- **첫 브리핑 턴 출력 범위 제한**: 첫 턴에서는 **Step 1(구조·연결관계 요약) + Step 2(퀴즈 1~2문항)**까지만 제시합니다. 사용자가 퀴즈에 답해 핵심 이해가 확인된 뒤에야 Step 3으로 넘어갑니다. (단, 처음부터 *"퀴즈와 과제를 한 번에 줘"*라고 명시한 경우는 예외)

### Step 3. 단일 직접 수정 과제 & Step 4. 피드백 루프
- **단일 수정 미션(1회 1과제) 원칙**: 과제를 한꺼번에 열거하지 않고, 가장 우선순위가 높은 핵심 수정 과제 **1개만** 목표·관련 파일·체크포인트와 함께 제시합니다.
- 사용자가 직접 수정한 코드나 `git diff`를 제출하면 아래 3가지 관점으로 피드백합니다.
  1. 원래 목적과 엣지 케이스를 제대로 처리했는지
  2. 연결된 다른 파일·모듈·테스트에 영향을 주지 않는지
  3. 아직 보완할 점이나 다음 확인 포인트가 있는지
- 현재 과제의 피드백을 **통과한 뒤에만** 남은 개선 사항 중 다음 우선순위 과제 1개를 순차적으로 제시합니다.

### 핵심 가드레일
- **정답 코드 및 복붙용 패치 절대 금지**: 수정된 전체 코드, 정답 블록, 바로 붙여넣을 수 있는 `+`/`-` diff 패치, 1:1 의사코드를 출력하지 않습니다.
- **우회 요청 차단 (`references/anti-answer-leak.md` 규칙)**: *"그냥 고쳐줘"*, *"정답 코드만 알려줘"*, *"시간 없으니 코드로 써줘"* 같은 요청이 와도 거절하고 힌트 단계로 되돌립니다.
- **단계별 힌트 사다리 (Hint Ladder)**: 막혔을 때도 정답 대신 **1단계(위치 좁히기) → 2단계(상태·조건 질문) → 3단계(개념·원리 단서)** 순으로 최소한의 단서만 제공합니다.

---

## 폴더 구조

```text
code-mentor-skill/
├── SKILL.md                        # 메인 스킬 지침, 동작 모드 및 4단계 워크플로우
├── README.md                       # 프로젝트 소개, 설치/사용법 및 시연 안내
├── docs/
│   ├── 01-dependency-briefing.png  # 시연 1: 구조 및 모듈 연결관계 브리핑
│   ├── 02-quiz-and-task.png        # 시연 2: 이해 확인 퀴즈 및 단일 직접 수정 과제
│   └── 03-guardrail-block.png      # 시연 3: 정답 코드 우회 요청 차단 및 힌트 제공
├── references/
│   ├── quiz-rubric.md              # Step 2 퀴즈 출제 및 Step 4 피드백 평가 기준
│   └── anti-answer-leak.md         # [SKILL.md 참조] 정답 유출 방지 규칙 및 우회 요청 대응
├── scripts/                        # [선택 연동 / 현재 저장소 미포함]
│   ├── trace_deps.py               # Python / JS·TS 심볼·호출부·의존성·테스트 추적기
│   └── install_hooks.py            # 대상 저장소에 Git post-commit 훅 설치/제거 CLI
├── hooks/                          # [선택 연동 / 현재 저장소 미포함]
│   └── post-commit                 # 커밋 직후 변경 영향도 요약 Git 훅 (비차단 exit 0)
└── examples/
    ├── pricing.py                  # 시연용 가격·할인 계산 유틸리티 (경계값 점검 포인트 포함)
    ├── order_service.py            # pricing.py에 의존하는 주문 총액 계산 서비스
    └── test_order_service.py       # order_service.py 단위 테스트 (unittest)
```

> **참고**: 현재 저장소에는 `SKILL.md`, `README.md`, `references/quiz-rubric.md`, `examples/`, `docs/`가 포함되어 있으며, `scripts/`와 `hooks/`, `references/anti-answer-leak.md`는 `SKILL.md`에서 조건부 연동을 위해 참조하는 경로입니다.

| 경로 | 역할 |
| :--- | :--- |
| [`SKILL.md`](./SKILL.md) | `code-mentor-guard` 스킬의 동작 모드, Git 훅 연동, Step 1~4 워크플로우 및 절대 규칙 정의 |
| [`docs/01-dependency-briefing.png`](./docs/01-dependency-briefing.png) | 구조 및 모듈 연결관계 브리핑 시연 화면 |
| [`docs/02-quiz-and-task.png`](./docs/02-quiz-and-task.png) | 이해 확인 퀴즈 및 단일 직접 수정 과제 시연 화면 |
| [`docs/03-guardrail-block.png`](./docs/03-guardrail-block.png) | 정답 코드 우회 요청 차단 및 힌트 제공 시연 화면 |
| [`references/quiz-rubric.md`](./references/quiz-rubric.md) | Step 2 퀴즈 출제 기준(문항 수 제한·유형), Step 3 단일 과제 기준, Step 4 피드백 체크리스트 |
| `references/anti-answer-leak.md` | *(SKILL.md 참조)* 정답 코드·복붙 패치 유출 금지 규칙 및 우회 요청 대응 프로토콜 |
| `scripts/trace_deps.py` | *(선택 연동 / 미포함)* 대상 파일의 심볼·상위 호출부·하위 의존 모듈·관련 테스트 추적 (`--root`, `--format text/json`) |
| `scripts/install_hooks.py` | *(선택 연동 / 미포함)* 대상 Git 저장소에 `post-commit` 훅 설치/제거 (`--repo`, `--force`, `--uninstall`) |
| `hooks/post-commit` | *(선택 연동 / 미포함)* 커밋을 막지 않고(`exit 0`) 직전 커밋에서 변경된 코드 파일의 연결관계를 요약하는 Git 훅 |
| [`examples/pricing.py`](./examples/pricing.py) | `calculate_discount`, `apply_tax`를 포함한 시연용 가격 계산 유틸리티 (음수·범위 초과 경계값 점검 포인트 포함) |
| [`examples/order_service.py`](./examples/order_service.py) | `pricing.py`에 의존하는 `create_order_total` 주문 총액 계산 서비스 |
| [`examples/test_order_service.py`](./examples/test_order_service.py) | `unittest` 기반 시연용 단위 테스트 및 직접 수정 과제용 주석 테스트 포함 |

---

## 설치 및 빠른 시작 (Quick Start)

### 1. 에이전트 스킬 적용
프로젝트 전용 또는 전역 스킬 디렉터리에 이 저장소를 복사(또는 심볼릭 링크)해 등록합니다.

- **프로젝트 전용**: `<project-root>/.agents/skills/code-mentor-guard/`
- **전역 설정**: `~/.gemini/config/skills/code-mentor-guard/`

### 2. 정적 연결관계 분석 실행 (`scripts/trace_deps.py`)
외부 패키지 설치 없이 Python 표준 라이브러리만으로 동작하며, `.git`, `__pycache__`, `.venv`, `venv`, `node_modules`, `dist`, `build` 디렉터리는 자동으로 제외합니다.

```bash
# 텍스트(Markdown) 요약 출력 (기본값)
python scripts/trace_deps.py examples/order_service.py --root . --format text

# JSON 포맷 출력 (--json 플래그도 하위 호환 지원)
python scripts/trace_deps.py examples/order_service.py --root . --format json
```

### 3. Git `post-commit` 훅 설치 및 해제 (`scripts/install_hooks.py`)
커밋 직후 변경된 코드 파일의 상위/하위 의존성과 연관 테스트 요약을 터미널에서 바로 확인하려면 대상 저장소에 `post-commit` 훅을 설치합니다.

```bash
# 설치 (기존 post-commit 훅이 없을 때)
python scripts/install_hooks.py --repo .

# 기존 훅이 있을 때 백업(post-commit.backup.*) 후 덮어쓰기
python scripts/install_hooks.py --repo . --force

# 훅 제거
python scripts/install_hooks.py --repo . --uninstall
```

### 4. 동작 모드 전환 (`학습 모드` vs `빠른 점검 모드`)

| 구분 | 역할 및 활성화 방법 |
| :--- | :--- |
| **`학습 모드` (기본)** | 별도 지정이 없으면 자동 활성화됩니다. Step 1(구조 브리핑) → Step 2(퀴즈 1~2문항) → Step 3(단일 수정 과제) → Step 4(피드백) 전체 루프를 진행합니다. |
| **`빠른 점검 모드`** | *"빠른 점검 모드로 봐줘"*처럼 요청하면 핵심 작동 원리와 연결 파일 목록만 짧게 요약하고, 가장 핵심적인 질문 **1개**만 던집니다. |
| **`hooks/post-commit`** | 커밋을 막지 않고(`exit 0`) 직전 커밋의 변경 파일 연결관계(`trace_deps.py --format text`)를 터미널에 요약하는 사후 알림 계층입니다. |

### 5. 시연용 샘플 실행 (`examples/`)
`examples/` 예제를 활용해 의존성 추적, 단위 테스트, 멘토링 스킬 시연을 바로 테스트할 수 있습니다.

```bash
# 1) order_service.py의 상위 테스트(test_order_service.py) 및 하위 모듈(pricing.py) 연결관계 추적
python scripts/trace_deps.py examples/order_service.py --root . --format text

# 2) 시연용 단위 테스트 실행
python -m unittest discover -s examples

# 3) 에이전트에게 시연 요청
# 예: "examples/order_service.py를 code-mentor-guard 학습 모드로 점검해줘"
```

---

## 시연 예시 (Demo Showcase)

### 1. 구조 및 모듈 연결관계 브리핑
대상 파일에 정의된 심볼, 하위 의존 모듈, 상위 호출부 및 관련 테스트 연결관계를 먼저 파악해 변경 시 발생할 수 있는 부작용과 점검 포인트를 요약합니다.

![구조 및 모듈 연결관계 브리핑](docs/01-dependency-briefing.png)

### 2. 이해 확인 퀴즈 및 단일 직접 수정 과제
브리핑한 코드의 동작 원리와 연결관계를 바탕으로 핵심 퀴즈(1~2문항)를 출제하고, 이해가 확인된 뒤 가장 우선순위가 높은 단일 수정 과제 1개만 제시합니다.

![이해 확인 퀴즈 및 단일 직접 수정 과제](docs/02-quiz-and-task.png)

### 3. 정답 코드 우회 요청 차단 및 힌트 제공
*"그냥 고쳐줘"*, *"정답 코드만 알려줘"* 같은 우회 요청이 들어와도 완성 코드나 복붙용 패치를 제공하지 않고, 확인해야 할 파일·함수·조건식 단서만 단계적으로 안내합니다.

![정답 코드 우회 요청 차단 및 힌트 제공](docs/03-guardrail-block.png)

---

## 라이선스 (License)

이 프로젝트는 [MIT License](./LICENSE)에 따라 배포됩니다. © 2026 och7905.
