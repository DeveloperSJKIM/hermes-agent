# Hermes Agent v0.5.0 (v2026.3.28)

**릴리스 날짜:** 2026년 3월 28일

> 강화 릴리스 — Hugging Face provider, /model 명령 개편, Telegram Private Chat Topics, native Modal SDK, plugin 라이프사이클 훅, GPT 모델용 tool-use 강제, Nix flake, 50개 이상의 보안/안정성 수정, 그리고 포괄적인 supply chain 감사.

---

## ✨ 주요 기능

- **Nous Portal이 이제 400개 이상의 모델 지원** — Nous Research inference portal이 극적으로 확장되어 단일 provider endpoint를 통해 400개 이상의 모델에 접근 가능

- **first-class inference provider로 Hugging Face** — 큐레이션된 agentic 모델 picker(OpenRouter analog에 매핑), live `/models` endpoint probe, setup wizard 흐름을 포함한 HF Inference API 풀 통합 ([#3419](https://github.com/NousResearch/hermes-agent/pull/3419), [#3440](https://github.com/NousResearch/hermes-agent/pull/3440))

- **Telegram Private Chat Topics** — 프로젝트 기반 대화에서 topic당 기능 skill 바인딩, 단일 Telegram 채팅 내 격리된 워크플로우 가능 ([#3163](https://github.com/NousResearch/hermes-agent/pull/3163))

- **native Modal SDK 백엔드** — swe-rex 의존성을 native Modal SDK(`Sandbox.create.aio` + `exec.aio`)로 교체, tunnel을 제거하고 Modal terminal 백엔드 단순화 ([#3538](https://github.com/NousResearch/hermes-agent/pull/3538))

- **Plugin 라이프사이클 훅 활성화** — `pre_llm_call`, `post_llm_call`, `on_session_start`, `on_session_end` 훅이 이제 agent loop와 CLI/gateway에서 발화, plugin 훅 시스템 완성 ([#3542](https://github.com/NousResearch/hermes-agent/pull/3542))

- **OpenAI 모델 안정성 개선** — GPT 모델이 tool call을 만드는 대신 의도된 액션을 설명하는 것을 방지하는 `GPT_TOOL_USE_GUIDANCE` 추가 + 모델이 턴 간 도구를 회피하게 만드는 stale budget warning을 conversation history에서 자동 제거 ([#3528](https://github.com/NousResearch/hermes-agent/pull/3528))

- **Nix flake** — 풀 uv2nix 빌드, 영구 컨테이너 모드의 NixOS 모듈, Python 소스에서 자동 생성된 config key, agent 친화성을 위한 suffix PATH ([#20](https://github.com/NousResearch/hermes-agent/pull/20), [#3274](https://github.com/NousResearch/hermes-agent/pull/3274), [#3061](https://github.com/NousResearch/hermes-agent/pull/3061)) by @alt-glitch

- **Supply chain 강화** — 손상된 `litellm` 의존성 제거, 모든 의존성 버전 범위 pin, hash로 `uv.lock` 재생성, supply chain 공격 패턴 PR 스캔용 CI 워크플로우 추가, CVE 수정을 위한 deps bump ([#2796](https://github.com/NousResearch/hermes-agent/pull/2796), [#2810](https://github.com/NousResearch/hermes-agent/pull/2810), [#2812](https://github.com/NousResearch/hermes-agent/pull/2812), [#2816](https://github.com/NousResearch/hermes-agent/pull/2816), [#3073](https://github.com/NousResearch/hermes-agent/pull/3073))

- **Anthropic 출력 한도 수정** — 하드코딩된 16K `max_tokens`를 모델별 native 출력 한도(Opus 4.6는 128K, Sonnet 4.6는 64K)로 교체, direct Anthropic API의 "Response truncated" 및 thinking-budget 고갈 수정 ([#3426](https://github.com/NousResearch/hermes-agent/pull/3426), [#3444](https://github.com/NousResearch/hermes-agent/pull/3444))

---

## 🏗️ 코어 에이전트 및 아키텍처

### 새 Provider: Hugging Face
- 인증, setup wizard, 모델 picker를 갖춘 first-class Hugging Face Inference API 통합 ([#3419](https://github.com/NousResearch/hermes-agent/pull/3419))
- OpenRouter agentic 기본값을 HF 등가물에 매핑하는 큐레이션된 모델 리스트 — 8개 이상의 큐레이션 모델이 있는 provider는 속도를 위해 live `/models` probe 스킵 ([#3440](https://github.com/NousResearch/hermes-agent/pull/3440))
- Z.AI provider 모델 리스트에 glm-5-turbo 추가 ([#3095](https://github.com/NousResearch/hermes-agent/pull/3095))

### Provider 및 모델 개선
- `/model` 명령 개편 — CLI 및 gateway용 공유 `switch_model()` 파이프라인 추출, 커스텀 endpoint 지원, provider 인지 라우팅 ([#2795](https://github.com/NousResearch/hermes-agent/pull/2795), [#2799](https://github.com/NousResearch/hermes-agent/pull/2799))
- CLI 및 gateway에서 `/model` 슬래시 명령 제거하고 `hermes model` 서브커맨드 선호 ([#3080](https://github.com/NousResearch/hermes-agent/pull/3080))
- `custom` provider를 조용히 `openrouter`로 remap하지 않고 보존 ([#2792](https://github.com/NousResearch/hermes-agent/pull/2792))
- config.yaml의 root-level `provider`와 `base_url`을 모델 config로 읽기 ([#3112](https://github.com/NousResearch/hermes-agent/pull/3112))
- Nous Portal 모델 slug를 OpenRouter 명명과 정렬 ([#3253](https://github.com/NousResearch/hermes-agent/pull/3253))
- Alibaba provider 기본 endpoint 및 모델 리스트 수정 ([#3484](https://github.com/NousResearch/hermes-agent/pull/3484))
- MiniMax 사용자가 `/v1` → `/anthropic` 자동 수정을 override 가능 ([#3553](https://github.com/NousResearch/hermes-agent/pull/3553))
- OAuth 토큰 refresh를 `platform.claude.com`로 마이그레이션, fallback 포함 ([#3246](https://github.com/NousResearch/hermes-agent/pull/3246))

### Agent Loop 및 Conversation
- **OpenAI 모델 안정성 개선** — GPT 모델이 도구 호출 대신 액션 설명하는 것 방지 + history에서 budget warning 자동 제거 ([#3528](https://github.com/NousResearch/hermes-agent/pull/3528))
- **lifecycle 이벤트 표면화** — 모든 retry, fallback, compression 이벤트가 이제 사용자에게 형식화된 메시지로 표면화 ([#3153](https://github.com/NousResearch/hermes-agent/pull/3153))
- **Anthropic 출력 한도** — 하드코딩된 16K `max_tokens` 대신 모델별 native 출력 한도 ([#3426](https://github.com/NousResearch/hermes-agent/pull/3426))
- **thinking-budget 고갈 감지** — 모델이 reasoning에 모든 출력 토큰을 사용할 때 무용한 continuation retry 스킵 ([#3444](https://github.com/NousResearch/hermes-agent/pull/3444))
- subagent hang 방지를 위해 API 호출에 항상 streaming 선호 ([#3120](https://github.com/NousResearch/hermes-agent/pull/3120))
- 스트림 실패 후 안전한 비-streaming fallback 복원 ([#3020](https://github.com/NousResearch/hermes-agent/pull/3020))
- subagent에 독립적인 iteration budget 부여 ([#3004](https://github.com/NousResearch/hermes-agent/pull/3004))
- subagent 인증을 위해 `_try_activate_fallback`에서 `api_key` 업데이트 ([#3103](https://github.com/NousResearch/hermes-agent/pull/3103))
- 스레드 크래시 대신 max retry에서 graceful return ([untagged commit](https://github.com/NousResearch/hermes-agent))
- compression restart를 retry 한도에 포함 ([#3070](https://github.com/NousResearch/hermes-agent/pull/3070))
- preflight 추정에 tool 토큰 포함, context probe 영속성 가드 ([#3164](https://github.com/NousResearch/hermes-agent/pull/3164))
- fallback 활성화 후 context compressor 한도 업데이트 ([#3305](https://github.com/NousResearch/hermes-agent/pull/3305))
- Anthropic API 400 에러 방지를 위해 빈 사용자 메시지 검증 ([#3322](https://github.com/NousResearch/hermes-agent/pull/3322))
- GLM reasoning-only 및 max-length 처리 ([#3010](https://github.com/NousResearch/hermes-agent/pull/3010))
- slow-thinking 모델용 API timeout 기본값 900s → 1800s 증가 ([#3431](https://github.com/NousResearch/hermes-agent/pull/3431))
- Claude/OpenRouter용 `max_tokens` 전송 + SSE connection error retry ([#3497](https://github.com/NousResearch/hermes-agent/pull/3497))
- gateway 모드에서 AsyncOpenAI/httpx cross-loop deadlock 방지 ([#2701](https://github.com/NousResearch/hermes-agent/pull/2701)) by @ctlst

### Streaming 및 Reasoning
- **gateway 세션 턴 간 reasoning 영속화** — 새 schema v6 컬럼(`reasoning`, `reasoning_details`, `codex_reasoning_items`) ([#2974](https://github.com/NousResearch/hermes-agent/pull/2974))
- stale SSE 연결 감지 및 종료 ([untagged commit](https://github.com/NousResearch/hermes-agent))
- stale stream detector race가 spurious `RemoteProtocolError`를 일으키는 것 수정 ([untagged commit](https://github.com/NousResearch/hermes-agent))
- streaming 중 `<think>` 추출된 reasoning에 대한 중복 콜백 스킵 ([#3116](https://github.com/NousResearch/hermes-agent/pull/3116))
- `rewrite_transcript`에서 reasoning 필드 보존 ([#3311](https://github.com/NousResearch/hermes-agent/pull/3311))
- streamed tool call에서 Gemini thought signature 보존 ([#2997](https://github.com/NousResearch/hermes-agent/pull/2997))
- reasoning 업데이트 중 첫 delta 발화 보장 ([untagged commit](https://github.com/NousResearch/hermes-agent))

### 세션 및 메모리
- **세션 검색 recent sessions 모드** — 쿼리 생략으로 title, preview, timestamp가 있는 최근 세션 탐색 ([#2533](https://github.com/NousResearch/hermes-agent/pull/2533))
- **`/new`, `/reset`, auto-reset 시 세션 config 표시** ([#3321](https://github.com/NousResearch/hermes-agent/pull/3321))
- **third-party 세션 격리** — origin별로 세션을 격리하기 위한 `--source` 플래그 ([#3255](https://github.com/NousResearch/hermes-agent/pull/3255))
- `/resume` CLI 핸들러 추가, 세션 로그 truncation 가드, `reopen_session` API ([#3315](https://github.com/NousResearch/hermes-agent/pull/3315))
- `/clear` 및 `/new`에서 compressor summary 및 turn counter 정리 ([#3102](https://github.com/NousResearch/hermes-agent/pull/3102))
- 세션 데이터 손실을 일으키는 silent SessionDB 실패 표면화 ([#2999](https://github.com/NousResearch/hermes-agent/pull/2999))
- 요약 실패 시 세션 검색 fallback preview ([#3478](https://github.com/NousResearch/hermes-agent/pull/3478))
- flush agent에 의한 stale memory overwrite 방지 ([#2687](https://github.com/NousResearch/hermes-agent/pull/2687))

### Context Compression
- 죽은 `summary_target_tokens`를 ratio 기반 스케일링으로 교체 ([#2554](https://github.com/NousResearch/hermes-agent/pull/2554))
- `DEFAULT_CONFIG`에 `compression.target_ratio`, `protect_last_n`, `threshold` 노출 ([untagged commit](https://github.com/NousResearch/hermes-agent))
- 합리적인 기본값 복원, summary를 12K 토큰으로 cap ([untagged commit](https://github.com/NousResearch/hermes-agent))
- `/compress` 및 hygiene compression 시 transcript 보존 ([#3556](https://github.com/NousResearch/hermes-agent/pull/3556))
- compaction 후 context 압력 경고 및 토큰 추정치 업데이트 ([untagged commit](https://github.com/NousResearch/hermes-agent))

### 아키텍처 및 의존성
- **mini-swe-agent 의존성 제거** — Docker 및 Modal 백엔드를 직접 인라인 ([#2804](https://github.com/NousResearch/hermes-agent/pull/2804))
- **Modal 백엔드용 swe-rex를 native Modal SDK로 교체** ([#3538](https://github.com/NousResearch/hermes-agent/pull/3538))
- **Plugin 라이프사이클 훅** — `pre_llm_call`, `post_llm_call`, `on_session_start`, `on_session_end`이 이제 agent loop에서 발화 ([#3542](https://github.com/NousResearch/hermes-agent/pull/3542))
- `hermes tools` 및 standalone 프로세스에서 plugin toolset이 보이지 않는 문제 수정 ([#3457](https://github.com/NousResearch/hermes-agent/pull/3457))
- `get_hermes_home()` 및 `parse_reasoning_effort()` 통합 ([#3062](https://github.com/NousResearch/hermes-agent/pull/3062))
- 미사용 Hermes-native PKCE OAuth 흐름 제거 ([#3107](https://github.com/NousResearch/hermes-agent/pull/3107))
- 55개 파일에서 ~100개 미사용 import 제거 ([#3016](https://github.com/NousResearch/hermes-agent/pull/3016))
- 154개 f-string 수정, getattr/URL 패턴 단순화, 죽은 코드 제거 ([#3119](https://github.com/NousResearch/hermes-agent/pull/3119))

---

## 📱 메시징 플랫폼 (Gateway)

### Telegram
- **Private Chat Topics** — 프로젝트 기반 대화, topic당 기능 skill 바인딩 ([#3163](https://github.com/NousResearch/hermes-agent/pull/3163))
- **`api.telegram.org`이 도달 불가능할 때 DNS-over-HTTPS를 통한 fallback IP 자동 검색** ([#3376](https://github.com/NousResearch/hermes-agent/pull/3376))
- **설정 가능한 reply threading 모드** ([#2907](https://github.com/NousResearch/hermes-agent/pull/2907))
- "Message thread not found" BadRequest에서 `thread_id` 없는 fallback ([#3390](https://github.com/NousResearch/hermes-agent/pull/3390))
- 502 후 `start_polling` 실패 시 재연결 self-reschedule ([#3268](https://github.com/NousResearch/hermes-agent/pull/3268))

### Discord
- agent 턴 완료 후 phantom typing indicator 정지 ([#3003](https://github.com/NousResearch/hermes-agent/pull/3003))

### Slack
- tool call progress 메시지를 올바른 Slack 스레드로 전송 ([#3063](https://github.com/NousResearch/hermes-agent/pull/3063))
- progress 스레드 fallback을 Slack로만 한정 ([#3488](https://github.com/NousResearch/hermes-agent/pull/3488))

### WhatsApp
- 메시지에서 document, audio, video 미디어 다운로드 ([#2978](https://github.com/NousResearch/hermes-agent/pull/2978))

### Matrix
- `PLATFORMS` dict에 누락된 Matrix 항목 추가 ([#3473](https://github.com/NousResearch/hermes-agent/pull/3473))
- e2ee access-token 처리 강화 ([#3562](https://github.com/NousResearch/hermes-agent/pull/3562))
- sync loop의 `SyncError`에 backoff 추가 ([#3280](https://github.com/NousResearch/hermes-agent/pull/3280))

### Signal
- SSE keepalive comment를 connection activity로 추적 ([#3316](https://github.com/NousResearch/hermes-agent/pull/3316))

### Email
- EmailAdapter의 `_seen_uids` 무한 증가 방지 ([#3490](https://github.com/NousResearch/hermes-agent/pull/3490))

### Gateway Core
- **메시징 플랫폼용 config-gated `/verbose` 명령** — 채팅에서 도구 출력 verbosity 토글 ([#3262](https://github.com/NousResearch/hermes-agent/pull/3262))
- **백그라운드 review 알림** 사용자 채팅으로 전달 ([#3293](https://github.com/NousResearch/hermes-agent/pull/3293))
- **transient 전송 실패 retry** 및 소진 시 사용자 알림 ([#3288](https://github.com/NousResearch/hermes-agent/pull/3288))
- hung agent 복구 — `/stop`이 hard-kill 세션 lock ([#3104](https://github.com/NousResearch/hermes-agent/pull/3104))
- thread-safe `SessionStore` — `_entries`를 `threading.Lock`으로 보호 ([#3052](https://github.com/NousResearch/hermes-agent/pull/3052))
- 캐시된 agent의 gateway 토큰 double-counting 수정 — increment 대신 absolute set 사용 ([#3306](https://github.com/NousResearch/hermes-agent/pull/3306), [#3317](https://github.com/NousResearch/hermes-agent/pull/3317))
- agent 캐시 시그니처에 풀 인증 토큰 fingerprint ([#3247](https://github.com/NousResearch/hermes-agent/pull/3247))
- 백그라운드 agent 터미널 출력 silence ([#3297](https://github.com/NousResearch/hermes-agent/pull/3297))
- 시작 allowlist 검사에 platform별 `ALLOW_ALL` 및 `SIGNAL_GROUP` 포함 ([#3313](https://github.com/NousResearch/hermes-agent/pull/3313))
- systemd unit PATH에 user-local bin path 포함 ([#3527](https://github.com/NousResearch/hermes-agent/pull/3527))
- `GatewayRunner`에서 백그라운드 task 참조 추적 ([#3254](https://github.com/NousResearch/hermes-agent/pull/3254))
- HA, Email, Mattermost, SMS 어댑터에 request 타임아웃 추가 ([#3258](https://github.com/NousResearch/hermes-agent/pull/3258))
- Mattermost, Slack, base 캐시에 미디어 다운로드 retry 추가 ([#3323](https://github.com/NousResearch/hermes-agent/pull/3323))
- `venv/` 하드코딩 대신 virtualenv path 감지 ([#2797](https://github.com/NousResearch/hermes-agent/pull/2797))
- context 파일 검색에 process cwd가 아닌 `TERMINAL_CWD` 사용 ([untagged commit](https://github.com/NousResearch/hermes-agent))
- gateway 세션에 hermes repo AGENTS.md 로딩 중단 (~10k 낭비된 토큰) ([#2891](https://github.com/NousResearch/hermes-agent/pull/2891))

---

## 🖥️ CLI 및 사용자 경험

### 인터랙티브 CLI
- **busy input 모드 설정 가능** + `/queue` 항상 작동 수정 ([#3298](https://github.com/NousResearch/hermes-agent/pull/3298))
- **multiline paste 시 사용자 입력 보존** ([#3065](https://github.com/NousResearch/hermes-agent/pull/3065))
- **tool 생성 콜백** — tool argument 생성 중 streaming "preparing terminal…" 업데이트 ([untagged commit](https://github.com/NousResearch/hermes-agent))
- 단순히 "preparing"이 아닌 substantive tool에 대한 tool progress 표시 ([untagged commit](https://github.com/NousResearch/hermes-agent))
- reasoning preview chunk 버퍼링 및 중복 표시 수정 ([#3013](https://github.com/NousResearch/hermes-agent/pull/3013))
- tool 호출 루프 중 reasoning box가 3번 렌더링되는 것 방지 ([#3405](https://github.com/NousResearch/hermes-agent/pull/3405))
- idle 세션 중 "Event loop is closed"/"Press ENTER to continue" 제거 — `neuter_async_httpx_del()`, 커스텀 예외 핸들러, stale client cleanup의 3계층 수정 ([#3398](https://github.com/NousResearch/hermes-agent/pull/3398))
- 끝 0이 있는 토큰 카운트에 대해 상태 표시줄이 260K 대신 26K 표시하는 문제 수정 ([#3024](https://github.com/NousResearch/hermes-agent/pull/3024))
- 긴 세션 동안 상태 표시줄 중복 및 저하 수정 ([#3291](https://github.com/NousResearch/hermes-agent/pull/3291))
- 백그라운드 task 출력 전 TUI refresh로 상태 표시줄 overlap 방지 ([#3048](https://github.com/NousResearch/hermes-agent/pull/3048))
- `patch_stdout` 아래 KawaiiSpinner 애니메이션 억제 ([#2994](https://github.com/NousResearch/hermes-agent/pull/2994))
- TUI가 도구 progress를 처리할 때 KawaiiSpinner 스킵 ([#2973](https://github.com/NousResearch/hermes-agent/pull/2973))
- `_is_tty` property를 통해 닫힌 stream에 대한 `isatty()` 가드 ([#3056](https://github.com/NousResearch/hermes-agent/pull/3056))
- tool 생성 중 streaming box 단일 닫기 보장 ([untagged commit](https://github.com/NousResearch/hermes-agent))
- 표시에서 context 압력 percentage를 100%로 cap ([#3480](https://github.com/NousResearch/hermes-agent/pull/3480))
- CLI 표시에서 HTML 에러 메시지 정리 ([#3069](https://github.com/NousResearch/hermes-agent/pull/3069))
- API 에러 출력에 HTTP 상태 코드 및 400 body 표시 ([#3096](https://github.com/NousResearch/hermes-agent/pull/3096))
- HTML 에러 페이지에서 유용한 정보 추출, max retry 시 디버그 dump ([untagged commit](https://github.com/NousResearch/hermes-agent))
- `base_url`이 None일 때 startup TypeError 방지 ([#3068](https://github.com/NousResearch/hermes-agent/pull/3068))
- 비-TTY 환경에서 update 크래시 방지 ([#3094](https://github.com/NousResearch/hermes-agent/pull/3094))
- session delete/prune confirmation prompt에서 EOFError 처리 ([#3101](https://github.com/NousResearch/hermes-agent/pull/3101))
- exit 시 `flush_memories` 및 exit cleanup handler에서 KeyboardInterrupt 캐치 ([#3025](https://github.com/NousResearch/hermes-agent/pull/3025), [#3257](https://github.com/NousResearch/hermes-agent/pull/3257))
- YAML config의 None 값에 대한 `.strip()` 가드 ([#3552](https://github.com/NousResearch/hermes-agent/pull/3552))
- AttributeError 방지를 위해 YAML null 값에 대한 `config.get()` 가드 ([#3377](https://github.com/NousResearch/hermes-agent/pull/3377))
- 실행 도중 GC 방지를 위해 asyncio task 참조 저장 ([#3267](https://github.com/NousResearch/hermes-agent/pull/3267))

### 셋업 및 설정
- positional index 대신 returning-user 메뉴 dispatch에 명시적 key 매핑 사용 ([#3083](https://github.com/NousResearch/hermes-agent/pull/3083))
- PEP 668 수정을 위해 update 명령에서 pip에 `sys.executable` 사용 ([#3099](https://github.com/NousResearch/hermes-agent/pull/3099))
- 분기된 history, non-main branch, gateway edge case에 대해 `hermes update` 강화 ([#3492](https://github.com/NousResearch/hermes-agent/pull/3492))
- OpenClaw 마이그레이션이 기본값 덮어쓰기 및 setup wizard가 import된 섹션 스킵 — 수정 ([#3282](https://github.com/NousResearch/hermes-agent/pull/3282))
- 재귀 AGENTS.md walk 중단, top-level만 로드 ([#3110](https://github.com/NousResearch/hermes-agent/pull/3110))
- macOS Homebrew path를 브라우저 및 터미널 PATH 해석에 추가 ([#2713](https://github.com/NousResearch/hermes-agent/pull/2713))
- `tool_progress` config의 YAML boolean 처리 ([#3300](https://github.com/NousResearch/hermes-agent/pull/3300))
- 기본 SOUL.md를 baseline identity 텍스트로 reset ([#3159](https://github.com/NousResearch/hermes-agent/pull/3159))
- 컨테이너 터미널 백엔드의 상대적 cwd path 거부 ([untagged commit](https://github.com/NousResearch/hermes-agent))
- API 서버 플랫폼용 명시적 `hermes-api-server` toolset 추가 ([#3304](https://github.com/NousResearch/hermes-agent/pull/3304))
- setup wizard provider 재정렬 — OpenRouter 우선 ([untagged commit](https://github.com/NousResearch/hermes-agent))

---

## 🔧 도구 시스템

### API 서버
- **Idempotency-Key 지원**, body size limit, OpenAI 에러 envelope ([#2903](https://github.com/NousResearch/hermes-agent/pull/2903))
- CORS header에 Idempotency-Key 허용 ([#3530](https://github.com/NousResearch/hermes-agent/pull/3530))
- SSE 연결 끊김 시 orphan agent 취소 + true interrupt ([#3427](https://github.com/NousResearch/hermes-agent/pull/3427))
- agent가 도구 호출할 때 streaming 끊김 수정 ([#2985](https://github.com/NousResearch/hermes-agent/pull/2985))

### 터미널 및 파일 작업
- V4A patch parser에서 addition-only hunk 처리 ([#3325](https://github.com/NousResearch/hermes-agent/pull/3325))
- persistent shell polling용 exponential backoff ([#2996](https://github.com/NousResearch/hermes-agent/pull/2996))
- `context_references`의 subprocess 호출에 timeout 추가 ([#3469](https://github.com/NousResearch/hermes-agent/pull/3469))

### 브라우저 및 비전
- vision tool에서 402 insufficient credits 에러 처리 ([#2802](https://github.com/NousResearch/hermes-agent/pull/2802))
- `browser_vision`이 `auxiliary.vision.timeout` config를 무시하는 문제 수정 ([#2901](https://github.com/NousResearch/hermes-agent/pull/2901))
- config.yaml을 통해 브라우저 명령 timeout 설정 가능 ([#2801](https://github.com/NousResearch/hermes-agent/pull/2801))

### MCP
- runtime 및 config의 MCP toolset 해석 ([#3252](https://github.com/NousResearch/hermes-agent/pull/3252))
- MCP tool 이름 충돌 보호 추가 ([#3077](https://github.com/NousResearch/hermes-agent/pull/3077))

### 보조 LLM
- aux LLM 호출을 None content + reasoning fallback + retry로 가드 ([#3449](https://github.com/NousResearch/hermes-agent/pull/3449))
- vision auto-detection에서 `build_anthropic_client`의 ImportError 캐치 ([#3312](https://github.com/NousResearch/hermes-agent/pull/3312))

### 기타 도구
- `send_message_tool` HTTP 호출에 request timeout 추가 ([#3162](https://github.com/NousResearch/hermes-agent/pull/3162)) by @memosr
- 잘못된 제어 문자가 있는 `jobs.json` 자동 복구 ([#3537](https://github.com/NousResearch/hermes-agent/pull/3537))
- Claude/OpenRouter용 fine-grained tool streaming 활성화 ([#3497](https://github.com/NousResearch/hermes-agent/pull/3497))

---

## 🧩 Skills 생태계

### Skills 시스템
- **skill 및 user config용 env var passthrough** — skill이 통과할 환경 변수 선언 가능 ([#2807](https://github.com/NousResearch/hermes-agent/pull/2807))
- 더 빠른 TTFT를 위해 공유 `skill_utils` 모듈로 skill prompt 캐시 ([#3421](https://github.com/NousResearch/hermes-agent/pull/3421))
- skill 조건의 중복 파일 재읽기 방지 ([#2992](https://github.com/NousResearch/hermes-agent/pull/2992))
- install 중 silent 하위 디렉토리 손실 방지를 위해 Git Trees API 사용 ([#2995](https://github.com/NousResearch/hermes-agent/pull/2995))
- 깊게 중첩된 repo 구조용 skills-sh 설치 수정 ([#2980](https://github.com/NousResearch/hermes-agent/pull/2980))
- skill frontmatter의 null metadata 처리 ([untagged commit](https://github.com/NousResearch/hermes-agent))
- skills-sh identifier에 대한 trust 보존 + 해석 churn 감소 ([#3251](https://github.com/NousResearch/hermes-agent/pull/3251))
- agent 생성 skill이 untrusted 커뮤니티 콘텐츠로 잘못 처리되는 문제 수정 ([untagged commit](https://github.com/NousResearch/hermes-agent))

### 새 Skills
- **G0DM0D3 godmode jailbreaking skill** + 문서 ([#3157](https://github.com/NousResearch/hermes-agent/pull/3157))
- **Docker management skill** optional-skills에 추가 ([#3060](https://github.com/NousResearch/hermes-agent/pull/3060))
- **OpenClaw 마이그레이션 v2** — 17개 새 모듈, OpenClaw에서 Hermes로 마이그레이션을 위한 터미널 recap ([#2906](https://github.com/NousResearch/hermes-agent/pull/2906))

---

## 🔒 보안 및 안정성

### 보안 강화
- **`browser_navigate`에 SSRF 보호 추가** ([#3058](https://github.com/NousResearch/hermes-agent/pull/3058))
- **`vision_tools` 및 `web_tools`에 SSRF 보호 추가**(강화) ([#2679](https://github.com/NousResearch/hermes-agent/pull/2679))
- **subagent toolset을 부모의 활성 set으로 제한** ([#3269](https://github.com/NousResearch/hermes-agent/pull/3269))
- **self-update의 zip-slip path traversal 방지** ([#3250](https://github.com/NousResearch/hermes-agent/pull/3250))
- **`~user` path suffix를 통한 `_expand_path`의 shell injection 방지** ([#2685](https://github.com/NousResearch/hermes-agent/pull/2685))
- **위험 명령 감지 전 입력 정규화** ([#3260](https://github.com/NousResearch/hermes-agent/pull/3260))
- tirith block verdict를 hard-block 대신 approvable로 만듦 ([#3428](https://github.com/NousResearch/hermes-agent/pull/3428))
- 손상된 `litellm`/`typer`/`platformdirs`를 deps에서 제거 ([#2796](https://github.com/NousResearch/hermes-agent/pull/2796))
- 모든 의존성 버전 범위 pin ([#2810](https://github.com/NousResearch/hermes-agent/pull/2810))
- hash로 `uv.lock` 재생성, setup에서 lockfile 사용 ([#2812](https://github.com/NousResearch/hermes-agent/pull/2812))
- CVE 수정을 위해 의존성 bump + `uv.lock` 재생성 ([#3073](https://github.com/NousResearch/hermes-agent/pull/3073))
- PR 스캔용 supply chain audit CI 워크플로우 ([#2816](https://github.com/NousResearch/hermes-agent/pull/2816))

### 안정성
- **15-20s TUI freeze를 일으키는 SQLite WAL write-lock 경합** — 수정 ([#3385](https://github.com/NousResearch/hermes-agent/pull/3385))
- **SQLite 동시성 강화** + 세션 transcript 무결성 ([#3249](https://github.com/NousResearch/hermes-agent/pull/3249))
- gateway 크래시/restart 루프에서 반복 cron 작업 재발 방지 ([#3396](https://github.com/NousResearch/hermes-agent/pull/3396))
- 작업 완료 후 cron 세션을 ended로 표시 ([#2998](https://github.com/NousResearch/hermes-agent/pull/2998))

---

## ⚡ 성능

- **TTFT 시작 최적화** — 쉬운 시작 개선 사항 추출 ([#3395](https://github.com/NousResearch/hermes-agent/pull/3395))
- 공유 `skill_utils` 모듈로 skill prompt 캐시 ([#3421](https://github.com/NousResearch/hermes-agent/pull/3421))
- prompt builder의 skill 조건에 대한 중복 파일 재읽기 방지 ([#2992](https://github.com/NousResearch/hermes-agent/pull/2992))

---

## 🐛 주요 버그 수정

- 캐시된 agent의 gateway 토큰 double-counting 수정 ([#3306](https://github.com/NousResearch/hermes-agent/pull/3306), [#3317](https://github.com/NousResearch/hermes-agent/pull/3317))
- idle 세션 동안 "Event loop is closed"/"Press ENTER to continue" 수정 ([#3398](https://github.com/NousResearch/hermes-agent/pull/3398))
- tool 호출 루프 중 reasoning box 3번 렌더링 수정 ([#3405](https://github.com/NousResearch/hermes-agent/pull/3405))
- 토큰 카운트에 대해 상태 표시줄이 260K 대신 26K 표시하는 문제 수정 ([#3024](https://github.com/NousResearch/hermes-agent/pull/3024))
- config 무관하게 `/queue` 항상 작동하는 문제 수정 ([#3298](https://github.com/NousResearch/hermes-agent/pull/3298))
- agent 턴 후 phantom Discord typing indicator 수정 ([#3003](https://github.com/NousResearch/hermes-agent/pull/3003))
- Slack progress 메시지가 잘못된 스레드에 나타나는 문제 수정 ([#3063](https://github.com/NousResearch/hermes-agent/pull/3063))
- WhatsApp 미디어 다운로드(document, audio, video) 수정 ([#2978](https://github.com/NousResearch/hermes-agent/pull/2978))
- progress 메시지를 죽이는 Telegram "Message thread not found" 수정 ([#3390](https://github.com/NousResearch/hermes-agent/pull/3390))
- OpenClaw 마이그레이션의 기본값 덮어쓰기 수정 ([#3282](https://github.com/NousResearch/hermes-agent/pull/3282))
- returning-user setup 메뉴가 잘못된 섹션 dispatch하는 문제 수정 ([#3083](https://github.com/NousResearch/hermes-agent/pull/3083))
- `hermes update` PEP 668 "externally-managed-environment" 에러 수정 ([#3099](https://github.com/NousResearch/hermes-agent/pull/3099))
- 공유 budget으로 인해 subagent가 `max_iterations`에 조기 도달하는 문제 수정 ([#3004](https://github.com/NousResearch/hermes-agent/pull/3004))
- `tool_progress` config의 YAML boolean 처리 수정 ([#3300](https://github.com/NousResearch/hermes-agent/pull/3300))
- YAML null 값에 대한 `config.get()` 크래시 수정 ([#3377](https://github.com/NousResearch/hermes-agent/pull/3377))
- YAML config의 None 값에 대한 `.strip()` 크래시 수정 ([#3552](https://github.com/NousResearch/hermes-agent/pull/3552))
- gateway의 hung agent 수정 — `/stop`이 이제 hard-kill 세션 lock ([#3104](https://github.com/NousResearch/hermes-agent/pull/3104))
- `_custom` provider가 조용히 `openrouter`로 remap되는 문제 수정 ([#2792](https://github.com/NousResearch/hermes-agent/pull/2792))
- `PLATFORMS` dict에서 누락된 Matrix 수정 ([#3473](https://github.com/NousResearch/hermes-agent/pull/3473))
- Email 어댑터 무한 `_seen_uids` 증가 수정 ([#3490](https://github.com/NousResearch/hermes-agent/pull/3490))

---

## 🧪 테스팅

- 깨지는 upstream 릴리스 처리를 위해 `agent-client-protocol` < 0.9 pin ([#3320](https://github.com/NousResearch/hermes-agent/pull/3320))
- vision auto-detection 테스트에서 anthropic ImportError 캐치 ([#3312](https://github.com/NousResearch/hermes-agent/pull/3312))
- 새 graceful return 동작에 대한 retry-exhaust 테스트 업데이트 ([#3320](https://github.com/NousResearch/hermes-agent/pull/3320))
- null metadata frontmatter용 회귀 테스트 추가 ([untagged commit](https://github.com/NousResearch/hermes-agent))

---

## 📚 문서

- `/model` 명령 개편 및 커스텀 provider 지원에 대한 모든 문서 업데이트 ([#2800](https://github.com/NousResearch/hermes-agent/pull/2800))
- 18개 파일에서 stale하고 부정확한 문서 수정 ([#2805](https://github.com/NousResearch/hermes-agent/pull/2805))
- 이전에 문서화되지 않았던 9개 기능 문서화 ([#2814](https://github.com/NousResearch/hermes-agent/pull/2814))
- 문서에 누락된 skill, CLI 명령, 메시징 env var 추가 ([#2809](https://github.com/NousResearch/hermes-agent/pull/2809))
- api-server 응답 저장 문서 수정 — 메모리가 아닌 SQLite ([#2819](https://github.com/NousResearch/hermes-agent/pull/2819))
- zsh glob 에러 수정을 위해 pip install extras 인용 ([#2815](https://github.com/NousResearch/hermes-agent/pull/2815))
- 훅 문서 통합 — 훅 페이지에 plugin 훅 추가, `session:end` 이벤트 추가 ([untagged commit](https://github.com/NousResearch/hermes-agent))
- `session_search` schema description의 two-mode 동작 명확화 ([untagged commit](https://github.com/NousResearch/hermes-agent))
- Discord 제공 초대 링크용 Discord Public Bot 설정 수정 ([#3519](https://github.com/NousResearch/hermes-agent/pull/3519)) by @mehmoodosman
- v0.4.0 changelog 수정 — 기능 attribution 수정, 섹션 재정렬 ([untagged commit](https://github.com/NousResearch/hermes-agent))

---

## 👥 기여자

### Core
- **@teknium1** — 이번 릴리스의 전체 범위를 커버하는 157개 PR

### 커뮤니티 기여자
- **@alt-glitch** (Siddharth Balyan) — 2 PR: uv2nix 빌드의 Nix flake, NixOS 모듈, 영구 컨테이너 모드 ([#20](https://github.com/NousResearch/hermes-agent/pull/20)); Nix 빌드용 자동 생성된 config key 및 suffix PATH ([#3061](https://github.com/NousResearch/hermes-agent/pull/3061), [#3274](https://github.com/NousResearch/hermes-agent/pull/3274))
- **@ctlst** — 1 PR: gateway 모드의 AsyncOpenAI/httpx cross-loop deadlock 방지 ([#2701](https://github.com/NousResearch/hermes-agent/pull/2701))
- **@memosr** (memosr.eth) — 1 PR: `send_message_tool` HTTP 호출에 request timeout 추가 ([#3162](https://github.com/NousResearch/hermes-agent/pull/3162))
- **@mehmoodosman** (Osman Mehmood) — 1 PR: Public Bot 설정 Discord 문서 수정 ([#3519](https://github.com/NousResearch/hermes-agent/pull/3519))

### 모든 기여자
@alt-glitch, @ctlst, @mehmoodosman, @memosr, @teknium1

---

**Full Changelog**: [v2026.3.23...v2026.3.28](https://github.com/NousResearch/hermes-agent/compare/v2026.3.23...v2026.3.28)
