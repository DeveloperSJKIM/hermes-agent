# Hermes Agent에 기여하기 (Contributing to Hermes Agent)

Hermes Agent에 기여해 주셔서 감사합니다! 이 가이드는 개발 환경 설정, 아키텍처 이해, 무엇을 만들지 결정하기, 그리고 PR을 머지하기까지 필요한 모든 것을 다룹니다.

---

## 기여 우선순위 (Contribution Priorities)

다음 순서로 기여를 가치 있게 평가합니다:

1. **버그 수정(Bug fixes)** — 크래시(crash), 잘못된 동작, 데이터 손실. 항상 최상위 우선순위.
2. **크로스 플랫폼 호환성** — macOS, 다양한 Linux 배포판, Windows의 WSL2. Hermes가 어디서나 동작하길 원합니다.
3. **보안 강화(Security hardening)** — shell injection, prompt injection, path traversal, 권한 상승(privilege escalation). [Security](#security-considerations) 참고.
4. **성능 및 견고성(Performance and robustness)** — retry 로직, 에러 핸들링, graceful degradation.
5. **새 스킬(New skills)** — 단, 광범위하게 유용한 것만. [Skill인가 Tool인가?](#should-it-be-a-skill-or-a-tool) 참고
6. **새 도구(New tools)** — 거의 필요 없음. 대부분의 능력은 스킬이어야 합니다. 아래 참고.
7. **문서(Documentation)** — 수정, 명확화, 새 예제.

---

## Skill인가 Tool인가? (Should it be a Skill or a Tool?)

신규 기여자에게 가장 흔한 질문입니다. 답은 거의 항상 **skill**입니다.

### Skill로 만들어야 할 때:

- 능력이 instruction + shell 명령 + 기존 도구로 표현 가능
- `terminal`이나 `web_extract`로 에이전트가 호출할 수 있는 외부 CLI 또는 API를 wrap하는 것
- 에이전트에 baked-in된 커스텀 Python 통합이나 API 키 관리가 필요하지 않음
- 예: arXiv 검색, git 워크플로우, Docker 관리, PDF 처리, CLI 도구를 통한 이메일

### Tool로 만들어야 할 때:

- 에이전트 하니스(harness)가 관리하는 API 키, auth flow, 또는 다중 컴포넌트 설정과 함께 end-to-end 통합이 필요
- 매번 정확하게 실행되어야 하는 커스텀 처리 로직이 필요(LLM 해석에 의한 "best effort"가 아님)
- 터미널을 통과할 수 없는 binary 데이터, 스트리밍, 또는 실시간 이벤트를 다룸
- 예: 브라우저 자동화 (Browserbase 세션 관리), TTS (오디오 인코딩 + 플랫폼 전송), vision 분석 (base64 이미지 처리)

### 그 Skill을 번들해야 할까?

번들된 스킬(`skills/` 안)은 모든 Hermes 설치와 함께 출시됩니다. **대부분의 사용자에게 광범위하게 유용**해야 합니다:

- 문서 처리, 웹 리서치, 일반적인 개발 워크플로우, 시스템 관리
- 다양한 사람들이 정기적으로 사용

스킬이 official하고 유용하지만 보편적으로 필요하지 않다면(예: 유료 서비스 통합, 무거운 의존성), **`optional-skills/`**에 넣으세요 — repo와 함께 출시되지만 기본적으로는 활성화되지 않습니다. 사용자는 `hermes skills browse`("official"로 라벨링됨)로 발견하고 `hermes skills install`로 설치할 수 있습니다 (third-party 경고 없음, builtin 신뢰).

스킬이 특화된 것이거나 커뮤니티 기여, 니치한 것이라면, **Skills Hub**가 더 적합합니다 — 스킬 레지스트리에 업로드하고 [Nous Research Discord](https://discord.gg/NousResearch)에서 공유. 사용자는 `hermes skills install`로 설치할 수 있습니다.

---

## 개발 환경 설정 (Development Setup)

### 사전 요구사항 (Prerequisites)

| 요구사항 | 비고 |
|-------------|-------|
| **Git** | `--recurse-submodules` 지원 + `git-lfs` extension 설치 |
| **Python 3.11+** | 없으면 uv가 설치 |
| **uv** | 빠른 Python 패키지 매니저 ([설치](https://docs.astral.sh/uv/)) |
| **Node.js 20+** | 선택 — 브라우저 도구 및 WhatsApp 브릿지에 필요 (root `package.json` engines와 일치) |

### Clone 및 설치

```bash
git clone --recurse-submodules https://github.com/NousResearch/hermes-agent.git
cd hermes-agent

# Python 3.11로 venv 생성
uv venv venv --python 3.11
export VIRTUAL_ENV="$(pwd)/venv"

# 모든 extras로 설치 (messaging, cron, CLI 메뉴, 개발 도구)
uv pip install -e ".[all,dev]"

# 선택: RL 학습 서브모듈
# git submodule update --init tinker-atropos && uv pip install -e "./tinker-atropos"

# 선택: 브라우저 도구
npm install
```

### 개발용 설정

```bash
mkdir -p ~/.hermes/{cron,sessions,logs,memories,skills}
cp cli-config.yaml.example ~/.hermes/config.yaml
touch ~/.hermes/.env

# 최소한 LLM provider 키 추가:
echo "OPENROUTER_API_KEY=***" >> ~/.hermes/.env
```

### 실행

```bash
# 글로벌 접근을 위한 symlink
mkdir -p ~/.local/bin
ln -sf "$(pwd)/venv/bin/hermes" ~/.local/bin/hermes

# 검증
hermes doctor
hermes chat -q "Hello"
```

### 테스트 실행

```bash
pytest tests/ -v
```

---

## 프로젝트 구조 (Project Structure)

```
hermes-agent/
├── run_agent.py              # AIAgent 클래스 — 핵심 대화 루프, 도구 디스패치, 세션 영속화
├── cli.py                    # HermesCLI 클래스 — 인터랙티브 TUI, prompt_toolkit 통합
├── model_tools.py            # 도구 오케스트레이션 (tools/registry.py 위의 얇은 레이어)
├── toolsets.py               # 도구 그룹화 및 preset (hermes-cli, hermes-telegram 등)
├── hermes_state.py           # FTS5 풀텍스트 검색을 가진 SQLite 세션 데이터베이스, 세션 제목
├── batch_runner.py           # 트래젝토리 생성을 위한 병렬 배치 처리
│
├── agent/                    # 에이전트 내부 (추출된 모듈들)
│   ├── prompt_builder.py         # 시스템 프롬프트 조립 (identity, skills, context files, memory)
│   ├── context_compressor.py     # context 한도 접근 시 자동 요약(summarization)
│   ├── auxiliary_client.py       # 보조 OpenAI 클라이언트 해석 (요약, vision)
│   ├── display.py                # KawaiiSpinner, 도구 진행 상황 포매팅
│   ├── model_metadata.py         # 모델 context length, 토큰 추정
│   └── trajectory.py             # 트래젝토리 저장 헬퍼
│
├── hermes_cli/               # CLI 명령 구현
│   ├── main.py                   # 진입점, 인자 파싱, 명령 디스패치
│   ├── config.py                 # config 관리, 마이그레이션, env 변수 정의
│   ├── setup.py                  # 인터랙티브 setup wizard
│   ├── auth.py                   # Provider 해석, OAuth, Nous Portal
│   ├── models.py                 # OpenRouter 모델 선택 리스트
│   ├── banner.py                 # 환영 banner, ASCII art
│   ├── commands.py               # 중앙 슬래시 명령 레지스트리(CommandDef), 자동완성, 게이트웨이 헬퍼
│   ├── callbacks.py              # 인터랙티브 콜백 (clarify, sudo, approval)
│   ├── doctor.py                 # 진단(diagnostics)
│   ├── skills_hub.py             # Skills Hub CLI + /skills 슬래시 명령
│   └── skin_engine.py            # Skin/theme 엔진 — 데이터 기반 CLI 비주얼 커스터마이징
│
├── tools/                    # 도구 구현체 (자가 등록)
│   ├── registry.py               # 중앙 도구 레지스트리 (schema, handler, dispatch)
│   ├── approval.py               # 위험 명령 감지 + 세션별 승인
│   ├── terminal_tool.py          # 터미널 오케스트레이션 (sudo, env 라이프사이클, 백엔드)
│   ├── file_operations.py        # read_file, write_file, search, patch 등
│   ├── web_tools.py              # web_search, web_extract (Parallel/Firecrawl + Gemini 요약)
│   ├── vision_tools.py           # 멀티모달 모델을 통한 이미지 분석
│   ├── delegate_tool.py          # 서브에이전트 spawn 및 병렬 작업 실행
│   ├── code_execution_tool.py    # RPC 도구 접근을 가진 샌드박스 Python
│   ├── session_search_tool.py    # FTS5 + 요약으로 과거 대화 검색
│   ├── cronjob_tools.py          # 스케줄링된 작업 관리
│   ├── skill_tools.py            # 스킬 검색, 로드, 관리
│   └── environments/             # 터미널 실행 백엔드
│       ├── base.py                   # BaseEnvironment ABC
│       ├── local.py, docker.py, ssh.py, singularity.py, modal.py, daytona.py
│
├── gateway/                  # 메시징 게이트웨이
│   ├── run.py                    # GatewayRunner — 플랫폼 라이프사이클, 메시지 라우팅, cron
│   ├── config.py                 # 플랫폼 설정 해석
│   ├── session.py                # 세션 저장, context 프롬프트, 리셋 정책
│   └── platforms/                # 플랫폼 어댑터
│       ├── telegram.py, discord_adapter.py, slack.py, whatsapp.py
│
├── scripts/                  # 인스톨러 및 브릿지 스크립트
│   ├── install.sh                # Linux/macOS 인스톨러
│   ├── install.ps1               # Windows PowerShell 인스톨러
│   └── whatsapp-bridge/          # Node.js WhatsApp 브릿지 (Baileys)
│
├── skills/                   # 번들된 스킬 (설치 시 ~/.hermes/skills/로 복사됨)
├── optional-skills/          # 공식 옵션 스킬 (hub로 발견 가능, 기본 비활성)
├── environments/             # RL 학습 환경 (Atropos 통합)
├── tests/                    # 테스트 스위트
├── website/                  # 문서 사이트 (hermes-agent.nousresearch.com)
│
├── cli-config.yaml.example   # 예제 설정 (~/.hermes/config.yaml로 복사됨)
└── AGENTS.md                 # AI 코딩 어시스턴트용 개발 가이드
```

### 사용자 설정 (`~/.hermes/`에 저장)

| 경로 | 용도 |
|------|---------|
| `~/.hermes/config.yaml` | 설정 (model, terminal, toolsets, compression 등) |
| `~/.hermes/.env` | API 키 및 시크릿 |
| `~/.hermes/auth.json` | OAuth 자격 증명 (Nous Portal) |
| `~/.hermes/skills/` | 모든 활성 스킬 (번들 + hub 설치 + 에이전트 생성) |
| `~/.hermes/memories/` | 영구 메모리 (MEMORY.md, USER.md) |
| `~/.hermes/state.db` | SQLite 세션 데이터베이스 |
| `~/.hermes/sessions/` | JSON 세션 로그 |
| `~/.hermes/cron/` | 스케줄링된 작업 데이터 |
| `~/.hermes/whatsapp/session/` | WhatsApp 브릿지 자격 증명 |

---

## 아키텍처 개요 (Architecture Overview)

### 핵심 루프 (Core Loop)

```
사용자 메시지 → AIAgent._run_agent_loop()
  ├── 시스템 프롬프트 빌드 (prompt_builder.py)
  ├── API kwargs 빌드 (model, messages, tools, reasoning config)
  ├── LLM 호출 (OpenAI 호환 API)
  ├── 응답에 tool_calls가 있으면:
  │     ├── 레지스트리 디스패치를 통해 각 도구 실행
  │     ├── 도구 결과를 대화에 추가
  │     └── 다시 LLM 호출로 루프
  ├── 텍스트 응답이면:
  │     ├── 세션을 DB에 영속화
  │     └── final_response 반환
  └── 토큰 한도 접근 시 context 압축
```

### 주요 디자인 패턴 (Key Design Patterns)

- **자가 등록(Self-registering) 도구**: 각 도구 파일이 import 시 `registry.register()`를 호출. `model_tools.py`가 모든 도구 모듈을 import해서 발견을 트리거.
- **Toolset 그룹화**: 도구는 toolset(`web`, `terminal`, `file`, `browser` 등)으로 그룹화되며, 플랫폼별로 활성/비활성화 가능.
- **세션 영속화(Session persistence)**: 모든 대화는 풀텍스트 검색과 고유 세션 제목을 가진 SQLite(`hermes_state.py`)에 저장됨. JSON 로그는 `~/.hermes/sessions/`로.
- **Ephemeral 주입**: 시스템 프롬프트와 prefill 메시지는 API 호출 시점에 주입되며, DB나 로그에 영속화되지 않음.
- **Provider 추상화**: 에이전트는 OpenAI 호환 API와 동작. Provider 해석은 init 시점에 발생 (Nous Portal OAuth, OpenRouter API 키, 또는 커스텀 endpoint).
- **Provider 라우팅**: OpenRouter 사용 시, config.yaml의 `provider_routing`이 provider 선택을 제어 (throughput/latency/price 정렬, 특정 provider 허용/무시, 데이터 보존 정책). 이들은 API 요청에 `extra_body.provider`로 주입됨.

---

## 코드 스타일 (Code Style)

- **PEP 8** + 실용적 예외 (엄격한 라인 길이 강제 안 함)
- **주석**: 자명하지 않은 의도, 트레이드오프, 또는 API quirk를 설명할 때만. 코드가 무엇을 하는지 narrate하지 마세요 — `# increment counter`는 가치가 없습니다
- **에러 처리**: 구체적인 예외를 catch. `logger.warning()`/`logger.error()`로 로깅 — 예상치 못한 에러에는 `exc_info=True`를 사용해 stack trace가 로그에 나타나게
- **크로스 플랫폼**: Unix를 가정하지 마세요. [크로스 플랫폼 호환성](#cross-platform-compatibility) 참고

---

## 새 도구 추가하기 (Adding a New Tool)

도구를 작성하기 전에 [이게 스킬이어야 하는 건 아닌가?](#should-it-be-a-skill-or-a-tool)를 자문하세요.

도구는 중앙 레지스트리에 자가 등록됩니다. 각 도구 파일은 schema, handler, registration을 한 곳에 둡니다:

```python
"""my_tool — 이 도구가 무엇을 하는지에 대한 간단한 설명."""

import json
from tools.registry import registry


def my_tool(param1: str, param2: int = 10, **kwargs) -> str:
    """핸들러. 문자열 결과 반환 (보통 JSON)."""
    result = do_work(param1, param2)
    return json.dumps(result)


MY_TOOL_SCHEMA = {
    "type": "function",
    "function": {
        "name": "my_tool",
        "description": "이 도구가 무엇을 하고 에이전트가 언제 사용해야 하는지.",
        "parameters": {
            "type": "object",
            "properties": {
                "param1": {"type": "string", "description": "param1이 무엇인지"},
                "param2": {"type": "integer", "description": "param2가 무엇인지", "default": 10},
            },
            "required": ["param1"],
        },
    },
}


def _check_requirements() -> bool:
    """이 도구의 의존성이 사용 가능하면 True 반환."""
    return True


registry.register(
    name="my_tool",
    toolset="my_toolset",
    schema=MY_TOOL_SCHEMA,
    handler=lambda args, **kw: my_tool(**args, **kw),
    check_fn=_check_requirements,
)
```

그런 다음 `model_tools.py`의 `_modules` 리스트에 import를 추가:

```python
_modules = [
    # ... 기존 모듈들 ...
    "tools.my_tool",
]
```

새 toolset이라면 `toolsets.py`에 추가하고 관련 플랫폼 preset에도 추가하세요.

---

## 스킬 추가하기 (Adding a Skill)

번들된 스킬은 카테고리별로 구성된 `skills/`에 위치합니다. 공식 옵션 스킬은 `optional-skills/`에서 동일 구조를 사용:

```
skills/
├── research/
│   └── arxiv/
│       ├── SKILL.md              # 필수: 메인 instruction
│       └── scripts/              # 선택: 헬퍼 스크립트
│           └── search_arxiv.py
├── productivity/
│   └── ocr-and-documents/
│       ├── SKILL.md
│       ├── scripts/
│       └── references/
└── ...
```

### SKILL.md 포맷

```markdown
---
name: my-skill
description: 간단한 설명 (스킬 검색 결과에 표시됨)
version: 1.0.0
author: Your Name
license: MIT
platforms: [macos, linux]          # 선택 — 특정 OS 플랫폼으로 제한
                                   #   유효값: macos, linux, windows
                                   #   생략하면 모든 플랫폼에서 로드 (기본값)
required_environment_variables:    # 선택 — 안전한 setup-on-load 메타데이터
  - name: MY_API_KEY
    prompt: API key
    help: Where to get it
    required_for: full functionality
prerequisites:                     # 선택 — 레거시 런타임 요구사항
  env_vars: [MY_API_KEY]           #   필수 env 변수의 하위 호환 alias
  commands: [curl, jq]             #   advisory only; 스킬을 숨기지는 않음
metadata:
  hermes:
    tags: [Category, Subcategory, Keywords]
    related_skills: [other-skill-name]
    fallback_for_toolsets: [web]       # 선택 — toolset이 없을 때만 표시
    requires_toolsets: [terminal]      # 선택 — toolset이 있을 때만 표시
---

# Skill Title

간단한 intro.

## When to Use
트리거 조건 — 에이전트가 이 스킬을 언제 로드해야 하나?

## Quick Reference
일반 명령 또는 API 호출 표.

## Procedure
에이전트가 따를 단계별 instruction.

## Pitfalls
알려진 실패 모드와 처리 방법.

## Verification
에이전트가 동작했음을 확인하는 방법.
```

### 플랫폼 특화 스킬

스킬은 frontmatter의 `platforms` 필드로 어떤 OS 플랫폼을 지원하는지 선언할 수 있습니다. 이 필드를 가진 스킬은 호환되지 않는 플랫폼의 시스템 프롬프트, `skills_list()`, 슬래시 명령에서 자동으로 숨겨집니다.

```yaml
platforms: [macos]            # macOS 전용 (예: iMessage, Apple Reminders)
platforms: [macos, linux]     # macOS와 Linux
platforms: [windows]          # Windows 전용
```

필드가 생략되거나 비어있으면, 스킬은 모든 플랫폼에서 로드됩니다 (하위 호환). macOS 전용 스킬 예제는 `skills/apple/` 참고.

### 조건부 스킬 활성화

스킬은 현재 세션에서 어떤 도구와 toolset이 사용 가능한지에 따라 시스템 프롬프트에 나타날 시점을 제어하는 조건을 선언할 수 있습니다. 이는 주로 **fallback skill**에 사용됩니다 — 1차 도구를 사용할 수 없을 때만 표시되어야 하는 대안.

`metadata.hermes` 아래 4개 필드 지원:

```yaml
metadata:
  hermes:
    fallback_for_toolsets: [web]      # 이 toolset들이 없을 때만 표시
    requires_toolsets: [terminal]     # 이 toolset들이 있을 때만 표시
    fallback_for_tools: [web_search]  # 이 특정 도구들이 없을 때만 표시
    requires_tools: [terminal]        # 이 특정 도구들이 있을 때만 표시
```

**의미론(Semantics):**
- `fallback_for_*`: 스킬이 백업입니다. 나열된 도구/toolset이 사용 가능할 때 **숨겨지고**, 사용 불가능할 때 **표시됩니다**. 프리미엄 도구의 무료 대안에 사용.
- `requires_*`: 스킬이 특정 도구를 필요로 합니다. 나열된 도구/toolset이 사용 불가능할 때 **숨겨집니다**. 특정 능력에 의존하는 스킬에 사용 (예: 터미널 접근이 있어야 의미 있는 스킬).
- 둘 다 명시되면, 스킬이 나타나려면 두 조건 모두 충족되어야 합니다.
- 둘 다 명시되지 않으면, 스킬은 항상 표시됩니다 (하위 호환).

**예제:**

```yaml
# DuckDuckGo 검색 — Firecrawl(web toolset)이 없을 때 표시
metadata:
  hermes:
    fallback_for_toolsets: [web]

# 스마트 홈 스킬 — 터미널이 있을 때만 유용
metadata:
  hermes:
    requires_toolsets: [terminal]

# 로컬 브라우저 fallback — Browserbase가 없을 때 표시
metadata:
  hermes:
    fallback_for_toolsets: [browser]
```

필터링은 `agent/prompt_builder.py`의 prompt 빌드 시점에 발생합니다. `build_skills_system_prompt()` 함수가 에이전트로부터 사용 가능한 도구와 toolset의 집합을 받아 `_skill_should_show()`로 각 스킬의 조건을 평가합니다.

### 스킬 setup 메타데이터

스킬은 frontmatter의 `required_environment_variables` 필드를 통해 안전한 setup-on-load 메타데이터를 선언할 수 있습니다. 누락된 값은 발견에서 스킬을 숨기지 않습니다; 스킬이 실제로 로드될 때 CLI 전용 secure prompt를 트리거합니다.

```yaml
required_environment_variables:
  - name: TENOR_API_KEY
    prompt: Tenor API key
    help: Get a key from https://developers.google.com/tenor
    required_for: full functionality
```

사용자는 setup을 건너뛰고 스킬을 계속 로드할 수 있습니다. Hermes는 모델에게 메타데이터(`stored_as`, `skipped`, `validated`)만 노출하며 — 시크릿 값은 절대 노출하지 않습니다.

레거시 `prerequisites.env_vars`는 계속 지원되며 새 표현으로 정규화됩니다.

```yaml
prerequisites:
  env_vars: [TENOR_API_KEY]       # required_environment_variables의 레거시 alias
  commands: [curl, jq]            # advisory CLI 체크
```

게이트웨이와 메시징 세션은 in-band로 시크릿을 수집하지 않습니다; 사용자에게 `hermes setup`을 실행하거나 `~/.hermes/.env`를 로컬에서 업데이트하라고 안내합니다.

**필수 env 변수를 언제 선언할까:**
- 스킬이 로드 시점에 안전하게 수집되어야 하는 API 키 또는 토큰을 사용
- 사용자가 setup을 건너뛰어도 스킬이 유용할 수 있지만 graceful하게 degrade 가능

**명령 prerequisite를 언제 선언할까:**
- 스킬이 설치되지 않을 수 있는 CLI 도구에 의존 (예: `himalaya`, `openhue`, `ddgs`)
- 명령 체크는 발견 시점 숨김이 아닌 가이드로 취급

예제는 `skills/gifs/gif-search/`와 `skills/email/himalaya/` 참고.

### 스킬 가이드라인

- **꼭 필요하지 않으면 외부 의존성 추가하지 마세요.** stdlib Python, curl, 그리고 기존 Hermes 도구(`web_extract`, `terminal`, `read_file`)를 우선.
- **점진적 노출(Progressive disclosure).** 가장 일반적인 워크플로우를 먼저 두세요. edge case와 고급 사용법은 맨 아래로.
- **헬퍼 스크립트 포함**: XML/JSON 파싱이나 복잡한 로직 — LLM이 매번 인라인으로 파서를 작성하길 기대하지 마세요.
- **테스트하세요.** `hermes --toolsets skills -q "Use the X skill to do Y"`를 실행해 에이전트가 instruction을 올바르게 따르는지 검증.

---

## Skin / 테마 추가하기

Hermes는 데이터 기반 skin 시스템을 사용합니다 — 새 skin 추가에 코드 변경 불필요.

**Option A: 사용자 skin (YAML 파일)**

`~/.hermes/skins/<name>.yaml` 생성:

```yaml
name: mytheme
description: Short description of the theme

colors:
  banner_border: "#HEX"     # Panel border 색상
  banner_title: "#HEX"      # Panel title 색상
  banner_accent: "#HEX"     # Section header 색상
  banner_dim: "#HEX"        # Muted/dim 텍스트 색상
  banner_text: "#HEX"       # Body 텍스트 색상
  response_border: "#HEX"   # Response box border

spinner:
  waiting_faces: ["(⚔)", "(⛨)"]
  thinking_faces: ["(⚔)", "(⌁)"]
  thinking_verbs: ["forging", "plotting"]
  wings:                     # 선택적 좌/우 데코레이션
    - ["⟪⚔", "⚔⟫"]

branding:
  agent_name: "My Agent"
  welcome: "Welcome message"
  response_label: " ⚔ Agent "
  prompt_symbol: "⚔ ❯ "

tool_prefix: "╎"             # 도구 출력 라인 prefix
```

모든 필드는 선택 — 누락된 값은 default skin에서 상속.

**Option B: 빌트인 skin**

`hermes_cli/skin_engine.py`의 `_BUILTIN_SKINS` dict에 추가. 위와 같은 schema를 Python dict로 사용. 빌트인 skin은 패키지와 함께 출시되며 항상 사용 가능.

**활성화:**
- CLI: `/skin mytheme` 또는 config.yaml에 `display.skin: mytheme` 설정
- Config: `display: { skin: mytheme }`

전체 schema와 기존 skin 예제는 `hermes_cli/skin_engine.py` 참고.

---

## 크로스 플랫폼 호환성 (Cross-Platform Compatibility)

Hermes는 Linux, macOS, 그리고 Windows의 WSL2에서 동작합니다. OS를 건드리는 코드를 작성할 때:

### 핵심 규칙

1. **`termios`와 `fcntl`은 Unix 전용.** 항상 `ImportError`와 `NotImplementedError` 둘 다 catch:
   ```python
   try:
       from simple_term_menu import TerminalMenu
       menu = TerminalMenu(options)
       idx = menu.show()
   except (ImportError, NotImplementedError):
       # Fallback: Windows용 번호 메뉴
       for i, opt in enumerate(options):
           print(f"  {i+1}. {opt}")
       idx = int(input("Choice: ")) - 1
   ```

2. **파일 인코딩.** Windows는 `.env` 파일을 `cp1252`로 저장할 수 있습니다. 항상 인코딩 에러 처리:
   ```python
   try:
       load_dotenv(env_path)
   except UnicodeDecodeError:
       load_dotenv(env_path, encoding="latin-1")
   ```

3. **프로세스 관리.** `os.setsid()`, `os.killpg()`, signal 처리는 Windows에서 다릅니다. 플랫폼 체크 사용:
   ```python
   import platform
   if platform.system() != "Windows":
       kwargs["preexec_fn"] = os.setsid
   ```

4. **경로 구분자.** `/` 문자열 연결 대신 `pathlib.Path` 사용.

5. **인스톨러의 shell 명령.** `scripts/install.sh`를 변경한다면, `scripts/install.ps1`에 동등한 변경이 필요한지 확인.

---

## 보안 고려사항 (Security Considerations)

Hermes는 터미널 접근 권한이 있습니다. 보안이 중요합니다.

### 기존 보호 장치

| 레이어 | 구현 |
|-------|---------------|
| **Sudo 패스워드 piping** | shell injection 방지를 위해 `shlex.quote()` 사용 |
| **위험 명령 감지** | `tools/approval.py`의 정규식 패턴 + 사용자 승인 흐름 |
| **Cron prompt injection** | `tools/cronjob_tools.py`의 스캐너가 instruction-override 패턴 차단 |
| **Write deny list** | 보호 경로(`~/.ssh/authorized_keys`, `/etc/shadow`)는 symlink 우회 방지를 위해 `os.path.realpath()`로 해석 |
| **Skills guard** | hub 설치 스킬에 대한 보안 스캐너 (`tools/skills_guard.py`) |
| **Code execution sandbox** | `execute_code` 자식 프로세스는 환경에서 API 키 제거 후 실행 |
| **컨테이너 강화(hardening)** | Docker: 모든 capability drop, 권한 상승 없음, PID 제한, 크기 제한 tmpfs |

### 보안에 민감한 코드 기여 시

- 사용자 입력을 shell 명령에 끼워 넣을 때는 **항상 `shlex.quote()` 사용**
- 경로 기반 접근 제어 체크 전에 **`os.path.realpath()`로 symlink 해석**
- **시크릿을 로깅하지 마세요.** API 키, 토큰, 패스워드는 절대 로그 출력에 나타나선 안 됩니다
- 단일 실패가 에이전트 루프를 크래시시키지 않도록 도구 실행 주위에서 **광범위 예외 catch**
- 변경이 파일 경로, 프로세스 관리, 또는 shell 명령을 건드린다면 **모든 플랫폼에서 테스트**

PR이 보안에 영향을 준다면 description에 명시적으로 표시하세요.

---

## Pull Request 프로세스

### 브랜치 네이밍

```
fix/description        # 버그 수정
feat/description       # 새 기능
docs/description       # 문서
test/description       # 테스트
refactor/description   # 코드 재구성
```

### 제출 전

1. **테스트 실행**: `pytest tests/ -v`
2. **수동 테스트**: `hermes`를 실행하고 변경한 코드 경로를 운용
3. **크로스 플랫폼 영향 확인**: 파일 I/O, 프로세스 관리, 또는 터미널 처리를 건드린다면 macOS, Linux, WSL2를 고려
4. **PR을 집중적으로 유지**: PR당 하나의 논리적 변경. 버그 수정과 리팩토링과 새 기능을 섞지 마세요.

### PR 설명

포함할 것:
- **무엇이** 변경되었고 **왜**
- **어떻게 테스트하는지** (버그의 재현 단계, 기능의 사용 예제)
- **어떤 플랫폼**에서 테스트했는지
- 관련 이슈 참조

### 커밋 메시지

[Conventional Commits](https://www.conventionalcommits.org/) 사용:

```
<type>(<scope>): <description>
```

| Type | 사용처 |
|------|---------|
| `fix` | 버그 수정 |
| `feat` | 새 기능 |
| `docs` | 문서 |
| `test` | 테스트 |
| `refactor` | 코드 재구성 (행위 변경 없음) |
| `chore` | 빌드, CI, 의존성 업데이트 |

Scope: `cli`, `gateway`, `tools`, `skills`, `agent`, `install`, `whatsapp`, `security` 등.

예제:
```
fix(cli): prevent crash in save_config_value when model is a string
feat(gateway): add WhatsApp multi-user session isolation
fix(security): prevent shell injection in sudo password piping
test(tools): add unit tests for file_operations
```

---

## 이슈 보고하기

- [GitHub Issues](https://github.com/NousResearch/hermes-agent/issues) 사용
- 포함: OS, Python 버전, Hermes 버전(`hermes version`), 전체 에러 traceback
- 재현 단계 포함
- 중복 생성 전에 기존 이슈 확인
- 보안 취약점은 비공개로 보고해 주세요

---

## 커뮤니티

- **Discord**: [discord.gg/NousResearch](https://discord.gg/NousResearch) — 질문, 프로젝트 쇼케이스, 스킬 공유
- **GitHub Discussions**: 디자인 제안 및 아키텍처 논의
- **Skills Hub**: 특화된 스킬을 레지스트리에 업로드하고 커뮤니티와 공유

---

## 라이선스

기여하면 본인의 기여가 [MIT License](LICENSE) 하에 라이선스됨에 동의하는 것입니다.
