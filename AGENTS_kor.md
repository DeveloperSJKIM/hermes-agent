# Hermes Agent - 개발 가이드

hermes-agent 코드베이스에서 작업하는 AI 코딩 어시스턴트 및 개발자를 위한 안내서입니다.

## 개발 환경 (Development Environment)

```bash
# .venv를 우선 사용; 본인 체크아웃이 venv를 쓰면 그쪽으로 fallback.
source .venv/bin/activate   # 또는: source venv/bin/activate
```

`scripts/run_tests.sh`는 `.venv`를 먼저 탐지하고, 그 다음 `venv`, 마지막으로 `$HOME/.hermes/hermes-agent/venv`(메인 체크아웃과 venv를 공유하는 worktree용)를 차례로 시도합니다.

## 프로젝트 구조 (Project Structure)

파일 개수는 계속 변하므로 아래 트리를 완전한 목록으로 받아들이지 마세요. 정식 출처는 파일시스템입니다. 아래 노트는 실제로 편집하게 될 핵심 진입점(load-bearing entry points)을 강조합니다.

```
hermes-agent/
├── run_agent.py          # AIAgent 클래스 — 핵심 대화 루프 (~12k LOC)
├── model_tools.py        # 도구 오케스트레이션, discover_builtin_tools(), handle_function_call()
├── toolsets.py           # Toolset 정의, _HERMES_CORE_TOOLS 리스트
├── cli.py                # HermesCLI 클래스 — 인터랙티브 CLI 오케스트레이터 (~11k LOC)
├── hermes_state.py       # SessionDB — SQLite 세션 저장소 (FTS5 검색)
├── hermes_constants.py   # get_hermes_home(), display_hermes_home() — 프로파일 인지 경로
├── hermes_logging.py     # setup_logging() — agent.log / errors.log / gateway.log (프로파일 인지)
├── batch_runner.py       # 병렬 배치 처리(parallel batch processing)
├── agent/                # 에이전트 내부 (provider 어댑터, memory, caching, compression 등)
├── hermes_cli/           # CLI 서브커맨드, setup wizard, plugins 로더, skin 엔진
├── tools/                # 도구 구현체 — tools/registry.py를 통해 자동 발견
│   └── environments/     # 터미널 백엔드 (local, docker, ssh, modal, daytona, singularity)
├── gateway/              # 메시징 게이트웨이 — run.py + session.py + platforms/
│   ├── platforms/        # 플랫폼별 어댑터 (telegram, discord, slack, whatsapp,
│   │                     #   homeassistant, signal, matrix, mattermost, email, sms,
│   │                     #   dingtalk, wecom, weixin, feishu, qqbot, bluebubbles,
│   │                     #   webhook, api_server, ...). ADDING_A_PLATFORM.md 참고.
│   └── builtin_hooks/    # 항상 등록되는 게이트웨이 훅(hook) (boot-md, ...)
├── plugins/              # 플러그인 시스템 (아래 "Plugins" 섹션 참고)
│   ├── memory/           # Memory-provider 플러그인 (honcho, mem0, supermemory, ...)
│   ├── context_engine/   # Context-engine 플러그인
│   └── <others>/         # Dashboard, image-gen, disk-cleanup, examples, ...
├── optional-skills/      # 무거운/니치한(niche) 스킬, 기본적으로 활성화되지 않음
├── skills/               # 저장소에 번들된 빌트인 스킬
├── ui-tui/               # Ink (React) 터미널 UI — `hermes --tui`
│   └── src/              # entry.tsx, app.tsx, gatewayClient.ts + app/components/hooks/lib
├── tui_gateway/          # TUI용 Python JSON-RPC 백엔드
├── acp_adapter/          # ACP 서버 (VS Code / Zed / JetBrains 통합)
├── cron/                 # 스케줄러 — jobs.py, scheduler.py
├── environments/         # RL 학습 환경 (Atropos)
├── scripts/              # run_tests.sh, release.py, 보조 스크립트
├── website/              # Docusaurus 문서 사이트
└── tests/                # Pytest 테스트 스위트 (2026년 4월 기준 ~700파일에 ~15k 테스트)
```

**사용자 설정:** `~/.hermes/config.yaml` (settings), `~/.hermes/.env` (API 키 전용).
**로그:** `~/.hermes/logs/` — `agent.log` (INFO+), `errors.log` (WARNING+), 게이트웨이 실행 시 `gateway.log`. `get_hermes_home()`을 통해 프로파일 인지 동작.
`hermes logs [--follow] [--level ...] [--session ...]`로 조회 가능.

## 파일 의존성 체인 (File Dependency Chain)

```
tools/registry.py  (의존성 없음 — 모든 도구 파일에서 import됨)
       ↑
tools/*.py  (각 파일이 import 시 registry.register()를 호출)
       ↑
model_tools.py  (tools/registry import + 도구 발견(discovery) 트리거)
       ↑
run_agent.py, cli.py, batch_runner.py, environments/
```

---

## AIAgent 클래스 (run_agent.py)

실제 `AIAgent.__init__`은 ~60개의 파라미터(자격 증명, 라우팅, 콜백, 세션 컨텍스트, 예산(budget), credential pool 등)를 받습니다. 아래 시그니처는 보통 다루게 될 최소 부분집합 — 전체 목록은 `run_agent.py`를 참고하세요.

```python
class AIAgent:
    def __init__(self,
        base_url: str = None,
        api_key: str = None,
        provider: str = None,
        api_mode: str = None,              # "chat_completions" | "codex_responses" | ...
        model: str = "",                   # 비어있으면 → 나중에 config/provider에서 해석됨
        max_iterations: int = 90,          # tool-calling 반복 횟수 (서브에이전트와 공유)
        enabled_toolsets: list = None,
        disabled_toolsets: list = None,
        quiet_mode: bool = False,
        save_trajectories: bool = False,
        platform: str = None,              # "cli", "telegram" 등
        session_id: str = None,
        skip_context_files: bool = False,
        skip_memory: bool = False,
        credential_pool=None,
        # ... 추가로 callbacks, thread/user/chat IDs, iteration_budget, fallback_model,
        # checkpoints config, prefill_messages, service_tier, reasoning_config 등
    ): ...

    def chat(self, message: str) -> str:
        """단순 인터페이스 — 최종 응답 문자열 반환."""

    def run_conversation(self, user_message: str, system_message: str = None,
                         conversation_history: list = None, task_id: str = None) -> dict:
        """전체 인터페이스 — final_response + messages를 담은 dict 반환."""
```

### 에이전트 루프 (Agent Loop)

핵심 루프는 `run_conversation()` 안에 있습니다 — 완전히 동기(synchronous)이며, 인터럽트 체크, 예산 추적, 그리고 한 턴(one-turn) grace 호출 포함:

```python
while (api_call_count < self.max_iterations and self.iteration_budget.remaining > 0) \
        or self._budget_grace_call:
    if self._interrupt_requested: break
    response = client.chat.completions.create(model=model, messages=messages, tools=tool_schemas)
    if response.tool_calls:
        for tool_call in response.tool_calls:
            result = handle_function_call(tool_call.name, tool_call.args, task_id)
            messages.append(tool_result_message(result))
        api_call_count += 1
    else:
        return response.content
```

메시지는 OpenAI 포맷을 따릅니다: `{"role": "system/user/assistant/tool", ...}`.
Reasoning 콘텐츠는 `assistant_msg["reasoning"]`에 저장됩니다.

---

## CLI 아키텍처 (cli.py)

- **Rich**로 banner/panel을, **prompt_toolkit**으로 자동완성 input을 처리
- **KawaiiSpinner** (`agent/display.py`) — API 호출 중 애니메이션 얼굴, `┊`로 도구 결과의 activity feed
- `cli.py`의 `load_cli_config()`가 하드코딩된 기본값 + 사용자 config YAML을 병합
- **Skin engine** (`hermes_cli/skin_engine.py`) — 데이터 기반 CLI 테마 시스템; 시작 시 `display.skin` 설정 키에서 초기화; skin이 banner 색상, spinner의 얼굴/동사/wing, tool prefix, response box, branding 텍스트를 커스터마이징
- `process_command()`는 `HermesCLI`의 메서드 — 중앙 레지스트리에서 `resolve_command()`로 해석한 canonical 명령 이름을 기준으로 디스패치
- 스킬 슬래시 명령(skill slash commands): `agent/skill_commands.py`가 `~/.hermes/skills/`를 스캔하고, 프롬프트 캐싱(prompt caching)을 보존하기 위해 시스템 프롬프트가 아닌 **user message**로 주입

### 슬래시 명령 레지스트리 (`hermes_cli/commands.py`)

모든 슬래시 명령은 중앙 `COMMAND_REGISTRY` 리스트의 `CommandDef` 객체로 정의됩니다. 모든 다운스트림 소비자(consumer)는 자동으로 이 레지스트리에서 파생됩니다:

- **CLI** — `process_command()`가 `resolve_command()`를 통해 alias를 해석하고 canonical 이름으로 디스패치
- **Gateway** — 훅 emission용 `GATEWAY_KNOWN_COMMANDS` frozenset, 디스패치용 `resolve_command()`
- **Gateway help** — `gateway_help_lines()`가 `/help` 출력을 생성
- **Telegram** — `telegram_bot_commands()`가 BotCommand 메뉴를 생성
- **Slack** — `slack_subcommand_map()`이 `/hermes` 서브커맨드 라우팅을 생성
- **Autocomplete** — flat dict인 `COMMANDS`가 `SlashCommandCompleter`를 채움
- **CLI help** — `COMMANDS_BY_CATEGORY` dict가 `show_help()`를 채움

### 슬래시 명령 추가하기

1. `hermes_cli/commands.py`의 `COMMAND_REGISTRY`에 `CommandDef` 항목을 추가:
```python
CommandDef("mycommand", "Description of what it does", "Session",
           aliases=("mc",), args_hint="[arg]"),
```
2. `cli.py`의 `HermesCLI.process_command()`에 핸들러 추가:
```python
elif canonical == "mycommand":
    self._handle_mycommand(cmd_original)
```
3. 게이트웨이에서도 사용 가능한 명령이라면 `gateway/run.py`에 핸들러를 추가:
```python
if canonical == "mycommand":
    return await self._handle_mycommand(event)
```
4. 영구 설정(persistent setting)이라면 `cli.py`의 `save_config_value()`를 사용

**CommandDef 필드:**
- `name` — 슬래시 없는 canonical 이름 (예: `"background"`)
- `description` — 사람이 읽을 수 있는 설명
- `category` — `"Session"`, `"Configuration"`, `"Tools & Skills"`, `"Info"`, `"Exit"` 중 하나
- `aliases` — 대체 이름들의 튜플 (예: `("bg",)`)
- `args_hint` — help에 표시될 인자 placeholder (예: `"<prompt>"`, `"[name]"`)
- `cli_only` — 인터랙티브 CLI에서만 사용 가능
- `gateway_only` — 메시징 플랫폼에서만 사용 가능
- `gateway_config_gate` — config의 dotpath (예: `"display.tool_progress_command"`); `cli_only` 명령에 설정되어 있고 해당 config 값이 truthy면 게이트웨이에서도 사용 가능. `GATEWAY_KNOWN_COMMANDS`는 항상 config-gated 명령을 포함하므로 게이트웨이가 디스패치할 수 있음. help/메뉴는 게이트가 열려 있을 때만 표시.

**Alias 추가**는 기존 `CommandDef`의 `aliases` 튜플에 추가하는 것만으로 끝납니다. 다른 파일 변경 불필요 — 디스패치, help 텍스트, Telegram 메뉴, Slack 매핑, 자동완성이 모두 자동으로 갱신됩니다.

---

## TUI 아키텍처 (ui-tui + tui_gateway)

TUI는 `hermes --tui` 또는 `HERMES_TUI=1`로 활성화되며, classic(prompt_toolkit) CLI의 완전한 대체품입니다.

### 프로세스 모델 (Process Model)

```
hermes --tui
  └─ Node (Ink)  ──stdio JSON-RPC──  Python (tui_gateway)
       │                                  └─ AIAgent + tools + sessions
       └─ 트랜스크립트, composer, 프롬프트, activity 렌더링
```

TypeScript는 화면을 담당. Python은 세션, 도구, 모델 호출, 슬래시 명령 로직을 담당.

### 트랜스포트 (Transport)

stdio 위에서 newline-delimited JSON-RPC. Ink에서 요청, Python에서 이벤트. 전체 method/event 카탈로그는 `tui_gateway/server.py` 참고.

### 주요 표면 (Key Surfaces)

| 표면 | Ink 컴포넌트 | Gateway 메서드 |
|---------|---------------|----------------|
| Chat 스트리밍 | `app.tsx` + `messageLine.tsx` | `prompt.submit` → `message.delta/complete` |
| 도구 활동(Tool activity) | `thinking.tsx` | `tool.start/progress/complete` |
| 승인(Approvals) | `prompts.tsx` | `approval.respond` ← `approval.request` |
| Clarify/sudo/secret | `prompts.tsx`, `maskedPrompt.tsx` | `clarify/sudo/secret.respond` |
| 세션 picker | `sessionPicker.tsx` | `session.list/resume` |
| 슬래시 명령 | 로컬 핸들러 + fallthrough | `slash.exec` → `_SlashWorker`, `command.dispatch` |
| 자동완성(Completions) | `useCompletion` 훅 | `complete.slash`, `complete.path` |
| 테마(Theming) | `theme.ts` + `branding.tsx` | skin 데이터를 담은 `gateway.ready` |

### 슬래시 명령 흐름

1. 빌트인 클라이언트 명령(`/help`, `/quit`, `/clear`, `/resume`, `/copy`, `/paste` 등)은 `app.tsx`에서 로컬로 처리
2. 그 외 모든 것 → `slash.exec` (영구 `_SlashWorker` 서브프로세스에서 실행) → `command.dispatch` fallback

### 개발 명령어

```bash
cd ui-tui
npm install       # 최초 1회
npm run dev       # watch 모드 (hermes-ink 재빌드 + tsx --watch)
npm start         # 프로덕션
npm run build     # 풀 빌드 (hermes-ink + tsc)
npm run type-check # 타입체크만 (tsc --noEmit)
npm run lint      # eslint
npm run fmt       # prettier
npm test          # vitest
```

### 대시보드 안의 TUI (`hermes dashboard` → `/chat`)

대시보드는 실제 `hermes --tui`를 임베드합니다 — **재구현이 아닙니다**. `hermes_cli/pty_bridge.py` + `hermes_cli/web_server.py`의 `@app.websocket("/api/pty")` 엔드포인트 참고.

- 브라우저는 `web/src/pages/ChatPage.tsx`를 로드, WebGL 렌더러를 쓰는 xterm.js의 `Terminal`, 컨테이너 기반 리사이즈를 위한 `@xterm/addon-fit`, 모던 wide-character 폭을 위한 `@xterm/addon-unicode11`을 마운트.
- `/api/pty?token=…`은 WebSocket으로 업그레이드; 인증은 REST와 동일한 ephemeral `_SESSION_TOKEN`을 query param으로 사용 (브라우저는 WS 업그레이드에서 `Authorization` 헤더를 설정할 수 없음).
- 서버는 `hermes --tui`가 spawn할 것과 동일한 것을 `ptyprocess`를 통해 spawn (POSIX PTY — WSL은 동작, native Windows는 미지원).
- 프레임: 양방향으로 raw PTY 바이트; 리사이즈는 `\x1b[RESIZE:<cols>;<rows>]`를 서버에서 가로채 `TIOCSWINSZ`로 적용.

**대시보드용으로 1차 채팅 경험을 React로 재구현하지 마세요.** 메인 트랜스크립트, composer/입력 흐름(슬래시 명령 동작 포함), 그리고 PTY 기반 터미널은 임베드된 `hermes --tui`의 영역입니다 — Ink에 새로 추가한 것은 자동으로 대시보드에 나타납니다. 대시보드용 트랜스크립트나 composer를 다시 만들고 있다면, 멈추고 Ink를 확장하세요.

**TUI 주변의 구조화된 React UI는 두 번째 채팅 표면이 아닐 때 허용됩니다.** 사이드바 위젯, inspector, 요약, 상태 패널, 그리고 유사한 보조 뷰(예: `ChatSidebar`, `ModelPickerDialog`, `ToolCall`)는 트랜스크립트를 대체하지 않고 임베디드 TUI를 보완할 때 괜찮습니다. 이들의 상태는 PTY 자식 세션과 독립적으로 유지하고, 실패는 비파괴적으로 표면화하여 터미널 pane이 손상 없이 계속 동작하도록 하세요.

---

## 새 도구 추가하기 (Adding New Tools)

**2개 파일** 변경이 필요합니다:

**1. `tools/your_tool.py` 생성:**
```python
import json, os
from tools.registry import registry

def check_requirements() -> bool:
    return bool(os.getenv("EXAMPLE_API_KEY"))

def example_tool(param: str, task_id: str = None) -> str:
    return json.dumps({"success": True, "data": "..."})

registry.register(
    name="example_tool",
    toolset="example",
    schema={"name": "example_tool", "description": "...", "parameters": {...}},
    handler=lambda args, **kw: example_tool(param=args.get("param", ""), task_id=kw.get("task_id")),
    check_fn=check_requirements,
    requires_env=["EXAMPLE_API_KEY"],
)
```

**2. `toolsets.py`에 추가** — `_HERMES_CORE_TOOLS`(전 플랫폼) 또는 새 toolset에 등록.

자동 발견(Auto-discovery): 최상위에서 `registry.register()`를 호출하는 `tools/*.py` 파일은 자동으로 import됩니다 — 수동으로 import 리스트를 관리할 필요 없음.

레지스트리는 schema 수집, dispatch, 가용성 체크, 에러 래핑(error wrapping)을 처리합니다. 모든 핸들러는 반드시 JSON 문자열을 반환해야 합니다.

**도구 schema의 경로 참조**: schema 설명에 파일 경로(예: 기본 출력 디렉토리)가 언급된다면, `display_hermes_home()`을 사용해 프로파일 인지(profile-aware)로 만드세요. schema는 import 시점에 생성되며, 이는 `_apply_profile_override()`가 `HERMES_HOME`을 설정한 이후입니다.

**상태 파일(State files)**: 도구가 영구 상태(캐시, 로그, 체크포인트)를 저장한다면, 베이스 디렉토리로 `get_hermes_home()`을 사용하세요 — `Path.home() / ".hermes"`는 절대 사용하지 마세요. 이것이 각 프로파일이 자신만의 상태를 가지도록 보장합니다.

**에이전트 레벨 도구(Agent-level tools)** (todo, memory): `run_agent.py`가 `handle_function_call()` 전에 가로챕니다. 패턴은 `tools/todo_tool.py` 참고.

---

## 설정 추가하기 (Adding Configuration)

### config.yaml 옵션:
1. `hermes_cli/config.py`의 `DEFAULT_CONFIG`에 추가
2. `_config_version`을 bump (`DEFAULT_CONFIG` 상단에서 현재 값 확인)
   기존 사용자 설정을 능동적으로 마이그레이션/변환해야 하는 경우(키 이름 변경, 구조 변경)에만. 기존 섹션에 새 키를 추가하는 것은 deep-merge로 자동 처리되며 버전 bump 불필요.

### .env 변수 (시크릿 전용 — API 키, 토큰, 패스워드):
1. 메타데이터와 함께 `hermes_cli/config.py`의 `OPTIONAL_ENV_VARS`에 추가:
```python
"NEW_API_KEY": {
    "description": "What it's for",
    "prompt": "Display name",
    "url": "https://...",
    "password": True,
    "category": "tool",  # provider, tool, messaging, setting
},
```

비-시크릿 설정(타임아웃, 임계값, feature flag, 경로, 디스플레이 환경설정)은 `.env`가 아닌 `config.yaml`에 속합니다. 내부 코드가 하위 호환성을 위해 env 변수 미러를 필요로 한다면, 코드에서 `config.yaml`을 env 변수로 브리지하세요(`gateway_timeout`, `terminal.cwd` → `TERMINAL_CWD` 참고).

### Config 로더 (세 가지 경로 — 본인이 어느 쪽에 있는지 알 것):

| 로더 | 사용처 | 위치 |
|--------|---------|----------|
| `load_cli_config()` | CLI 모드 | `cli.py` — CLI 전용 기본값 + 사용자 YAML 병합 |
| `load_config()` | `hermes tools`, `hermes setup`, 대부분의 CLI 서브커맨드 | `hermes_cli/config.py` — `DEFAULT_CONFIG` + 사용자 YAML 병합 |
| Direct YAML load | 게이트웨이 런타임 | `gateway/run.py` + `gateway/config.py` — 사용자 YAML을 raw로 읽음 |

새 키를 추가했는데 CLI에서는 보이지만 게이트웨이에서는 안 보인다(혹은 그 반대)면, 잘못된 로더에 있는 것입니다. `DEFAULT_CONFIG` 커버리지를 확인하세요.

### 작업 디렉토리 (Working directory):
- **CLI** — 프로세스의 현재 디렉토리(`os.getcwd()`)를 사용.
- **메시징** — `config.yaml`의 `terminal.cwd`를 사용. 게이트웨이가 이를 자식 도구의 `TERMINAL_CWD` env 변수로 브리지함. **`MESSAGING_CWD`는 제거됨** — `.env`에 설정되어 있으면 config 로더가 deprecation 경고를 출력. `.env`의 `TERMINAL_CWD`도 마찬가지; 정식 설정은 `config.yaml`의 `terminal.cwd`.

---

## Skin/Theme 시스템

skin 엔진(`hermes_cli/skin_engine.py`)은 데이터 기반 CLI 비주얼 커스터마이징을 제공합니다. Skin은 **순수 데이터** — 새 skin을 추가하기 위한 코드 변경이 필요 없습니다.

### 아키텍처

```
hermes_cli/skin_engine.py    # SkinConfig 데이터클래스, 빌트인 skin들, YAML 로더
~/.hermes/skins/*.yaml       # 사용자가 설치한 커스텀 skin (drop-in)
```

- `init_skin_from_config()` — CLI 시작 시 호출, config의 `display.skin`을 읽음
- `get_active_skin()` — 현재 skin의 캐시된 `SkinConfig` 반환
- `set_active_skin(name)` — 런타임에 skin 전환 (`/skin` 명령에서 사용)
- `load_skin(name)` — 사용자 skin을 먼저, 그 다음 빌트인, 마지막으로 default로 fallback
- 누락된 skin 값은 자동으로 `default` skin에서 상속됨

### Skin이 커스터마이징하는 요소

| 요소 | Skin Key | 사용처 |
|---------|----------|---------|
| Banner panel border | `colors.banner_border` | `banner.py` |
| Banner panel title | `colors.banner_title` | `banner.py` |
| Banner section header | `colors.banner_accent` | `banner.py` |
| Banner dim text | `colors.banner_dim` | `banner.py` |
| Banner body text | `colors.banner_text` | `banner.py` |
| Response box border | `colors.response_border` | `cli.py` |
| Spinner faces (waiting) | `spinner.waiting_faces` | `display.py` |
| Spinner faces (thinking) | `spinner.thinking_faces` | `display.py` |
| Spinner verbs | `spinner.thinking_verbs` | `display.py` |
| Spinner wings (선택) | `spinner.wings` | `display.py` |
| Tool output prefix | `tool_prefix` | `display.py` |
| 도구별 이모지 | `tool_emojis` | `display.py` → `get_tool_emoji()` |
| Agent name | `branding.agent_name` | `banner.py`, `cli.py` |
| Welcome 메시지 | `branding.welcome` | `cli.py` |
| Response box label | `branding.response_label` | `cli.py` |
| Prompt 심볼 | `branding.prompt_symbol` | `cli.py` |

### 빌트인 skin

- `default` — Classic Hermes gold/kawaii (현재 룩)
- `ares` — Crimson/bronze 전쟁신 테마, 커스텀 spinner wing 포함
- `mono` — 깔끔한 그레이스케일 모노크롬
- `slate` — 차가운 블루 개발자 친화 테마

### 빌트인 skin 추가하기

`hermes_cli/skin_engine.py`의 `_BUILTIN_SKINS` dict에 추가:

```python
"mytheme": {
    "name": "mytheme",
    "description": "Short description",
    "colors": { ... },
    "spinner": { ... },
    "branding": { ... },
    "tool_prefix": "┊",
},
```

### 사용자 skin (YAML)

사용자는 `~/.hermes/skins/<name>.yaml`을 생성:

```yaml
name: cyberpunk
description: Neon-soaked terminal theme

colors:
  banner_border: "#FF00FF"
  banner_title: "#00FFFF"
  banner_accent: "#FF1493"

spinner:
  thinking_verbs: ["jacking in", "decrypting", "uploading"]
  wings:
    - ["⟨⚡", "⚡⟩"]

branding:
  agent_name: "Cyber Agent"
  response_label: " ⚡ Cyber "

tool_prefix: "▏"
```

`/skin cyberpunk` 또는 config.yaml에 `display.skin: cyberpunk`로 활성화.

---

## 플러그인 (Plugins)

Hermes는 두 종류의 플러그인 표면(plugin surface)을 가집니다. 둘 다 저장소의 `plugins/` 아래에 위치하므로, repo와 함께 출시되는 플러그인은 `~/.hermes/plugins/`의 사용자 설치 플러그인 및 pip로 설치된 entry point와 함께 발견될 수 있습니다.

### 일반 플러그인 (`hermes_cli/plugins.py` + `plugins/<name>/`)

`PluginManager`는 `~/.hermes/plugins/`, `./.hermes/plugins/`, 그리고 pip entry point에서 플러그인을 발견합니다. 각 플러그인은 다음을 할 수 있는 `register(ctx)` 함수를 노출합니다:

- Python 콜백 라이프사이클 훅 등록:
  `pre_tool_call`, `post_tool_call`, `pre_llm_call`, `post_llm_call`,
  `on_session_start`, `on_session_end`
- `ctx.register_tool(...)`을 통해 새 도구 등록
- `ctx.register_cli_command(...)`을 통해 CLI 서브커맨드 등록 — 플러그인의 argparse 트리가 시작 시 `hermes`에 자동으로 wired되므로 `hermes <pluginname> <subcmd>`가 `main.py` 변경 없이 동작

훅은 `model_tools.py`(pre/post tool)와 `run_agent.py`(라이프사이클)에서 호출됩니다. **Discovery 타이밍 함정:** `discover_plugins()`는 `model_tools.py`를 import한 부수효과로만 실행됩니다. `model_tools.py`를 먼저 import하지 않고 플러그인 상태를 읽는 코드 경로는 `discover_plugins()`를 명시적으로 호출해야 합니다(idempotent함).

### Memory-provider 플러그인 (`plugins/memory/<name>/`)

플러그인 가능한 메모리 백엔드를 위한 별도의 발견 시스템. 현재 빌트인 provider는 **honcho, mem0, supermemory, byterover, hindsight, holographic, openviking, retaindb**.

각 provider는 `MemoryProvider` ABC(`agent/memory_provider.py` 참고)를 구현하며, `agent/memory_manager.py`에 의해 오케스트레이션됩니다. 라이프사이클 훅은 `sync_turn(turn_messages)`, `prefetch(query)`, `shutdown()`, 그리고 setup-wizard 통합을 위한 선택적 `post_setup(hermes_home, config)`를 포함합니다.

**`plugins/memory/<name>/cli.py`를 통한 CLI 명령:** 메모리 플러그인이 `register_cli(subparser)`를 정의하면, `discover_plugin_cli_commands()`가 argparse setup 시점에 이를 찾아서 `hermes <plugin>`에 wire합니다. 프레임워크는 **현재 활성** 메모리 provider(config.yaml의 `memory.provider`에서 읽음)에 대해서만 CLI 명령을 노출하므로, 비활성 provider가 `hermes --help`를 어지럽히지 않습니다.

**규칙 (Teknium, 2026년 5월):** 플러그인은 코어 파일(`run_agent.py`, `cli.py`, `gateway/run.py`, `hermes_cli/main.py` 등)을 수정해서는 안 됩니다. 플러그인이 프레임워크가 노출하지 않는 능력을 필요로 한다면, 일반 플러그인 표면을 확장하세요(새 훅, 새 ctx 메서드) — 플러그인 전용 로직을 코어에 하드코딩하지 마세요. PR #5295에서 정확히 이 이유로 `main.py`에서 95줄의 하드코딩된 honcho argparse를 제거했습니다.

### Dashboard / context-engine / image-gen 플러그인 디렉토리

`plugins/context_engine/`, `plugins/image_gen/`, `plugins/example-dashboard/` 등은 동일한 패턴을 따릅니다 (ABC + 오케스트레이터 + 플러그인별 디렉토리). Context engine은 `agent/context_engine.py`에, image-gen provider는 `agent/image_gen_provider.py`에 plug-in 됩니다.

---

## 스킬 (Skills)

두 가지 병렬 표면:

- **`skills/`** — 저장소에 번들되어 기본적으로 로드 가능한 빌트인 스킬. 카테고리 디렉토리로 구성됨 (예: `skills/github/`, `skills/mlops/`).
- **`optional-skills/`** — 저장소와 함께 출시되지만 기본적으로 활성화되지 않는 무거운/니치한 스킬. `hermes skills install official/<category>/<skill>`로 명시적으로 설치. 어댑터는 `tools/skills_hub.py`(`OptionalSkillSource`)에 위치. 카테고리: `autonomous-ai-agents`, `blockchain`, `communication`, `creative`, `devops`, `email`, `health`, `mcp`, `migration`, `mlops`, `productivity`, `research`, `security`, `web-development`.

스킬 PR을 리뷰할 때, 어느 디렉토리를 대상으로 하는지 확인하세요 — 무거운 의존성 또는 니치한 스킬은 `optional-skills/`에 속합니다.

### SKILL.md frontmatter

표준 필드: `name`, `description`, `version`, `platforms` (OS 게이팅 리스트: `[macos]`, `[linux, macos]`, ...), `metadata.hermes.tags`, `metadata.hermes.category`, `metadata.hermes.config` (스킬이 필요로 하는 config.yaml 설정 — `skills.config.<key>` 아래 저장, setup 중 prompt, 로드 시 주입).

---

## 중요한 정책 (Important Policies)

### 프롬프트 캐싱은 깨져선 안 된다

Hermes-Agent는 대화 전체에서 캐싱이 유효하게 유지되도록 보장합니다. 다음과 같은 변경은 **구현하지 마세요**:
- 대화 중간에 과거 context 변경
- 대화 중간에 toolset 변경
- 대화 중간에 메모리 재로드 또는 시스템 프롬프트 재구성

캐시를 깨면 비용이 극적으로 증가합니다. 우리가 context를 변경하는 유일한 경우는 context 압축 중입니다.

시스템 프롬프트 상태(스킬, 도구, 메모리 등)를 변형하는 슬래시 명령은 **cache-aware**여야 합니다: 기본적으로 deferred invalidation(다음 세션에서 적용), 즉시 invalidation을 위한 opt-in `--now` 플래그. 정식 패턴은 `/skills install --now` 참고.

### 백그라운드 프로세스 알림 (Gateway)

`terminal(background=true, notify_on_complete=true)`이 사용되면, 게이트웨이가 프로세스 완료를 감지하고 새 에이전트 턴을 트리거하는 watcher를 실행합니다. 백그라운드 프로세스 메시지의 verbosity는 config.yaml의 `display.background_process_notifications`(또는 `HERMES_BACKGROUND_NOTIFICATIONS` env 변수)로 제어:

- `all` — 실행 중 출력 업데이트 + 최종 메시지 (기본값)
- `result` — 최종 완료 메시지만
- `error` — exit code != 0일 때만 최종 메시지
- `off` — watcher 메시지 전혀 없음

---

## 프로파일(Profiles): 다중 인스턴스 지원

Hermes는 **profiles**를 지원합니다 — 각자 자신의 `HERMES_HOME` 디렉토리(config, API 키, memory, sessions, skills, gateway 등)를 가지는 완전히 격리된 다중 인스턴스.

핵심 메커니즘: `hermes_cli/main.py`의 `_apply_profile_override()`가 모든 모듈 import 전에 `HERMES_HOME`을 설정. 모든 `get_hermes_home()` 참조는 자동으로 활성 프로파일로 scope됩니다.

### 프로파일-안전(profile-safe) 코드의 규칙

1. **모든 HERMES_HOME 경로에 `get_hermes_home()`을 사용하세요.** `hermes_constants`에서 import. 상태를 읽고/쓰는 코드에서 `~/.hermes`나 `Path.home() / ".hermes"`를 절대 하드코딩하지 마세요.
   ```python
   # GOOD
   from hermes_constants import get_hermes_home
   config_path = get_hermes_home() / "config.yaml"

   # BAD — 프로파일을 깨뜨림
   config_path = Path.home() / ".hermes" / "config.yaml"
   ```

2. **사용자에게 보이는 메시지에는 `display_hermes_home()`을 사용하세요.** `hermes_constants`에서 import. 기본은 `~/.hermes`, 프로파일이면 `~/.hermes/profiles/<name>`을 반환.
   ```python
   # GOOD
   from hermes_constants import display_hermes_home
   print(f"Config saved to {display_hermes_home()}/config.yaml")

   # BAD — 프로파일에서 잘못된 경로 표시
   print("Config saved to ~/.hermes/config.yaml")
   ```

3. **모듈 레벨 상수는 괜찮습니다** — import 시점에 `get_hermes_home()`을 캐시하며, 이는 `_apply_profile_override()`가 env 변수를 설정한 *이후*입니다. `Path.home() / ".hermes"`가 아닌 `get_hermes_home()`을 사용하면 됩니다.

4. **`Path.home()`을 mock하는 테스트는 `HERMES_HOME`도 설정해야 합니다** — 코드가 이제 `get_hermes_home()`(env 변수를 읽음)을 사용하기 때문이며, `Path.home() / ".hermes"`가 아닙니다:
   ```python
   with patch.object(Path, "home", return_value=tmp_path), \
        patch.dict(os.environ, {"HERMES_HOME": str(tmp_path / ".hermes")}):
       ...
   ```

5. **게이트웨이 플랫폼 어댑터는 token lock을 사용해야 합니다** — 어댑터가 고유 자격 증명(bot 토큰, API 키)으로 연결한다면, `connect()`/`start()` 메서드에서 `gateway.status`의 `acquire_scoped_lock()`을, `disconnect()`/`stop()`에서 `release_scoped_lock()`을 호출하세요. 이것이 두 프로파일이 같은 자격 증명을 사용하는 것을 방지합니다. 정식 패턴은 `gateway/platforms/telegram.py` 참고.

6. **프로파일 작업은 HERMES_HOME이 아닌 HOME에 앵커링됩니다** — `_get_profiles_root()`는 `get_hermes_home() / "profiles"`가 아닌 `Path.home() / ".hermes" / "profiles"`를 반환합니다. 의도적인 설계 — `hermes -p coder profile list`가 어떤 프로파일이 활성이든 모든 프로파일을 볼 수 있게 합니다.

## 알려진 함정들 (Known Pitfalls)

### `~/.hermes` 경로를 하드코딩하지 마세요
코드 경로에는 `hermes_constants`의 `get_hermes_home()`을, 사용자에게 보이는 print/log 메시지에는 `display_hermes_home()`을 사용하세요. `~/.hermes`를 하드코딩하면 프로파일이 깨집니다 — 각 프로파일은 자신의 `HERMES_HOME` 디렉토리를 가집니다. 이것이 PR #3575에서 수정된 5개 버그의 원인이었습니다.

### 새로운 `simple_term_menu` 사용을 도입하지 마세요
`hermes_cli/main.py`의 기존 호출 사이트는 legacy fallback으로만 남아있습니다; 선호되는 UI는 curses (stdlib)이며, `simple_term_menu`가 tmux/iTerm2의 화살표 키에서 ghost-duplication 렌더링 버그가 있기 때문입니다. 새 인터랙티브 메뉴는 `hermes_cli/curses_ui.py`를 사용해야 합니다 — 정식 패턴은 `hermes_cli/tools_config.py` 참고.

### spinner/display 코드에서 `\033[K` (ANSI erase-to-EOL)를 사용하지 마세요
`prompt_toolkit`의 `patch_stdout` 아래에서 literal `?[K` 텍스트로 leak됩니다. 공백 패딩 사용: `f"\r{line}{' ' * pad}"`.

### `_last_resolved_tool_names`는 `model_tools.py`의 프로세스 전역
`delegate_tool.py`의 `_run_single_child()`가 서브에이전트 실행 주위에서 이 전역을 저장하고 복원합니다. 이 전역을 읽는 새 코드를 추가한다면, child 에이전트 실행 중 일시적으로 stale일 수 있음을 인지하세요.

### schema description에 cross-tool 참조를 하드코딩하지 마세요
도구 schema description은 다른 toolset의 도구를 이름으로 언급해서는 안 됩니다 (예: `browser_navigate`가 "prefer web_search"라고 언급). 그 도구들은 사용 불가능할 수 있고(API 키 누락, toolset 비활성), 모델이 존재하지 않는 도구를 hallucinate해서 호출할 수 있습니다. cross-reference가 필요하다면, `model_tools.py`의 `get_tool_definitions()`에서 동적으로 추가하세요 — 패턴은 `browser_navigate` / `execute_code` 후처리 블록 참고.

### 게이트웨이는 두 개의 메시지 가드(guard)를 가짐 — 둘 다 approval/control 명령을 우회해야 함
에이전트가 실행 중일 때, 메시지는 두 개의 순차적 가드를 통과합니다:
(1) **base 어댑터** (`gateway/platforms/base.py`)는 `session_key in self._active_sessions`일 때 메시지를 `_pending_messages`에 큐잉,
(2) **게이트웨이 러너** (`gateway/run.py`)는 `running_agent.interrupt()`에 도달하기 전에 `/stop`, `/new`, `/queue`, `/status`, `/approve`, `/deny`를 가로챕니다. 에이전트가 블록된 상태에서 러너에 도달해야 하는 새 명령(예: 승인 프롬프트)은 두 가드를 모두 우회해야 하며, `_process_message_background()`(세션 라이프사이클과 race)가 아닌 인라인으로 디스패치되어야 합니다.

### 오래된 브랜치(stale branch)에서의 squash merge가 최근 수정사항을 조용히 되돌릴 수 있음
PR을 squash-merge하기 전에, 브랜치가 `main`과 최신 상태인지 확인하세요(`git fetch origin main && git reset --hard origin/main` worktree에서 한 다음 PR의 커밋들을 재적용). 오래된 브랜치의 무관한 파일 버전이 squash 시 main의 최근 수정사항을 조용히 덮어쓸 수 있습니다. 머지 후 `git diff HEAD~1..HEAD`로 검증하세요 — 예상치 못한 삭제는 red flag입니다.

### E2E 검증 없이 dead code를 wire-in 하지 마세요
한 번도 출시되지 않은 미사용 코드는 이유가 있어서 dead였던 것입니다. 미사용 모듈을 live 코드 경로에 wiring하기 전에, mock이 아닌 실제 import로 임시 `HERMES_HOME`에 대해 실제 resolution chain을 E2E 테스트하세요.

### 테스트는 `~/.hermes/`에 쓰면 안 됨
`tests/conftest.py`의 `_isolate_hermes_home` autouse fixture가 `HERMES_HOME`을 임시 디렉토리로 리다이렉트합니다. 테스트에서 `~/.hermes/` 경로를 절대 하드코딩하지 마세요.

**프로파일 테스트**: 프로파일 기능을 테스트할 때는 `Path.home()`도 mock해서 `_get_profiles_root()`와 `_get_default_hermes_home()`이 임시 디렉토리 안에서 resolve되도록 하세요. `tests/hermes_cli/test_profiles.py`의 패턴 사용:
```python
@pytest.fixture
def profile_env(tmp_path, monkeypatch):
    home = tmp_path / ".hermes"
    home.mkdir()
    monkeypatch.setattr(Path, "home", lambda: tmp_path)
    monkeypatch.setenv("HERMES_HOME", str(home))
    return home
```

---

## 테스팅 (Testing)

**항상 `scripts/run_tests.sh`를 사용하세요** — `pytest`를 직접 호출하지 마세요. 스크립트는 CI와의 hermetic 환경 동등성을 강제합니다(자격 증명 변수 unset, TZ=UTC, LANG=C.UTF-8, GHA ubuntu-latest와 일치하는 4 xdist worker). 16+ 코어 개발자 머신에서 API 키가 설정된 채로 `pytest`를 직접 실행하면 CI와 다르게 동작하여 여러 번의 "로컬에서는 되는데 CI에서 실패" 사고를 일으킨 적이 있습니다(반대도 마찬가지).

```bash
scripts/run_tests.sh                                  # 전체 스위트, CI 동등성
scripts/run_tests.sh tests/gateway/                   # 한 디렉토리
scripts/run_tests.sh tests/agent/test_foo.py::test_x  # 한 테스트
scripts/run_tests.sh -v --tb=long                     # pytest 플래그 통과(pass-through)
```

### 왜 wrapper인가 (그리고 왜 옛날 "그냥 pytest 호출"이 동작 안 하는가)

스크립트가 닫는 5개의 진짜 로컬-vs-CI drift 원인:

| | wrapper 없이 | wrapper로 |
|---|---|---|
| Provider API 키 | env에 있는 그대로 (auto-detect pool) | 모든 `*_API_KEY`/`*_TOKEN`/등 unset |
| HOME / `~/.hermes/` | 진짜 config+auth.json | 테스트당 임시 디렉토리 |
| 타임존 | 로컬 TZ (PDT 등) | UTC |
| 로케일 | 설정된 그대로 | C.UTF-8 |
| xdist worker | `-n auto` = 모든 코어 (워크스테이션에서 20+) | CI와 일치하는 `-n 4` |

`tests/conftest.py`도 1-4번을 autouse fixture로 강제하므로 어떤 pytest 호출(IDE 통합 포함)도 hermetic 동작을 얻습니다 — 하지만 wrapper가 belt-and-suspenders입니다.

### wrapper 없이 실행 (정말 어쩔 수 없을 때만)

wrapper를 사용할 수 없다면(예: Windows나 pytest를 직접 shell하는 IDE 안), 최소한 venv를 활성화하고 `-n 4`를 전달하세요:

```bash
source .venv/bin/activate   # 또는: source venv/bin/activate
python -m pytest tests/ -q -n 4
```

4를 초과하는 worker 개수는 CI에서는 절대 보지 못하는 테스트-순서 flake를 표면화합니다.

변경사항을 push하기 전에 항상 전체 스위트를 실행하세요.

### change-detector 테스트를 작성하지 마세요

테스트가 **change-detector**라는 것은, **변경될 것으로 예상되는** 데이터(모델 카탈로그, config 버전 번호, enumeration 카운트, provider 모델의 하드코딩된 리스트)가 업데이트될 때마다 실패한다는 의미입니다. 이런 테스트는 행위 커버리지를 추가하지 않습니다; 그저 일상적인 소스 업데이트가 CI를 깨뜨리고 엔지니어링 시간을 "fix"에 쓰게 만들 뿐입니다.

**작성하지 마세요:**

```python
# 카탈로그 스냅샷 — 모든 모델 릴리스마다 깨짐
assert "gemini-2.5-pro" in _PROVIDER_MODELS["gemini"]
assert "MiniMax-M2.7" in models

# config 버전 literal — 모든 schema bump마다 깨짐
assert DEFAULT_CONFIG["_config_version"] == 21

# enumeration 카운트 — 스킬/provider가 추가될 때마다 깨짐
assert len(_PROVIDER_MODELS["huggingface"]) == 8
```

**작성하세요:**

```python
# 행위: 카탈로그 plumbing이 동작하기는 하는가?
assert "gemini" in _PROVIDER_MODELS
assert len(_PROVIDER_MODELS["gemini"]) >= 1

# 행위: 마이그레이션이 사용자 버전을 현재 최신으로 bump하는가?
assert raw["_config_version"] == DEFAULT_CONFIG["_config_version"]

# invariant: plan-only 모델이 legacy 리스트로 새지 않는가
assert not (set(moonshot_models) & coding_plan_only_models)

# invariant: 카탈로그의 모든 모델이 context-length 항목을 가지는가
for m in _PROVIDER_MODELS["huggingface"]:
    assert m.lower() in DEFAULT_CONTEXT_LENGTHS_LOWER
```

규칙: 테스트가 현재 데이터의 스냅샷처럼 읽힌다면, 삭제하세요. 두 데이터 조각이 어떻게 관련되어야 하는지에 대한 계약(contract)처럼 읽힌다면, 유지하세요. PR이 새 provider/모델을 추가하고 테스트를 원한다면, 특정 이름이 아니라 관계를 assert하는 테스트를 만드세요(예: "카탈로그 항목들은 모두 context length를 가진다").

리뷰어는 새 change-detector 테스트를 거부해야 하고, 작성자는 리뷰 재요청 전에 invariant로 변환해야 합니다.
