# Hermes Agent v0.11.0 (v2026.4.23)

**릴리스 날짜:** 2026년 4월 23일
**v0.9.0 이후:** 1,556 commit · 761 merged PR · 1,314개 파일 변경 · 224,174 insertion · 29명 커뮤니티 기여자 (co-author 포함 290명)

> Interface 릴리스 — 인터랙티브 CLI의 풀 React/Ink 재작성, 모든 provider 아래의 플러그블한 transport 아키텍처, native AWS Bedrock 지원, 5개 새 inference 경로, 17번째 메시징 플랫폼 (QQBot), 극적으로 확장된 plugin 표면, Codex OAuth를 통한 GPT-5.5.

이 릴리스는 또한 v0.10.0 (Nous Tool Gateway만 출시)에서 미뤄진 모든 하이라이트를 포함 — 따라서 전체 스택의 약 2주간의 작업을 커버.

---

## ✨ 주요 기능

- **새로운 Ink 기반 TUI** — `hermes --tui`가 이제 인터랙티브 CLI의 풀 React/Ink 재작성, Python JSON-RPC 백엔드(`tui_gateway`) 포함. sticky composer, OSC-52 클립보드 지원과 함께 라이브 streaming, 안정적인 picker key, per-turn stopwatch 및 git branch가 있는 status bar, `/clear` confirm, 라이트 테마 preset, subagent spawn 관찰 가능성 overlay. `ui-tui/` + `tui_gateway/`에 ~310 commit. (@OutThisLife + Teknium)

- **Transport ABC + Native AWS Bedrock** — 형식 변환 및 HTTP transport가 `run_agent.py`에서 플러그블한 `agent/transports/` 레이어로 추출. `AnthropicTransport`, `ChatCompletionsTransport`, `ResponsesApiTransport`, `BedrockTransport` 각각 자체 형식 변환 및 API shape 소유. 새 추상화 위에 native AWS Bedrock 지원을 Converse API를 통해 출시. ([#10549](https://github.com/NousResearch/hermes-agent/pull/10549), [#13347](https://github.com/NousResearch/hermes-agent/pull/13347), [#13366](https://github.com/NousResearch/hermes-agent/pull/13366), [#13430](https://github.com/NousResearch/hermes-agent/pull/13430), [#13805](https://github.com/NousResearch/hermes-agent/pull/13805), [#13814](https://github.com/NousResearch/hermes-agent/pull/13814) — @kshitijk4poor + Teknium)

- **5개 새 inference 경로** — Native NVIDIA NIM ([#11774](https://github.com/NousResearch/hermes-agent/pull/11774)), Arcee AI ([#9276](https://github.com/NousResearch/hermes-agent/pull/9276)), Step Plan ([#13893](https://github.com/NousResearch/hermes-agent/pull/13893)), Google Gemini CLI OAuth ([#11270](https://github.com/NousResearch/hermes-agent/pull/11270)), 가격 + 동적 검색이 있는 Vercel ai-gateway ([#13223](https://github.com/NousResearch/hermes-agent/pull/13223) — @jerilynzheng). 더 나은 성능을 위해 native AI Studio API를 통해 라우팅된 Gemini ([#12674](https://github.com/NousResearch/hermes-agent/pull/12674)).

- **Codex OAuth를 통한 GPT-5.5** — OpenAI의 새 GPT-5.5 reasoning 모델이 ChatGPT Codex OAuth를 통해 사용 가능, 라이브 모델 검색이 모델 picker에 wired되어 새 OpenAI 릴리스가 카탈로그 업데이트 없이 표시. ([#14720](https://github.com/NousResearch/hermes-agent/pull/14720))

- **QQBot — 17번째 지원 플랫폼** — QR 스캔 설정 wizard, streaming cursor, emoji reaction, WeCom/Weixin parity와 일치하는 DM/그룹 정책 gating이 있는 QQ Official API v2를 통한 Native QQBot 어댑터. ([#9364](https://github.com/NousResearch/hermes-agent/pull/9364), [#11831](https://github.com/NousResearch/hermes-agent/pull/11831))

- **Plugin 표면 확장** — Plugin이 이제 슬래시 명령 등록 (`register_command`), 도구 직접 dispatch (`dispatch_tool`), 훅에서 도구 실행 차단 (`pre_tool_call` veto 가능), 도구 결과 재작성 (`transform_tool_result`), 터미널 출력 변환 (`transform_terminal_output`), image_gen 백엔드 출시, 커스텀 대시보드 탭 추가 가능. 번들된 disk-cleanup plugin이 reference 구현으로 기본 opt-in. ([#9377](https://github.com/NousResearch/hermes-agent/pull/9377), [#10626](https://github.com/NousResearch/hermes-agent/pull/10626), [#10763](https://github.com/NousResearch/hermes-agent/pull/10763), [#10951](https://github.com/NousResearch/hermes-agent/pull/10951), [#12929](https://github.com/NousResearch/hermes-agent/pull/12929), [#12944](https://github.com/NousResearch/hermes-agent/pull/12944), [#12972](https://github.com/NousResearch/hermes-agent/pull/12972), [#13799](https://github.com/NousResearch/hermes-agent/pull/13799), [#14175](https://github.com/NousResearch/hermes-agent/pull/14175))

- **`/steer` — mid-run agent nudge** — `/steer <prompt>`가 실행 중인 agent가 다음 도구 호출 후 보는 노트 주입, 턴 인터럽트 또는 prompt cache 깨뜨리지 않음. 비행 중 agent를 코스 수정하고 싶을 때. ([#12116](https://github.com/NousResearch/hermes-agent/pull/12116))

- **Shell 훅** — Python plugin 작성 없이 어떤 shell 스크립트든 Hermes 라이프사이클 훅(pre_tool_call, post_tool_call, on_session_start 등)으로 wire. ([#13296](https://github.com/NousResearch/hermes-agent/pull/13296))

- **Webhook 직접 delivery 모드** — Webhook 구독이 이제 agent 통과 없이 페이로드를 플랫폼 채팅에 직접 전달 — 알림, uptime 검사, 이벤트 stream용 zero-LLM push 알림. ([#12473](https://github.com/NousResearch/hermes-agent/pull/12473))

- **스마트 delegation** — Subagent가 이제 자체 worker를 spawn할 수 있는 명시적 `orchestrator` role 보유, 설정 가능한 `max_spawn_depth` (기본 flat). 동시 sibling subagent가 file 조정 레이어를 통해 파일 시스템 상태 공유로 서로의 edit을 clobber하지 않음. ([#13691](https://github.com/NousResearch/hermes-agent/pull/13691), [#13718](https://github.com/NousResearch/hermes-agent/pull/13718))

- **보조 모델 — 설정 가능한 UI + main-model-first** — `hermes model`에 per-task override (compression, vision, session_search, title_generation)용 전용 "보조 모델 구성" 화면. `auto` 라우팅이 이제 모든 사용자에 대해 사이드 task용 main 모델로 기본 (이전엔 aggregator 사용자가 silently 저렴한 provider-side 기본값으로 라우팅). ([#11891](https://github.com/NousResearch/hermes-agent/pull/11891), [#11900](https://github.com/NousResearch/hermes-agent/pull/11900))

- **대시보드 plugin 시스템 + 라이브 테마 전환** — 웹 대시보드가 이제 확장 가능. third-party plugin이 fork 없이 커스텀 탭, 위젯, 뷰 추가 가능. 라이브 전환 테마 시스템과 페어링 — 테마가 이제 색상, 폰트, 레이아웃, 밀도 제어 — 사용자가 reload 없이 대시보드 룩 hot-swap. CLI가 가진 동일한 테마 규율, 이제 웹에. ([#10951](https://github.com/NousResearch/hermes-agent/pull/10951), [#10687](https://github.com/NousResearch/hermes-agent/pull/10687), [#14725](https://github.com/NousResearch/hermes-agent/pull/14725))

- **대시보드 polish** — i18n (영어 + 중국어), react-router 사이드바 레이아웃, 모바일 반응형, Vercel 배포, 실제 per-session API 호출 추적, 원클릭 업데이트 + gateway 재시작 버튼. ([#9228](https://github.com/NousResearch/hermes-agent/pull/9228), [#9370](https://github.com/NousResearch/hermes-agent/pull/9370), [#9453](https://github.com/NousResearch/hermes-agent/pull/9453), [#10686](https://github.com/NousResearch/hermes-agent/pull/10686), [#13526](https://github.com/NousResearch/hermes-agent/pull/13526), [#14004](https://github.com/NousResearch/hermes-agent/pull/14004) — @austinpickett + @DeployFaith + Teknium)

---

## 🏗️ 코어 에이전트 및 아키텍처

### Transport 레이어 (NEW)
- **Transport ABC**가 형식 변환 및 HTTP transport를 `run_agent.py`에서 `agent/transports/`로 추상화 ([#13347](https://github.com/NousResearch/hermes-agent/pull/13347))
- **AnthropicTransport** — Anthropic Messages API 경로 ([#13366](https://github.com/NousResearch/hermes-agent/pull/13366), @kshitijk4poor)
- **ChatCompletionsTransport** — OpenAI 호환 provider용 기본 경로 ([#13805](https://github.com/NousResearch/hermes-agent/pull/13805))
- **ResponsesApiTransport** — OpenAI Responses API + Codex build_kwargs wiring ([#13430](https://github.com/NousResearch/hermes-agent/pull/13430), @kshitijk4poor)
- **BedrockTransport** — AWS Bedrock Converse API transport ([#13814](https://github.com/NousResearch/hermes-agent/pull/13814))

### Provider 및 모델 지원
- **Native AWS Bedrock provider** Converse API 통해 ([#10549](https://github.com/NousResearch/hermes-agent/pull/10549))
- **NVIDIA NIM native provider** (#11703 추출) ([#11774](https://github.com/NousResearch/hermes-agent/pull/11774))
- **Arcee AI direct provider** ([#9276](https://github.com/NousResearch/hermes-agent/pull/9276))
- **Step Plan provider** (추출 #6005) ([#13893](https://github.com/NousResearch/hermes-agent/pull/13893), @kshitijk4poor)
- **Google Gemini CLI OAuth** inference provider ([#11270](https://github.com/NousResearch/hermes-agent/pull/11270))
- **Vercel ai-gateway** + 가격, attribution, 동적 검색 ([#13223](https://github.com/NousResearch/hermes-agent/pull/13223), @jerilynzheng)
- **Codex OAuth를 통한 GPT-5.5** + picker의 라이브 모델 검색 ([#14720](https://github.com/NousResearch/hermes-agent/pull/14720))
- **native AI Studio API를 통해 라우팅된 Gemini** ([#12674](https://github.com/NousResearch/hermes-agent/pull/12674))
- **xAI Grok이 Responses API로 업그레이드** ([#10783](https://github.com/NousResearch/hermes-agent/pull/10783))
- **Ollama 개선** — Cloud provider 지원, GLM continuation, `think=false` 제어, surrogate 정화, `/v1` hint ([#10782](https://github.com/NousResearch/hermes-agent/pull/10782))
- **Kimi K2.6** OpenRouter, Nous Portal, native Kimi, HuggingFace 전반 ([#13148](https://github.com/NousResearch/hermes-agent/pull/13148), [#13152](https://github.com/NousResearch/hermes-agent/pull/13152), [#13169](https://github.com/NousResearch/hermes-agent/pull/13169))
- **Kimi K2.5**가 모든 모델 제안 리스트의 첫 위치로 promote ([#11745](https://github.com/NousResearch/hermes-agent/pull/11745), @kshitijk4poor)
- **Xiaomi MiMo v2.5-pro + v2.5** OpenRouter, Nous Portal, native에 ([#14184](https://github.com/NousResearch/hermes-agent/pull/14184), [#14635](https://github.com/NousResearch/hermes-agent/pull/14635), @kshitijk4poor)
- **GLM-5V-Turbo** coding plan용 ([#9907](https://github.com/NousResearch/hermes-agent/pull/9907))
- **Claude Opus 4.7** Nous Portal 카탈로그에 ([#11398](https://github.com/NousResearch/hermes-agent/pull/11398))
- **OpenRouter elephant-alpha** 큐레이션된 리스트에 ([#9378](https://github.com/NousResearch/hermes-agent/pull/9378))
- **OpenCode-Go** — 큐레이션된 카탈로그의 Kimi K2.6 및 Qwen3.5/3.6 Plus ([#13429](https://github.com/NousResearch/hermes-agent/pull/13429))
- **minimax/minimax-m2.5:free** OpenRouter 카탈로그에 ([#13836](https://github.com/NousResearch/hermes-agent/pull/13836))
- **`/model`이 lesser-loved provider용 models.dev 항목 병합** ([#14221](https://github.com/NousResearch/hermes-agent/pull/14221))
- **per-provider + per-model `request_timeout_seconds`** config ([#12652](https://github.com/NousResearch/hermes-agent/pull/12652))
- **`agent.api_max_retries`를 통해 설정 가능한 API retry 카운트** ([#14730](https://github.com/NousResearch/hermes-agent/pull/14730))
- **Lemonade 서버용 ctx_size context length key** (추출 #8536) ([#14215](https://github.com/NousResearch/hermes-agent/pull/14215))
- **커스텀 provider 표시 이름 prompt** ([#9420](https://github.com/NousResearch/hermes-agent/pull/9420))
- **도구 provider 선택의 추천 배지** ([#9929](https://github.com/NousResearch/hermes-agent/pull/9929))
- 수정: fallback 기본값의 GPT-5 family context length 수정 ([#9309](https://github.com/NousResearch/hermes-agent/pull/9309))
- 수정: Responses API의 `minimal` reasoning effort를 `low`로 clamp ([#9429](https://github.com/NousResearch/hermes-agent/pull/9429))
- 수정: `store=False`일 때 Responses API 입력에서 reasoning 항목 ID 제거 ([#10217](https://github.com/NousResearch/hermes-agent/pull/10217))
- 수정: OpenViking 정확한 account 기본값 + `/new` 및 압축 시 세션 commit ([#10463](https://github.com/NousResearch/hermes-agent/pull/10463))
- 수정: Kimi `/coding` thinking 블록 생존 + 빈 reasoning_content + 블록 순서 (다중 PR)
- 수정: api.kimi.com/coding에 Anthropic thinking 보내지 않음 ([#13826](https://github.com/NousResearch/hermes-agent/pull/13826))
- 수정: Kimi/Moonshot용 `max_tokens`, `reasoning_effort`, `thinking` 전송
- 수정: 발화하는 OpenAI 호환 provider를 통한 reasoning 콘텐츠 stream

### Agent Loop 및 Conversation
- **`/steer <prompt>`** — 다음 도구 호출 후 mid-run agent nudge ([#12116](https://github.com/NousResearch/hermes-agent/pull/12116))
- **Orchestrator role + 설정 가능한 spawn depth** `delegate_task`용 (기본 flat) ([#13691](https://github.com/NousResearch/hermes-agent/pull/13691))
- **동시 subagent용 크로스 에이전트 파일 상태 조정** ([#13718](https://github.com/NousResearch/hermes-agent/pull/13718))
- **Compressor 스마트 collapse, dedup, 안티 thrashing**, 템플릿 업그레이드, 강화 ([#10088](https://github.com/NousResearch/hermes-agent/pull/10088))
- **Compression summary가 대화 언어 존중** ([#12556](https://github.com/NousResearch/hermes-agent/pull/12556))
- **Compression 모델이 영구 503/404에서 main 모델로 fallback** ([#10093](https://github.com/NousResearch/hermes-agent/pull/10093))
- **gateway 재시작 후 인터럽트된 agent 작업 자동 continue** ([#9934](https://github.com/NousResearch/hermes-agent/pull/9934))
- **활동 heartbeat**가 거짓 gateway inactivity 타임아웃 방지 ([#10501](https://github.com/NousResearch/hermes-agent/pull/10501))
- **보조 모델 UI** — per-task override용 전용 화면 ([#11891](https://github.com/NousResearch/hermes-agent/pull/11891))
- **모든 사용자에 대해 보조 auto 라우팅이 main 모델로 기본** ([#11900](https://github.com/NousResearch/hermes-agent/pull/11900))
- **Matrix, Mattermost, Feishu용 PLATFORM_HINTS** ([#14428](https://github.com/NousResearch/hermes-agent/pull/14428), @alt-glitch)
- 수정: 압축 후 retry 카운터 reset; 대화 history 오염 중지 ([#10055](https://github.com/NousResearch/hermes-agent/pull/10055))
- 수정: compression-exhaustion 무한 루프 차단 및 자동 세션 reset ([#10063](https://github.com/NousResearch/hermes-agent/pull/10063))
- 수정: stale agent 타임아웃, uv venv 감지, 도구 후 빈 응답 ([#10065](https://github.com/NousResearch/hermes-agent/pull/10065))
- 수정: substantive 도구 호출 후 약한 모델이 비어 있을 때 조기 루프 exit 방지 ([#10472](https://github.com/NousResearch/hermes-agent/pull/10472))
- 수정: pre-start 터미널 인터럽트 보존 ([#10504](https://github.com/NousResearch/hermes-agent/pull/10504))
- 수정: 동시 도구 실행 중 인터럽트 응답성 개선 ([#10935](https://github.com/NousResearch/hermes-agent/pull/10935))
- 수정: 단어 wrap spinner, interruptable agent join, delegate_task 인터럽트 ([#10940](https://github.com/NousResearch/hermes-agent/pull/10940))
- 수정: `/stop`이 더 이상 세션 reset하지 않음 ([#9224](https://github.com/NousResearch/hermes-agent/pull/9224))
- 수정: MCP 도구 wait 중 인터럽트 존중 ([#9382](https://github.com/NousResearch/hermes-agent/pull/9382), @helix4u)
- 수정: 반복된 재시작 후 stuck 세션 resume 루프 차단 ([#9941](https://github.com/NousResearch/hermes-agent/pull/9941))
- 수정: 빈 응답 nudge 크래시 + cron target에 placeholder 누출 ([#11021](https://github.com/NousResearch/hermes-agent/pull/11021))
- 수정: 메시지 truncation 방지를 위한 streaming cursor 정화 (다중 PR)
- 수정: plugin context engine용 `context_length` 해석 ([#9238](https://github.com/NousResearch/hermes-agent/pull/9238))

### 세션 및 메모리
- **시작 시 오래된 세션 자동 prune + state.db VACUUM** ([#13861](https://github.com/NousResearch/hermes-agent/pull/13861))
- **Honcho 개편** — context 주입, 5-도구 표면, 비용 안전, 세션 격리 ([#10619](https://github.com/NousResearch/hermes-agent/pull/10619))
- **Hindsight 더 풍부한 세션 범위 retain 메타데이터** (#6290 추출) ([#13987](https://github.com/NousResearch/hermes-agent/pull/13987))
- 수정: strict provider의 400 방지를 위해 memory provider 도구 deduplicate ([#10511](https://github.com/NousResearch/hermes-agent/pull/10511))
- 수정: `$HERMES_HOME/plugins/`에서 사용자 설치 memory provider 검색 ([#10529](https://github.com/NousResearch/hermes-agent/pull/10529))
- 수정: sequential 도구 실행 경로에 `on_memory_write` 브릿지 추가 ([#10507](https://github.com/NousResearch/hermes-agent/pull/10507))
- 수정: `/v1/responses`의 `previous_response_id` chain 간 `session_id` 보존 ([#10059](https://github.com/NousResearch/hermes-agent/pull/10059))

---

## 🖥️ 새로운 Ink 기반 TUI

인터랙티브 CLI의 풀 React/Ink 재작성 — `hermes --tui` 또는 `HERMES_TUI=1`을 통해 호출. `ui-tui/` 및 `tui_gateway/`에 ~310 commit으로 출시.

### TUI 기반
- Ink + Python JSON-RPC 백엔드 기반 새 TUI
- `ui-tui/`용 Prettier + ESLint + vitest 도구
- `src/entry.tsx` (TTY 게이트)와 `src/app.tsx` (상태 머신) 사이의 entry 분할
- 슬래시 명령 dispatch용 영구 `_SlashWorker` 서브프로세스

### UX 및 기능
- **안정적인 picker key, /clear confirm, 라이트 테마 preset** ([#12312](https://github.com/NousResearch/hermes-agent/pull/12312), @OutThisLife)
- **status bar의 Git branch** cwd 라벨 ([#12305](https://github.com/NousResearch/hermes-agent/pull/12305), @OutThisLife)
- **FaceTicker의 per-turn 경과 stopwatch + done-in sys 라인** ([#13105](https://github.com/NousResearch/hermes-agent/pull/13105), @OutThisLife)
- **Subagent spawn 관찰 가능성 overlay** ([#14045](https://github.com/NousResearch/hermes-agent/pull/14045), @OutThisLife)
- **status bar의 per-prompt 경과 stopwatch** ([#12948](https://github.com/NousResearch/hermes-agent/pull/12948))
- 스크롤 중 freeze되는 sticky composer
- SSH 세션 간 복사용 OSC-52 클립보드 지원
- 성능을 위한 가상화된 history 렌더링
- `complete.slash` RPC를 통한 슬래시 명령 자동완성
- `complete.path` RPC를 통한 path 자동완성
- 일주일 동안 도착한 수십 개의 resize/ghosting/sticky-prompt 수정

### 구조적 리팩터
- `app.tsx`를 `app/event-handler`, `app/slash-handler`, `app/stores`, `app/hooks`로 분해 ([#14640](https://github.com/NousResearch/hermes-agent/pull/14640) 및 주변)
- 컴포넌트 분할: `branding.tsx`, `markdown.tsx`, `prompts.tsx`, `sessionPicker.tsx`, `messageLine.tsx`, `thinking.tsx`, `maskedPrompt.tsx`
- 훅 분할: `useCompletion`, `useInputHistory`, `useQueue`, `useVirtualHistory`

---

## 📱 메시징 플랫폼 (Gateway)

### 새 플랫폼
- **QQBot (17번째 플랫폼)** — QR setup, streaming, 패키지 분할이 있는 QQ Official API v2 어댑터 ([#9364](https://github.com/NousResearch/hermes-agent/pull/9364), [#11831](https://github.com/NousResearch/hermes-agent/pull/11831))

### Telegram
- **전용 `TELEGRAM_PROXY` env var + config.yaml 프록시 지원** (#9414, #6530, #9074, #7786 close) ([#10681](https://github.com/NousResearch/hermes-agent/pull/10681))
- **Telegram 그룹용 `ignored_threads` config** ([#9530](https://github.com/NousResearch/hermes-agent/pull/9530))
- **link preview 비활성화 config 옵션** (#8728 close) ([#10610](https://github.com/NousResearch/hermes-agent/pull/10610))
- **markdown 테이블 자동 wrap** 코드 블록에 ([#11794](https://github.com/NousResearch/hermes-agent/pull/11794))
- 수정: stream task 취소 시 중복 reply 방지 ([#9319](https://github.com/NousResearch/hermes-agent/pull/9319))
- 수정: streaming cursor (▉)가 standalone 메시지로 나타나는 것 방지 ([#9538](https://github.com/NousResearch/hermes-agent/pull/9538))
- 수정: transient 도구 전송 retry + cold-boot budget ([#10947](https://github.com/NousResearch/hermes-agent/pull/10947))
- 수정: `send_exec_approval`의 Markdown 특수 문자 escape
- 수정: MarkdownV2 link 변환 중 URL의 괄호
- 수정: 모델 전환의 Unicode 대시 정규화 (iOS 스마트 punctuation 이슈 close)
- 다수의 플랫폼 hint / streaming / 세션 key 수정

### Discord
- **포럼 채널 지원** (#10145 추출 + 미디어 + polish) ([#11920](https://github.com/NousResearch/hermes-agent/pull/11920))
- **role 기반 접근 제어용 `DISCORD_ALLOWED_ROLES`** ([#11608](https://github.com/NousResearch/hermes-agent/pull/11608))
- **슬래시 명령 비활성화 config 옵션** (추출 #13130) ([#14315](https://github.com/NousResearch/hermes-agent/pull/14315))
- **인라인 GIF 재생용 native `send_animation`** ([#10283](https://github.com/NousResearch/hermes-agent/pull/10283))
- **`send_message` Discord 미디어 첨부** ([#10246](https://github.com/NousResearch/hermes-agent/pull/10246))
- **카테고리 서브커맨드가 있는 `/skill` 명령 그룹** ([#9909](https://github.com/NousResearch/hermes-agent/pull/9909))
- **메시지 참조에서 reply 텍스트 추출** ([#9781](https://github.com/NousResearch/hermes-agent/pull/9781))

### Feishu
- **3-tier 접근 제어가 있는 문서 댓글의 지능형 reply** ([#11898](https://github.com/NousResearch/hermes-agent/pull/11898))
- **사용자 메시지의 reaction을 통한 처리 상태 표시** ([#12927](https://github.com/NousResearch/hermes-agent/pull/12927))
- **agent 소비를 위한 @mention context 보존** (추출 #13874) ([#14167](https://github.com/NousResearch/hermes-agent/pull/14167))

### DingTalk
- **`require_mention` + `allowed_users` gating** (Slack/Telegram/Discord parity) ([#11564](https://github.com/NousResearch/hermes-agent/pull/11564))
- **setup wizard용 QR 코드 device-flow 인증** ([#11574](https://github.com/NousResearch/hermes-agent/pull/11574))
- **AI Cards streaming, emoji reaction, 미디어 처리** (#10985 추출) ([#11910](https://github.com/NousResearch/hermes-agent/pull/11910))

### WhatsApp
- **`send_voice`** — native 오디오 메시지 delivery ([#13002](https://github.com/NousResearch/hermes-agent/pull/13002))
- **`dm_policy` 및 `group_policy`** WeCom/Weixin/QQ 어댑터와의 parity ([#13151](https://github.com/NousResearch/hermes-agent/pull/13151))

### WeCom / Weixin
- **WeCom QR 스캔 봇 생성 + 인터랙티브 setup wizard** (추출 #13923) ([#13961](https://github.com/NousResearch/hermes-agent/pull/13961))

### Signal
- **`send_message`를 통한 미디어 delivery 지원** ([#13178](https://github.com/NousResearch/hermes-agent/pull/13178))

### Slack
- **DM용 기본 per-thread 세션** ([#10987](https://github.com/NousResearch/hermes-agent/pull/10987))

### BlueBubbles (iMessage)
- 그룹 채팅 세션 분리, webhook 등록 및 auth 수정 ([#9806](https://github.com/NousResearch/hermes-agent/pull/9806))

### Gateway Core
- **Gateway 프록시 모드** — 메시지를 원격 API 서버로 전달 ([#9787](https://github.com/NousResearch/hermes-agent/pull/9787))
- **per-channel ephemeral prompt** (Discord, Telegram, Slack, Mattermost) ([#10564](https://github.com/NousResearch/hermes-agent/pull/10564))
- **모든 플랫폼에 plugin 슬래시 명령을 native하게 표면화** + decision 가능 명령 훅 ([#14175](https://github.com/NousResearch/hermes-agent/pull/14175))
- **MEDIA: tag 추출의 문서/아카이브 확장 지원** (#8255 추출) ([#14307](https://github.com/NousResearch/hermes-agent/pull/14307))
- **MEDIA: tag 추출의 `.pdf` 인식** ([#13683](https://github.com/NousResearch/hermes-agent/pull/13683))
- **`gateway start` 및 `restart`용 `--all` 플래그** ([#10043](https://github.com/NousResearch/hermes-agent/pull/10043))
- **gateway 셧다운 시 활성 세션 알림** + 헬스 체크 업데이트 ([#9850](https://github.com/NousResearch/hermes-agent/pull/9850))
- **agent가 터미널을 통해 gateway를 자가 파괴하는 것 차단** (#6666 close) ([#9895](https://github.com/NousResearch/hermes-agent/pull/9895))
- 수정: 인터럽트 시 중복 reply 억제 및 streaming flood 컨트롤 ([#10235](https://github.com/NousResearch/hermes-agent/pull/10235))
- 수정: 일회성 task 후 임시 agent close ([#11028](https://github.com/NousResearch/hermes-agent/pull/11028), @kshitijk4poor)
- 수정: 사용자가 활성 agent 실행 중 메시지할 때 busy 세션 ack ([#10068](https://github.com/NousResearch/hermes-agent/pull/10068))
- 수정: watch 패턴 알림을 발신 세션으로 라우팅 ([#10460](https://github.com/NousResearch/hermes-agent/pull/10460))
- 수정: executor 스레드의 알림 context 보존 ([#10921](https://github.com/NousResearch/hermes-agent/pull/10921), @kshitijk4poor)
- 수정: 인터럽트된 긴 task 후 중복 reply 회피 ([#11018](https://github.com/NousResearch/hermes-agent/pull/11018))
- 수정: 정리 시 stale PID + lock 파일 unlink
- 수정: `--replace` takeover 후 stale PID 파일 강제 unlink

---

## 🔧 도구 시스템

### Plugin 표면 (주요 확장)
- **`register_command()`** — plugin이 이제 슬래시 명령 추가 가능 ([#10626](https://github.com/NousResearch/hermes-agent/pull/10626))
- **`dispatch_tool()`** — plugin이 자체 코드에서 도구 호출 가능 ([#10763](https://github.com/NousResearch/hermes-agent/pull/10763))
- **`pre_tool_call` 차단** — plugin이 도구 실행 veto 가능 ([#9377](https://github.com/NousResearch/hermes-agent/pull/9377))
- **`transform_tool_result`** — plugin이 도구 결과 generic하게 재작성 ([#12972](https://github.com/NousResearch/hermes-agent/pull/12972))
- **`transform_terminal_output`** — plugin이 터미널 도구 출력 재작성 ([#12929](https://github.com/NousResearch/hermes-agent/pull/12929))
- **plugin skill 번들용 namespace된 skill 등록** ([#9786](https://github.com/NousResearch/hermes-agent/pull/9786))
- **opt-in-by-default + 번들된 disk-cleanup plugin** (#12212 추출) ([#12944](https://github.com/NousResearch/hermes-agent/pull/12944))
- **플러그블한 `image_gen` 백엔드 + OpenAI provider** ([#13799](https://github.com/NousResearch/hermes-agent/pull/13799))
- **`openai-codex` image_gen plugin** (Codex OAuth를 통한 gpt-image-2) ([#14317](https://github.com/NousResearch/hermes-agent/pull/14317))
- **Shell 훅** — shell 스크립트를 훅 콜백으로 wire ([#13296](https://github.com/NousResearch/hermes-agent/pull/13296))

### 브라우저
- **`browser_cdp` raw DevTools Protocol passthrough** ([#12369](https://github.com/NousResearch/hermes-agent/pull/12369))
- 윈도우 전반의 Camofox 강화 + 연결 안정성

### Execute Code
- **프로젝트/strict 실행 모드** (기본: 프로젝트) ([#11971](https://github.com/NousResearch/hermes-agent/pull/11971))

### 이미지 생성
- **`hermes tools`의 picker가 있는 다중 모델 FAL 지원** ([#11265](https://github.com/NousResearch/hermes-agent/pull/11265))
- **Recraft V3 → V4 Pro, Nano Banana → Pro 업그레이드** ([#11406](https://github.com/NousResearch/hermes-agent/pull/11406))
- **GPT Image 2** FAL 카탈로그에 ([#13677](https://github.com/NousResearch/hermes-agent/pull/13677))
- **xAI 이미지 생성 provider** (grok-imagine-image) ([#14765](https://github.com/NousResearch/hermes-agent/pull/14765))

### TTS / STT / Voice
- **Google Gemini TTS provider** ([#11229](https://github.com/NousResearch/hermes-agent/pull/11229))
- **xAI Grok STT provider** ([#14473](https://github.com/NousResearch/hermes-agent/pull/14473))
- **xAI TTS** (Responses API 업그레이드와 함께 출시) ([#10783](https://github.com/NousResearch/hermes-agent/pull/10783))
- **KittenTTS 로컬 provider** (#2109 추출) ([#13395](https://github.com/NousResearch/hermes-agent/pull/13395))
- **CLI 녹음 비프 토글** ([#13247](https://github.com/NousResearch/hermes-agent/pull/13247), @helix4u)

### Webhook / Cron
- **Webhook 직접 delivery 모드** — zero-LLM push 알림 ([#12473](https://github.com/NousResearch/hermes-agent/pull/12473))
- **Cron `wakeAgent` 게이트** — 스크립트가 agent를 완전히 스킵 가능 ([#12373](https://github.com/NousResearch/hermes-agent/pull/12373))
- **Cron per-job `enabled_toolsets`** — job당 토큰 오버헤드 + 비용 cap ([#14767](https://github.com/NousResearch/hermes-agent/pull/14767))

### Delegate
- **Orchestrator role** + 설정 가능한 spawn depth (기본 flat) ([#13691](https://github.com/NousResearch/hermes-agent/pull/13691))
- **크로스 에이전트 파일 상태 조정** ([#13718](https://github.com/NousResearch/hermes-agent/pull/13718))

### 파일 / Patch
- **`patch` — patch가 매치 실패할 때 "did you mean?" 피드백** ([#13435](https://github.com/NousResearch/hermes-agent/pull/13435))

### API 서버
- **Stream `/v1/responses` SSE 도구 이벤트** (#9779 추출) ([#10049](https://github.com/NousResearch/hermes-agent/pull/10049))
- **`/v1/chat/completions` 및 `/v1/responses`의 인라인 이미지 입력** ([#12969](https://github.com/NousResearch/hermes-agent/pull/12969))

### Docker / Podman
- **Entry-level Podman 지원** — `find_docker()` + rootless entrypoint ([#10066](https://github.com/NousResearch/hermes-agent/pull/10066))
- **Docker 이미지에 docker-cli 추가** (#10096 추출) ([#14232](https://github.com/NousResearch/hermes-agent/pull/14232))
- **teardown 시 호스트로 파일 sync 백** (#8189 추출 + 강화) ([#11291](https://github.com/NousResearch/hermes-agent/pull/11291))

### MCP
- 윈도우 전반의 12개 MCP 개선 (상태, 타임아웃 처리, 도구 호출 forwarding 등)

---

## 🧩 Skills 생태계

### Skill 시스템
- **plugin 번들용 namespace된 skill 등록** ([#9786](https://github.com/NousResearch/hermes-agent/pull/9786))
- **번들된 skill의 stuck 해제용 `hermes skills reset`** ([#11468](https://github.com/NousResearch/hermes-agent/pull/11468))
- **Skill guard opt-in** — `config.skills.guard_agent_created` (기본 off) ([#14557](https://github.com/NousResearch/hermes-agent/pull/14557))
- **번들된 skill 스크립트가 즉시 실행 가능** ([#13384](https://github.com/NousResearch/hermes-agent/pull/13384))
- **`xitter`가 `xurl`로 교체** — 공식 X API CLI ([#12303](https://github.com/NousResearch/hermes-agent/pull/12303))
- **MiniMax-AI/cli가 기본 skill tap으로** (#7501 추출) ([#14493](https://github.com/NousResearch/hermes-agent/pull/14493))
- **Fuzzy `@` 파일 자동완성 + mtime 정렬** ([#9467](https://github.com/NousResearch/hermes-agent/pull/9467))

### 새 Skills
- **concept-diagrams** (#11045 추출, @v1k22) ([#11363](https://github.com/NousResearch/hermes-agent/pull/11363))
- **architecture-diagram** (Cocoon AI port) ([#9906](https://github.com/NousResearch/hermes-agent/pull/9906))
- **pixel-art** + 하드웨어 팔레트 및 비디오 애니메이션 ([#12663](https://github.com/NousResearch/hermes-agent/pull/12663), [#12725](https://github.com/NousResearch/hermes-agent/pull/12725))
- **baoyu-comic** ([#13257](https://github.com/NousResearch/hermes-agent/pull/13257), @JimLiu)
- **baoyu-infographic** — 21 레이아웃 × 21 스타일 (#9901 추출) ([#12254](https://github.com/NousResearch/hermes-agent/pull/12254))
- **page-agent** — 웹앱에 Alibaba의 in-page GUI agent 임베드 ([#13976](https://github.com/NousResearch/hermes-agent/pull/13976))
- **fitness-nutrition** optional skill + optional env var 지원 ([#9355](https://github.com/NousResearch/hermes-agent/pull/9355))
- **drug-discovery** — ChEMBL, PubChem, OpenFDA, ADMET ([#9443](https://github.com/NousResearch/hermes-agent/pull/9443))
- **touchdesigner-mcp** (#10081 추출) ([#12298](https://github.com/NousResearch/hermes-agent/pull/12298))
- **adversarial-ux-test** optional skill (#2494 추출, @omnissiah-comelse) ([#13425](https://github.com/NousResearch/hermes-agent/pull/13425))
- **maps** — `guest_house`, `camp_site`, dual-key 베이커리 lookup 추가 ([#13398](https://github.com/NousResearch/hermes-agent/pull/13398))
- **llm-wiki** — port provenance marker, source hashing, 품질 시그널 ([#13700](https://github.com/NousResearch/hermes-agent/pull/13700))

---

## 📊 웹 대시보드

- **i18n (영어 + 중국어) 언어 스위처** ([#9453](https://github.com/NousResearch/hermes-agent/pull/9453))
- **라이브 전환 테마 시스템** ([#10687](https://github.com/NousResearch/hermes-agent/pull/10687))
- **대시보드 plugin 시스템** — 커스텀 탭으로 웹 UI 확장 ([#10951](https://github.com/NousResearch/hermes-agent/pull/10951))
- **react-router, 사이드바 레이아웃, sticky 헤더, dropdown 컴포넌트** ([#9370](https://github.com/NousResearch/hermes-agent/pull/9370), @austinpickett)
- **모바일 반응형** ([#9228](https://github.com/NousResearch/hermes-agent/pull/9228), @DeployFaith)
- **Vercel 배포** ([#10686](https://github.com/NousResearch/hermes-agent/pull/10686), [#11061](https://github.com/NousResearch/hermes-agent/pull/11061), @austinpickett)
- **Context window config 지원** ([#9357](https://github.com/NousResearch/hermes-agent/pull/9357))
- **크로스 컨테이너 gateway 감지용 HTTP 헬스 probe** ([#9894](https://github.com/NousResearch/hermes-agent/pull/9894))
- **업데이트 + gateway 재시작 버튼** ([#13526](https://github.com/NousResearch/hermes-agent/pull/13526), @austinpickett)
- **per-session 실제 API 호출 카운트** (#10140 추출) ([#14004](https://github.com/NousResearch/hermes-agent/pull/14004))

---

## 🖱️ CLI 및 사용자 경험

- **bash, zsh, fish용 동적 shell 자동완성** ([#9785](https://github.com/NousResearch/hermes-agent/pull/9785))
- **라이트 모드 skin + skin 인지 자동완성 메뉴** ([#9461](https://github.com/NousResearch/hermes-agent/pull/9461))
- **approval 및 clarify prompt의 번호 키보드 단축키** ([#13416](https://github.com/NousResearch/hermes-agent/pull/13416))
- **Markdown 제거, 컴팩트한 multiline 미리보기, 외부 에디터** ([#12934](https://github.com/NousResearch/hermes-agent/pull/12934))
- **`--ignore-user-config` 및 `--ignore-rules` 플래그** (codex#18646 port) ([#14277](https://github.com/NousResearch/hermes-agent/pull/14277))
- **`/usage`의 account 한도 섹션** ([#13428](https://github.com/NousResearch/hermes-agent/pull/13428))
- **Doctor: `hermes` bin symlink용 명령 설치 검사** ([#10112](https://github.com/NousResearch/hermes-agent/pull/10112))
- **ESC가 secret/sudo prompt 취소**, 더 명확한 skip 메시징 ([#9902](https://github.com/NousResearch/hermes-agent/pull/9902))
- 수정: agent-facing 텍스트가 하드코딩된 `~/.hermes` 대신 `display_hermes_home()` 사용 ([#10285](https://github.com/NousResearch/hermes-agent/pull/10285))
- 수정: CWD source로 `config.yaml` 강제 + `.env` CWD var deprecate + `hermes memory reset` 추가 ([#11029](https://github.com/NousResearch/hermes-agent/pull/11029))

---

## 🔒 보안 및 안정성

- **private/internal URL 해석 허용 글로벌 토글** ([#14166](https://github.com/NousResearch/hermes-agent/pull/14166))
- **agent가 터미널을 통해 gateway를 자가 파괴하는 것 차단** (#6666 close) ([#9895](https://github.com/NousResearch/hermes-agent/pull/9895))
- **업데이트 prompt의 Telegram 콜백 인증** ([#10536](https://github.com/NousResearch/hermes-agent/pull/10536))
- **SECURITY.md** 추가 ([#10532](https://github.com/NousResearch/hermes-agent/pull/10532), @I3eg1nner)
- **`hermes update` 중 레거시 hermes.service unit 경고** ([#11918](https://github.com/NousResearch/hermes-agent/pull/11918))
- **`api_messages`/`reasoning_content`용 완전한 ASCII 로케일 UnicodeEncodeError 복구** (#6843 close) ([#10537](https://github.com/NousResearch/hermes-agent/pull/10537))
- **`clear_session_vars` 후 stale `os.environ` 누출 방지** ([#10527](https://github.com/NousResearch/hermes-agent/pull/10527))
- **터미널 도구를 통해 프로세스 백그라운드할 때 agent hang 방지** ([#10584](https://github.com/NousResearch/hermes-agent/pull/10584))
- 윈도우 전반의 다수 작은 세션 resume, 인터럽트, streaming, 메모리 race 수정

---

## 🐛 주요 버그 수정

이 윈도우의 `fix:` 카테고리는 482 PR을 커버. 하이라이트:

- Matrix, Telegram, WhatsApp, Discord에서 streaming cursor 아티팩트 필터링 (다중 PR)
- gateway stream consumer에서 `<think>` 및 `<thought>` 블록 필터링 ([#9408](https://github.com/NousResearch/hermes-agent/pull/9408))
- Gateway display.streaming root-config override 회귀 ([#9799](https://github.com/NousResearch/hermes-agent/pull/9799))
- Context `session_search`가 limit를 int로 강제 (TypeError 방지) ([#10522](https://github.com/NousResearch/hermes-agent/pull/10522))
- `fcntl`이 사용 불가능할 때 (Windows) memory 도구 사용 가능 유지 ([#9783](https://github.com/NousResearch/hermes-agent/pull/9783))
- Trajectory compressor credential이 `HERMES_HOME/.env`에서 로드 ([#9632](https://github.com/NousResearch/hermes-agent/pull/9632), @Dusk1e)
- `@_context_completions`가 더 이상 `@` mention에서 크래시 안 함 ([#9683](https://github.com/NousResearch/hermes-agent/pull/9683), @kshitijk4poor)
- 셧다운 알림에서 그룹 세션 `user_id`가 `thread_id`로 처리되지 않음 ([#10546](https://github.com/NousResearch/hermes-agent/pull/10546))
- Telegram `platform_hint` — markdown이 지원됨 (#8261 close) ([#10612](https://github.com/NousResearch/hermes-agent/pull/10612))
- Kimi China credential용 Doctor 검사 수정
- Streaming: commentary 메시지 전송 시 최종 응답 억제 안 함 ([#10540](https://github.com/NousResearch/hermes-agent/pull/10540))
- 빠른 Telegram 후속 메시지가 더 이상 잘리지 않음

---

## 🧪 테스팅 및 CI

- **PR의 기여자 attribution CI 검사** ([#9376](https://github.com/NousResearch/hermes-agent/pull/9376))
- 이 윈도우 전반에 hermetic 테스트 parity (`scripts/run_tests.sh`) 유지
- Transport 리팩터 후 테스트 카운트 안정화; transport 출시 동안 CI 매트릭스 그린 유지

---

## 📚 문서

- 사용자 가이드의 Atropos + wandb 링크
- ACP / VS Code / Zed / JetBrains 통합 문서 refresh
- 직접 delivery 모드용 Webhook 구독 문서 업데이트
- 새 훅(`register_command`, `dispatch_tool`, `transform_tool_result`)용 Plugin 작성자 가이드 확장
- Transport 레이어 개발자 가이드 추가
- 웹사이트가 README에서 Discussions 링크 제거

---

## 👥 기여자

### Core
- **@teknium1** (Teknium)

### Top 커뮤니티 기여자 (merged PR 카운트별)
- **@kshitijk4poor** — 49 PR · Transport 리팩터 (AnthropicTransport, ResponsesApiTransport), Step Plan provider, Xiaomi MiMo v2.5 지원, 다수 gateway 수정, Kimi K2.5 promote, @ mention 크래시 수정
- **@OutThisLife** (Brooklyn) — 31 PR · TUI polish, status bar의 git branch, per-turn stopwatch, 안정적인 picker key, `/clear` confirm, 라이트 테마 preset, subagent spawn 관찰 가능성 overlay
- **@helix4u** — 11 PR · Voice CLI 녹음 비프, MCP 도구 인터럽트 처리, 다양한 안정성 수정
- **@austinpickett** — 8 PR · 대시보드 react-router + 사이드바 + sticky 헤더 + dropdown, Vercel 배포, 업데이트 + 재시작 버튼
- **@alt-glitch** — 8 PR · Matrix/Mattermost/Feishu용 PLATFORM_HINTS, Matrix 수정
- **@ethernet8023** — 3 PR
- **@benbarclay** — 3 PR
- **@Aslaaen** — 2 PR

### 기타 기여
@jerilynzheng (ai-gateway 가격), @JimLiu (baoyu-comic skill), @Dusk1e (trajectory compressor credential), @DeployFaith (모바일 반응형 대시보드), @LeonSGP43, @v1k22 (concept-diagrams), @omnissiah-comelse (adversarial-ux-test), @coekfung (Telegram MarkdownV2 expandable blockquotes), @liftaris (TUI provider 해석), @arihantsethia (skill 분석 대시보드), @topcheer + @xing8star (QQBot 기반), @kovyrin, @I3eg1nner (SECURITY.md), @PeterBerthelsen, @lengxii, @priveperfumes, @sjz-ks, @cuyua9, @Disaster-Terminator, @leozeli, @LehaoLin, @trevthefoolish, @loongfay, @MrNiceRicee, @WideLee, @bluefishs, @malaiwah, @bobashopcashier, @dsocolobsky, @iamagenius00, @IAvecilla, @aniruddhaadak80, @Es1la, @asheriif, @walli, @jquesnelle (원본 Tool Gateway 작업).

### 모든 기여자 (알파벳순)

원본 RELEASE_v0.11.0.md의 전체 리스트 참조 — 290명 이상의 기여자 (co-author 포함).

---

**Full Changelog**: [v2026.4.13...v2026.4.23](https://github.com/NousResearch/hermes-agent/compare/v2026.4.13...v2026.4.23)
