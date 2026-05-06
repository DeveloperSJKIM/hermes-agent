# Hermes Agent v0.6.0 (v2026.3.30)

**릴리스 날짜:** 2026년 3월 30일

> 다중 인스턴스 릴리스 — 격리된 에이전트 인스턴스를 실행하기 위한 Profiles, MCP server mode, Docker 컨테이너, fallback provider chain, 두 개의 새 메시징 플랫폼(Feishu/Lark, WeCom), Telegram webhook mode, Slack 멀티 워크스페이스 OAuth 등 2일 동안 95개의 PR과 16개 이슈 해결.

---

## ✨ 주요 기능

- **Profiles — 다중 인스턴스 Hermes** — 동일한 설치본에서 여러 격리된 Hermes 인스턴스를 실행할 수 있습니다. 각 profile은 자체 config, memory, sessions, skills, gateway service를 가집니다. `hermes profile create`로 생성, `hermes -p <name>`으로 전환, 공유를 위한 export/import 지원. 전체 token-lock 격리로 두 profile이 같은 bot credential을 사용하는 것을 방지합니다. ([#3681](https://github.com/NousResearch/hermes-agent/pull/3681))

- **MCP Server Mode** — `hermes mcp serve`를 통해 Hermes 대화와 세션을 모든 MCP 호환 클라이언트(Claude Desktop, Cursor, VS Code 등)에 노출. Model Context Protocol을 통해 대화 탐색, 메시지 읽기, 세션 간 검색, 첨부 파일 관리. stdio 및 Streamable HTTP 전송 지원. ([#3795](https://github.com/NousResearch/hermes-agent/pull/3795))

- **Docker 컨테이너** — Hermes Agent를 컨테이너에서 실행하기 위한 공식 Dockerfile. 볼륨 마운트 config로 CLI와 gateway 모드 모두 지원. ([#3668](https://github.com/NousResearch/hermes-agent/pull/3668), closes [#850](https://github.com/NousResearch/hermes-agent/issues/850))

- **순서가 있는 Fallback Provider Chain** — 자동 페일오버를 갖춘 다중 inference provider 설정. 1차 provider가 에러를 반환하거나 도달 불가능할 때, Hermes는 자동으로 chain의 다음 provider를 시도합니다. config.yaml의 `fallback_providers`로 설정. ([#3813](https://github.com/NousResearch/hermes-agent/pull/3813), closes [#1734](https://github.com/NousResearch/hermes-agent/issues/1734))

- **Feishu/Lark 플랫폼 지원** — 이벤트 구독, 메시지 카드, 그룹 채팅, 이미지/파일 첨부, 인터랙티브 카드 콜백을 갖춘 Feishu(飞书)/Lark용 풀(full) gateway 어댑터. ([#3799](https://github.com/NousResearch/hermes-agent/pull/3799), [#3817](https://github.com/NousResearch/hermes-agent/pull/3817), closes [#1788](https://github.com/NousResearch/hermes-agent/issues/1788))

- **WeCom (Enterprise WeChat) 플랫폼 지원** — 텍스트/이미지/음성 메시지, 그룹 채팅, 콜백 검증을 지원하는 WeCom(企业微信)용 새 gateway 어댑터. ([#3847](https://github.com/NousResearch/hermes-agent/pull/3847))

- **Slack 멀티 워크스페이스 OAuth** — OAuth 토큰 파일을 통해 단일 Hermes gateway를 여러 Slack 워크스페이스에 연결. 각 워크스페이스는 자체 bot 토큰을 가지며 들어오는 이벤트별로 동적으로 해석됩니다. ([#3903](https://github.com/NousResearch/hermes-agent/pull/3903))

- **Telegram Webhook Mode 및 Group Controls** — polling 대신 webhook mode로 Telegram 어댑터 실행 — 응답 시간이 빠르고 reverse proxy 뒤의 프로덕션 배포에 적합. 새로운 group mention gating으로 봇 응답 시점 제어: 항상, @mention 시에만, 또는 regex 트리거로. ([#3880](https://github.com/NousResearch/hermes-agent/pull/3880), [#3870](https://github.com/NousResearch/hermes-agent/pull/3870))

- **Exa Search Backend** — Firecrawl 및 DuckDuckGo와 함께 web search 및 콘텐츠 추출을 위한 대안 백엔드로 Exa 추가. `EXA_API_KEY` 설정 후 선호 backend로 구성. ([#3648](https://github.com/NousResearch/hermes-agent/pull/3648))

- **원격 백엔드의 Skills와 Credentials** — Modal 및 Docker 컨테이너에 skill 디렉토리와 credential 파일 마운트, 원격 터미널 세션이 로컬 실행과 동일한 skill과 시크릿에 접근할 수 있게 함. ([#3890](https://github.com/NousResearch/hermes-agent/pull/3890), [#3671](https://github.com/NousResearch/hermes-agent/pull/3671), closes [#3665](https://github.com/NousResearch/hermes-agent/issues/3665), [#3433](https://github.com/NousResearch/hermes-agent/issues/3433))

---

## 🏗️ 코어 에이전트 및 아키텍처

### Provider 및 모델 지원
- **순서가 있는 fallback provider chain** — 다중 설정된 provider에 자동 페일오버 ([#3813](https://github.com/NousResearch/hermes-agent/pull/3813))
- **provider 전환 시 api_mode 수정** — `hermes model`을 통해 provider를 전환하면 stale `api_mode`가 올바르게 정리됨 (이전엔 `chat_completions` 하드코딩으로 Anthropic 호환 endpoint provider에서 404 발생) ([#3726](https://github.com/NousResearch/hermes-agent/pull/3726), [#3857](https://github.com/NousResearch/hermes-agent/pull/3857), closes [#3685](https://github.com/NousResearch/hermes-agent/issues/3685))
- **OpenRouter 무성한 fallback 중단** — provider가 설정되지 않았을 때 Hermes가 조용히 OpenRouter로 라우팅하지 않고 명확한 에러 발생 ([#3807](https://github.com/NousResearch/hermes-agent/pull/3807), [#3862](https://github.com/NousResearch/hermes-agent/pull/3862))
- **Gemini 3.1 preview 모델** — OpenRouter 및 Nous Portal 카탈로그에 추가 ([#3803](https://github.com/NousResearch/hermes-agent/pull/3803), closes [#3753](https://github.com/NousResearch/hermes-agent/issues/3753))
- **Gemini direct API context length** — Google AI direct endpoint에 대한 풀 context length 해석 ([#3876](https://github.com/NousResearch/hermes-agent/pull/3876))
- **gpt-5.4-mini** — Codex fallback 카탈로그에 추가 ([#3855](https://github.com/NousResearch/hermes-agent/pull/3855))
- **큐레이션된 모델 리스트 우선** — 라이브 API probe가 더 적은 모델을 반환할 때 ([#3856](https://github.com/NousResearch/hermes-agent/pull/3856), [#3867](https://github.com/NousResearch/hermes-agent/pull/3867))
- **사용자 친화적 429 rate limit 메시지** — Retry-After 카운트다운 포함 ([#3809](https://github.com/NousResearch/hermes-agent/pull/3809))
- **보조 client placeholder key** — 인증 요구사항 없는 로컬 서버용 ([#3842](https://github.com/NousResearch/hermes-agent/pull/3842))
- **보조 provider 해석 INFO 레벨 로깅** ([#3866](https://github.com/NousResearch/hermes-agent/pull/3866))

### Agent Loop 및 Conversation
- **subagent 상태 보고** — summary가 있을 때 generic failure 대신 `completed` 상태 보고 ([#3829](https://github.com/NousResearch/hermes-agent/pull/3829))
- **압축 중 세션 로그 파일 업데이트** — 컨텍스트 압축 후 stale 파일 참조 방지 ([#3835](https://github.com/NousResearch/hermes-agent/pull/3835))
- **빈 tools 파라미터 생략** — 비어 있을 때 `None` 대신 `tools` 파라미터 없이 전송, strict provider 호환성 수정 ([#3820](https://github.com/NousResearch/hermes-agent/pull/3820))

### Profiles 및 다중 인스턴스
- **Profiles 시스템** — `hermes profile create/list/switch/delete/export/import/rename`. 각 profile은 격리된 HERMES_HOME, gateway service, CLI wrapper. Token lock으로 credential 충돌 방지. profile 이름 탭 자동완성. ([#3681](https://github.com/NousResearch/hermes-agent/pull/3681))
- **profile-aware 표시 경로** — 사용자에게 표시되는 모든 `~/.hermes` 경로를 `display_hermes_home()`으로 교체해 올바른 profile 디렉토리 표시 ([#3623](https://github.com/NousResearch/hermes-agent/pull/3623))
- **lazy display_hermes_home import** — 모듈이 stale bytecode를 캐시할 때 `hermes update` 중 `ImportError` 방지 ([#3776](https://github.com/NousResearch/hermes-agent/pull/3776))
- **보호된 경로의 HERMES_HOME** — `.env` write-deny path가 하드코딩된 `~/.hermes` 대신 HERMES_HOME 존중 ([#3840](https://github.com/NousResearch/hermes-agent/pull/3840))

---

## 📱 메시징 플랫폼 (Gateway)

### 새 플랫폼
- **Feishu/Lark** — 이벤트 구독, 메시지 카드, 그룹 채팅, 이미지/파일 첨부, 인터랙티브 카드 콜백을 갖춘 풀 어댑터 ([#3799](https://github.com/NousResearch/hermes-agent/pull/3799), [#3817](https://github.com/NousResearch/hermes-agent/pull/3817))
- **WeCom (Enterprise WeChat)** — 텍스트/이미지/음성 메시지, 그룹 채팅, 콜백 검증 ([#3847](https://github.com/NousResearch/hermes-agent/pull/3847))

### Telegram
- **Webhook mode** — 프로덕션 배포를 위해 polling 대신 webhook endpoint로 실행 ([#3880](https://github.com/NousResearch/hermes-agent/pull/3880))
- **Group mention gating 및 regex 트리거** — 그룹에서 봇 응답 동작 설정 가능: 항상, @mention 전용, 또는 regex 매치 ([#3870](https://github.com/NousResearch/hermes-agent/pull/3870))
- **삭제된 reply 대상 graceful 처리** — 답장 중인 메시지가 삭제되었을 때 더 이상 크래시 없음 ([#3858](https://github.com/NousResearch/hermes-agent/pull/3858), closes [#3229](https://github.com/NousResearch/hermes-agent/issues/3229))

### Discord
- **메시지 처리 reaction** — 처리 중 reaction emoji 추가, 완료 시 제거하여 채널에 시각적 피드백 제공 ([#3871](https://github.com/NousResearch/hermes-agent/pull/3871))
- **DISCORD_IGNORE_NO_MENTION** — 다른 사용자/봇은 @mention하지만 Hermes는 안 한 메시지 스킵 ([#3640](https://github.com/NousResearch/hermes-agent/pull/3640))
- **deferred "thinking..." 정리** — 슬래시 명령 완료 후 "thinking..." indicator 제대로 제거 ([#3674](https://github.com/NousResearch/hermes-agent/pull/3674), closes [#3595](https://github.com/NousResearch/hermes-agent/issues/3595))

### Slack
- **멀티 워크스페이스 OAuth** — OAuth 토큰 파일을 통해 단일 gateway에서 여러 Slack 워크스페이스에 연결 ([#3903](https://github.com/NousResearch/hermes-agent/pull/3903))

### WhatsApp
- **persistent aiohttp session** — 메시지마다 새로 만들지 않고 요청 간에 HTTP session 재사용 ([#3818](https://github.com/NousResearch/hermes-agent/pull/3818))
- **LID↔phone alias 해석** — allowlist에서 Linked ID와 phone number 형식을 정확히 매치 ([#3830](https://github.com/NousResearch/hermes-agent/pull/3830))
- **bot mode에서 reply prefix 스킵** — WhatsApp 봇으로 실행 시 더 깔끔한 메시지 형식 ([#3931](https://github.com/NousResearch/hermes-agent/pull/3931))

### Matrix
- **MSC3245를 통한 native 음성 메시지** — 파일 첨부가 아닌 적절한 Matrix voice 이벤트로 음성 메시지 전송 ([#3877](https://github.com/NousResearch/hermes-agent/pull/3877))

### Mattermost
- **설정 가능한 mention 동작** — @mention 없이도 메시지에 응답 ([#3664](https://github.com/NousResearch/hermes-agent/pull/3664))

### Signal
- **phone number URL-encode** + 첨부 파일 RPC 파라미터 수정 — 특정 phone number 형식의 전송 실패 수정 ([#3670](https://github.com/NousResearch/hermes-agent/pull/3670)) — @kshitijk4poor

### Email
- **실패 시 SMTP/IMAP 연결 닫기** — 에러 시나리오 중 connection leak 방지 ([#3804](https://github.com/NousResearch/hermes-agent/pull/3804))

### Gateway Core
- **atomic config 쓰기** — gateway 크래시 시 데이터 손실 방지를 위해 config.yaml에 atomic file write 사용 ([#3800](https://github.com/NousResearch/hermes-agent/pull/3800))
- **home channel env override** — home channel 환경 변수 override 일관 적용 ([#3796](https://github.com/NousResearch/hermes-agent/pull/3796), [#3808](https://github.com/NousResearch/hermes-agent/pull/3808))
- **print()를 logger로 교체** — BasePlatformAdapter가 이제 print 문 대신 적절한 로깅 사용 ([#3669](https://github.com/NousResearch/hermes-agent/pull/3669))
- **cron delivery label** — 채널 디렉토리를 통해 사람이 읽기 쉬운 delivery label 해석 ([#3860](https://github.com/NousResearch/hermes-agent/pull/3860), closes [#1945](https://github.com/NousResearch/hermes-agent/issues/1945))
- **cron [SILENT] 강화** — 에이전트가 [SILENT] prefix로 delivery 억제하는 것 방지 ([#3901](https://github.com/NousResearch/hermes-agent/pull/3901))
- **백그라운드 task media delivery** 및 vision download 타임아웃 수정 ([#3919](https://github.com/NousResearch/hermes-agent/pull/3919))
- **boot-md 훅** — gateway 시작 시 BOOT.md 파일을 실행하는 예제 빌트인 훅 ([#3733](https://github.com/NousResearch/hermes-agent/pull/3733))

---

## 🖥️ CLI 및 사용자 경험

### 인터랙티브 CLI
- **설정 가능한 도구 미리보기 길이** — 기본적으로 40자에서 자르지 않고 전체 파일 경로 표시 ([#3841](https://github.com/NousResearch/hermes-agent/pull/3841))
- **도구 토큰 컨텍스트 표시** — `hermes tools` 체크리스트가 toolset당 추정 토큰 비용 표시 ([#3805](https://github.com/NousResearch/hermes-agent/pull/3805))
- **/bg spinner TUI 수정** — 상태 표시줄 충돌 방지를 위해 백그라운드 task spinner를 TUI 위젯을 통해 라우팅 ([#3643](https://github.com/NousResearch/hermes-agent/pull/3643))
- **상태 표시줄 wrapping 방지** — 중복 row로 wrapping되는 것 방지 ([#3883](https://github.com/NousResearch/hermes-agent/pull/3883)) — @kshitijk4poor
- **닫힌 stdout ValueError 처리** — gateway 스레드 셧다운 중 stdout이 닫힐 때 크래시 수정 ([#3843](https://github.com/NousResearch/hermes-agent/pull/3843), closes [#3534](https://github.com/NousResearch/hermes-agent/issues/3534))
- **/tools disable에서 input() 제거** — tool 비활성화 시 터미널 freeze 제거 ([#3918](https://github.com/NousResearch/hermes-agent/pull/3918))
- **인터랙티브 CLI 명령의 TTY 가드** — 터미널 없이 실행될 때 CPU spin 방지 ([#3933](https://github.com/NousResearch/hermes-agent/pull/3933))
- **argparse entrypoint** — 더 깔끔한 에러 처리를 위해 최상위 launcher에서 argparse 사용 ([#3874](https://github.com/NousResearch/hermes-agent/pull/3874))
- **지연 초기화된 tool은 banner에서 노란색 표시** — 빨간색이 아니라, "missing" tool에 대한 거짓 경보 감소 ([#3822](https://github.com/NousResearch/hermes-agent/pull/3822))
- **Honcho tool은 설정될 때 banner에 표시** ([#3810](https://github.com/NousResearch/hermes-agent/pull/3810))

### 셋업 및 설정
- **`hermes setup` 중 matrix-nio 자동 설치** — Matrix 선택 시 ([#3802](https://github.com/NousResearch/hermes-agent/pull/3802), [#3873](https://github.com/NousResearch/hermes-agent/pull/3873))
- **세션 export stdout 지원** — `-`로 stdout에 세션 export하여 파이핑 가능 ([#3641](https://github.com/NousResearch/hermes-agent/pull/3641), closes [#3609](https://github.com/NousResearch/hermes-agent/issues/3609))
- **설정 가능한 approval 타임아웃** — 위험 명령 approval 프롬프트가 자동 거부 전 대기하는 시간 설정 ([#3886](https://github.com/NousResearch/hermes-agent/pull/3886), closes [#3765](https://github.com/NousResearch/hermes-agent/issues/3765))
- **업데이트 중 __pycache__ 정리** — `hermes update` 후 stale bytecode ImportError 방지 ([#3819](https://github.com/NousResearch/hermes-agent/pull/3819))

---

## 🔧 도구 시스템

### MCP
- **MCP Server Mode** — `hermes mcp serve`로 stdio 또는 Streamable HTTP를 통해 conversation, session, attachment를 MCP client에 노출 ([#3795](https://github.com/NousResearch/hermes-agent/pull/3795))
- **dynamic tool discovery** — 재연결 없이 MCP 서버에서 새 도구를 가져오기 위해 `notifications/tools/list_changed` 이벤트에 응답 ([#3812](https://github.com/NousResearch/hermes-agent/pull/3812))
- **deprecated되지 않은 HTTP 전송** — `sse_client`에서 `streamable_http_client`로 전환 ([#3646](https://github.com/NousResearch/hermes-agent/pull/3646))

### 웹 도구
- **Exa search backend** — web search 및 추출을 위한 Firecrawl과 DuckDuckGo의 대안 ([#3648](https://github.com/NousResearch/hermes-agent/pull/3648))

### 브라우저
- **browser snapshot 및 vision tool에서 None LLM 응답 가드** ([#3642](https://github.com/NousResearch/hermes-agent/pull/3642))

### 터미널 및 원격 백엔드
- **Modal 및 Docker 컨테이너에 skill 디렉토리 마운트** ([#3890](https://github.com/NousResearch/hermes-agent/pull/3890))
- **mtime+size 캐싱과 함께 원격 백엔드에 credential 파일 마운트** ([#3671](https://github.com/NousResearch/hermes-agent/pull/3671))
- **명령 타임아웃 시 부분 출력 보존** — 모든 것을 잃는 대신 ([#3868](https://github.com/NousResearch/hermes-agent/pull/3868))
- **원격 백엔드에서 persisted env var를 missing으로 표시 중단** ([#3650](https://github.com/NousResearch/hermes-agent/pull/3650))

### 오디오
- **transcription tool에서 .aac 형식 지원** ([#3865](https://github.com/NousResearch/hermes-agent/pull/3865), closes [#1963](https://github.com/NousResearch/hermes-agent/issues/1963))
- **오디오 다운로드 retry** — 기존 이미지 다운로드 패턴과 일치하는 `cache_audio_from_url`의 retry 로직 ([#3401](https://github.com/NousResearch/hermes-agent/pull/3401)) — @binhnt92

### 비전
- **비-이미지 파일 거부** — 비전 분석을 위해 website-only 정책 강제 ([#3845](https://github.com/NousResearch/hermes-agent/pull/3845))

### 도구 스키마
- **name 필드 항상 보장** — tool definition에 항상 존재하도록 하여 `KeyError: 'name'` 크래시 수정 ([#3811](https://github.com/NousResearch/hermes-agent/pull/3811), closes [#3729](https://github.com/NousResearch/hermes-agent/issues/3729))

### ACP (에디터 통합)
- **VS Code/Zed/JetBrains 클라이언트를 위한 완전한 세션 관리 표면** — 적절한 task 라이프사이클, 취소 지원, 세션 영속성 ([#3675](https://github.com/NousResearch/hermes-agent/pull/3675))

---

## 🧩 Skills 및 플러그인

### Skills 시스템
- **외부 skill 디렉토리** — config.yaml의 `skills.external_dirs`로 추가 skill 디렉토리 설정 ([#3678](https://github.com/NousResearch/hermes-agent/pull/3678))
- **카테고리 path traversal 차단** — skill 카테고리 이름의 `../` 공격 방지 ([#3844](https://github.com/NousResearch/hermes-agent/pull/3844))
- **parallel-cli를 optional-skills로 이동** — 기본 skill 풋프린트 감소 ([#3673](https://github.com/NousResearch/hermes-agent/pull/3673)) — @kshitijk4poor

### 새 Skills
- **memento-flashcards** — spaced repetition flashcard 시스템 ([#3827](https://github.com/NousResearch/hermes-agent/pull/3827))
- **songwriting-and-ai-music** — 작사 craft 및 AI 음악 생성 prompt ([#3834](https://github.com/NousResearch/hermes-agent/pull/3834))
- **SiYuan Note** — SiYuan 노트 앱 통합 ([#3742](https://github.com/NousResearch/hermes-agent/pull/3742))
- **Scrapling** — Scrapling 라이브러리를 사용한 웹 스크레이핑 skill ([#3742](https://github.com/NousResearch/hermes-agent/pull/3742))
- **one-three-one-rule** — 커뮤니케이션 프레임워크 skill ([#3797](https://github.com/NousResearch/hermes-agent/pull/3797))

### 플러그인 시스템
- **플러그인 enable/disable 명령** — 플러그인을 제거하지 않고 상태 관리하기 위한 `hermes plugins enable/disable <name>` ([#3747](https://github.com/NousResearch/hermes-agent/pull/3747))
- **플러그인 메시지 주입** — 플러그인이 이제 `ctx.inject_message()`를 통해 사용자 대신 대화 stream에 메시지 주입 가능 ([#3778](https://github.com/NousResearch/hermes-agent/pull/3778)) — @winglian
- **Honcho 자가 호스팅 지원** — API key 요구 없이 로컬 Honcho 인스턴스 허용 ([#3644](https://github.com/NousResearch/hermes-agent/pull/3644))

---

## 🔒 보안 및 안정성

### 보안 강화
- **위험 명령 감지 강화** — 위험 shell 명령에 대한 패턴 매칭 확장 + 민감 위치(`/etc/`, `/boot/`, docker.sock)에 대한 file tool path 가드 추가 ([#3872](https://github.com/NousResearch/hermes-agent/pull/3872))
- **approval 시스템의 민감 경로 쓰기 검사** — 터미널뿐만 아니라 file tool을 통한 시스템 config 파일 쓰기 포착 ([#3859](https://github.com/NousResearch/hermes-agent/pull/3859))
- **secret redaction 확장** — 이제 ElevenLabs, Tavily, Exa API key 포함 ([#3920](https://github.com/NousResearch/hermes-agent/pull/3920))
- **vision 파일 거부** — 정보 노출 방지를 위해 vision 분석에 전달된 비-이미지 파일 거부 ([#3845](https://github.com/NousResearch/hermes-agent/pull/3845))
- **카테고리 path traversal 차단** — skill 카테고리 이름에서 디렉토리 traversal 방지 ([#3844](https://github.com/NousResearch/hermes-agent/pull/3844))

### 안정성
- **atomic config.yaml 쓰기** — gateway 크래시 시 데이터 손실 방지 ([#3800](https://github.com/NousResearch/hermes-agent/pull/3800))
- **업데이트 시 __pycache__ 정리** — 업데이트 후 stale bytecode가 ImportError를 일으키는 것 방지 ([#3819](https://github.com/NousResearch/hermes-agent/pull/3819))
- **업데이트 안전을 위한 lazy import** — 모듈이 새 함수를 참조할 때 `hermes update` 중 ImportError chain 방지 ([#3776](https://github.com/NousResearch/hermes-agent/pull/3776))
- **patch 손상에서 terminalbench2 복원** — patch tool의 secret redaction으로 손상된 파일 복구 ([#3801](https://github.com/NousResearch/hermes-agent/pull/3801))
- **터미널 타임아웃이 부분 출력 보존** — 더 이상 타임아웃 시 명령 출력 손실 없음 ([#3868](https://github.com/NousResearch/hermes-agent/pull/3868))

---

## 🐛 주요 버그 수정

- **OpenClaw 마이그레이션 model config overwrite** — 마이그레이션이 더 이상 model config dict를 문자열로 덮어쓰지 않음 ([#3924](https://github.com/NousResearch/hermes-agent/pull/3924)) — @0xbyt4
- **OpenClaw 마이그레이션 확장** — 세션, cron, memory 포함 전체 데이터 풋프린트 커버 ([#3869](https://github.com/NousResearch/hermes-agent/pull/3869))
- **Telegram 삭제된 reply 대상** — 크래시 대신 삭제된 메시지 reply 처리 ([#3858](https://github.com/NousResearch/hermes-agent/pull/3858))
- **Discord "thinking..." 영구 표시** — deferred 응답 indicator 정리 ([#3674](https://github.com/NousResearch/hermes-agent/pull/3674))
- **WhatsApp LID↔phone alias** — Linked ID 형식의 allowlist 매칭 실패 수정 ([#3830](https://github.com/NousResearch/hermes-agent/pull/3830))
- **Signal URL-encoded phone number** — 특정 형식 전송 실패 수정 ([#3670](https://github.com/NousResearch/hermes-agent/pull/3670))
- **Email 연결 누수** — 에러 시 SMTP/IMAP 연결 적절히 닫기 ([#3804](https://github.com/NousResearch/hermes-agent/pull/3804))
- **_safe_print ValueError** — 닫힌 stdout에서 더 이상 gateway 스레드 크래시 없음 ([#3843](https://github.com/NousResearch/hermes-agent/pull/3843))
- **도구 스키마 KeyError 'name'** — tool definition에 name 필드 항상 존재 보장 ([#3811](https://github.com/NousResearch/hermes-agent/pull/3811))
- **provider 전환 시 stale api_mode** — `hermes model`로 provider 전환 시 정확히 정리 ([#3857](https://github.com/NousResearch/hermes-agent/pull/3857))

---

## 🧪 테스팅

- hooks, tiktoken, plugins, skill 테스트 전반의 10개+ CI 실패 해결 ([#3848](https://github.com/NousResearch/hermes-agent/pull/3848), [#3721](https://github.com/NousResearch/hermes-agent/pull/3721), [#3936](https://github.com/NousResearch/hermes-agent/pull/3936))

---

## 📚 문서

- **포괄적인 OpenClaw 마이그레이션 가이드** — OpenClaw/Claw3D에서 Hermes Agent로 마이그레이션하는 단계별 가이드 ([#3864](https://github.com/NousResearch/hermes-agent/pull/3864), [#3900](https://github.com/NousResearch/hermes-agent/pull/3900))
- **credential 파일 passthrough 문서** — credential 파일 및 env var를 원격 백엔드로 전달하는 방법 문서화 ([#3677](https://github.com/NousResearch/hermes-agent/pull/3677))
- **DuckDuckGo 요구사항 명확화** — duckduckgo-search 패키지의 런타임 의존성 표시 ([#3680](https://github.com/NousResearch/hermes-agent/pull/3680))
- **skill 카탈로그 업데이트** — red-teaming 카테고리 및 optional skill 목록 추가 ([#3745](https://github.com/NousResearch/hermes-agent/pull/3745))
- **Feishu 문서 MDX 수정** — Docusaurus 빌드를 깨뜨리는 angle-bracket URL 이스케이프 ([#3902](https://github.com/NousResearch/hermes-agent/pull/3902))

---

## 👥 기여자

### Core
- **@teknium1** — 모든 서브시스템에 걸쳐 90개 PR

### 커뮤니티 기여자
- **@kshitijk4poor** — 3 PR: Signal phone number 수정 ([#3670](https://github.com/NousResearch/hermes-agent/pull/3670)), parallel-cli를 optional-skills로 이동 ([#3673](https://github.com/NousResearch/hermes-agent/pull/3673)), 상태 표시줄 wrapping 수정 ([#3883](https://github.com/NousResearch/hermes-agent/pull/3883))
- **@winglian** — 1 PR: 플러그인 메시지 주입 인터페이스 ([#3778](https://github.com/NousResearch/hermes-agent/pull/3778))
- **@binhnt92** — 1 PR: 오디오 다운로드 retry 로직 ([#3401](https://github.com/NousResearch/hermes-agent/pull/3401))
- **@0xbyt4** — 1 PR: OpenClaw 마이그레이션 model config 수정 ([#3924](https://github.com/NousResearch/hermes-agent/pull/3924))

### 커뮤니티에서 해결된 이슈
@Material-Scientist ([#850](https://github.com/NousResearch/hermes-agent/issues/850)), @hanxu98121 ([#1734](https://github.com/NousResearch/hermes-agent/issues/1734)), @penwyp ([#1788](https://github.com/NousResearch/hermes-agent/issues/1788)), @dan-and ([#1945](https://github.com/NousResearch/hermes-agent/issues/1945)), @AdrianScott ([#1963](https://github.com/NousResearch/hermes-agent/issues/1963)), @clawdbot47 ([#3229](https://github.com/NousResearch/hermes-agent/issues/3229)), @alanfwilliams ([#3404](https://github.com/NousResearch/hermes-agent/issues/3404)), @kentimsit ([#3433](https://github.com/NousResearch/hermes-agent/issues/3433)), @hayka-pacha ([#3534](https://github.com/NousResearch/hermes-agent/issues/3534)), @primmer ([#3595](https://github.com/NousResearch/hermes-agent/issues/3595)), @dagelf ([#3609](https://github.com/NousResearch/hermes-agent/issues/3609)), @HenkDz ([#3685](https://github.com/NousResearch/hermes-agent/issues/3685)), @tmdgusya ([#3729](https://github.com/NousResearch/hermes-agent/issues/3729)), @TypQxQ ([#3753](https://github.com/NousResearch/hermes-agent/issues/3753)), @acsezen ([#3765](https://github.com/NousResearch/hermes-agent/issues/3765))

---

**Full Changelog**: [v2026.3.28...v2026.3.30](https://github.com/NousResearch/hermes-agent/compare/v2026.3.28...v2026.3.30)
