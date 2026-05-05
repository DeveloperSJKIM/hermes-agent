<p align="center">
  <img src="assets/banner.png" alt="Hermes Agent" width="100%">
</p>

# Hermes Agent ☤

<p align="center">
  <a href="https://hermes-agent.nousresearch.com/docs/"><img src="https://img.shields.io/badge/Docs-hermes--agent.nousresearch.com-FFD700?style=for-the-badge" alt="Documentation"></a>
  <a href="https://discord.gg/NousResearch"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord"></a>
  <a href="https://github.com/NousResearch/hermes-agent/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="License: MIT"></a>
  <a href="https://nousresearch.com"><img src="https://img.shields.io/badge/Built%20by-Nous%20Research-blueviolet?style=for-the-badge" alt="Built by Nous Research"></a>
</p>

**[Nous Research](https://nousresearch.com)가 만든 자가 개선형(self-improving) AI 에이전트입니다.** 학습 루프(learning loop)가 내장된 유일한 에이전트로, 경험을 통해 스스로 스킬(Skill)을 만들어 내고, 사용 중에 그 스킬을 점점 더 똑똑하게 다듬으며, 알게 된 지식을 잊지 않도록 스스로를 nudge하고, 자신의 과거 대화를 검색하며, 세션을 거치는 동안 여러분이 어떤 사람인지에 대한 이해를 점점 깊이 쌓아갑니다. $5짜리 VPS에서도, GPU 클러스터에서도, 유휴 상태일 때 거의 비용이 들지 않는 serverless 인프라에서도 실행할 수 있습니다. 노트북에 묶여 있지 않습니다 — 클라우드 VM에서 작업이 돌아가는 동안 Telegram으로 대화할 수 있습니다.

원하는 어떤 모델이든 사용하세요 — [Nous Portal](https://portal.nousresearch.com), [OpenRouter](https://openrouter.ai)(200개 이상 모델), [NVIDIA NIM](https://build.nvidia.com)(Nemotron), [Xiaomi MiMo](https://platform.xiaomimimo.com), [z.ai/GLM](https://z.ai), [Kimi/Moonshot](https://platform.moonshot.ai), [MiniMax](https://www.minimax.io), [Hugging Face](https://huggingface.co), OpenAI, 또는 직접 띄운 endpoint까지. `hermes model` 명령어 한 줄로 전환됩니다 — 코드 변경도, 락인(lock-in)도 없습니다.

<table>
<tr><td><b>제대로 된 터미널 인터페이스</b></td><td>멀티라인 편집, 슬래시 커맨드 자동완성, 대화 히스토리, 인터럽트 후 방향 전환(interrupt-and-redirect), 그리고 스트리밍 도구 출력까지 갖춘 풀(full) TUI.</td></tr>
<tr><td><b>여러분이 있는 곳 어디든 함께</b></td><td>Telegram, Discord, Slack, WhatsApp, Signal, 그리고 CLI — 단일 게이트웨이 프로세스에서 모두 동작합니다. 음성 메모 transcription과 플랫폼을 넘나드는 대화 연속성을 지원합니다.</td></tr>
<tr><td><b>자체 완결된 학습 루프</b></td><td>주기적인 nudge로 에이전트가 직접 큐레이션하는 메모리. 복잡한 작업이 끝나면 자율적으로 새 스킬을 만들어 냅니다. 스킬은 사용되는 동안 스스로 개선됩니다. 세션 간 회상을 위해 LLM 요약과 결합한 FTS5 세션 검색. <a href="https://github.com/plastic-labs/honcho">Honcho</a>의 변증법적(dialectic) 사용자 모델링. <a href="https://agentskills.io">agentskills.io</a> 오픈 표준과 호환됩니다.</td></tr>
<tr><td><b>스케줄링된 자동화</b></td><td>플랫폼 어디로든 결과를 전달할 수 있는 내장 cron 스케줄러. 일일 리포트, 야간 백업, 주간 감사(audit) — 전부 자연어 한 문장으로, 무인(unattended)으로 돌아갑니다.</td></tr>
<tr><td><b>위임하고 병렬화합니다</b></td><td>병렬 워크스트림(workstream)을 위한 격리된 서브에이전트(subagent) 생성. 도구를 RPC로 호출하는 Python 스크립트를 작성해 멀티스텝 파이프라인을 컨텍스트 비용이 거의 0인 한 턴으로 압축할 수 있습니다.</td></tr>
<tr><td><b>노트북에 묶이지 않고, 어디서나 실행</b></td><td>여섯 가지 터미널 백엔드 — local, Docker, SSH, Daytona, Singularity, 그리고 Modal. Daytona와 Modal은 serverless 영속성(persistence)까지 제공합니다 — 에이전트의 환경이 유휴 상태일 때 hibernate 되었다가 필요한 순간 깨어나므로, 세션 사이에는 비용이 거의 들지 않습니다. $5짜리 VPS든 GPU 클러스터든 어디서든 실행하세요.</td></tr>
<tr><td><b>리서치(연구)에 바로 활용</b></td><td>차세대 도구 호출(tool-calling) 모델 학습을 위한 배치(batch) 트래젝토리 생성, Atropos RL 환경, 그리고 트래젝토리 압축까지 지원합니다.</td></tr>
</table>

---

## 빠른 설치

```bash
curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash
```

Linux, macOS, WSL2, 그리고 Termux를 통한 Android에서 동작합니다. 인스톨러가 플랫폼별 셋업을 알아서 처리해 줍니다.

> **Android / Termux:** 검증된 수동 설치 경로는 [Termux 가이드](https://hermes-agent.nousresearch.com/docs/getting-started/termux)에 정리되어 있습니다. Termux에서는 전체 `.[all]` extra가 현재 Android와 호환되지 않는 음성(voice) 의존성을 가져오기 때문에, Hermes는 큐레이션된 `.[termux]` extra를 설치합니다.
>
> **Windows:** 네이티브 Windows는 지원하지 않습니다. [WSL2](https://learn.microsoft.com/en-us/windows/wsl/install)를 설치한 뒤 위 명령어를 실행해 주세요.

설치 후:

```bash
source ~/.bashrc    # 셸 다시 로드 (zsh라면: source ~/.zshrc)
hermes              # 채팅 시작!
```

---

## 시작하기

```bash
hermes              # 인터랙티브 CLI — 대화 시작
hermes model        # LLM provider와 모델 선택
hermes tools        # 어떤 도구를 활성화할지 설정
hermes config set   # 개별 config 값 설정
hermes gateway      # 메시징 게이트웨이 시작 (Telegram, Discord 등)
hermes setup        # 전체 셋업 위저드 실행 (모든 항목을 한 번에 설정)
hermes claw migrate # OpenClaw에서 마이그레이션 (OpenClaw 사용자였다면)
hermes update       # 최신 버전으로 업데이트
hermes doctor       # 문제 진단
```

📖 **[전체 문서 →](https://hermes-agent.nousresearch.com/docs/)**

## CLI vs 메시징 빠른 참조

Hermes는 두 가지 진입점(entry point)을 가집니다: `hermes`로 터미널 UI를 띄우거나, 게이트웨이를 실행해 Telegram, Discord, Slack, WhatsApp, Signal, 또는 Email에서 대화할 수 있습니다. 일단 대화에 진입하고 나면 많은 슬래시 커맨드가 두 인터페이스에서 공통으로 동작합니다.

| 동작 | CLI | 메시징 플랫폼 |
|---------|-----|---------------------|
| 채팅 시작 | `hermes` | `hermes gateway setup` 후 `hermes gateway start` 실행, 그다음 봇에게 메시지 전송 |
| 새 대화 시작 | `/new` 또는 `/reset` | `/new` 또는 `/reset` |
| 모델 변경 | `/model [provider:model]` | `/model [provider:model]` |
| 페르소나(personality) 설정 | `/personality [name]` | `/personality [name]` |
| 마지막 턴 재시도 또는 되돌리기 | `/retry`, `/undo` | `/retry`, `/undo` |
| 컨텍스트 압축 / 사용량 확인 | `/compress`, `/usage`, `/insights [--days N]` | `/compress`, `/usage`, `/insights [days]` |
| 스킬 둘러보기 | `/skills` 또는 `/<skill-name>` | `/<skill-name>` |
| 현재 작업 인터럽트 | `Ctrl+C` 또는 새 메시지 전송 | `/stop` 또는 새 메시지 전송 |
| 플랫폼별 상태 확인 | `/platforms` | `/status`, `/sethome` |

전체 명령어 목록은 [CLI 가이드](https://hermes-agent.nousresearch.com/docs/user-guide/cli)와 [Messaging Gateway 가이드](https://hermes-agent.nousresearch.com/docs/user-guide/messaging)를 참고하세요.

---

## 문서

모든 문서는 **[hermes-agent.nousresearch.com/docs](https://hermes-agent.nousresearch.com/docs/)**에 있습니다:

| 섹션 | 다루는 내용 |
|---------|---------------|
| [Quickstart](https://hermes-agent.nousresearch.com/docs/getting-started/quickstart) | 설치 → 셋업 → 첫 대화까지 2분 안에 |
| [CLI Usage](https://hermes-agent.nousresearch.com/docs/user-guide/cli) | 명령어, 키바인딩, 페르소나, 세션 |
| [Configuration](https://hermes-agent.nousresearch.com/docs/user-guide/configuration) | Config 파일, provider, 모델, 모든 옵션 |
| [Messaging Gateway](https://hermes-agent.nousresearch.com/docs/user-guide/messaging) | Telegram, Discord, Slack, WhatsApp, Signal, Home Assistant |
| [Security](https://hermes-agent.nousresearch.com/docs/user-guide/security) | 명령어 승인(approval), DM 페어링(pairing), 컨테이너 격리 |
| [Tools & Toolsets](https://hermes-agent.nousresearch.com/docs/user-guide/features/tools) | 40개 이상의 도구, toolset 시스템, 터미널 백엔드 |
| [Skills System](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills) | 절차적(procedural) 메모리, Skills Hub, 스킬 만들기 |
| [Memory](https://hermes-agent.nousresearch.com/docs/user-guide/features/memory) | 영속(persistent) 메모리, 사용자 프로필, 베스트 프랙티스 |
| [MCP Integration](https://hermes-agent.nousresearch.com/docs/user-guide/features/mcp) | 어떤 MCP 서버든 연결해 기능 확장 |
| [Cron Scheduling](https://hermes-agent.nousresearch.com/docs/user-guide/features/cron) | 플랫폼 전송이 가능한 스케줄링된 작업 |
| [Context Files](https://hermes-agent.nousresearch.com/docs/user-guide/features/context-files) | 모든 대화의 흐름을 결정짓는 프로젝트 컨텍스트 |
| [Architecture](https://hermes-agent.nousresearch.com/docs/developer-guide/architecture) | 프로젝트 구조, 에이전트 루프, 핵심 클래스 |
| [Contributing](https://hermes-agent.nousresearch.com/docs/developer-guide/contributing) | 개발 환경 셋업, PR 프로세스, 코드 스타일 |
| [CLI Reference](https://hermes-agent.nousresearch.com/docs/reference/cli-commands) | 모든 명령어와 플래그 |
| [Environment Variables](https://hermes-agent.nousresearch.com/docs/reference/environment-variables) | 전체 환경 변수 레퍼런스 |

---

## OpenClaw에서 마이그레이션

OpenClaw에서 넘어오는 사용자라면, Hermes가 설정, 메모리, 스킬, 그리고 API 키를 자동으로 가져올 수 있습니다.

**최초 셋업 중:** 셋업 위저드(`hermes setup`)가 `~/.openclaw`를 자동으로 감지하고, 설정을 시작하기 전에 마이그레이션을 제안합니다.

**설치 후 언제든지:**

```bash
hermes claw migrate              # 인터랙티브 마이그레이션 (full preset)
hermes claw migrate --dry-run    # 마이그레이션될 항목 미리보기
hermes claw migrate --preset user-data   # 시크릿 제외하고 마이그레이션
hermes claw migrate --overwrite  # 기존 충돌 항목을 덮어쓰기
```

가져오는 항목:
- **SOUL.md** — 페르소나 파일
- **메모리** — MEMORY.md와 USER.md 항목
- **스킬** — 사용자가 만든 스킬 → `~/.hermes/skills/openclaw-imports/`
- **명령어 allowlist** — 승인 패턴
- **메시징 설정** — 플랫폼 config, 허용 사용자 목록, 작업 디렉토리
- **API 키** — allowlist에 등록된 시크릿 (Telegram, OpenRouter, OpenAI, Anthropic, ElevenLabs)
- **TTS 에셋** — 워크스페이스 오디오 파일
- **워크스페이스 인스트럭션** — AGENTS.md (`--workspace-target` 사용 시)

모든 옵션은 `hermes claw migrate --help`를 참고하거나, dry-run 미리보기를 곁들여 에이전트가 안내해 주는 인터랙티브 마이그레이션을 원한다면 `openclaw-migration` 스킬을 사용하세요.

---

## 기여하기

기여를 환영합니다! 개발 환경 셋업, 코드 스타일, PR 프로세스에 대한 안내는 [Contributing Guide](https://hermes-agent.nousresearch.com/docs/developer-guide/contributing)를 참고하세요.

기여자를 위한 빠른 시작 — `setup-hermes.sh` 한 방으로 클론하고 바로 시작:

```bash
git clone https://github.com/NousResearch/hermes-agent.git
cd hermes-agent
./setup-hermes.sh     # uv 설치, venv 생성, .[all] 설치, ~/.local/bin/hermes 심볼릭 링크 생성
./hermes              # venv를 자동으로 감지하므로 먼저 `source` 할 필요 없음
```

수동 설치 경로 (위와 동일한 결과):

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
uv venv venv --python 3.11
source venv/bin/activate
uv pip install -e ".[all,dev]"
scripts/run_tests.sh
```

> **RL Training (선택사항):** RL/Atropos 통합(`environments/`)은 `.[all,dev]`로 함께 가져오는 `atroposlib`와 `tinker` 의존성으로 제공됩니다 — 별도의 submodule 셋업이 필요 없습니다.

---

## 커뮤니티

- 💬 [Discord](https://discord.gg/NousResearch)
- 📚 [Skills Hub](https://agentskills.io)
- 🐛 [Issues](https://github.com/NousResearch/hermes-agent/issues)
- 🔌 [HermesClaw](https://github.com/AaronWong1999/hermesclaw) — 커뮤니티 WeChat 브릿지: 같은 WeChat 계정에서 Hermes Agent와 OpenClaw를 함께 운영할 수 있습니다.

---

## 라이선스

MIT — [LICENSE](LICENSE) 참조.

[Nous Research](https://nousresearch.com)가 만들었습니다.
