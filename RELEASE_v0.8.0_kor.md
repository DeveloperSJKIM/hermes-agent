# Hermes Agent v0.8.0 (v2026.4.8)

**릴리스 날짜:** 2026년 4월 8일

> 인텔리전스 릴리스 — 백그라운드 task 자동 알림, Nous Portal 무료 MiMo v2 Pro, 모든 플랫폼 라이브 모델 전환, 자가 최적화된 GPT/Codex 가이던스, native Google AI Studio, 스마트 inactivity 타임아웃, approval 버튼, MCP OAuth 2.1, 209개 PR 및 82개 이슈 해결.

---

## ✨ 주요 기능

- **백그라운드 프로세스 자동 알림 (`notify_on_complete`)** — 백그라운드 task가 이제 완료 시 agent에 자동 알림. 장시간 실행 프로세스(AI 모델 학습, 테스트 스위트, 배포, 빌드) 시작 후 완료 시 agent가 알림 받음 — 폴링 불필요. agent는 다른 작업을 계속하다가 결과가 도착하면 처리 가능. ([#5779](https://github.com/NousResearch/hermes-agent/pull/5779))

- **Nous Portal의 무료 Xiaomi MiMo v2 Pro** — Nous Portal이 이제 보조 task(compression, vision, summarization)용 무료 tier Xiaomi MiMo v2 Pro 모델 지원, 모델 선택의 무료 tier 모델 gating 및 가격 표시 포함. ([#6018](https://github.com/NousResearch/hermes-agent/pull/6018), [#5880](https://github.com/NousResearch/hermes-agent/pull/5880))

- **라이브 모델 전환 (`/model` 명령)** — CLI, Telegram, Discord, Slack 또는 모든 gateway 플랫폼에서 mid-session 모델 및 provider 전환. aggregator 인지 해석으로 가능할 때 OpenRouter/Nous 유지, 필요 시 자동 cross-provider fallback. Telegram 및 Discord의 인터랙티브 모델 picker. ([#5181](https://github.com/NousResearch/hermes-agent/pull/5181), [#5742](https://github.com/NousResearch/hermes-agent/pull/5742))

- **자가 최적화된 GPT/Codex 도구 사용 가이던스** — agent가 자동화된 행동 벤치마킹을 통해 GPT 및 Codex 도구 호출의 5가지 실패 모드 진단 및 패치, OpenAI 모델의 안정성 극적 개선. 구조화된 reasoning을 위한 실행 규율 가이던스 및 thinking-only prefill continuation 포함. ([#6120](https://github.com/NousResearch/hermes-agent/pull/6120), [#5414](https://github.com/NousResearch/hermes-agent/pull/5414), [#5931](https://github.com/NousResearch/hermes-agent/pull/5931))

- **Google AI Studio (Gemini) Native Provider** — Google의 AI Studio API를 통한 Gemini 모델 직접 접근. 모든 provider의 실시간 context length 감지를 위한 자동 models.dev 레지스트리 통합 포함. ([#5577](https://github.com/NousResearch/hermes-agent/pull/5577))

- **inactivity 기반 agent 타임아웃** — Gateway 및 cron 타임아웃이 이제 wall-clock 시간 대신 실제 도구 활동 추적. 적극적으로 작동하는 장시간 실행 task는 죽지 않음 — 진정으로 idle한 agent만 타임아웃. ([#5389](https://github.com/NousResearch/hermes-agent/pull/5389), [#5440](https://github.com/NousResearch/hermes-agent/pull/5440))

- **Slack 및 Telegram의 Approval 버튼** — `/approve` 입력 대신 native 플랫폼 버튼을 통한 위험 명령 approval. Slack은 스레드 context 보존, Telegram은 approval 상태용 emoji reaction. ([#5890](https://github.com/NousResearch/hermes-agent/pull/5890), [#5975](https://github.com/NousResearch/hermes-agent/pull/5975))

- **MCP OAuth 2.1 PKCE + OSV 멀웨어 스캔** — MCP 서버 인증을 위한 풀 표준 호환 OAuth, OSV 취약점 데이터베이스를 통한 MCP extension 패키지 자동 멀웨어 스캔. ([#5420](https://github.com/NousResearch/hermes-agent/pull/5420), [#5305](https://github.com/NousResearch/hermes-agent/pull/5305))

- **중앙화된 로깅 및 Config 검증** — `~/.hermes/logs/`로 구조화된 로깅(agent.log + errors.log), 테일링 및 필터링용 `hermes logs` 명령. config 구조 검증으로 시작 시 잘못된 YAML이 cryptic 실패 일으키기 전에 포착. ([#5430](https://github.com/NousResearch/hermes-agent/pull/5430), [#5426](https://github.com/NousResearch/hermes-agent/pull/5426))

- **플러그인 시스템 확장** — 플러그인이 이제 CLI 서브커맨드 등록, correlation ID와 함께 request-scoped API 훅 수신, 설치 중 필요 env var prompt, 세션 라이프사이클 이벤트(finalize/reset) 훅 가능. ([#5295](https://github.com/NousResearch/hermes-agent/pull/5295), [#5427](https://github.com/NousResearch/hermes-agent/pull/5427), [#5470](https://github.com/NousResearch/hermes-agent/pull/5470), [#6129](https://github.com/NousResearch/hermes-agent/pull/6129))

- **Matrix Tier 1 및 플랫폼 강화** — Matrix가 reaction, 읽기 영수증, 풍부한 형식, room 관리 받음. Discord에 채널 컨트롤 및 ignored 채널 추가. Signal에 풀 MEDIA: tag delivery. Mattermost에 파일 첨부. 모든 플랫폼 전반의 포괄적 안정성 수정. ([#5275](https://github.com/NousResearch/hermes-agent/pull/5275), [#5975](https://github.com/NousResearch/hermes-agent/pull/5975), [#5602](https://github.com/NousResearch/hermes-agent/pull/5602))

- **보안 강화 패스** — 통합된 SSRF 보호, timing 공격 완화, tar traversal 방지, credential 누출 가드, cron path traversal 강화, 크로스 세션 격리. 모든 백엔드의 터미널 workdir 정화. ([#5944](https://github.com/NousResearch/hermes-agent/pull/5944), [#5613](https://github.com/NousResearch/hermes-agent/pull/5613), [#5629](https://github.com/NousResearch/hermes-agent/pull/5629))

---

## 🏗️ 코어 에이전트 및 아키텍처

### Provider 및 모델 지원
- **Native Google AI Studio (Gemini) provider** + 자동 context length 감지를 위한 models.dev 통합 ([#5577](https://github.com/NousResearch/hermes-agent/pull/5577))
- **`/model` 명령 — 풀 provider+모델 시스템 개편** — CLI 및 모든 gateway 플랫폼에서 aggregator 인지 해석을 갖춘 라이브 전환 ([#5181](https://github.com/NousResearch/hermes-agent/pull/5181))
- **Telegram 및 Discord용 인터랙티브 모델 picker** — 인라인 버튼 기반 모델 선택 ([#5742](https://github.com/NousResearch/hermes-agent/pull/5742))
- **모델 선택의 가격 표시를 갖춘 Nous Portal 무료 tier 모델 gating** ([#5880](https://github.com/NousResearch/hermes-agent/pull/5880))
- **OpenRouter 및 Nous Portal provider용 모델 가격 표시** ([#5416](https://github.com/NousResearch/hermes-agent/pull/5416))
- **xAI (Grok) prompt 캐싱** `x-grok-conv-id` 헤더 통해 ([#5604](https://github.com/NousResearch/hermes-agent/pull/5604))
- **direct xAI 사용용 Grok가 도구 사용 강제 모델에 추가** ([#5595](https://github.com/NousResearch/hermes-agent/pull/5595))
- **MiniMax TTS provider** (speech-2.8) ([#4963](https://github.com/NousResearch/hermes-agent/pull/4963))
- **non-agentic 모델 경고** — 도구 사용용으로 설계되지 않은 Hermes LLM 모델 로드 시 경고 ([#5378](https://github.com/NousResearch/hermes-agent/pull/5378))
- **Ollama Cloud auth, /model 전환 영속화**, alias 탭 자동완성 ([#5269](https://github.com/NousResearch/hermes-agent/pull/5269))
- **OpenCode Go 모델 이름의 점 보존** (minimax-m2.7, glm-4.5, kimi-k2.5) ([#5597](https://github.com/NousResearch/hermes-agent/pull/5597))
- **MiniMax 모델 404 수정** — OpenCode Go용 Anthropic base URL에서 /v1 제거 ([#4918](https://github.com/NousResearch/hermes-agent/pull/4918))
- **pooled 페일오버에서 provider credential reset window 존중** ([#5188](https://github.com/NousResearch/hermes-agent/pull/5188))
- **credential pool과 credentials 파일 간 OAuth 토큰 sync** ([#4981](https://github.com/NousResearch/hermes-agent/pull/4981))
- **stale OAuth credential**이 더 이상 OpenRouter 사용자를 자동 감지에서 차단하지 않음 ([#5746](https://github.com/NousResearch/hermes-agent/pull/5746))
- **Codex OAuth credential pool 연결 끊김** + expired token import 수정 ([#5681](https://github.com/NousResearch/hermes-agent/pull/5681))
- **소진 시 `~/.codex/auth.json`에서 Codex pool 항목 sync** — @GratefulDave ([#5610](https://github.com/NousResearch/hermes-agent/pull/5610))
- **보조 client payment fallback** — 402 시 다음 provider로 retry ([#5599](https://github.com/NousResearch/hermes-agent/pull/5599))
- **보조 client가 명명된 커스텀 provider 해석** 및 'main' alias ([#5978](https://github.com/NousResearch/hermes-agent/pull/5978))
- **Nous 무료 tier에서 비-vision 보조 task용 mimo-v2-pro 사용** ([#6018](https://github.com/NousResearch/hermes-agent/pull/6018))
- **Vision 자동 감지**가 main provider 먼저 시도 ([#6041](https://github.com/NousResearch/hermes-agent/pull/6041))
- **Provider 재정렬 및 빠른 설치** — @austinpickett ([#4664](https://github.com/NousResearch/hermes-agent/pull/4664))
- **Nous OAuth access_token**이 더 이상 inference API key로 사용되지 않음 — @SHL0MS ([#5564](https://github.com/NousResearch/hermes-agent/pull/5564))
- **Nous 로그인 중 HERMES_PORTAL_BASE_URL env var 존중** — @benbarclay ([#5745](https://github.com/NousResearch/hermes-agent/pull/5745))
- **Nous portal/inference URL용 env var override** ([#5419](https://github.com/NousResearch/hermes-agent/pull/5419))
- **probe 및 캐시를 통한 Z.AI endpoint 자동 감지** ([#5763](https://github.com/NousResearch/hermes-agent/pull/5763))
- **MiniMax context length, 모델 카탈로그, thinking 가드, aux 모델, config base_url** 수정 ([#6082](https://github.com/NousResearch/hermes-agent/pull/6082))
- **커뮤니티 provider/모델 해석 수정** — 4개 커뮤니티 PR + MiniMax aux URL 추출 ([#5983](https://github.com/NousResearch/hermes-agent/pull/5983))

### Agent Loop 및 Conversation
- **자동화된 행동 벤치마킹을 통한 자가 최적화된 GPT/Codex 도구 사용 가이던스** — agent 자가 진단 및 5개 실패 모드 패치 ([#6120](https://github.com/NousResearch/hermes-agent/pull/6120))
- **시스템 prompt의 GPT/Codex 실행 규율 가이던스** ([#5414](https://github.com/NousResearch/hermes-agent/pull/5414))
- **구조화된 reasoning 응답용 thinking-only prefill continuation** ([#5931](https://github.com/NousResearch/hermes-agent/pull/5931))
- **retry 없이 reasoning-only 응답 수락** — 무한 retry 대신 콘텐츠를 "(empty)"로 설정 ([#5278](https://github.com/NousResearch/hermes-agent/pull/5278))
- **Jittered retry backoff** — API retry용 jitter를 갖춘 exponential backoff ([#6048](https://github.com/NousResearch/hermes-agent/pull/6048))
- **스마트 thinking 블록 시그니처 관리** — 턴 간 Anthropic thinking 시그니처 보존 및 관리 ([#6112](https://github.com/NousResearch/hermes-agent/pull/6112))
- **JSON Schema 타입에 도구 호출 인자 강제** — 숫자/boolean 대신 문자열을 보내는 모델 수정 ([#5265](https://github.com/NousResearch/hermes-agent/pull/5265))
- **oversized 도구 결과를 파일에 저장** 파괴적 truncation 대신 ([#5210](https://github.com/NousResearch/hermes-agent/pull/5210))
- **샌드박스 인지 도구 결과 영속화** ([#6085](https://github.com/NousResearch/hermes-agent/pull/6085))
- **edit 실패 후 streaming fallback 개선** ([#6110](https://github.com/NousResearch/hermes-agent/pull/6110))
- **Codex 빈 출력 갭** fallback + normalizer + 보조 client에서 커버 ([#5724](https://github.com/NousResearch/hermes-agent/pull/5724), [#5730](https://github.com/NousResearch/hermes-agent/pull/5730), [#5734](https://github.com/NousResearch/hermes-agent/pull/5734))
- **output_item.done 이벤트에서 Codex stream 출력 backfill** ([#5689](https://github.com/NousResearch/hermes-agent/pull/5689))
- **도구 경계 후 stream consumer가 새 메시지 생성** ([#5739](https://github.com/NousResearch/hermes-agent/pull/5739))
- **빈 stream 출력용 정규화와 Codex 검증 정렬** ([#5940](https://github.com/NousResearch/hermes-agent/pull/5940))
- **copilot-acp 어댑터의 도구 호출 브릿지** ([#5460](https://github.com/NousResearch/hermes-agent/pull/5460))
- **chat-completions 페이로드에서 transcript-only role 필터링** ([#4880](https://github.com/NousResearch/hermes-agent/pull/4880))
- **temperature 제한 모델의 context compaction 실패 수정** — @MadKangYu ([#5608](https://github.com/NousResearch/hermes-agent/pull/5608))
- **모든 strict API용 tool_calls 정화** (Fireworks, Mistral 등) — @lumethegreat ([#5183](https://github.com/NousResearch/hermes-agent/pull/5183))

### 메모리 및 세션
- **Supermemory memory provider** — 다중 컨테이너, search_mode, identity 템플릿, env var override를 갖춘 새 memory plugin ([#5737](https://github.com/NousResearch/hermes-agent/pull/5737), [#5933](https://github.com/NousResearch/hermes-agent/pull/5933))
- **기본 공유 스레드 세션** — gateway 플랫폼 전반의 다중 사용자 스레드 지원 ([#5391](https://github.com/NousResearch/hermes-agent/pull/5391))
- **부모에 연결되고 세션 리스트에서 숨겨진 subagent 세션** ([#5309](https://github.com/NousResearch/hermes-agent/pull/5309))
- **profile 범위 메모리 격리** 및 clone 지원 ([#4845](https://github.com/NousResearch/hermes-agent/pull/4845))
- **per-user scoping을 위해 memory plugin에 gateway user_id 전달** ([#5895](https://github.com/NousResearch/hermes-agent/pull/5895))
- **Honcho plugin drift 개편** + plugin CLI 등록 시스템 ([#5295](https://github.com/NousResearch/hermes-agent/pull/5295))
- **Honcho holographic prompt 및 trust score** 렌더링 보존 ([#4872](https://github.com/NousResearch/hermes-agent/pull/4872))
- **Honcho doctor 수정** — memory_mode 대신 recall_mode 사용 — @techguysimon ([#5645](https://github.com/NousResearch/hermes-agent/pull/5645))
- **RetainDB** — API 라우트, 쓰기 큐, dialectic, agent 모델, file tools 수정 ([#5461](https://github.com/NousResearch/hermes-agent/pull/5461))
- **Hindsight memory plugin 개편** + memory setup wizard 수정 ([#5094](https://github.com/NousResearch/hermes-agent/pull/5094))
- **mem0 API v2 호환**, prefetch context 펜싱, secret redaction ([#5423](https://github.com/NousResearch/hermes-agent/pull/5423))
- **mem0 env var가 either/or 대신 mem0.json과 병합** ([#4939](https://github.com/NousResearch/hermes-agent/pull/4939))
- **모든 memory provider 작업에 사용되는 깨끗한 사용자 메시지** ([#4940](https://github.com/NousResearch/hermes-agent/pull/4940))
- **/new 및 /resume의 silent memory flush 실패 수정** — @ryanautomated ([#5640](https://github.com/NousResearch/hermes-agent/pull/5640))
- **세션 commit용 OpenViking atexit safety net** ([#5664](https://github.com/NousResearch/hermes-agent/pull/5664))
- **다중 tenant 서버용 OpenViking tenant 범위 헤더** ([#4936](https://github.com/NousResearch/hermes-agent/pull/4936))
- **ByteRover brv 쿼리**가 LLM 호출 전 동기적으로 실행 ([#4831](https://github.com/NousResearch/hermes-agent/pull/4831))

---

## 📱 메시징 플랫폼 (Gateway)

### Gateway Core
- **inactivity 기반 agent 타임아웃** — 스마트 활동 추적으로 wall-clock 타임아웃 교체; 장시간 활성 task는 죽지 않음 ([#5389](https://github.com/NousResearch/hermes-agent/pull/5389))
- **Slack 및 Telegram의 approval 버튼** + Slack 스레드 context 보존 ([#5890](https://github.com/NousResearch/hermes-agent/pull/5890))
- **/update 출력 라이브 streaming** + 사용자에게 인터랙티브 prompt 전달 ([#5180](https://github.com/NousResearch/hermes-agent/pull/5180))
- **무한 타임아웃 지원** + 주기적 알림 + actionable 에러 메시지 ([#4959](https://github.com/NousResearch/hermes-agent/pull/4959))
- **중복 메시지 방지** — gateway dedup + partial stream 가드 ([#4878](https://github.com/NousResearch/hermes-agent/pull/4878))
- **Webhook delivery_info 영속화** + /status의 풀 세션 ID ([#5942](https://github.com/NousResearch/hermes-agent/pull/5942))
- **도구 미리보기 truncation**이 모든 all/new progress 모드에서 tool_preview_length 존중 ([#5937](https://github.com/NousResearch/hermes-agent/pull/5937))
- **all/new 도구 progress 모드용 짧은 미리보기 truncation 복원** ([#4935](https://github.com/NousResearch/hermes-agent/pull/4935))
- **업데이트 대기 상태**가 손상 방지를 위해 atomic 작성 ([#4923](https://github.com/NousResearch/hermes-agent/pull/4923))
- **턴별 격리된 approval 세션 key** ([#4884](https://github.com/NousResearch/hermes-agent/pull/4884))
- **/approve, /deny, /stop, /new용 활성 세션 가드 우회** ([#4926](https://github.com/NousResearch/hermes-agent/pull/4926), [#5765](https://github.com/NousResearch/hermes-agent/pull/5765))
- **approval 대기 중 typing indicator 일시 중지** ([#5893](https://github.com/NousResearch/hermes-agent/pull/5893))
- **caption 검사**가 substring 대신 정확한 line-by-line 매치 사용(모든 플랫폼) ([#5939](https://github.com/NousResearch/hermes-agent/pull/5939))
- **streamed gateway 메시지에서 MEDIA: tag 제거** ([#5152](https://github.com/NousResearch/hermes-agent/pull/5152))
- **전송 전 cron delivery에서 MEDIA: tag 추출** ([#5598](https://github.com/NousResearch/hermes-agent/pull/5598))
- **profile 인지 서비스 unit** + voice transcription 정리 ([#5972](https://github.com/NousResearch/hermes-agent/pull/5972))
- **atomic 쓰기를 갖춘 thread-safe PairingStore** — @CharlieKerfoot ([#5656](https://github.com/NousResearch/hermes-agent/pull/5656))
- **base 플랫폼 로그의 미디어 URL 정화** — @WAXLYY ([#5631](https://github.com/NousResearch/hermes-agent/pull/5631))
- **Telegram fallback IP 활성화 로그 노이즈 감소** — @MadKangYu ([#5615](https://github.com/NousResearch/hermes-agent/pull/5615))
- **self-binding 방지를 위한 cron static 메서드 wrapper** ([#5299](https://github.com/NousResearch/hermes-agent/pull/5299))
- **stale 'hermes login'을 'hermes auth'로 교체** + credential 제거 re-seeding 수정 ([#5670](https://github.com/NousResearch/hermes-agent/pull/5670))

### Telegram
- **supergroup 포럼 토픽용 그룹 토픽 skill 바인딩** ([#4886](https://github.com/NousResearch/hermes-agent/pull/4886))
- **approval 상태 및 알림용 emoji reaction** ([#5975](https://github.com/NousResearch/hermes-agent/pull/5975))
- **전송 타임아웃의 중복 메시지 delivery 방지** ([#5153](https://github.com/NousResearch/hermes-agent/pull/5153))
- **명령 이름 정화**로 잘못된 문자 제거 ([#5596](https://github.com/NousResearch/hermes-agent/pull/5596))
- **per-platform 비활성화 skill**이 Telegram 메뉴 및 gateway dispatch에서 존중 ([#4799](https://github.com/NousResearch/hermes-agent/pull/4799))
- **/approve 및 /deny**가 running-agent 가드를 통해 라우팅 ([#4798](https://github.com/NousResearch/hermes-agent/pull/4798))

### Discord
- **채널 컨트롤** — ignored_channels 및 no_thread_channels config 옵션 ([#5975](https://github.com/NousResearch/hermes-agent/pull/5975))
- **공유 gateway 로직을 통해 native 슬래시 명령으로 등록된 skill** ([#5603](https://github.com/NousResearch/hermes-agent/pull/5603))
- **/approve, /deny, /queue, /background, /btw**가 native 슬래시 명령으로 등록 ([#4800](https://github.com/NousResearch/hermes-agent/pull/4800), [#5477](https://github.com/NousResearch/hermes-agent/pull/5477))
- **시작 시 불필요한 members intent** 제거 + 토큰 lock 누수 수정 ([#5302](https://github.com/NousResearch/hermes-agent/pull/5302))

### Slack
- **스레드 engagement** — 봇이 시작한 및 mention된 스레드에서 자동 응답 ([#5897](https://github.com/NousResearch/hermes-agent/pull/5897))
- **edit_message의 mrkdwn** + @mention 없는 스레드 reply ([#5733](https://github.com/NousResearch/hermes-agent/pull/5733))

### Matrix
- **Tier 1 기능 parity** — reaction, 읽기 영수증, 풍부한 형식, room 관리 ([#5275](https://github.com/NousResearch/hermes-agent/pull/5275))
- **MATRIX_REQUIRE_MENTION 및 MATRIX_AUTO_THREAD** 지원 ([#5106](https://github.com/NousResearch/hermes-agent/pull/5106))
- **포괄적 안정성** — 암호화된 미디어, auth 복구, cron E2EE, Synapse 호환 ([#5271](https://github.com/NousResearch/hermes-agent/pull/5271))
- **CJK 입력, E2EE, 재연결** 수정 ([#5665](https://github.com/NousResearch/hermes-agent/pull/5665))

### Signal
- **풀 MEDIA: tag delivery** — send_image_file, send_voice, send_video 구현 ([#5602](https://github.com/NousResearch/hermes-agent/pull/5602))

### Mattermost
- **파일 첨부** — post에 파일 첨부 있을 때 메시지 타입을 DOCUMENT로 설정 — @nericervin ([#5609](https://github.com/NousResearch/hermes-agent/pull/5609))

### Feishu
- **인터랙티브 카드 approval 버튼** ([#6043](https://github.com/NousResearch/hermes-agent/pull/6043))
- **재연결 및 ACL** 수정 ([#5665](https://github.com/NousResearch/hermes-agent/pull/5665))

### Webhooks
- **`{__raw__}` 템플릿 토큰** 및 포럼 토픽용 thread_id passthrough ([#5662](https://github.com/NousResearch/hermes-agent/pull/5662))

---

## 🖥️ CLI 및 사용자 경험

### 인터랙티브 CLI
- **reasoning 블록 완료까지 응답 콘텐츠 지연** ([#5773](https://github.com/NousResearch/hermes-agent/pull/5773))
- **터미널 resize 시 ghost 상태 표시줄 라인 정리** ([#4960](https://github.com/NousResearch/hermes-agent/pull/4960))
- **paste된 텍스트의 \r\n 및 \r 줄 끝 정규화** ([#4849](https://github.com/NousResearch/hermes-agent/pull/4849))
- **ChatConsole 에러, curses 스크롤, skin 인지 banner, git 상태** banner 수정 ([#5974](https://github.com/NousResearch/hermes-agent/pull/5974))
- **native Windows 이미지 paste** 지원 ([#5917](https://github.com/NousResearch/hermes-agent/pull/5917))
- **--yolo 및 기타 플래그**가 'chat' 서브커맨드 앞에 놓일 때 더 이상 silently 떨어지지 않음 ([#5145](https://github.com/NousResearch/hermes-agent/pull/5145))

### 셋업 및 설정
- **config 구조 검증** — 시작 시 actionable 에러 메시지로 잘못된 YAML 감지 ([#5426](https://github.com/NousResearch/hermes-agent/pull/5426))
- **`~/.hermes/logs/`로 중앙화된 로깅** — `hermes logs` 명령을 갖춘 agent.log (INFO+), errors.log (WARNING+) ([#5430](https://github.com/NousResearch/hermes-agent/pull/5430))
- **setup wizard 섹션에 문서 링크 추가** ([#5283](https://github.com/NousResearch/hermes-agent/pull/5283))
- **Doctor 진단** — sync provider 검사, config migration, WAL 및 mem0 진단 ([#5077](https://github.com/NousResearch/hermes-agent/pull/5077))
- **타임아웃 디버그 로깅** 및 사용자 진단 개선 ([#5370](https://github.com/NousResearch/hermes-agent/pull/5370))
- **reasoning effort를 config.yaml만으로 통합** ([#6118](https://github.com/NousResearch/hermes-agent/pull/6118))
- **시작 시 영구 명령 allowlist 로드** ([#5076](https://github.com/NousResearch/hermes-agent/pull/5076))
- **`hermes auth remove`**가 이제 env-seeded credential 영구 정리 ([#5285](https://github.com/NousResearch/hermes-agent/pull/5285))
- **업데이트 중 모든 profile에 번들 skill sync** ([#5795](https://github.com/NousResearch/hermes-agent/pull/5795))
- **`hermes update`가 더 이상 갓 재시작된 gateway 서비스 죽이지 않음** ([#5448](https://github.com/NousResearch/hermes-agent/pull/5448))
- **모든 gateway CLI 명령에 subprocess.run() 타임아웃 추가** ([#5424](https://github.com/NousResearch/hermes-agent/pull/5424))
- **Codex refresh 토큰 재사용 시 actionable 에러 메시지** — @tymrtn ([#5612](https://github.com/NousResearch/hermes-agent/pull/5612))
- **Google-workspace skill 스크립트가 이제 직접 실행 가능** — @xinbenlv ([#5624](https://github.com/NousResearch/hermes-agent/pull/5624))

### Cron 시스템
- **inactivity 기반 cron 타임아웃** — wall-clock 교체; 활성 task가 무기한 실행 ([#5440](https://github.com/NousResearch/hermes-agent/pull/5440))
- **데이터 수집 및 변경 감지용 사전 실행 스크립트 주입** ([#5082](https://github.com/NousResearch/hermes-agent/pull/5082))
- **작업 상태의 delivery 실패 추적** ([#6042](https://github.com/NousResearch/hermes-agent/pull/6042))
- **cron prompt의 delivery 가이던스** — send_message thrashing 중지 ([#5444](https://github.com/NousResearch/hermes-agent/pull/5444))
- **MEDIA 파일이 native 플랫폼 첨부로 delivery** ([#5921](https://github.com/NousResearch/hermes-agent/pull/5921))
- **응답 어디서나 [SILENT] 억제 작동** — @auspic7 ([#5654](https://github.com/NousResearch/hermes-agent/pull/5654))
- **Cron path traversal** 강화 ([#5147](https://github.com/NousResearch/hermes-agent/pull/5147))

---

## 🔧 도구 시스템

### 터미널 및 실행
- **원격 백엔드의 execute_code** — 코드 실행이 이제 Docker, SSH, Modal 및 기타 원격 터미널 백엔드에서 작동 ([#5088](https://github.com/NousResearch/hermes-agent/pull/5088))
- **터미널 결과의 일반 CLI 도구용 exit 코드 context** — agent가 무엇이 잘못되었는지 이해하는 데 도움 ([#5144](https://github.com/NousResearch/hermes-agent/pull/5144))
- **점진적 하위 디렉토리 hint 검색** — agent가 탐색하면서 프로젝트 구조 학습 ([#5291](https://github.com/NousResearch/hermes-agent/pull/5291))
- **백그라운드 프로세스용 notify_on_complete** — 장시간 실행 task 완료 시 알림 받기 ([#5779](https://github.com/NousResearch/hermes-agent/pull/5779))
- **Docker env config** — docker_env config를 통한 명시적 컨테이너 환경 변수 ([#4738](https://github.com/NousResearch/hermes-agent/pull/4738))
- **터미널 도구 결과에 approval 메타데이터 포함** ([#5141](https://github.com/NousResearch/hermes-agent/pull/5141))
- **모든 백엔드의 터미널 도구 workdir 파라미터 정화** ([#5629](https://github.com/NousResearch/hermes-agent/pull/5629))
- **detached 프로세스 크래시 복구** 상태 수정 ([#6101](https://github.com/NousResearch/hermes-agent/pull/6101))
- **공백이 있는 agent-browser path 보존** — @Vasanthdev2004 ([#6077](https://github.com/NousResearch/hermes-agent/pull/6077))
- **macOS의 이미지 읽기용 portable base64 인코딩** — @CharlieKerfoot ([#5657](https://github.com/NousResearch/hermes-agent/pull/5657))

### 브라우저
- **관리되는 브라우저 provider를 Browserbase에서 Browser Use로 전환** — @benbarclay ([#5750](https://github.com/NousResearch/hermes-agent/pull/5750))
- **Firecrawl 클라우드 브라우저** provider — @alt-glitch ([#5628](https://github.com/NousResearch/hermes-agent/pull/5628))
- **browser_console 표현식 파라미터를 통한 JS 평가** ([#5303](https://github.com/NousResearch/hermes-agent/pull/5303))
- **Windows 브라우저** 수정 ([#5665](https://github.com/NousResearch/hermes-agent/pull/5665))

### MCP
- **MCP OAuth 2.1 PKCE** — 풀 표준 호환 OAuth 클라이언트 지원 ([#5420](https://github.com/NousResearch/hermes-agent/pull/5420))
- **MCP extension 패키지용 OSV 멀웨어 검사** ([#5305](https://github.com/NousResearch/hermes-agent/pull/5305))
- **structuredContent를 텍스트보다 선호** + no_mcp 센티넬 ([#5979](https://github.com/NousResearch/hermes-agent/pull/5979))
- **MCP 서버 이름의 unknown toolset 경고 억제** ([#5279](https://github.com/NousResearch/hermes-agent/pull/5279))

### 웹 및 파일
- **.zip 문서 지원** + 원격 백엔드에 캐시 디렉토리 자동 마운트 ([#4846](https://github.com/NousResearch/hermes-agent/pull/4846))
- **send_message 에러의 쿼리 secret redact** — @WAXLYY ([#5650](https://github.com/NousResearch/hermes-agent/pull/5650))

### Delegation
- **credential pool 공유** + subagent용 워크스페이스 path hint ([#5748](https://github.com/NousResearch/hermes-agent/pull/5748))

### ACP (VS Code / Zed / JetBrains)
- **ACP 개선 집계** — auth 호환, 프로토콜 수정, 명령 광고, delegation, SSE 이벤트 ([#5292](https://github.com/NousResearch/hermes-agent/pull/5292))

---

## 🧩 Skills 생태계

### Skills 시스템
- **skill config 인터페이스** — skill이 setup 중 prompt되고 로드 시 주입되는 필수 config.yaml 설정 선언 가능 ([#5635](https://github.com/NousResearch/hermes-agent/pull/5635))
- **Plugin CLI 등록 시스템** — plugin이 main.py를 건드리지 않고 자체 CLI 서브커맨드 등록 ([#5295](https://github.com/NousResearch/hermes-agent/pull/5295))
- **plugin용 도구 호출 correlation ID를 갖춘 request 범위 API 훅** ([#5427](https://github.com/NousResearch/hermes-agent/pull/5427))
- **세션 라이프사이클 훅** — CLI + gateway용 on_session_finalize 및 on_session_reset ([#6129](https://github.com/NousResearch/hermes-agent/pull/6129))
- **plugin 설치 중 필요 env var prompt** — @kshitijk4poor ([#5470](https://github.com/NousResearch/hermes-agent/pull/5470))
- **Plugin 이름 검증** — plugin 루트로 해석되는 이름 거부 ([#5368](https://github.com/NousResearch/hermes-agent/pull/5368))
- **prompt cache 보존을 위해 사용자 메시지로 이동된 pre_llm_call plugin context** ([#5146](https://github.com/NousResearch/hermes-agent/pull/5146))

### 새 및 업데이트된 Skills
- **popular-web-designs** — 54개 프로덕션 웹사이트 디자인 시스템 ([#5194](https://github.com/NousResearch/hermes-agent/pull/5194))
- **p5js creative coding** — @SHL0MS ([#5600](https://github.com/NousResearch/hermes-agent/pull/5600))
- **manim-video** — 수학 및 기술 애니메이션 — @SHL0MS ([#4930](https://github.com/NousResearch/hermes-agent/pull/4930))
- **llm-wiki** — Karpathy의 LLM Wiki skill ([#5635](https://github.com/NousResearch/hermes-agent/pull/5635))
- **gitnexus-explorer** — 코드베이스 인덱싱 및 지식 서빙 ([#5208](https://github.com/NousResearch/hermes-agent/pull/5208))
- **research-paper-writing** — AI-Scientist 및 GPT-Researcher 패턴 — @SHL0MS ([#5421](https://github.com/NousResearch/hermes-agent/pull/5421))
- **blogwatcher**가 JulienTant fork로 업데이트 ([#5759](https://github.com/NousResearch/hermes-agent/pull/5759))
- **claude-code skill** 포괄적 재작성 v2.0 + v2.2 ([#5155](https://github.com/NousResearch/hermes-agent/pull/5155), [#5158](https://github.com/NousResearch/hermes-agent/pull/5158))
- **코드 검증 skill** 하나로 통합 ([#4854](https://github.com/NousResearch/hermes-agent/pull/4854))
- **Manim CE 참조 문서** 확장 — geometry, 애니메이션, LaTeX — @leotrs ([#5791](https://github.com/NousResearch/hermes-agent/pull/5791))
- **Manim-video 참조** — design thinking, updater, paper explainer, decoration, production quality — @SHL0MS ([#5588](https://github.com/NousResearch/hermes-agent/pull/5588), [#5408](https://github.com/NousResearch/hermes-agent/pull/5408))

---

## 🔒 보안 및 안정성

### 보안 강화
- **통합된 보안** — SSRF 보호, timing 공격 완화, tar traversal 방지, credential 누출 가드 ([#5944](https://github.com/NousResearch/hermes-agent/pull/5944))
- **크로스 세션 격리** + cron path traversal 강화 ([#5613](https://github.com/NousResearch/hermes-agent/pull/5613))
- **모든 백엔드의 터미널 도구 workdir 파라미터 정화** ([#5629](https://github.com/NousResearch/hermes-agent/pull/5629))
- **approval 'once' 세션 escalation 방지** + cron delivery 플랫폼 검증 ([#5280](https://github.com/NousResearch/hermes-agent/pull/5280))
- **profile 범위 Google Workspace OAuth 토큰** 보호 ([#4910](https://github.com/NousResearch/hermes-agent/pull/4910))

### 안정성
- **누적 방지를 위한 적극적 worktree 및 branch 정리** ([#6134](https://github.com/NousResearch/hermes-agent/pull/6134))
- **redact 정규식의 O(n²) 재앙적 backtracking 수정** — 큰 출력에 100x 개선 ([#4962](https://github.com/NousResearch/hermes-agent/pull/4962))
- **core, web, delegate, browser tool 전반의 런타임 안정성 수정** ([#4843](https://github.com/NousResearch/hermes-agent/pull/4843))
- **API 서버 streaming 수정** + 대화 history 지원 ([#5977](https://github.com/NousResearch/hermes-agent/pull/5977))
- **OpenViking API endpoint path 및 응답 파싱 수정** ([#5078](https://github.com/NousResearch/hermes-agent/pull/5078))

---

## 🐛 주요 버그 수정

- **9개 커뮤니티 버그 수정 추출** — gateway, cron, deps, macOS launchd 한 배치 ([#5288](https://github.com/NousResearch/hermes-agent/pull/5288))
- **코어 버그 수정 배치** — 모델 config, 세션 reset, alias fallback, launchctl, delegation, atomic 쓰기 ([#5630](https://github.com/NousResearch/hermes-agent/pull/5630))
- **gateway/플랫폼 수정 배치** — matrix E2EE, CJK 입력, Windows 브라우저, Feishu 재연결 + ACL ([#5665](https://github.com/NousResearch/hermes-agent/pull/5665))
- **stale 테스트 skip 제거**, 정규식 backtracking, 파일 검색 버그, 테스트 flakiness ([#4969](https://github.com/NousResearch/hermes-agent/pull/4969))
- **Nix flake** — 버전 읽기, uv.lock 재생성, hermes_logging 추가 — @alt-glitch ([#5651](https://github.com/NousResearch/hermes-agent/pull/5651))
- **소문자 변수 redaction** 회귀 테스트 ([#5185](https://github.com/NousResearch/hermes-agent/pull/5185))

---

## 🧪 테스팅

- **14개 파일에서 57개 실패 CI 테스트 복구** ([#5823](https://github.com/NousResearch/hermes-agent/pull/5823))
- **테스트 스위트 재아키텍처** + CI 실패 수정 — @alt-glitch ([#5946](https://github.com/NousResearch/hermes-agent/pull/5946))
- **코드베이스 전반 lint 정리** — 미사용 import, 죽은 코드, 비효율적 패턴 ([#5821](https://github.com/NousResearch/hermes-agent/pull/5821))
- **browser_close 도구 제거** — 자동 정리가 처리 ([#5792](https://github.com/NousResearch/hermes-agent/pull/5792))

---

## 📚 문서

- **포괄적 문서 감사** — stale 정보 수정, thin 페이지 확장, 깊이 추가 ([#5393](https://github.com/NousResearch/hermes-agent/pull/5393))
- **40개+ 불일치 수정** 문서와 코드베이스 간 ([#5818](https://github.com/NousResearch/hermes-agent/pull/5818))
- **지난주 PR의 13개 기능 문서화** ([#5815](https://github.com/NousResearch/hermes-agent/pull/5815))
- **가이드 섹션 개편** — 기존 수정 + 3개 새 튜토리얼 추가 ([#5735](https://github.com/NousResearch/hermes-agent/pull/5735))
- **4개 docs PR 추출** — docker setup, 업데이트 후 검증, 로컬 LLM 가이드, signal-cli 설치 ([#5727](https://github.com/NousResearch/hermes-agent/pull/5727))
- **Discord 설정 참조** ([#5386](https://github.com/NousResearch/hermes-agent/pull/5386))
- **커뮤니티 FAQ 항목** 일반 워크플로우 및 트러블슈팅용 ([#4797](https://github.com/NousResearch/hermes-agent/pull/4797))
- **로컬 모델 서버용 WSL2 네트워킹 가이드** ([#5616](https://github.com/NousResearch/hermes-agent/pull/5616))
- **Honcho CLI 참조** + plugin CLI 등록 문서 ([#5308](https://github.com/NousResearch/hermes-agent/pull/5308))
- **llm-wiki의 서버용 Obsidian Headless setup** ([#5660](https://github.com/NousResearch/hermes-agent/pull/5660))
- **Hermes Mod 비주얼 skin 에디터** skin 페이지에 추가 ([#6095](https://github.com/NousResearch/hermes-agent/pull/6095))

---

## 👥 기여자

### Core
- **@teknium1** — 179 PR

### Top 커뮤니티 기여자
- **@SHL0MS** (7 PR) — p5js creative coding skill, manim-video skill + 5개 reference 확장, research-paper-writing, Nous OAuth 수정, manim 폰트 수정
- **@alt-glitch** (3 PR) — Firecrawl 클라우드 브라우저 provider, 테스트 재아키텍처 + CI 수정, Nix flake 수정
- **@benbarclay** (2 PR) — Browser Use 관리 provider 전환, Nous portal base URL 수정
- **@CharlieKerfoot** (2 PR) — macOS portable base64 인코딩, thread-safe PairingStore
- **@WAXLYY** (2 PR) — send_message secret redaction, gateway 미디어 URL 정화
- **@MadKangYu** (2 PR) — Telegram 로그 노이즈 감소, temperature 제한 모델용 context compaction 수정

### 모든 기여자
@alt-glitch, @austinpickett, @auspic7, @benbarclay, @CharlieKerfoot, @GratefulDave, @kshitijk4poor, @leotrs, @lumethegreat, @MadKangYu, @nericervin, @ryanautomated, @SHL0MS, @techguysimon, @tymrtn, @Vasanthdev2004, @WAXLYY, @xinbenlv

---

**Full Changelog**: [v2026.4.3...v2026.4.8](https://github.com/NousResearch/hermes-agent/compare/v2026.4.3...v2026.4.8)
