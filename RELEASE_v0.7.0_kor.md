# Hermes Agent v0.7.0 (v2026.4.3)

**릴리스 날짜:** 2026년 4월 3일

> 회복력 릴리스 — 플러그블한 메모리 provider, credential pool 로테이션, Camofox 안티-디텍션 브라우저, 인라인 diff 미리보기, race condition과 approval 라우팅 전반의 gateway 강화, 168개 PR 및 46개 이슈 해결을 통한 깊은 보안 수정.

---

## ✨ 주요 기능

- **플러그블한 메모리 Provider 인터페이스** — Memory가 이제 확장 가능한 플러그인 시스템. third-party 메모리 백엔드(Honcho, vector store, 커스텀 DB)가 단순한 provider ABC를 구현하고 plugin 시스템을 통해 등록. 빌트인 메모리가 기본 provider. Honcho 통합이 reference plugin으로 풀 parity 복원되며 profile 범위 host/peer 해석. ([#4623](https://github.com/NousResearch/hermes-agent/pull/4623), [#4616](https://github.com/NousResearch/hermes-agent/pull/4616), [#4355](https://github.com/NousResearch/hermes-agent/pull/4355))

- **동일 Provider Credential Pool** — 자동 로테이션을 갖춘 동일 provider용 다중 API key 설정. thread-safe `least_used` 전략이 key 간 부하 분산, 401 실패가 다음 credential로 자동 로테이션 트리거. setup wizard 또는 `credential_pool` config로 설정. ([#4188](https://github.com/NousResearch/hermes-agent/pull/4188), [#4300](https://github.com/NousResearch/hermes-agent/pull/4300), [#4361](https://github.com/NousResearch/hermes-agent/pull/4361))

- **Camofox 안티-디텍션 브라우저 백엔드** — 스텔스 브라우징을 위한 Camoufox 사용 새 로컬 브라우저 백엔드. 비주얼 디버깅용 VNC URL 검색을 갖춘 영구 세션, 로컬 백엔드용 설정 가능 SSRF 우회, `hermes tools`를 통한 자동 설치. ([#4008](https://github.com/NousResearch/hermes-agent/pull/4008), [#4419](https://github.com/NousResearch/hermes-agent/pull/4419), [#4292](https://github.com/NousResearch/hermes-agent/pull/4292))

- **인라인 Diff 미리보기** — 파일 쓰기 및 patch 작업이 이제 도구 활동 피드에 인라인 diff 표시, 에이전트가 다음 단계로 이동하기 전 변경 사항의 시각적 확인 제공. ([#4411](https://github.com/NousResearch/hermes-agent/pull/4411), [#4423](https://github.com/NousResearch/hermes-agent/pull/4423))

- **API 서버 세션 연속성 및 도구 streaming** — API 서버(Open WebUI 통합)는 이제 도구 progress 이벤트를 실시간으로 streaming하고 요청 간 영구 세션을 위해 `X-Hermes-Session-Id` 헤더 지원. 세션이 공유 SessionDB에 영속화. ([#4092](https://github.com/NousResearch/hermes-agent/pull/4092), [#4478](https://github.com/NousResearch/hermes-agent/pull/4478), [#4802](https://github.com/NousResearch/hermes-agent/pull/4802))

- **ACP: 클라이언트 제공 MCP 서버** — 에디터 통합(VS Code, Zed, JetBrains)이 이제 자체 MCP 서버를 등록할 수 있고, Hermes가 추가 에이전트 도구로 사용. 에디터의 MCP 생태계가 직접 에이전트로 흐름. ([#4705](https://github.com/NousResearch/hermes-agent/pull/4705))

- **Gateway 강화** — race condition, photo media 전송, flood control, stuck 세션, approval 라우팅, compression 죽음의 나선 전반의 주요 안정성 패스. gateway가 프로덕션에서 실질적으로 더 안정적. ([#4727](https://github.com/NousResearch/hermes-agent/pull/4727), [#4750](https://github.com/NousResearch/hermes-agent/pull/4750), [#4798](https://github.com/NousResearch/hermes-agent/pull/4798), [#4557](https://github.com/NousResearch/hermes-agent/pull/4557))

- **보안: Secret 유출 차단** — 브라우저 URL 및 LLM 응답이 secret 패턴을 위해 스캔되어 URL 인코딩, base64 또는 prompt injection을 통한 유출 시도 차단. credential 디렉토리 보호가 `.docker`, `.azure`, `.config/gh`로 확장. execute_code 샌드박스 출력이 redact됨. ([#4483](https://github.com/NousResearch/hermes-agent/pull/4483), [#4360](https://github.com/NousResearch/hermes-agent/pull/4360), [#4305](https://github.com/NousResearch/hermes-agent/pull/4305), [#4327](https://github.com/NousResearch/hermes-agent/pull/4327))

---

## 🏗️ 코어 에이전트 및 아키텍처

### Provider 및 모델 지원
- **동일 provider credential pool** — 자동 `least_used` 로테이션과 401 페일오버를 갖춘 다중 API key 설정 ([#4188](https://github.com/NousResearch/hermes-agent/pull/4188), [#4300](https://github.com/NousResearch/hermes-agent/pull/4300))
- **smart 라우팅을 통한 credential pool 보존** — pool 상태가 fallback provider 전환에서 살아남고 429 시 eager fallback 지연 ([#4361](https://github.com/NousResearch/hermes-agent/pull/4361))
- **턴별 primary runtime 복원** — fallback provider 사용 후, agent가 transport 복구와 함께 다음 턴에서 자동으로 primary provider 복원 ([#4624](https://github.com/NousResearch/hermes-agent/pull/4624))
- **GPT-5 및 Codex 모델용 `developer` role** — 새 모델용 OpenAI 권장 시스템 메시지 role 사용 ([#4498](https://github.com/NousResearch/hermes-agent/pull/4498))
- **Google 모델 운영 가이던스** — Gemini 및 Gemma 모델이 provider별 prompting 가이던스 받음 ([#4641](https://github.com/NousResearch/hermes-agent/pull/4641))
- **Anthropic 긴 context tier 429 처리** — tier 한도 도달 시 자동으로 200k로 context 감소 ([#4747](https://github.com/NousResearch/hermes-agent/pull/4747))
- **third-party Anthropic endpoint용 URL 기반 인증** + CI 테스트 수정 ([#4148](https://github.com/NousResearch/hermes-agent/pull/4148))
- **MiniMax Anthropic endpoint용 Bearer 인증** ([#4028](https://github.com/NousResearch/hermes-agent/pull/4028))
- **Fireworks context length 감지** ([#4158](https://github.com/NousResearch/hermes-agent/pull/4158))
- **표준 DashScope international endpoint** for Alibaba provider ([#4133](https://github.com/NousResearch/hermes-agent/pull/4133), closes [#3912](https://github.com/NousResearch/hermes-agent/issues/3912))
- **커스텀 provider context_length** hygiene 압축에서 존중 ([#4085](https://github.com/NousResearch/hermes-agent/pull/4085))
- **non-sk-ant key**가 OAuth 토큰이 아닌 일반 API key로 처리됨 ([#4093](https://github.com/NousResearch/hermes-agent/pull/4093))
- **Claude-sonnet-4.6** OpenRouter 및 Nous 모델 리스트 추가 ([#4157](https://github.com/NousResearch/hermes-agent/pull/4157))
- **Qwen 3.6 Plus Preview** 모델 리스트 추가 ([#4376](https://github.com/NousResearch/hermes-agent/pull/4376))
- **MiniMax M2.7** hermes 모델 picker 및 OpenCode에 추가 ([#4208](https://github.com/NousResearch/hermes-agent/pull/4208))
- **커스텀 endpoint setup에서 서버 probe로 모델 자동 감지** ([#4218](https://github.com/NousResearch/hermes-agent/pull/4218))
- **endpoint URL의 단일 source of truth로 config.yaml** — env var vs config.yaml 충돌 없음 ([#4165](https://github.com/NousResearch/hermes-agent/pull/4165))
- **setup wizard가 더 이상 커스텀 endpoint config 덮어쓰기 안 함** ([#4180](https://github.com/NousResearch/hermes-agent/pull/4180), closes [#4172](https://github.com/NousResearch/hermes-agent/issues/4172))
- **`hermes model`과 통합된 setup wizard provider 선택** — 두 흐름 모두 단일 코드 경로 ([#4200](https://github.com/NousResearch/hermes-agent/pull/4200))
- **root-level provider config**가 더 이상 `model.provider`를 override하지 않음 ([#4329](https://github.com/NousResearch/hermes-agent/pull/4329))
- **rate-limit 페어링 거부 메시지** 스팸 방지 ([#4081](https://github.com/NousResearch/hermes-agent/pull/4081))

### Agent Loop 및 Conversation
- **tool-use 턴 간 Anthropic thinking 블록 시그니처 보존** ([#4626](https://github.com/NousResearch/hermes-agent/pull/4626))
- **think-only 빈 응답 분류** retry 전 — thinking 블록을 콘텐츠 없이 생성하는 모델의 무한 retry 루프 방지 ([#4645](https://github.com/NousResearch/hermes-agent/pull/4645))
- **API 연결 끊김으로 인한 compression 죽음의 나선 방지** — compression이 트리거, 실패, 다시 compression하는 루프 중지 ([#4750](https://github.com/NousResearch/hermes-agent/pull/4750), closes [#2153](https://github.com/NousResearch/hermes-agent/issues/2153))
- **mid-run 압축 후 gateway 세션에 압축된 context 영속화** ([#4095](https://github.com/NousResearch/hermes-agent/pull/4095))
- **context 초과 에러 메시지에 actionable 가이던스 포함** ([#4155](https://github.com/NousResearch/hermes-agent/pull/4155), closes [#4061](https://github.com/NousResearch/hermes-agent/issues/4061))
- **사용자 응답에서 orphaned think/reasoning 태그 제거** ([#4311](https://github.com/NousResearch/hermes-agent/pull/4311), closes [#4285](https://github.com/NousResearch/hermes-agent/issues/4285))
- **Codex responses preflight 강화** 및 stream 에러 처리 ([#4313](https://github.com/NousResearch/hermes-agent/pull/4313))
- **prompt cache 일관성을 위한 random UUID 대신 deterministic call_id fallback** ([#3991](https://github.com/NousResearch/hermes-agent/pull/3991))
- **압축 후 context 압력 경고 스팸 방지** ([#4012](https://github.com/NousResearch/hermes-agent/pull/4012))
- **trajectory compressor의 AsyncOpenAI lazy 생성**으로 closed event loop 에러 방지 ([#4013](https://github.com/NousResearch/hermes-agent/pull/4013))

### 메모리 및 세션
- **플러그블한 memory provider 인터페이스** — profile 격리를 갖춘 커스텀 메모리 백엔드용 ABC 기반 plugin 시스템 ([#4623](https://github.com/NousResearch/hermes-agent/pull/4623))
- **Honcho 풀 통합 parity** reference memory provider plugin으로 복원 ([#4355](https://github.com/NousResearch/hermes-agent/pull/4355)) — @erosika
- **Honcho profile 범위** host 및 peer 해석 ([#4616](https://github.com/NousResearch/hermes-agent/pull/4616))
- **gateway restart 시 중복 re-flush 방지를 위한 메모리 flush 상태 영속화** ([#4481](https://github.com/NousResearch/hermes-agent/pull/4481))
- **memory provider 도구**가 sequential 실행 경로를 통해 라우팅됨 ([#4803](https://github.com/NousResearch/hermes-agent/pull/4803))
- **profile 격리를 위해 instance-local path에 작성된 Honcho config** ([#4037](https://github.com/NousResearch/hermes-agent/pull/4037))
- **API 서버 세션**이 공유 SessionDB에 영속화 ([#4802](https://github.com/NousResearch/hermes-agent/pull/4802))
- **non-CLI 세션용 토큰 사용량 영속화** ([#4627](https://github.com/NousResearch/hermes-agent/pull/4627))
- **FTS5 쿼리에서 dotted term 인용** — 점이 포함된 용어용 세션 검색 수정 ([#4549](https://github.com/NousResearch/hermes-agent/pull/4549))

---

## 📱 메시징 플랫폼 (Gateway)

### Gateway Core
- **race condition 수정** — photo 미디어 손실, flood control, stuck 세션, STT config 이슈가 한 번의 강화 패스로 해결 ([#4727](https://github.com/NousResearch/hermes-agent/pull/4727))
- **running-agent 가드를 통한 approval 라우팅** — `/approve` 및 `/deny`가 이제 agent가 approval 대기로 차단될 때 interrupt로 삼켜지지 않고 정확히 라우팅 ([#4798](https://github.com/NousResearch/hermes-agent/pull/4798), [#4557](https://github.com/NousResearch/hermes-agent/pull/4557), closes [#4542](https://github.com/NousResearch/hermes-agent/issues/4542))
- **/approve 후 agent 재개** — 차단된 명령 실행 시 도구 결과 더 이상 손실 안 됨 ([#4418](https://github.com/NousResearch/hermes-agent/pull/4418))
- **DM thread 세션이 부모 transcript로 시드됨** context 보존을 위해 ([#4559](https://github.com/NousResearch/hermes-agent/pull/4559))
- **skill 인지 슬래시 명령** — gateway가 설치된 skill을 paginated `/commands` 리스트와 Telegram 100-명령 cap을 갖춘 슬래시 명령으로 동적 등록 ([#3934](https://github.com/NousResearch/hermes-agent/pull/3934), [#4005](https://github.com/NousResearch/hermes-agent/pull/4005), [#4006](https://github.com/NousResearch/hermes-agent/pull/4006), [#4010](https://github.com/NousResearch/hermes-agent/pull/4010), [#4023](https://github.com/NousResearch/hermes-agent/pull/4023))
- **per-platform 비활성화 skill**이 Telegram 메뉴 및 gateway dispatch에서 존중 ([#4799](https://github.com/NousResearch/hermes-agent/pull/4799))
- **사용자에게 보이는 압축 경고 제거** — 더 깔끔한 메시지 흐름 ([#4139](https://github.com/NousResearch/hermes-agent/pull/4139))
- **gateway 서비스용 stderr 로깅에 wired된 `-v/-q` 플래그** ([#4474](https://github.com/NousResearch/hermes-agent/pull/4474))
- **시스템 서비스 unit에서 target user로 remap된 HERMES_HOME** ([#4456](https://github.com/NousResearch/hermes-agent/pull/4456))
- **잘못된 bool 같은 config 값에 대해 default 존중** ([#4029](https://github.com/NousResearch/hermes-agent/pull/4029))
- **`/update` 명령용 systemd-run 대신 setsid** — systemd 권한 이슈 회피 ([#4104](https://github.com/NousResearch/hermes-agent/pull/4104), closes [#4017](https://github.com/NousResearch/hermes-agent/issues/4017))
- **첫 메시지에서 'Initializing agent...' 표시** UX 개선 ([#4086](https://github.com/NousResearch/hermes-agent/pull/4086))
- **LXC/컨테이너 환경용 root로 gateway 서비스 실행 허용** ([#4732](https://github.com/NousResearch/hermes-agent/pull/4732))

### Telegram
- **충돌 회피와 함께 명령 이름 32자 한도** ([#4211](https://github.com/NousResearch/hermes-agent/pull/4211))
- **메뉴에서 우선순위 강제** — core > plugins > skills ([#4023](https://github.com/NousResearch/hermes-agent/pull/4023))
- **50개 명령 한도** — API가 ~60개 이상 거부 ([#4006](https://github.com/NousResearch/hermes-agent/pull/4006))
- **빈/whitespace 텍스트 스킵**으로 400 에러 방지 ([#4388](https://github.com/NousResearch/hermes-agent/pull/4388))
- **E2E gateway 테스트** 추가 ([#4497](https://github.com/NousResearch/hermes-agent/pull/4497)) — @pefontana

### Discord
- **버튼 기반 approval UI** — `/approve` 및 `/deny` 슬래시 명령을 인터랙티브 버튼 prompt와 함께 등록 ([#4800](https://github.com/NousResearch/hermes-agent/pull/4800))
- **설정 가능한 reaction** — 메시지 처리 reaction 비활성화용 `discord.reactions` config 옵션 ([#4199](https://github.com/NousResearch/hermes-agent/pull/4199))
- **권한 없는 사용자에 대한 reaction 및 자동-threading 스킵** ([#4387](https://github.com/NousResearch/hermes-agent/pull/4387))

### Slack
- **스레드에서 reply** — 스레드 응답용 `slack.reply_in_thread` config 옵션 ([#4643](https://github.com/NousResearch/hermes-agent/pull/4643), closes [#2662](https://github.com/NousResearch/hermes-agent/issues/2662))

### WhatsApp
- **그룹 채팅에서 require_mention 강제** ([#4730](https://github.com/NousResearch/hermes-agent/pull/4730))

### Webhook
- **플랫폼 지원 수정** — webhook 어댑터용 home channel prompt 스킵, tool progress 비활성화 ([#4660](https://github.com/NousResearch/hermes-agent/pull/4660))

### Matrix
- **E2EE 복호화 강화** — 누락된 key 요청, 자동 신뢰 디바이스, 버퍼링된 이벤트 retry ([#4083](https://github.com/NousResearch/hermes-agent/pull/4083))

---

## 🖥️ CLI 및 사용자 경험

### 새 슬래시 명령
- **`/yolo`** — 세션의 위험 명령 approval 토글 ([#3990](https://github.com/NousResearch/hermes-agent/pull/3990))
- **`/btw`** — 메인 대화 context에 영향을 주지 않는 ephemeral 사이드 질문 ([#4161](https://github.com/NousResearch/hermes-agent/pull/4161))
- **`/profile`** — 채팅 세션을 떠나지 않고 활성 profile 정보 표시 ([#4027](https://github.com/NousResearch/hermes-agent/pull/4027))

### 인터랙티브 CLI
- **도구 활동 피드의 쓰기 및 patch 작업용 인라인 diff 미리보기** ([#4411](https://github.com/NousResearch/hermes-agent/pull/4411), [#4423](https://github.com/NousResearch/hermes-agent/pull/4423))
- **시작 시 TUI를 하단에 고정** — 응답과 입력 간 큰 빈 공간 더 이상 없음 ([#4412](https://github.com/NousResearch/hermes-agent/pull/4412), [#4359](https://github.com/NousResearch/hermes-agent/pull/4359), closes [#4398](https://github.com/NousResearch/hermes-agent/issues/4398), [#4421](https://github.com/NousResearch/hermes-agent/issues/4421))
- **`/history` 및 `/resume`**이 이제 검색 요구 없이 최근 세션 직접 표시 ([#4728](https://github.com/NousResearch/hermes-agent/pull/4728))
- **`/insights` 개요에 cache 토큰 표시**로 총합이 합산됨 ([#4428](https://github.com/NousResearch/hermes-agent/pull/4428))
- **agent iteration 제한용 `hermes chat`의 `--max-turns` CLI 플래그** ([#4314](https://github.com/NousResearch/hermes-agent/pull/4314))
- **드래그된 파일 경로 감지** — 슬래시 명령으로 처리하지 않음 ([#4533](https://github.com/NousResearch/hermes-agent/pull/4533)) — @rolme
- **`config set`에서 빈 문자열 및 falsy 값 허용** ([#4310](https://github.com/NousResearch/hermes-agent/pull/4310), closes [#4277](https://github.com/NousResearch/hermes-agent/issues/4277))
- **PulseAudio 브릿지가 설정될 때 WSL의 voice 모드** ([#4317](https://github.com/NousResearch/hermes-agent/pull/4317))
- **접근성을 위한 `NO_COLOR` env var 및 `TERM=dumb` 존중** ([#4079](https://github.com/NousResearch/hermes-agent/pull/4079), closes [#4066](https://github.com/NousResearch/hermes-agent/issues/4066)) — @SHL0MS
- **macOS/zsh 사용자용 정확한 shell reload 안내** ([#4025](https://github.com/NousResearch/hermes-agent/pull/4025))
- **성공한 quiet 모드 쿼리에 zero exit code** ([#4613](https://github.com/NousResearch/hermes-agent/pull/4613), closes [#4601](https://github.com/NousResearch/hermes-agent/issues/4601)) — @devorun
- **interrupted exit 시 on_session_end 훅 발화** ([#4159](https://github.com/NousResearch/hermes-agent/pull/4159))
- **profile 리스트 표시**가 `model.default` key 정확히 읽음 ([#4160](https://github.com/NousResearch/hermes-agent/pull/4160))
- **reconfigure 메뉴에 표시된 Browser 및 TTS** ([#4041](https://github.com/NousResearch/hermes-agent/pull/4041))
- **Web 백엔드 우선순위** 감지 단순화 ([#4036](https://github.com/NousResearch/hermes-agent/pull/4036))

### 셋업 및 설정
- **setup 중 allowed_users 보존** 및 quiet하지 않은 unconfigured provider 경고 ([#4551](https://github.com/NousResearch/hermes-agent/pull/4551)) — @kshitijk4poor
- **커스텀 endpoint용 모델 config에 API key 저장** ([#4202](https://github.com/NousResearch/hermes-agent/pull/4202), closes [#4182](https://github.com/NousResearch/hermes-agent/issues/4182))
- **wizard 트리거의 명시적 Hermes config 뒤로 Claude Code credential gated** ([#4210](https://github.com/NousResearch/hermes-agent/pull/4210))
- **인터럽트 시 config 손실 방지를 위한 save_config_value의 atomic 쓰기** ([#4298](https://github.com/NousResearch/hermes-agent/pull/4298), [#4320](https://github.com/NousResearch/hermes-agent/pull/4320))
- **토큰 refresh 시 Claude Code credential에 작성된 Scopes 필드** ([#4126](https://github.com/NousResearch/hermes-agent/pull/4126))

### 업데이트 시스템
- **`hermes update`의 fork 감지 및 upstream sync** ([#4744](https://github.com/NousResearch/hermes-agent/pull/4744))
- **업데이트 중 하나의 extra가 실패할 때 작동하는 optional extras 보존** ([#4550](https://github.com/NousResearch/hermes-agent/pull/4550))
- **hermes update 중 conflicted git index 처리** ([#4735](https://github.com/NousResearch/hermes-agent/pull/4735))
- **macOS의 launchd restart race 회피** ([#4736](https://github.com/NousResearch/hermes-agent/pull/4736))
- **doctor 및 status 명령에 누락된 subprocess.run() 타임아웃 추가** ([#4009](https://github.com/NousResearch/hermes-agent/pull/4009))

---

## 🔧 도구 시스템

### 브라우저
- **Camofox 안티-디텍션 브라우저 백엔드** — `hermes tools`를 통한 자동 설치를 갖춘 로컬 스텔스 브라우징 ([#4008](https://github.com/NousResearch/hermes-agent/pull/4008))
- **비주얼 디버깅용 VNC URL 검색을 갖춘 영구 Camofox 세션** ([#4419](https://github.com/NousResearch/hermes-agent/pull/4419))
- **로컬 백엔드용 SSRF 검사 스킵** (Camofox, headless Chromium) ([#4292](https://github.com/NousResearch/hermes-agent/pull/4292))
- **`browser.allow_private_urls`를 통한 설정 가능한 SSRF 검사** ([#4198](https://github.com/NousResearch/hermes-agent/pull/4198)) — @nils010485
- **CAMOFOX_PORT=9377** Docker 명령에 추가 ([#4340](https://github.com/NousResearch/hermes-agent/pull/4340))

### 파일 작업
- **쓰기 및 patch 액션의 인라인 diff 미리보기** ([#4411](https://github.com/NousResearch/hermes-agent/pull/4411), [#4423](https://github.com/NousResearch/hermes-agent/pull/4423))
- **쓰기 및 patch 시 stale 파일 감지** — 마지막 읽기 이후 외부에서 파일이 수정되었을 때 경고 ([#4345](https://github.com/NousResearch/hermes-agent/pull/4345))
- **쓰기 후 stale 타임스탬프 refresh** ([#4390](https://github.com/NousResearch/hermes-agent/pull/4390))
- **read_file의 size 가드, dedup, 디바이스 차단** ([#4315](https://github.com/NousResearch/hermes-agent/pull/4315))

### MCP
- **안정성 수정 팩** — reload 타임아웃, shutdown 정리, event loop 핸들러, OAuth 비차단 ([#4757](https://github.com/NousResearch/hermes-agent/pull/4757), closes [#4462](https://github.com/NousResearch/hermes-agent/issues/4462), [#2537](https://github.com/NousResearch/hermes-agent/issues/2537))

### ACP (에디터 통합)
- **클라이언트 제공 MCP 서버**가 에이전트 도구로 등록 — 에디터가 MCP 서버를 Hermes에 전달 ([#4705](https://github.com/NousResearch/hermes-agent/pull/4705))

### Skills 시스템
- **에이전트 쓰기용 size 한도** 및 **skill patch용 fuzzy 매칭** — oversized skill 쓰기 방지 및 edit 안정성 향상 ([#4414](https://github.com/NousResearch/hermes-agent/pull/4414))
- **install 전 hub bundle path 검증** — skill bundle의 path traversal 차단 ([#3986](https://github.com/NousResearch/hermes-agent/pull/3986))
- **hermes-agent와 hermes-agent-setup을 단일 skill로 통합** ([#4332](https://github.com/NousResearch/hermes-agent/pull/4332))
- **extract_skill_conditions의 skill metadata 타입 검사** ([#4479](https://github.com/NousResearch/hermes-agent/pull/4479))

### 새/업데이트된 Skills
- **research-paper-writing** — 풀 end-to-end 연구 파이프라인 (ml-paper-writing 교체) ([#4654](https://github.com/NousResearch/hermes-agent/pull/4654)) — @SHL0MS
- **ascii-video** — 텍스트 가독성 기법 및 외부 layout oracle ([#4054](https://github.com/NousResearch/hermes-agent/pull/4054)) — @SHL0MS
- **youtube-transcript** youtube-transcript-api v1.x용 업데이트 ([#4455](https://github.com/NousResearch/hermes-agent/pull/4455)) — @el-analista
- **Skill 탐색 및 검색 페이지** 문서 사이트에 추가 ([#4500](https://github.com/NousResearch/hermes-agent/pull/4500)) — @IAvecilla

---

## 🔒 보안 및 안정성

### 보안 강화
- **브라우저 URL 및 LLM 응답을 통한 secret 유출 차단** — URL 인코딩, base64, prompt injection 벡터의 secret 패턴 스캔 ([#4483](https://github.com/NousResearch/hermes-agent/pull/4483))
- **execute_code 샌드박스 출력에서 secret redact** ([#4360](https://github.com/NousResearch/hermes-agent/pull/4360))
- **`.docker`, `.azure`, `.config/gh` credential 디렉토리 보호** file tool 및 터미널을 통한 읽기/쓰기로부터 ([#4305](https://github.com/NousResearch/hermes-agent/pull/4305), [#4327](https://github.com/NousResearch/hermes-agent/pull/4327)) — @memosr
- **GitHub OAuth 토큰 패턴**이 redaction에 추가 + 스냅샷 redact 플래그 ([#4295](https://github.com/NousResearch/hermes-agent/pull/4295))
- **Telegram DoH fallback에서 private 및 loopback IP 거부** ([#4129](https://github.com/NousResearch/hermes-agent/pull/4129))
- **credential 파일 등록의 path traversal 거부** ([#4316](https://github.com/NousResearch/hermes-agent/pull/4316))
- **profile import의 tar 아카이브 멤버 path 검증** — zip-slip 공격 차단 ([#4318](https://github.com/NousResearch/hermes-agent/pull/4318))
- **profile export에서 auth.json 및 .env 제외** ([#4475](https://github.com/NousResearch/hermes-agent/pull/4475))

### 안정성
- **API 연결 끊김으로 인한 compression 죽음의 나선 방지** ([#4750](https://github.com/NousResearch/hermes-agent/pull/4750), closes [#2153](https://github.com/NousResearch/hermes-agent/issues/2153))
- **OpenAI SDK의 `is_closed`를 메서드로 처리** — 거짓 양성 client 종료 감지 방지 ([#4416](https://github.com/NousResearch/hermes-agent/pull/4416), closes [#4377](https://github.com/NousResearch/hermes-agent/issues/4377))
- **[all] extras에서 matrix 제외** — python-olm이 upstream-broken, install 실패 방지 ([#4615](https://github.com/NousResearch/hermes-agent/pull/4615), closes [#4178](https://github.com/NousResearch/hermes-agent/issues/4178))
- **OpenCode 모델 라우팅** 복구 ([#4508](https://github.com/NousResearch/hermes-agent/pull/4508))
- **Docker 컨테이너 이미지** 최적화 ([#4034](https://github.com/NousResearch/hermes-agent/pull/4034)) — @bcross

### Windows 및 크로스 플랫폼
- **PulseAudio 브릿지를 갖춘 WSL의 voice 모드** ([#4317](https://github.com/NousResearch/hermes-agent/pull/4317))
- **Homebrew 패키징** 준비 ([#4099](https://github.com/NousResearch/hermes-agent/pull/4099))
- **fork에서 워크플로우 실패 방지를 위한 CI fork 조건** ([#4107](https://github.com/NousResearch/hermes-agent/pull/4107))

---

## 🐛 주요 버그 수정

- **Gateway approval이 agent 스레드 차단** — approval이 이제 CLI처럼 agent 스레드를 차단하여 도구 결과 손실 방지 ([#4557](https://github.com/NousResearch/hermes-agent/pull/4557), closes [#4542](https://github.com/NousResearch/hermes-agent/issues/4542))
- **API 연결 끊김으로 인한 compression 죽음의 나선** — 루프 대신 감지 및 중단 ([#4750](https://github.com/NousResearch/hermes-agent/pull/4750), closes [#2153](https://github.com/NousResearch/hermes-agent/issues/2153))
- **tool-use 턴 간 Anthropic thinking 블록 손실** ([#4626](https://github.com/NousResearch/hermes-agent/pull/4626))
- **`-p` 플래그의 profile 모델 config 무시** — model.model이 이제 model.default로 정확히 promote ([#4160](https://github.com/NousResearch/hermes-agent/pull/4160), closes [#4486](https://github.com/NousResearch/hermes-agent/issues/4486))
- **응답과 입력 영역 간 CLI 빈 공간** ([#4412](https://github.com/NousResearch/hermes-agent/pull/4412), [#4359](https://github.com/NousResearch/hermes-agent/pull/4359), closes [#4398](https://github.com/NousResearch/hermes-agent/issues/4398))
- **드래그된 파일 경로**가 파일 참조가 아닌 슬래시 명령으로 처리됨 ([#4533](https://github.com/NousResearch/hermes-agent/pull/4533)) — @rolme
- **사용자 응답으로 새는 orphaned `</think>` 태그** ([#4311](https://github.com/NousResearch/hermes-agent/pull/4311), closes [#4285](https://github.com/NousResearch/hermes-agent/issues/4285))
- **OpenAI SDK `is_closed`는 property가 아닌 메서드** — 거짓 양성 client 종료 ([#4416](https://github.com/NousResearch/hermes-agent/pull/4416), closes [#4377](https://github.com/NousResearch/hermes-agent/issues/4377))
- **MCP OAuth 서버**가 graceful degrade 대신 Hermes startup을 차단할 수 있음 ([#4757](https://github.com/NousResearch/hermes-agent/pull/4757), closes [#4462](https://github.com/NousResearch/hermes-agent/issues/4462))
- **HTTP 서버로 shutdown 시 MCP event loop closed** ([#4757](https://github.com/NousResearch/hermes-agent/pull/4757), closes [#2537](https://github.com/NousResearch/hermes-agent/issues/2537))
- **Alibaba provider** 잘못된 endpoint 하드코딩 ([#4133](https://github.com/NousResearch/hermes-agent/pull/4133), closes [#3912](https://github.com/NousResearch/hermes-agent/issues/3912))
- **Slack reply_in_thread** 누락된 config 옵션 ([#4643](https://github.com/NousResearch/hermes-agent/pull/4643), closes [#2662](https://github.com/NousResearch/hermes-agent/issues/2662))
- **quiet 모드 exit code** — 성공한 `-q` 쿼리가 더 이상 nonzero exit 안 함 ([#4613](https://github.com/NousResearch/hermes-agent/pull/4613), closes [#4601](https://github.com/NousResearch/hermes-agent/issues/4601))
- **모바일 사이드바**가 문서 사이트의 backdrop-filter 이슈로 닫기 버튼만 표시 ([#4207](https://github.com/NousResearch/hermes-agent/pull/4207)) — @xsmyile
- **stale-branch squash merge로 reverted된 config 복원** — `_config_version` 수정 ([#4440](https://github.com/NousResearch/hermes-agent/pull/4440))

---

## 🧪 테스팅

- **Telegram gateway E2E 테스트** — Telegram 어댑터용 풀 통합 테스트 스위트 ([#4497](https://github.com/NousResearch/hermes-agent/pull/4497)) — @pefontana
- **11개 실제 테스트 실패 수정** + sys.modules cascade poisoner 해결 ([#4570](https://github.com/NousResearch/hermes-agent/pull/4570))
- **7개 CI 실패 해결** hooks, plugins, skill 테스트 전반 ([#3936](https://github.com/NousResearch/hermes-agent/pull/3936))
- **Codex 401 refresh 테스트** CI 호환성을 위해 업데이트 ([#4166](https://github.com/NousResearch/hermes-agent/pull/4166))
- **Stale OPENAI_BASE_URL 테스트** 수정 ([#4217](https://github.com/NousResearch/hermes-agent/pull/4217))

---

## 📚 문서

- **포괄적인 문서 감사** — 21개 파일에서 9개 HIGH 및 20개+ MEDIUM 갭 수정 ([#4087](https://github.com/NousResearch/hermes-agent/pull/4087))
- **사이트 네비게이션 재구성** — features 및 platforms를 top-level로 promote ([#4116](https://github.com/NousResearch/hermes-agent/pull/4116))
- **API 서버 및 Open WebUI용 도구 progress streaming 문서화** ([#4138](https://github.com/NousResearch/hermes-agent/pull/4138))
- **Telegram webhook 모드** 문서 ([#4089](https://github.com/NousResearch/hermes-agent/pull/4089))
- **로컬 LLM provider 가이드** — context length 경고를 갖춘 포괄적인 setup 가이드 ([#4294](https://github.com/NousResearch/hermes-agent/pull/4294))
- **WhatsApp allowlist 동작** `WHATSAPP_ALLOW_ALL_USERS` 문서로 명확화 ([#4293](https://github.com/NousResearch/hermes-agent/pull/4293))
- **Slack 설정 옵션** — Slack 문서의 새 config 섹션 ([#4644](https://github.com/NousResearch/hermes-agent/pull/4644))
- **터미널 백엔드 섹션** 확장 + 문서 빌드 수정 ([#4016](https://github.com/NousResearch/hermes-agent/pull/4016))
- **adding-providers 가이드** 통합된 setup 흐름용으로 업데이트 ([#4201](https://github.com/NousResearch/hermes-agent/pull/4201))
- **ACP Zed config** 수정 ([#4743](https://github.com/NousResearch/hermes-agent/pull/4743))
- **커뮤니티 FAQ** 일반 워크플로우 및 트러블슈팅용 항목 ([#4797](https://github.com/NousResearch/hermes-agent/pull/4797))
- **Skill 탐색 및 검색 페이지** 문서 사이트에 ([#4500](https://github.com/NousResearch/hermes-agent/pull/4500)) — @IAvecilla

---

## 👥 기여자

### Core
- **@teknium1** — 모든 서브시스템에 걸친 135개 commit

### Top 커뮤니티 기여자
- **@kshitijk4poor** — 13개 commit: setup 중 allowed_users 보존 ([#4551](https://github.com/NousResearch/hermes-agent/pull/4551)) 및 다양한 수정
- **@erosika** — 12개 commit: memory provider plugin으로 Honcho 풀 통합 parity 복원 ([#4355](https://github.com/NousResearch/hermes-agent/pull/4355))
- **@pefontana** — 9개 commit: Telegram gateway E2E 테스트 스위트 ([#4497](https://github.com/NousResearch/hermes-agent/pull/4497))
- **@bcross** — 5개 commit: Docker 컨테이너 이미지 최적화 ([#4034](https://github.com/NousResearch/hermes-agent/pull/4034))
- **@SHL0MS** — 4개 commit: NO_COLOR/TERM=dumb 지원 ([#4079](https://github.com/NousResearch/hermes-agent/pull/4079)), ascii-video skill 업데이트 ([#4054](https://github.com/NousResearch/hermes-agent/pull/4054)), research-paper-writing skill ([#4654](https://github.com/NousResearch/hermes-agent/pull/4654))

### 모든 기여자
@0xbyt4, @arasovic, @Bartok9, @bcross, @binhnt92, @camden-lowrance, @curtitoo, @Dakota, @Dave Tist, @Dean Kerr, @devorun, @dieutx, @Dilee, @el-analista, @erosika, @Gutslabs, @IAvecilla, @Jack, @Johannnnn506, @kshitijk4poor, @Laura Batalha, @Leegenux, @Lume, @MacroAnarchy, @maymuneth, @memosr, @NexVeridian, @Nick, @nils010485, @pefontana, @Penov, @rolme, @SHL0MS, @txchen, @xsmyile

### 커뮤니티에서 해결된 이슈
@acsezen ([#2537](https://github.com/NousResearch/hermes-agent/issues/2537)), @arasovic ([#4285](https://github.com/NousResearch/hermes-agent/issues/4285)), @camden-lowrance ([#4462](https://github.com/NousResearch/hermes-agent/issues/4462)), @devorun ([#4601](https://github.com/NousResearch/hermes-agent/issues/4601)), @eloklam ([#4486](https://github.com/NousResearch/hermes-agent/issues/4486)), @HenkDz ([#3719](https://github.com/NousResearch/hermes-agent/issues/3719)), @hypotyposis ([#2153](https://github.com/NousResearch/hermes-agent/issues/2153)), @kazamak ([#4178](https://github.com/NousResearch/hermes-agent/issues/4178)), @lstep ([#4366](https://github.com/NousResearch/hermes-agent/issues/4366)), @Mark-Lok ([#4542](https://github.com/NousResearch/hermes-agent/issues/4542)), @NoJster ([#4421](https://github.com/NousResearch/hermes-agent/issues/4421)), @patp ([#2662](https://github.com/NousResearch/hermes-agent/issues/2662)), @pr0n ([#4601](https://github.com/NousResearch/hermes-agent/issues/4601)), @saulmc ([#4377](https://github.com/NousResearch/hermes-agent/issues/4377)), @SHL0MS ([#4060](https://github.com/NousResearch/hermes-agent/issues/4060), [#4061](https://github.com/NousResearch/hermes-agent/issues/4061), [#4066](https://github.com/NousResearch/hermes-agent/issues/4066), [#4172](https://github.com/NousResearch/hermes-agent/issues/4172), [#4277](https://github.com/NousResearch/hermes-agent/issues/4277)), @Z-Mackintosh ([#4398](https://github.com/NousResearch/hermes-agent/issues/4398))

---

**Full Changelog**: [v2026.3.30...v2026.4.3](https://github.com/NousResearch/hermes-agent/compare/v2026.3.30...v2026.4.3)
