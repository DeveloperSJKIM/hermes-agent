# Hermes Agent v0.9.0 (v2026.4.13)

**릴리스 날짜:** 2026년 4월 13일
**v0.8.0 이후:** 487 commit · 269 merged PR · 167 해결된 이슈 · 493개 파일 변경 · 63,281 insertion · 24명 기여자

> The everywhere 릴리스 — Hermes가 Termux/Android와 함께 모바일로 진출, iMessage 및 WeChat 추가, OpenAI 및 Anthropic용 Fast Mode 출시, 백그라운드 프로세스 모니터링 도입, 에이전트 관리용 로컬 웹 대시보드 출시, 16개 지원 플랫폼 전반의 가장 깊은 보안 강화 패스 제공.

---

## ✨ 주요 기능

- **로컬 웹 대시보드** — Hermes Agent를 로컬에서 관리하기 위한 새 브라우저 기반 대시보드. 깔끔한 웹 인터페이스에서 config 파일이나 터미널 없이 설정 구성, 세션 모니터링, skill 탐색, gateway 관리. Hermes 시작에 가장 쉬운 방법.

- **Fast Mode (`/fast`)** — OpenAI 및 Anthropic 모델용 우선 처리. 지원 모델(GPT-5.4, Codex, Claude)에서 훨씬 낮은 latency를 위해 우선 큐를 통해 라우팅하기 위해 `/fast` 토글. 모든 OpenAI Priority Processing 모델 및 Anthropic의 fast tier로 확장. ([#6875](https://github.com/NousResearch/hermes-agent/pull/6875), [#6960](https://github.com/NousResearch/hermes-agent/pull/6960), [#7037](https://github.com/NousResearch/hermes-agent/pull/7037))

- **BlueBubbles를 통한 iMessage** — BlueBubbles를 통한 풀 iMessage 통합으로 Hermes를 Apple 메시징 생태계로 가져옴. 자동 webhook 등록, setup wizard 통합, 크래시 복원력. ([#6437](https://github.com/NousResearch/hermes-agent/pull/6437), [#6460](https://github.com/NousResearch/hermes-agent/pull/6460), [#6494](https://github.com/NousResearch/hermes-agent/pull/6494))

- **WeChat (Weixin) 및 WeCom 콜백 모드** — iLink Bot API를 통한 native WeChat 지원 및 자체 빌드 엔터프라이즈 앱용 새 WeCom 콜백 모드 어댑터. 스트리밍 cursor, 미디어 업로드, markdown 링크 처리, atomic 상태 영속화. Hermes가 이제 중국 메시징 생태계를 end-to-end로 커버. ([#7166](https://github.com/NousResearch/hermes-agent/pull/7166), [#7943](https://github.com/NousResearch/hermes-agent/pull/7943))

- **Termux / Android 지원** — Termux를 통해 Android에서 Hermes native 실행. 적응된 설치 path, 모바일 화면용 TUI 최적화, voice 백엔드 지원, on-device에서 작동하는 `/image` 명령. ([#6834](https://github.com/NousResearch/hermes-agent/pull/6834))

- **백그라운드 프로세스 모니터링 (`watch_patterns`)** — 백그라운드 프로세스 출력에서 watch할 패턴 설정 및 매치 시 실시간 알림. 에러 모니터링, 특정 이벤트("listening on port") 대기, 빌드 로그 watch — 모두 폴링 없이. ([#7635](https://github.com/NousResearch/hermes-agent/pull/7635))

- **Native xAI 및 Xiaomi MiMo Provider** — xAI (Grok) 및 Xiaomi MiMo용 first-class provider 지원, direct API 접근, 모델 카탈로그, setup wizard 통합. portal 요청 지원이 있는 Qwen OAuth 추가. ([#7372](https://github.com/NousResearch/hermes-agent/pull/7372), [#7855](https://github.com/NousResearch/hermes-agent/pull/7855))

- **플러그블한 Context Engine** — Context 관리가 이제 `hermes plugins`를 통한 플러그블한 슬롯. 매 턴마다 agent가 보는 것을 제어하는 커스텀 context engine 스왑 — 필터링, 요약, 또는 도메인별 context 주입. ([#7464](https://github.com/NousResearch/hermes-agent/pull/7464))

- **통합된 프록시 지원** — 모든 gateway 플랫폼 전반의 SOCKS 프록시, `DISCORD_PROXY`, 시스템 프록시 자동 감지. 기업 방화벽 뒤의 Hermes가 그냥 작동. ([#6814](https://github.com/NousResearch/hermes-agent/pull/6814))

- **포괄적 보안 강화** — 체크포인트 매니저의 path traversal 보호, 샌드박스 쓰기의 shell injection 무력화, Slack 이미지 업로드의 SSRF 리다이렉트 가드, Twilio webhook 시그니처 검증 (SMS RCE 수정), API 서버 auth 강제, git 인자 injection 방지, approval 버튼 인증. ([#7933](https://github.com/NousResearch/hermes-agent/pull/7933), [#7944](https://github.com/NousResearch/hermes-agent/pull/7944), [#7940](https://github.com/NousResearch/hermes-agent/pull/7940), [#7151](https://github.com/NousResearch/hermes-agent/pull/7151), [#7156](https://github.com/NousResearch/hermes-agent/pull/7156))

- **`hermes backup` 및 `hermes import`** — Hermes 설정, 세션, skill, 메모리의 풀 백업 및 복원. 머신 간 마이그레이션 또는 주요 변경 전 스냅샷 생성. ([#7997](https://github.com/NousResearch/hermes-agent/pull/7997))

- **16개 지원 플랫폼** — Telegram, Discord, Slack, WhatsApp, Signal, Matrix, Email, SMS, DingTalk, Feishu, WeCom, Mattermost, Home Assistant, Webhook에 BlueBubbles (iMessage)와 WeChat 합류로 Hermes가 이제 16개 메시징 플랫폼에서 즉시 실행.

- **`/debug` 및 `hermes debug share`** — 새 디버깅 툴킷: 모든 플랫폼의 빠른 진단을 위한 `/debug` 슬래시 명령, 트러블슈팅 시 쉬운 공유를 위한 pastebin에 풀 디버그 보고서를 업로드하는 `hermes debug share`. ([#8681](https://github.com/NousResearch/hermes-agent/pull/8681))

---

## 🏗️ 코어 에이전트 및 아키텍처

### Provider 및 모델 지원
- **Native xAI (Grok) provider** + direct API 접근 및 모델 카탈로그 ([#7372](https://github.com/NousResearch/hermes-agent/pull/7372))
- **first-class provider로서 Xiaomi MiMo** — setup wizard, 모델 카탈로그, 빈 응답 복구 ([#7855](https://github.com/NousResearch/hermes-agent/pull/7855))
- **Qwen OAuth provider** + portal 요청 지원 ([#6282](https://github.com/NousResearch/hermes-agent/pull/6282))
- **Fast Mode** — OpenAI Priority Processing + Anthropic fast tier용 `/fast` 토글 ([#6875](https://github.com/NousResearch/hermes-agent/pull/6875), [#6960](https://github.com/NousResearch/hermes-agent/pull/6960), [#7037](https://github.com/NousResearch/hermes-agent/pull/7037))
- **smart 페일오버 결정용 구조화된 API 에러 분류** ([#6514](https://github.com/NousResearch/hermes-agent/pull/6514))
- **/usage에 표시된 rate limit 헤더 캡처** ([#6541](https://github.com/NousResearch/hermes-agent/pull/6541))
- **profile 이름에서 파생된 API 서버 모델 이름** ([#6857](https://github.com/NousResearch/hermes-agent/pull/6857))
- **/model 리스팅 및 해석에 포함된 커스텀 provider** ([#7088](https://github.com/NousResearch/hermes-agent/pull/7088))
- **사용자에게 보이는 상태로 반복된 빈 응답에 fallback provider 활성화** ([#7505](https://github.com/NousResearch/hermes-agent/pull/7505))
- **모델 전환 시 OpenRouter 변형 태그**(`:free`, `:extended`, `:fast`) 보존 ([#6383](https://github.com/NousResearch/hermes-agent/pull/6383))
- **credential 소진 TTL** 24시간 → 1시간 감소 ([#6504](https://github.com/NousResearch/hermes-agent/pull/6504))
- **OAuth credential 라이프사이클** 강화 — stale pool key, auth.json sync, Codex CLI race 수정 ([#6874](https://github.com/NousResearch/hermes-agent/pull/6874))
- reasoning 모델용 빈 응답 복구 (MiMo, Qwen, GLM) ([#8609](https://github.com/NousResearch/hermes-agent/pull/8609))
- MiniMax context length, thinking 가드, endpoint 수정 ([#6082](https://github.com/NousResearch/hermes-agent/pull/6082), [#7126](https://github.com/NousResearch/hermes-agent/pull/7126))
- probe 및 캐시를 통한 Z.AI endpoint 자동 감지 ([#5763](https://github.com/NousResearch/hermes-agent/pull/5763))

### Agent Loop 및 Conversation
- **`hermes plugins`를 통한 플러그블한 context engine 슬롯** ([#7464](https://github.com/NousResearch/hermes-agent/pull/7464))
- **백그라운드 프로세스 모니터링** — 실시간 출력 알림용 `watch_patterns` ([#7635](https://github.com/NousResearch/hermes-agent/pull/7635))
- **개선된 context 압축** — 더 높은 한도, tool 추적, 저하 경고, 토큰 budget tail 보호 ([#6395](https://github.com/NousResearch/hermes-agent/pull/6395), [#6453](https://github.com/NousResearch/hermes-agent/pull/6453))
- **`/compress <focus>`** — focus 토픽이 있는 가이드된 압축 ([#8017](https://github.com/NousResearch/hermes-agent/pull/8017))
- **계층화된 context 압력 경고** + gateway dedup ([#6411](https://github.com/NousResearch/hermes-agent/pull/6411))
- **타임아웃 escalation 전 단계화된 inactivity 경고** ([#6387](https://github.com/NousResearch/hermes-agent/pull/6387))
- **agent가 task 중간에 멈추는 것 방지** — 압축 floor, budget 개편, 활동 추적 ([#7983](https://github.com/NousResearch/hermes-agent/pull/7983))
- **`delegate_task` 중 부모로 child 활동 전파** ([#7295](https://github.com/NousResearch/hermes-agent/pull/7295))
- **truncated streaming 도구 호출 감지** 실행 전 ([#6847](https://github.com/NousResearch/hermes-agent/pull/6847))
- 빈 응답 retry (nudge로 3회 시도) ([#6488](https://github.com/NousResearch/hermes-agent/pull/6488))
- 메시지 truncation 방지를 위한 적응형 streaming backoff + cursor strip ([#7683](https://github.com/NousResearch/hermes-agent/pull/7683))
- 압축이 stale persisted config 대신 라이브 세션 모델 사용 ([#8258](https://github.com/NousResearch/hermes-agent/pull/8258))
- Gemma 4 응답에서 `<thought>` 태그 제거 ([#8562](https://github.com/NousResearch/hermes-agent/pull/8562))
- 산문의 `<think>`가 응답 출력 억제하는 것 방지 ([#6968](https://github.com/NousResearch/hermes-agent/pull/6968))
- agent loop에 turn-exit 진단 로깅 ([#6549](https://github.com/NousResearch/hermes-agent/pull/6549))
- 크로스 세션 누출 방지를 위해 도구 인터럽트 시그널을 thread별로 범위 지정 ([#7930](https://github.com/NousResearch/hermes-agent/pull/7930))

### 메모리 및 세션
- **Hindsight memory plugin** — 기능 parity, setup wizard, config 개선 — @nicoloboschi ([#6428](https://github.com/NousResearch/hermes-agent/pull/6428))
- **Honcho** — tools 모드용 opt-in `initOnSessionStart` — @Kathie-yu ([#6995](https://github.com/NousResearch/hermes-agent/pull/6995))
- prune/delete에서 cascade 삭제 대신 child 고아 처리 ([#6513](https://github.com/NousResearch/hermes-agent/pull/6513))
- Doctor 명령이 활성 memory provider만 검사 ([#6285](https://github.com/NousResearch/hermes-agent/pull/6285))

---

## 📱 메시징 플랫폼 (Gateway)

### 새 플랫폼
- **BlueBubbles (iMessage)** — 자동 webhook 등록, setup wizard, 크래시 복원력을 갖춘 풀 어댑터 ([#6437](https://github.com/NousResearch/hermes-agent/pull/6437), [#6460](https://github.com/NousResearch/hermes-agent/pull/6460), [#6494](https://github.com/NousResearch/hermes-agent/pull/6494), [#7107](https://github.com/NousResearch/hermes-agent/pull/7107))
- **Weixin (WeChat)** — streaming, 미디어 업로드, markdown 링크가 있는 iLink Bot API를 통한 native 지원 ([#7166](https://github.com/NousResearch/hermes-agent/pull/7166), [#8665](https://github.com/NousResearch/hermes-agent/pull/8665))
- **WeCom 콜백 모드** — atomic 상태 영속화가 있는 자체 빌드 엔터프라이즈 앱 어댑터 ([#7943](https://github.com/NousResearch/hermes-agent/pull/7943), [#7928](https://github.com/NousResearch/hermes-agent/pull/7928))

### Discord
- **Allowed channels whitelist** config — @jarvis-phw ([#7044](https://github.com/NousResearch/hermes-agent/pull/7044))
- **Forum 채널 토픽 상속** 스레드 세션에서 — @hermes-agent-dhabibi ([#6377](https://github.com/NousResearch/hermes-agent/pull/6377))
- **DISCORD_REPLY_TO_MODE** 설정 ([#6333](https://github.com/NousResearch/hermes-agent/pull/6333))
- `.log` 첨부 수락, 문서 크기 한도 증가 — @kira-ariaki ([#6467](https://github.com/NousResearch/hermes-agent/pull/6467))
- 슬래시 sync에서 readiness 분리 ([#8016](https://github.com/NousResearch/hermes-agent/pull/8016))

### Slack
- **통합된 Slack 개선** — 7개 커뮤니티 PR 한 번에 추출 ([#6809](https://github.com/NousResearch/hermes-agent/pull/6809))
- 어시스턴트 스레드 라이프사이클 이벤트 처리 ([#6433](https://github.com/NousResearch/hermes-agent/pull/6433))

### Matrix
- **matrix-nio에서 mautrix-python으로 마이그레이션** ([#7518](https://github.com/NousResearch/hermes-agent/pull/7518))
- pickle 교체하는 SQLite crypto store (E2EE 복호화 수정) — @alt-glitch ([#7981](https://github.com/NousResearch/hermes-agent/pull/7981))
- E2EE 마이그레이션용 cross-signing recovery key 검증 ([#8282](https://github.com/NousResearch/hermes-agent/pull/8282))
- Feishu용 DM mention 스레드 + 그룹 채팅 이벤트 ([#7423](https://github.com/NousResearch/hermes-agent/pull/7423))

### Gateway Core
- **통합된 프록시 지원** — macOS 자동 감지가 있는 SOCKS, DISCORD_PROXY, 다중 플랫폼 ([#6814](https://github.com/NousResearch/hermes-agent/pull/6814))
- **Inbound 텍스트 batching** Discord, Matrix, WeCom용 + 적응형 지연 ([#6979](https://github.com/NousResearch/hermes-agent/pull/6979))
- **채팅 플랫폼의 자연스러운 mid-turn 어시스턴트 메시지 표면화** ([#7978](https://github.com/NousResearch/hermes-agent/pull/7978))
- **WSL 인지 gateway** + 스마트 systemd 감지 ([#7510](https://github.com/NousResearch/hermes-agent/pull/7510))
- **setup wizard에 누락된 모든 플랫폼 추가** ([#7949](https://github.com/NousResearch/hermes-agent/pull/7949))
- **per-platform `tool_progress` override** ([#6348](https://github.com/NousResearch/hermes-agent/pull/6348))
- **설정 가능한 'still working' 알림 인터벌** ([#8572](https://github.com/NousResearch/hermes-agent/pull/8572))
- 메시지 간 `/model` 전환 영속화 ([#7081](https://github.com/NousResearch/hermes-agent/pull/7081))
- 턴 간 `/usage`가 rate limit, 비용, 토큰 세부 정보 표시 ([#7038](https://github.com/NousResearch/hermes-agent/pull/7038))
- 재시작 전 in-flight 작업 drain ([#7503](https://github.com/NousResearch/hermes-agent/pull/7503))
- 실패한 실행 시 캐시된 agent를 evict하지 않음 — MCP 재시작 루프 방지 ([#7539](https://github.com/NousResearch/hermes-agent/pull/7539))
- `os.environ` 세션 상태를 `contextvars`로 교체 ([#7454](https://github.com/NousResearch/hermes-agent/pull/7454))
- 하드코딩된 리스트 대신 enum에서 채널 디렉토리 플랫폼 파생 ([#7450](https://github.com/NousResearch/hermes-agent/pull/7450))
- 캐싱 전 이미지 다운로드 검증 (크로스 플랫폼) ([#7125](https://github.com/NousResearch/hermes-agent/pull/7125))
- 모든 플랫폼용 크로스 플랫폼 webhook delivery ([#7095](https://github.com/NousResearch/hermes-agent/pull/7095))
- Cron Discord thread_id delivery 지원 ([#7106](https://github.com/NousResearch/hermes-agent/pull/7106))
- Feishu QR 기반 봇 온보딩 ([#8570](https://github.com/NousResearch/hermes-agent/pull/8570))
- 활성 profile에 범위 지정된 Gateway 상태 ([#7951](https://github.com/NousResearch/hermes-agent/pull/7951))
- 백그라운드 프로세스 알림이 거짓 페어링 요청 트리거 방지 ([#6434](https://github.com/NousResearch/hermes-agent/pull/6434))

---

## 🖥️ CLI 및 사용자 경험

### 인터랙티브 CLI
- **Termux / Android 지원** — 적응된 설치 path, TUI, voice, `/image` ([#6834](https://github.com/NousResearch/hermes-agent/pull/6834))
- **provider → 모델 선택용 native `/model` picker 모달** ([#8003](https://github.com/NousResearch/hermes-agent/pull/8003))
- **TUI spinner의 라이브 per-tool 경과 타이머 복원** ([#7359](https://github.com/NousResearch/hermes-agent/pull/7359))
- **TUI의 누적된 도구 progress scrollback** ([#8201](https://github.com/NousResearch/hermes-agent/pull/8201))
- **새 세션 시작 시 랜덤 팁** (CLI + gateway, 279개 팁) ([#8225](https://github.com/NousResearch/hermes-agent/pull/8225), [#8237](https://github.com/NousResearch/hermes-agent/pull/8237))
- **`hermes dump`** — 디버깅용 복사-붙여넣기 가능한 setup 요약 ([#6550](https://github.com/NousResearch/hermes-agent/pull/6550))
- **`hermes backup` / `hermes import`** — 풀 config 백업 및 복원 ([#7997](https://github.com/NousResearch/hermes-agent/pull/7997))
- **시스템 prompt의 WSL 환경 hint** ([#8285](https://github.com/NousResearch/hermes-agent/pull/8285))
- **profile 생성 UX** — SOUL.md seed + credential 경고 ([#8553](https://github.com/NousResearch/hermes-agent/pull/8553))
- shell 인지 sudo 감지, 빈 패스워드 지원 ([#6517](https://github.com/NousResearch/hermes-agent/pull/6517))
- escape 시퀀스 누출 방지를 위해 curses/터미널 메뉴 후 stdin flush ([#7167](https://github.com/NousResearch/hermes-agent/pull/7167))
- prompt_toolkit 시작에서 broken stdin 처리 ([#8560](https://github.com/NousResearch/hermes-agent/pull/8560))

### 셋업 및 설정
- **per-platform 표시 verbosity** 설정 ([#8006](https://github.com/NousResearch/hermes-agent/pull/8006))
- **세션 context 및 필터링이 있는 컴포넌트별 로깅** ([#7991](https://github.com/NousResearch/hermes-agent/pull/7991))
- **`network.force_ipv4`** IPv6 타임아웃 이슈 수정용 config ([#8196](https://github.com/NousResearch/hermes-agent/pull/8196))
- **메시지 공백 및 JSON 형식 표준화** ([#7988](https://github.com/NousResearch/hermes-agent/pull/7988))
- **마이그레이션 중 OpenClaw → Hermes 리브랜딩** ([#8210](https://github.com/NousResearch/hermes-agent/pull/8210))
- 보조 설정용 env var 대신 config.yaml 우선 ([#7889](https://github.com/NousResearch/hermes-agent/pull/7889))
- setup provider 흐름 강화 + 라이브 OpenRouter 카탈로그 refresh ([#7078](https://github.com/NousResearch/hermes-agent/pull/7078))
- 모든 표면의 reasoning effort 순서 정규화 ([#6804](https://github.com/NousResearch/hermes-agent/pull/6804))
- 죽은 `LLM_MODEL` env var 제거 + stale 항목 정리용 마이그레이션 ([#6543](https://github.com/NousResearch/hermes-agent/pull/6543))
- `/prompt` 슬래시 명령 제거 — prefix 확장 footgun ([#6752](https://github.com/NousResearch/hermes-agent/pull/6752))
- 권한 override용 `HERMES_HOME_MODE` env var — @ygd58 ([#6993](https://github.com/NousResearch/hermes-agent/pull/6993))
- 모델 config가 비어있을 때 기본 모델로 fallback ([#8303](https://github.com/NousResearch/hermes-agent/pull/8303))
- 압축 모델 context가 너무 작을 때 경고 ([#7894](https://github.com/NousResearch/hermes-agent/pull/7894))

---

## 🔧 도구 시스템

### 환경 및 실행
- **환경용 통합된 spawn-per-call 실행 레이어** ([#6343](https://github.com/NousResearch/hermes-agent/pull/6343))
- **mtime 추적, 삭제, transactional 상태가 있는 통합된 파일 sync** ([#7087](https://github.com/NousResearch/hermes-agent/pull/7087))
- **영구 샌드박스 env**가 턴 간 살아남음 ([#6412](https://github.com/NousResearch/hermes-agent/pull/6412))
- **SSH/Modal 백엔드용 tar pipe를 통한 일괄 파일 sync** — @alt-glitch ([#8014](https://github.com/NousResearch/hermes-agent/pull/8014))
- **Daytona** — 일괄 업로드, config 브릿지, silent 디스크 cap ([#7538](https://github.com/NousResearch/hermes-agent/pull/7538))
- 세션 deadlock 방지를 위한 foreground 타임아웃 cap ([#7082](https://github.com/NousResearch/hermes-agent/pull/7082))
- 잘못된 명령 값 가드 ([#6417](https://github.com/NousResearch/hermes-agent/pull/6417))

### MCP
- **`hermes mcp add --env` 및 `--preset`** 지원 ([#7970](https://github.com/NousResearch/hermes-agent/pull/7970))
- 둘 다 있을 때 `content`와 `structuredContent` 결합 ([#7118](https://github.com/NousResearch/hermes-agent/pull/7118))
- MCP 도구 이름 deconfliction 수정 ([#7654](https://github.com/NousResearch/hermes-agent/pull/7654))

### 브라우저
- 브라우저 강화 — 죽은 코드 제거, 캐싱, 스크롤 perf, 보안, thread 안전성 ([#7354](https://github.com/NousResearch/hermes-agent/pull/7354))
- `/browser connect` 자동 실행이 전용 Chrome profile dir 사용 ([#6821](https://github.com/NousResearch/hermes-agent/pull/6821))
- 시작 시 orphan 브라우저 세션 회수 ([#7931](https://github.com/NousResearch/hermes-agent/pull/7931))

### Voice 및 Vision
- **Voxtral TTS provider** (Mistral AI) ([#7653](https://github.com/NousResearch/hermes-agent/pull/7653))
- **Edge TTS, OpenAI TTS, MiniMax용 TTS 속도 지원** ([#8666](https://github.com/NousResearch/hermes-agent/pull/8666))
- **oversized 이미지용 Vision 자동 resize**, 한도 20 MB로 증가, 실패 시 retry ([#7883](https://github.com/NousResearch/hermes-agent/pull/7883), [#7902](https://github.com/NousResearch/hermes-agent/pull/7902))
- STT provider-모델 불일치 수정 (whisper-1 vs faster-whisper) ([#7113](https://github.com/NousResearch/hermes-agent/pull/7113))

### 기타 도구
- **`hermes dump`** setup 요약 명령 ([#6550](https://github.com/NousResearch/hermes-agent/pull/6550))
- TODO store가 replace 작업 중 ID 고유성 강제 ([#7986](https://github.com/NousResearch/hermes-agent/pull/7986))
- `delegate_task` schema description의 모든 사용 가능한 toolset 리스트 ([#8231](https://github.com/NousResearch/hermes-agent/pull/8231))
- API 서버: 모델 손상 방지를 위해 도구 progress를 커스텀 SSE 이벤트로 ([#7500](https://github.com/NousResearch/hermes-agent/pull/7500))
- API 서버: 모든 대화에서 하나의 Docker 컨테이너 공유 ([#7127](https://github.com/NousResearch/hermes-agent/pull/7127))

---

## 🧩 Skills 생태계

- **중앙화된 skills 인덱스 + tree 캐시** — 설치 시 rate-limit 실패 제거 ([#8575](https://github.com/NousResearch/hermes-agent/pull/8575))
- **시스템 prompt의 더 적극적인 skill 로딩 instruction** (v3) ([#8209](https://github.com/NousResearch/hermes-agent/pull/8209), [#8286](https://github.com/NousResearch/hermes-agent/pull/8286))
- **Google Workspace skill** GWS CLI 백엔드로 마이그레이션 ([#6788](https://github.com/NousResearch/hermes-agent/pull/6788))
- **Creative divergence strategies** skill — @SHL0MS ([#6882](https://github.com/NousResearch/hermes-agent/pull/6882))
- **Creative ideation** — 제약 기반 프로젝트 생성 — @SHL0MS ([#7555](https://github.com/NousResearch/hermes-agent/pull/7555))
- 행 행을 방지하기 위한 skill 탐색/검색 병렬화 ([#7301](https://github.com/NousResearch/hermes-agent/pull/7301))
- skills_sync에서 SKILL.md frontmatter의 이름 읽기 ([#7623](https://github.com/NousResearch/hermes-agent/pull/7623))

---

## 🔒 보안 및 안정성

### 보안 강화
- **Twilio webhook 시그니처 검증** — SMS RCE 수정 ([#7933](https://github.com/NousResearch/hermes-agent/pull/7933))
- **`_write_to_sandbox`의 path 인용을 통한 shell injection 무력화** ([#7940](https://github.com/NousResearch/hermes-agent/pull/7940))
- **체크포인트 매니저의 git 인자 injection 및 path traversal 방지** ([#7944](https://github.com/NousResearch/hermes-agent/pull/7944))
- **Slack 이미지 업로드의 SSRF 리다이렉트 우회** + base.py 캐시 helper ([#7151](https://github.com/NousResearch/hermes-agent/pull/7151))
- **Path traversal, credential 게이트, DANGEROUS_PATTERNS 갭** ([#7156](https://github.com/NousResearch/hermes-agent/pull/7156))
- **API bind 가드** — non-loopback 바인딩용 `API_SERVER_KEY` 강제 ([#7455](https://github.com/NousResearch/hermes-agent/pull/7455))
- **approval 버튼 인증** — 세션 continuation에 auth 요구 — @Cafexss ([#6930](https://github.com/NousResearch/hermes-agent/pull/6930))
- skill 매니저 작업의 path 경계 강제 ([#7156](https://github.com/NousResearch/hermes-agent/pull/7156))
- DingTalk/API webhook URL origin 검증, header injection 거부 ([#7455](https://github.com/NousResearch/hermes-agent/pull/7455))

### 안정성
- **잘못된 API 응답용 contextual 에러 진단** ([#8565](https://github.com/NousResearch/hermes-agent/pull/8565))
- **400 형식 에러가 Codex의 압축 루프를 트리거하는 것 방지** ([#6751](https://github.com/NousResearch/hermes-agent/pull/6751))
- **output-cap-too-large 에러에서 context_length를 절반으로 줄이지 않음** — @KUSH42 ([#6664](https://github.com/NousResearch/hermes-agent/pull/6664))
- **OpenAI transport 에러에서 primary client 복구** ([#7108](https://github.com/NousResearch/hermes-agent/pull/7108))
- **billing 분류된 400에서 credential pool 로테이션** ([#7112](https://github.com/NousResearch/hermes-agent/pull/7112))
- **로컬 LLM provider용 stream 읽기 타임아웃 자동 증가** ([#6967](https://github.com/NousResearch/hermes-agent/pull/6967))
- **CA bundle path가 존재하지 않을 때 기본 cert로 fallback** ([#7352](https://github.com/NousResearch/hermes-agent/pull/7352))
- **에러 분류기의 usage-limit 패턴 disambiguation** — @sprmn24 ([#6836](https://github.com/NousResearch/hermes-agent/pull/6836))
- cron 스크립트 타임아웃 및 provider 복구 강화 ([#7079](https://github.com/NousResearch/hermes-agent/pull/7079))
- monitor task 실패에 회복력 있는 Gateway 인터럽트 감지 ([#8208](https://github.com/NousResearch/hermes-agent/pull/8208))
- graceful gateway 재시작 후 원치 않는 세션 자동 reset 방지 ([#8299](https://github.com/NousResearch/hermes-agent/pull/8299))
- gateway watcher의 중복 업데이트 prompt 스팸 방지 ([#8343](https://github.com/NousResearch/hermes-agent/pull/8343))
- Responses API 입력의 reasoning 항목 deduplicate ([#7946](https://github.com/NousResearch/hermes-agent/pull/7946))

### 인프라
- **Multi-arch Docker 이미지** — amd64 + arm64 ([#6124](https://github.com/NousResearch/hermes-agent/pull/6124))
- **Docker가 virtualenv와 함께 non-root 사용자로 실행** — @benbarclay 기여 ([#8226](https://github.com/NousResearch/hermes-agent/pull/8226))
- **resolution-too-deep 수정을 위한 Docker 의존성 해석에 `uv` 사용** ([#6965](https://github.com/NousResearch/hermes-agent/pull/6965))
- **컨테이너 인지 Nix CLI** — 관리되는 컨테이너로 자동 라우팅 — @alt-glitch ([#7543](https://github.com/NousResearch/hermes-agent/pull/7543))
- **인터랙티브 CLI 사용자용 Nix 공유 상태 권한 모델** — @alt-glitch ([#6796](https://github.com/NousResearch/hermes-agent/pull/6796))
- **per-profile subprocess HOME 격리** ([#7357](https://github.com/NousResearch/hermes-agent/pull/7357))
- Docker의 profile path 수정 — profile이 마운트된 볼륨으로 ([#7170](https://github.com/NousResearch/hermes-agent/pull/7170))
- Docker 컨테이너 gateway 경로 강화 ([#8614](https://github.com/NousResearch/hermes-agent/pull/8614))
- 라이브 Docker 로그용 unbuffered stdout 활성화 ([#6749](https://github.com/NousResearch/hermes-agent/pull/6749))
- Docker 이미지에 procps 설치 — @HiddenPuppy ([#7032](https://github.com/NousResearch/hermes-agent/pull/7032))
- 더 빠른 설치를 위한 shallow git clone — @sosyz ([#8396](https://github.com/NousResearch/hermes-agent/pull/8396))
- stash 충돌 시 `hermes update`가 항상 reset ([#7010](https://github.com/NousResearch/hermes-agent/pull/7010))
- gateway 재시작 전 업데이트 exit 코드 작성 (cgroup kill race) ([#8288](https://github.com/NousResearch/hermes-agent/pull/8288))
- Nix: `setupSecrets` optional, tirith 런타임 dep — @devorun, @ethernet8023 ([#6261](https://github.com/NousResearch/hermes-agent/pull/6261), [#6721](https://github.com/NousResearch/hermes-agent/pull/6721))
- launchd 정지가 `bootout` 사용으로 `KeepAlive`가 respawn 안 함 ([#7119](https://github.com/NousResearch/hermes-agent/pull/7119))

---

## 🐛 주요 버그 수정

- 수정: 메시지 간 `/model` 전환이 영속화 안 되는 문제 ([#7081](https://github.com/NousResearch/hermes-agent/pull/7081))
- 수정: 세션 범위 gateway 모델 override 무시 — @Hygaard ([#7662](https://github.com/NousResearch/hermes-agent/pull/7662))
- 수정: config 무시한 compaction 모델 context length — 3개 관련 이슈 ([#8258](https://github.com/NousResearch/hermes-agent/pull/8258), [#8107](https://github.com/NousResearch/hermes-agent/pull/8107))
- 수정: OpenCode.ai context window가 1M 대신 128K로 해석 ([#6472](https://github.com/NousResearch/hermes-agent/pull/6472))
- 수정: Codex fallback auth-store lookup — @cherifya ([#6462](https://github.com/NousResearch/hermes-agent/pull/6462))
- 수정: 프로세스 죽었을 때 중복 완료 알림 ([#7124](https://github.com/NousResearch/hermes-agent/pull/7124))
- 수정: agent daemon thread가 탭 닫기 시 orphan CLI 프로세스 방지 ([#8557](https://github.com/NousResearch/hermes-agent/pull/8557))
- 수정: text paste 및 voice 입력의 stale 이미지 첨부 ([#7077](https://github.com/NousResearch/hermes-agent/pull/7077))
- 수정: 크로스 스레드 오염을 일으키는 DM thread 세션 시드 ([#7084](https://github.com/NousResearch/hermes-agent/pull/7084))
- 수정: OpenClaw 마이그레이션이 실행 전에 dry-run 미리보기 표시 ([#6769](https://github.com/NousResearch/hermes-agent/pull/6769))
- 수정: auth 에러가 retryable로 잘못 분류 — @kuishou68 ([#7027](https://github.com/NousResearch/hermes-agent/pull/7027))
- 수정: 누락된 Copilot-Integration-Id 헤더 ([#7083](https://github.com/NousResearch/hermes-agent/pull/7083))
- 수정: ACP 세션 capability — @luyao618 ([#6985](https://github.com/NousResearch/hermes-agent/pull/6985))
- 수정: top-level 필드의 ACP PromptResponse 사용량 ([#7086](https://github.com/NousResearch/hermes-agent/pull/7086))
- 수정: main의 여러 실패/flaky 테스트 — @dsocolobsky ([#6777](https://github.com/NousResearch/hermes-agent/pull/6777))
- 수정: 백업 마커 파일 이름 — @sprmn24 ([#8600](https://github.com/NousResearch/hermes-agent/pull/8600))
- 수정: fast_mode 검사의 `NoneType` — @0xbyt4 ([#7350](https://github.com/NousResearch/hermes-agent/pull/7350))
- 수정: uninstall.py의 누락된 import — @JiayuuWang ([#7034](https://github.com/NousResearch/hermes-agent/pull/7034))

---

## 📚 문서

- 플랫폼 어댑터 개발자 가이드 + WeCom Callback 문서 ([#7969](https://github.com/NousResearch/hermes-agent/pull/7969))
- Cron 트러블슈팅 가이드 ([#7122](https://github.com/NousResearch/hermes-agent/pull/7122))
- 로컬 LLM용 streaming 타임아웃 자동 감지 ([#6990](https://github.com/NousResearch/hermes-agent/pull/6990))
- 도구 사용 강제 문서 확장 ([#7984](https://github.com/NousResearch/hermes-agent/pull/7984))
- BlueBubbles 페어링 instruction ([#6548](https://github.com/NousResearch/hermes-agent/pull/6548))
- Telegram 프록시 지원 섹션 ([#6348](https://github.com/NousResearch/hermes-agent/pull/6348))
- `hermes dump` 및 `hermes logs` CLI 참조 ([#6552](https://github.com/NousResearch/hermes-agent/pull/6552))
- `tool_progress_overrides` 설정 참조 ([#6364](https://github.com/NousResearch/hermes-agent/pull/6364))
- 압축 모델 context length 경고 문서 ([#7879](https://github.com/NousResearch/hermes-agent/pull/7879))

---

## 👥 기여자

**269 merged PR**, **24명 기여자**, **487 commit**.

### 커뮤니티 기여자
- **@alt-glitch** (6 PR) — Nix 컨테이너 인지 CLI, 공유 상태 권한, Matrix SQLite crypto store, 일괄 SSH/Modal 파일 sync, Matrix mautrix 호환
- **@SHL0MS** (2 PR) — Creative divergence strategies skill, creative ideation skill
- **@sprmn24** (2 PR) — 에러 분류기 disambiguation, 백업 마커 수정
- **@nicoloboschi** — Hindsight memory plugin 기능 parity
- **@Hygaard** — 세션 범위 gateway 모델 override 수정
- **@jarvis-phw** — Discord allowed_channels whitelist
- **@Kathie-yu** — tools 모드용 Honcho initOnSessionStart
- **@hermes-agent-dhabibi** — Discord 포럼 채널 토픽 상속
- **@kira-ariaki** — Discord .log 첨부 및 크기 한도
- **@cherifya** — Codex fallback auth-store lookup
- **@Cafexss** — 보안: 세션 continuation을 위한 auth
- **@KUSH42** — Compaction context_length 수정
- **@kuishou68** — Auth 에러 retryable 분류 수정
- **@luyao618** — ACP 세션 capability
- **@ygd58** — HERMES_HOME_MODE env var override
- **@0xbyt4** — Fast mode NoneType 수정
- **@JiayuuWang** — CLI uninstall import 수정
- **@HiddenPuppy** — Docker procps 설치
- **@dsocolobsky** — 테스트 스위트 수정
- **@bobashopcashier** (1 PR) — 재시작 전 graceful gateway drain (#7290에서 #7503으로 추출)
- **@benbarclay** — Docker 이미지 태그 단순화
- **@sosyz** — 더 빠른 설치를 위한 shallow git clone
- **@devorun** — Nix setupSecrets optional
- **@ethernet8023** — Nix tirith 런타임 dep

---

**Full Changelog**: [v2026.4.8...v2026.4.13](https://github.com/NousResearch/hermes-agent/compare/v2026.4.8...v2026.4.13)
