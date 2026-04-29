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

**[Nous Research](https://nousresearch.com)가 만든 자가 개선형 AI 에이전트.** 내장된 학습 루프(learning loop)를 가진 유일한 에이전트로, 경험으로부터 skill을 만들어내고, 사용 중에 이를 개선하며, 스스로 지식을 영속화하도록 nudge하고, 자신의 과거 대화를 검색하며, 세션을 거쳐 사용자가 누구인지에 대한 모델을 점점 더 깊게 구축해 나갑니다. 월 5달러짜리 VPS, GPU 클러스터, 또는 유휴 상태일 때 비용이 거의 들지 않는 serverless 인프라에서 실행할 수 있습니다. 노트북에 묶여 있지 않습니다 — 클라우드 VM에서 작업하는 동안 Telegram으로 대화할 수 있습니다.

원하는 어떤 모델이든 사용하세요 — [Nous Portal](https://portal.nousresearch.com), [OpenRouter](https://openrouter.ai) (200개 이상의 모델), [NVIDIA NIM](https://build.nvidia.com) (Nemotron), [Xiaomi MiMo](https://platform.xiaomimimo.com), [z.ai/GLM](https://z.ai), [Kimi/Moonshot](https://platform.moonshot.ai), [MiniMax](https://www.minimax.io), [Hugging Face](https://huggingface.co), OpenAI, 또는 직접 만든 endpoint까지. `hermes model` 명령어로 전환하세요 — 코드 변경도, lock-in도 없습니다.

<table>
<tr><td><b>진정한 터미널 인터페이스</b></td><td>멀티라인 편집, 슬래시 커맨드 자동완성, 대화 히스토리, 인터럽트 및 리다이렉트, 그리고 스트리밍 도구 출력을 갖춘 완전한 TUI.</td></tr>
<tr><td><b>당신이 있는 곳에서 살아 숨쉽니다</b></td><td>Telegram, Discord, Slack, WhatsApp, Signal, 그리고 CLI — 모두 단일 gateway 프로세스에서 동작합니다. 음성 메모 transcription, 크로스 플랫폼 대화 연속성을 지원합니다.</td></tr>
<tr><td><b>닫힌 학습 루프</b></td><td>주기적인 nudge를 통한 에이전트 큐레이션 메모리. 복잡한 작업 후 자율적인 skill 생성. 사용 중에 스스로 개선되는 skill. 크로스 세션 회상을 위한 LLM 요약 기반 FTS5 세션 검색. <a href="https://github.com/plastic-labs/honcho">Honcho</a> 변증법적(dialectic) 사용자 모델링. <a href="https://agentskills.io">agentskills.io</a> 오픈 표준과 호환됩니다.</td></tr>
<tr><td><b>예약 자동화</b></td><td>모든 플랫폼으로 전달 가능한 내장 cron scheduler. 일일 리포트, 야간 백업, 주간 감사(audit) — 모두 자연어로, 무인 실행됩니다.</td></tr>
<tr><td><b>위임과 병렬화</b></td><td>병렬 워크스트림을 위한 격리된 subagent 생성. RPC를 통해 도구를 호출하는 Python 스크립트를 작성하여, 다단계 파이프라인을 컨텍스트 비용이 들지 않는 턴으로 압축합니다.</td></tr>
<tr><td><b>노트북뿐 아니라 어디서든 실행</b></td><td>여섯 가지 터미널 백엔드 — local, Docker, SSH, Daytona, Singularity, 그리고 Modal. Daytona와 Modal은 serverless 영속성을 제공합니다 — 에이전트의 환경이 유휴 상태일 때 hibernate되었다가 필요할 때 깨어나서, 세션 사이에는 비용이 거의 들지 않습니다. 월 5달러짜리 VPS나 GPU 클러스터에서 실행하세요.</td></tr>
<tr><td><b>리서치 준비 완료</b></td><td>차세대 도구 호출(tool-calling) 모델 학습을 위한 배치 trajectory 생성, Atropos RL 환경, trajectory 압축.</td></tr>
</table>

---

## 빠른 설치

```bash
curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash
```

Linux, macOS, WSL2, 그리고 Termux를 통한 Android에서 동작합니다. 인스톨러가 플랫폼별 설정을 자동으로 처리합니다.

> **Android / Termux:** 검증된 수동 설치 경로는 [Termux 가이드](https://hermes-agent.nousresearch.com/docs/getting-started/termux)에 문서화되어 있습니다. Termux에서는 전체 `.[all]` extra가 현재 Android와 호환되지 않는 음성 의존성을 가져오기 때문에, Hermes는 큐레이션된 `.[termux]` extra를 설치합니다.
>
> **Windows:** 네이티브 Windows는 지원되지 않습니다. [WSL2](https://learn.microsoft.com/en-us/windows/wsl/install)를 설치한 뒤 위 명령어를 실행해 주세요.

설치 후:

```bash
source ~/.bashrc    # 셸 재로드 (또는: source ~/.zshrc)
hermes              # 채팅 시작!
```

---

## 시작하기

```bash
hermes              # Interactive CLI — 대화 시작
hermes model        # LLM provider와 모델 선택
hermes tools        # 활성화할 도구 설정
hermes config set   # 개별 config 값 설정
hermes gateway      # 메시징 gateway 시작 (Telegram, Discord 등)
hermes setup        # 전체 setup 마법사 실행 (모든 항목을 한 번에 설정)
hermes claw migrate # OpenClaw에서 마이그레이션 (OpenClaw 사용자였다면)
hermes update       # 최신 버전으로 업데이트
hermes doctor       # 문제 진단
```

📖 **[전체 문서 →](https://hermes-agent.nousresearch.com/docs/)**

## CLI vs 메시징 빠른 참조

Hermes는 두 가지 진입점을 가집니다: `hermes`로 터미널 UI를 시작하거나, gateway를 실행해 Telegram, Discord, Slack, WhatsApp, Signal, 또는 Email에서 대화할 수 있습니다. 일단 대화에 진입하면, 많은 슬래시 커맨드가 두 인터페이스에서 공유됩니다.

| 동작 | CLI | 메시징 플랫폼 |
|---------|-----|---------------------|
| 채팅 시작 | `hermes` | `hermes gateway setup` + `hermes gateway start` 실행 후, 봇에게 메시지 전송 |
| 새 대화 시작 | `/new` 또는 `/reset` | `/new` 또는 `/reset` |
| 모델 변경 | `/model [provider:model]` | `/model [provider:model]` |
| 페르소나(personality) 설정 | `/personality [name]` | `/personality [name]` |
| 마지막 턴 재시도 또는 취소 | `/retry`, `/undo` | `/retry`, `/undo` |
| 컨텍스트 압축 / 사용량 확인 | `/compress`, `/usage`, `/insights [--days N]` | `/compress`, `/usage`, `/insights [days]` |
| skill 탐색 | `/skills` 또는 `/<skill-name>` | `/<skill-name>` |
| 현재 작업 인터럽트 | `Ctrl+C` 또는 새 메시지 전송 | `/stop` 또는 새 메시지 전송 |
| 플랫폼별 상태 | `/platforms` | `/status`, `/sethome` |

전체 명령어 목록은 [CLI 가이드](https://hermes-agent.nousresearch.com/docs/user-guide/cli)와 [Messaging Gateway 가이드](https://hermes-agent.nousresearch.com/docs/user-guide/messaging)를 참고하세요.

---

## 문서

모든 문서는 **[hermes-agent.nousresearch.com/docs](https://hermes-agent.nousresearch.com/docs/)**에 있습니다:

| 섹션 | 다루는 내용 |
|---------|---------------|
| [Quickstart](https://hermes-agent.nousresearch.com/docs/getting-started/quickstart) | 설치 → 설정 → 첫 대화까지 2분 만에 |
| [CLI Usage](https://hermes-agent.nousresearch.com/docs/user-guide/cli) | 명령어, 키바인딩, 페르소나, 세션 |
| [Configuration](https://hermes-agent.nousresearch.com/docs/user-guide/configuration) | Config 파일, provider, 모델, 모든 옵션 |
| [Messaging Gateway](https://hermes-agent.nousresearch.com/docs/user-guide/messaging) | Telegram, Discord, Slack, WhatsApp, Signal, Home Assistant |
| [Security](https://hermes-agent.nousresearch.com/docs/user-guide/security) | 명령어 승인(approval), DM 페어링, 컨테이너 격리 |
| [Tools & Toolsets](https://hermes-agent.nousresearch.com/docs/user-guide/features/tools) | 40개 이상의 도구, toolset 시스템, 터미널 백엔드 |
| [Skills System](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills) | 절차적(procedural) 메모리, Skills Hub, skill 생성 |
| [Memory](https://hermes-agent.nousresearch.com/docs/user-guide/features/memory) | 영속 메모리, 사용자 프로필, 모범 사례 |
| [MCP Integration](https://hermes-agent.nousresearch.com/docs/user-guide/features/mcp) | 확장 기능을 위한 모든 MCP 서버 연결 |
| [Cron Scheduling](https://hermes-agent.nousresearch.com/docs/user-guide/features/cron) | 플랫폼 전달이 가능한 예약 작업 |
| [Context Files](https://hermes-agent.nousresearch.com/docs/user-guide/features/context-files) | 모든 대화의 형태를 결정하는 프로젝트 컨텍스트 |
| [Architecture](https://hermes-agent.nousresearch.com/docs/developer-guide/architecture) | 프로젝트 구조, 에이전트 루프, 핵심 클래스 |
| [Contributing](https://hermes-agent.nousresearch.com/docs/developer-guide/contributing) | 개발 환경 설정, PR 프로세스, 코드 스타일 |
| [CLI Reference](https://hermes-agent.nousresearch.com/docs/reference/cli-commands) | 모든 명령어와 플래그 |
| [Environment Variables](https://hermes-agent.nousresearch.com/docs/reference/environment-variables) | 완전한 환경변수 레퍼런스 |

---

## OpenClaw에서 마이그레이션

OpenClaw에서 넘어오는 경우, Hermes는 설정, 메모리, skill, 그리고 API 키를 자동으로 가져올 수 있습니다.

**최초 설정 중:** Setup 마법사(`hermes setup`)는 `~/.openclaw`를 자동 감지하여 설정 시작 전에 마이그레이션을 제안합니다.

**설치 후 언제든지:**

```bash
hermes claw migrate              # Interactive 마이그레이션 (full preset)
hermes claw migrate --dry-run    # 마이그레이션될 항목 미리보기
hermes claw migrate --preset user-data   # 시크릿 없이 마이그레이션
hermes claw migrate --overwrite  # 기존 충돌을 덮어쓰기
```

가져오는 항목:
- **SOUL.md** — 페르소나 파일
- **Memories** — MEMORY.md와 USER.md 엔트리
- **Skills** — 사용자 생성 skill → `~/.hermes/skills/openclaw-imports/`
- **Command allowlist** — 승인 패턴
- **메시징 설정** — 플랫폼 config, 허용 사용자, 작업 디렉토리
- **API 키** — allowlist에 등록된 시크릿 (Telegram, OpenRouter, OpenAI, Anthropic, ElevenLabs)
- **TTS 에셋** — workspace 오디오 파일
- **Workspace 명령** — AGENTS.md (`--workspace-target` 사용 시)

모든 옵션은 `hermes claw migrate --help`를 참고하거나, dry-run 미리보기와 함께 인터랙티브 에이전트 가이드 마이그레이션을 수행하는 `openclaw-migration` skill을 사용하세요.

---

## 기여하기

기여를 환영합니다! 개발 환경 설정, 코드 스타일, PR 프로세스에 대한 내용은 [Contributing Guide](https://hermes-agent.nousresearch.com/docs/developer-guide/contributing)를 참고하세요.

기여자를 위한 빠른 시작 — `setup-hermes.sh`로 클론하고 바로 시작:

```bash
git clone https://github.com/NousResearch/hermes-agent.git
cd hermes-agent
./setup-hermes.sh     # uv 설치, venv 생성, .[all] 설치, ~/.local/bin/hermes 심볼릭 링크
./hermes              # venv를 자동 감지, 먼저 `source` 할 필요 없음
```

수동 경로(위와 동일):

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
uv venv venv --python 3.11
source venv/bin/activate
uv pip install -e ".[all,dev]"
scripts/run_tests.sh
```

> **RL Training (선택사항):** RL/Atropos 통합(`environments/`)은 `.[all,dev]`로 가져오는 `atroposlib`와 `tinker` 의존성을 통해 제공됩니다 — 별도의 submodule 설정이 필요 없습니다.

---

## 커뮤니티

- 💬 [Discord](https://discord.gg/NousResearch)
- 📚 [Skills Hub](https://agentskills.io)
- 🐛 [Issues](https://github.com/NousResearch/hermes-agent/issues)
- 🔌 [HermesClaw](https://github.com/AaronWong1999/hermesclaw) — 커뮤니티 WeChat 브릿지: 동일한 WeChat 계정에서 Hermes Agent와 OpenClaw를 함께 실행하세요.

---

## 라이선스

MIT — [LICENSE](LICENSE) 참조.

[Nous Research](https://nousresearch.com)가 만들었습니다.
