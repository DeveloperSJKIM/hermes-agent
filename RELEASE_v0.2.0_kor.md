# Hermes Agent v0.2.0 (v2026.3.12)

**릴리스 날짜:** 2026년 3월 12일

> v0.1.0 (초기 pre-public 기반) 이후 첫 태그된 릴리스. 2주 남짓 만에 Hermes Agent는 작은 내부 프로젝트에서 풀 기능 AI 에이전트 플랫폼으로 성장 — 폭발적인 커뮤니티 기여 덕분. 이번 릴리스는 **63명의 기여자**로부터 **216개 merged PR**, **119개 이슈 해결**.

---

## ✨ 주요 기능

- **다중 플랫폼 메시징 게이트웨이** — Telegram, Discord, Slack, WhatsApp, Signal, Email (IMAP/SMTP), Home Assistant 플랫폼, 통합 세션 관리, 미디어 첨부, per-platform 도구 설정.

- **MCP (Model Context Protocol) 클라이언트** — stdio 및 HTTP 전송, 재연결, 리소스/prompt 검색, sampling (서버 시작 LLM 요청)을 갖춘 native MCP 지원. ([#291](https://github.com/NousResearch/hermes-agent/pull/291) — @0xbyt4, [#301](https://github.com/NousResearch/hermes-agent/pull/301), [#753](https://github.com/NousResearch/hermes-agent/pull/753))

- **Skills 생태계** — 커뮤니티 검색용 Skills Hub, per-platform enable/disable, 도구 사용 가능성에 따른 조건부 활성화, 사전 요구 사항 검증을 갖춘 15개+ 카테고리의 70개+ 번들 및 optional skill. ([#743](https://github.com/NousResearch/hermes-agent/pull/743) — @teyrebaz33, [#785](https://github.com/NousResearch/hermes-agent/pull/785) — @teyrebaz33)

- **중앙화된 Provider Router** — 통합된 `call_llm()`/`async_call_llm()` API가 vision, summarization, compression, trajectory 저장 전반의 흩어진 provider 로직 교체. 모든 보조 consumer가 자동 credential 해석을 갖춘 단일 코드 경로를 통해 라우팅. ([#1003](https://github.com/NousResearch/hermes-agent/pull/1003))

- **ACP 서버** — Agent Communication Protocol 표준을 통한 VS Code, Zed, JetBrains 에디터 통합. ([#949](https://github.com/NousResearch/hermes-agent/pull/949))

- **CLI Skin/Theme Engine** — 데이터 기반 비주얼 커스터마이징: banner, spinner, 색상, branding. 7개 빌트인 skin + 커스텀 YAML skin.

- **Git Worktree 격리** — `hermes -w`가 git worktree에 격리된 agent 세션 시작, 동일 repo의 안전한 병렬 작업. ([#654](https://github.com/NousResearch/hermes-agent/pull/654))

- **파일시스템 체크포인트 및 롤백** — 파괴적 작업 전 자동 스냅샷, `/rollback`으로 복원. ([#824](https://github.com/NousResearch/hermes-agent/pull/824))

- **3,289개 테스트** — 거의 zero 테스트 커버리지에서 agent, gateway, 도구, cron, CLI를 커버하는 포괄적 테스트 스위트로.

---

## 🏗️ 코어 에이전트 및 아키텍처

### Provider 및 모델 지원
- `resolve_provider_client()` + `call_llm()` API를 갖춘 중앙화된 provider router ([#1003](https://github.com/NousResearch/hermes-agent/pull/1003))
- setup의 first-class provider인 Nous Portal ([#644](https://github.com/NousResearch/hermes-agent/issues/644))
- ChatGPT 구독 지원이 있는 OpenAI Codex (Responses API) ([#43](https://github.com/NousResearch/hermes-agent/pull/43)) — @grp06
- Codex OAuth vision 지원 + 멀티모달 콘텐츠 어댑터
- 하드코딩된 리스트 대신 라이브 API에 대해 `/model` 검증
- 자체 호스팅된 Firecrawl 지원 ([#460](https://github.com/NousResearch/hermes-agent/pull/460)) — @caentzminger
- Kimi Code API 지원 ([#635](https://github.com/NousResearch/hermes-agent/pull/635)) — @christomitov
- MiniMax 모델 ID 업데이트 ([#473](https://github.com/NousResearch/hermes-agent/pull/473)) — @tars90percent
- OpenRouter provider 라우팅 설정 (provider_preferences)
- 401 에러 시 Nous credential refresh ([#571](https://github.com/NousResearch/hermes-agent/pull/571), [#269](https://github.com/NousResearch/hermes-agent/pull/269)) — @rewbs
- z.ai/GLM, Kimi/Moonshot, MiniMax, Azure OpenAI를 first-class provider로
- `/model` 및 `/provider`를 단일 뷰로 통합

### Agent Loop 및 Conversation
- provider 회복력용 단순 fallback 모델 ([#740](https://github.com/NousResearch/hermes-agent/pull/740))
- 부모 + subagent delegation 간 공유 iteration budget
- 도구 결과 주입을 통한 iteration budget 압력
- 풀 credential 해석을 갖춘 설정 가능한 subagent provider/모델
- abort 대신 압축을 통해 413 payload-too-large 처리 ([#153](https://github.com/NousResearch/hermes-agent/pull/153)) — @tekelala
- 압축 후 재구축된 페이로드로 retry ([#616](https://github.com/NousResearch/hermes-agent/pull/616)) — @tripledoublev
- 병적으로 큰 gateway 세션 자동 압축 ([#628](https://github.com/NousResearch/hermes-agent/issues/628))
- 도구 호출 repair 미들웨어 — 자동 lowercase 및 잘못된 도구 핸들러
- Reasoning effort 설정 및 `/reasoning` 명령 ([#921](https://github.com/NousResearch/hermes-agent/pull/921))
- context 압축 후 파일 재읽기/검색 루프 감지 및 차단 ([#705](https://github.com/NousResearch/hermes-agent/pull/705)) — @0xbyt4

### 세션 및 메모리
- 고유 title, 자동 lineage, 풍부한 리스팅, 이름으로 resume이 있는 세션 명명 ([#720](https://github.com/NousResearch/hermes-agent/pull/720))
- 검색 필터링이 있는 인터랙티브 세션 브라우저 ([#733](https://github.com/NousResearch/hermes-agent/pull/733))
- 세션 resume 시 이전 메시지 표시 ([#734](https://github.com/NousResearch/hermes-agent/pull/734))
- Honcho AI-native 크로스 세션 사용자 모델링 ([#38](https://github.com/NousResearch/hermes-agent/pull/38)) — @erosika
- 세션 만료 시 proactive async 메모리 flush
- 영구 캐싱이 있는 스마트 context length probing + banner 표시
- gateway에서 명명된 세션으로 전환용 `/resume` 명령
- 메시징 플랫폼용 세션 reset 정책

---

## 📱 메시징 플랫폼 (Gateway)

### Telegram
- Native 파일 첨부: send_document + send_video
- PDF, 텍스트, Office 파일용 문서 파일 처리 — @tekelala
- 포럼 토픽 세션 격리 ([#766](https://github.com/NousResearch/hermes-agent/pull/766)) — @spanishflu-est1918
- MEDIA: 프로토콜을 통한 브라우저 스크린샷 공유 ([#657](https://github.com/NousResearch/hermes-agent/pull/657))
- find-nearby skill용 위치 지원
- TTS 음성 메시지 누적 수정 ([#176](https://github.com/NousResearch/hermes-agent/pull/176)) — @Bartok9
- 개선된 에러 처리 및 로깅 ([#763](https://github.com/NousResearch/hermes-agent/pull/763)) — @aydnOktay
- Italic 정규식 줄바꿈 수정 + 43개 형식 테스트 ([#204](https://github.com/NousResearch/hermes-agent/pull/204)) — @0xbyt4

### Discord
- 세션 context에 포함된 채널 토픽 ([#248](https://github.com/NousResearch/hermes-agent/pull/248)) — @Bartok9
- bot 메시지 필터링용 DISCORD_ALLOW_BOTS config ([#758](https://github.com/NousResearch/hermes-agent/pull/758))
- 문서 및 비디오 지원 ([#784](https://github.com/NousResearch/hermes-agent/pull/784))
- 개선된 에러 처리 및 로깅 ([#761](https://github.com/NousResearch/hermes-agent/pull/761)) — @aydnOktay

### Slack
- App_mention 404 수정 + 문서/비디오 지원 ([#784](https://github.com/NousResearch/hermes-agent/pull/784))
- print 문 교체하는 구조화된 로깅 — @aydnOktay

### WhatsApp
- Native 미디어 전송 — 이미지, 비디오, 문서 ([#292](https://github.com/NousResearch/hermes-agent/pull/292)) — @satelerd
- 다중 사용자 세션 격리 ([#75](https://github.com/NousResearch/hermes-agent/pull/75)) — @satelerd
- Linux 전용 fuser 교체하는 크로스 플랫폼 포트 정리 ([#433](https://github.com/NousResearch/hermes-agent/pull/433)) — @Farukest
- DM 인터럽트 키 불일치 수정 ([#350](https://github.com/NousResearch/hermes-agent/pull/350)) — @Farukest

### Signal
- signal-cli-rest-api를 통한 풀 Signal messenger gateway ([#405](https://github.com/NousResearch/hermes-agent/issues/405))
- 메시지 이벤트의 미디어 URL 지원 ([#871](https://github.com/NousResearch/hermes-agent/pull/871))

### Email (IMAP/SMTP)
- 새 email gateway 플랫폼 — @0xbyt4

### Home Assistant
- REST 도구 + WebSocket gateway 통합 ([#184](https://github.com/NousResearch/hermes-agent/pull/184)) — @0xbyt4
- 서비스 검색 및 향상된 setup
- Toolset 매핑 수정 ([#538](https://github.com/NousResearch/hermes-agent/pull/538)) — @Himess

### Gateway Core
- 사용자에게 subagent 도구 호출 및 thinking 노출 ([#186](https://github.com/NousResearch/hermes-agent/pull/186)) — @cutepawss
- 설정 가능한 백그라운드 프로세스 watcher 알림 ([#840](https://github.com/NousResearch/hermes-agent/pull/840))
- fallback이 있는 Telegram/Discord/Slack용 `edit_message()`
- `/compress`, `/usage`, `/update` 슬래시 명령
- gateway 세션의 3x SQLite 메시지 중복 제거 ([#873](https://github.com/NousResearch/hermes-agent/pull/873))
- 캐시 hit를 위해 gateway 턴 간 시스템 prompt 안정화 ([#754](https://github.com/NousResearch/hermes-agent/pull/754))
- gateway exit 시 MCP 서버 셧다운 ([#796](https://github.com/NousResearch/hermes-agent/pull/796)) — @0xbyt4
- AIAgent에 session_db 전달, session_search 에러 수정 ([#108](https://github.com/NousResearch/hermes-agent/pull/108)) — @Bartok9
- /retry, /undo의 transcript 변경 영속화; /reset 속성 수정 ([#217](https://github.com/NousResearch/hermes-agent/pull/217)) — @Farukest
- Windows 크래시 방지하는 UTF-8 인코딩 수정 ([#369](https://github.com/NousResearch/hermes-agent/pull/369)) — @ch3ronsa

---

## 🖥️ CLI 및 사용자 경험

### 인터랙티브 CLI
- 데이터 기반 skin/theme engine — 7개 빌트인 skin (default, ares, mono, slate, poseidon, sisyphus, charizard) + 커스텀 YAML skin
- 커스텀 personality + 비활성화 지원이 있는 `/personality` 명령 ([#773](https://github.com/NousResearch/hermes-agent/pull/773)) — @teyrebaz33
- agent 루프를 우회하는 사용자 정의 빠른 명령 ([#746](https://github.com/NousResearch/hermes-agent/pull/746)) — @teyrebaz33
- effort 레벨 및 표시 토글용 `/reasoning` 명령 ([#921](https://github.com/NousResearch/hermes-agent/pull/921))
- 런타임에 디버그 토글하는 `/verbose` 슬래시 명령 ([#94](https://github.com/NousResearch/hermes-agent/pull/94)) — @cesareth
- `/insights` 명령 — 사용량 분석, 비용 추정 및 활동 패턴 ([#552](https://github.com/NousResearch/hermes-agent/pull/552))
- 백그라운드 프로세스 관리용 `/background` 명령
- 명령 카테고리가 있는 `/help` 형식
- Bell-on-complete — agent 완료 시 터미널 벨 ([#738](https://github.com/NousResearch/hermes-agent/pull/738))
- 위/아래 화살표 history 탐색
- 클립보드 이미지 paste (Alt+V / Ctrl+V)
- 느린 슬래시 명령용 로딩 indicator ([#882](https://github.com/NousResearch/hermes-agent/pull/882))
- patch_stdout 아래 spinner 깜빡임 수정 ([#91](https://github.com/NousResearch/hermes-agent/pull/91)) — @0xbyt4
- 프로그래밍 단일 쿼리 모드용 `--quiet/-Q` 플래그
- 모든 approval prompt 우회용 `--fuck-it-ship-it` 플래그 ([#724](https://github.com/NousResearch/hermes-agent/pull/724)) — @dmahan93
- 도구 요약 플래그 ([#767](https://github.com/NousResearch/hermes-agent/pull/767)) — @luisv-1
- SSH 터미널 깜빡임 수정 ([#284](https://github.com/NousResearch/hermes-agent/pull/284)) — @ygd58
- 다중 라인 paste 감지 수정 ([#84](https://github.com/NousResearch/hermes-agent/pull/84)) — @0xbyt4

### 셋업 및 설정
- 섹션 서브커맨드 및 도구 우선 UX가 있는 모듈러 setup wizard
- 컨테이너 리소스 설정 prompt
- 필요 바이너리용 백엔드 검증
- Config 마이그레이션 시스템 (현재 v7)
- API key가 config.yaml 대신 .env로 정확히 라우팅 ([#469](https://github.com/NousResearch/hermes-agent/pull/469)) — @ygd58
- 크래시 시 API key 손실 방지를 위한 .env atomic 쓰기 ([#954](https://github.com/NousResearch/hermes-agent/pull/954))
- `hermes tools` — curses UI가 있는 per-platform 도구 enable/disable
- 모든 설정된 provider 전반의 헬스 체크용 `hermes doctor`
- gateway 서비스용 자동 재시작이 있는 `hermes update`
- CLI banner에 update-available 통지 표시
- 다중 명명된 커스텀 provider
- PATH setup용 shell config 감지 개선 ([#317](https://github.com/NousResearch/hermes-agent/pull/317)) — @mehmetkr-31
- 일관된 HERMES_HOME 및 .env path 해석 ([#51](https://github.com/NousResearch/hermes-agent/pull/51), [#48](https://github.com/NousResearch/hermes-agent/pull/48)) — @deankerr
- macOS의 Docker 백엔드 수정 + Nous Portal용 subagent auth ([#46](https://github.com/NousResearch/hermes-agent/pull/46)) — @rsavitt

---

## 🔧 도구 시스템

### MCP (Model Context Protocol)
- stdio + HTTP 전송이 있는 native MCP 클라이언트 ([#291](https://github.com/NousResearch/hermes-agent/pull/291) — @0xbyt4, [#301](https://github.com/NousResearch/hermes-agent/pull/301))
- Sampling 지원 — 서버 시작 LLM 요청 ([#753](https://github.com/NousResearch/hermes-agent/pull/753))
- 리소스 및 prompt 검색
- 자동 재연결 및 보안 강화
- Banner 통합, `/reload-mcp` 명령
- `hermes tools` UI 통합

### 브라우저
- 로컬 브라우저 백엔드 — zero-cost headless Chromium (Browserbase 불필요)
- Console/errors 도구, 주석된 스크린샷, 자동 녹음, dogfood QA skill ([#745](https://github.com/NousResearch/hermes-agent/pull/745))
- 모든 메시징 플랫폼의 MEDIA: 통한 스크린샷 공유 ([#657](https://github.com/NousResearch/hermes-agent/pull/657))

### 터미널 및 실행
- json_parse, shell_quote, retry helper가 있는 `execute_code` 샌드박스
- Docker: 커스텀 볼륨 마운트 ([#158](https://github.com/NousResearch/hermes-agent/pull/158)) — @Indelwin
- Daytona 클라우드 샌드박스 백엔드 ([#451](https://github.com/NousResearch/hermes-agent/pull/451)) — @rovle
- SSH 백엔드 수정 ([#59](https://github.com/NousResearch/hermes-agent/pull/59)) — @deankerr
- 환경 일관성용 shell 노이즈 필터링 및 로그인 shell 실행
- execute_code stdout 오버플로용 head+tail truncation
- 설정 가능한 백그라운드 프로세스 알림 모드

### 파일 작업
- 파일시스템 체크포인트 및 `/rollback` 명령 ([#824](https://github.com/NousResearch/hermes-agent/pull/824))
- patch 및 search_files용 구조화된 도구 결과 hint (다음 액션 가이던스) ([#722](https://github.com/NousResearch/hermes-agent/issues/722))
- 샌드박스 컨테이너 config에 전달된 Docker 볼륨 ([#687](https://github.com/NousResearch/hermes-agent/pull/687)) — @manuelschipper

---

## 🧩 Skills 생태계

### Skills 시스템
- Per-platform skill enable/disable ([#743](https://github.com/NousResearch/hermes-agent/pull/743)) — @teyrebaz33
- 도구 사용 가능성에 따른 조건부 skill 활성화 ([#785](https://github.com/NousResearch/hermes-agent/pull/785)) — @teyrebaz33
- Skill 사전 요구 사항 — 만족되지 않는 의존성이 있는 skill 숨김 ([#659](https://github.com/NousResearch/hermes-agent/pull/659)) — @kshitijk4poor
- Optional skill — 출시되지만 기본적으로 활성화 안 됨
- `hermes skills browse` — paginated hub 탐색
- Skills 하위 카테고리 구성
- Platform 조건부 skill 로딩
- Atomic skill 파일 쓰기 ([#551](https://github.com/NousResearch/hermes-agent/pull/551)) — @aydnOktay
- Skills sync 데이터 손실 방지 ([#563](https://github.com/NousResearch/hermes-agent/pull/563)) — @0xbyt4
- CLI 및 gateway용 동적 skill 슬래시 명령

### 새 Skills (선택)
- **ASCII Art** — pyfiglet (571 폰트), cowsay, image-to-ascii ([#209](https://github.com/NousResearch/hermes-agent/pull/209)) — @0xbyt4
- **ASCII Video** — 풀 프로덕션 파이프라인 ([#854](https://github.com/NousResearch/hermes-agent/pull/854)) — @SHL0MS
- **DuckDuckGo Search** — Firecrawl fallback ([#267](https://github.com/NousResearch/hermes-agent/pull/267)) — @gamedevCloudy; DDGS API 확장 ([#598](https://github.com/NousResearch/hermes-agent/pull/598)) — @areu01or00
- **Solana Blockchain** — 지갑 잔액, USD 가격, 토큰 이름 ([#212](https://github.com/NousResearch/hermes-agent/pull/212)) — @gizdusum
- **AgentMail** — Agent 소유 이메일 inbox ([#330](https://github.com/NousResearch/hermes-agent/pull/330)) — @teyrebaz33
- **Polymarket** — 예측 시장 데이터 (read-only) ([#629](https://github.com/NousResearch/hermes-agent/pull/629))
- **OpenClaw 마이그레이션** — 공식 마이그레이션 도구 ([#570](https://github.com/NousResearch/hermes-agent/pull/570)) — @unmodeled-tyler
- **Domain Intelligence** — Passive recon: subdomain, SSL, WHOIS, DNS ([#136](https://github.com/NousResearch/hermes-agent/pull/136)) — @FurkanL0
- **Superpowers** — 소프트웨어 개발 skill ([#137](https://github.com/NousResearch/hermes-agent/pull/137)) — @kaos35
- **Hermes-Atropos** — RL 환경 개발 skill ([#815](https://github.com/NousResearch/hermes-agent/pull/815))
- 추가: arXiv 검색, OCR/문서, Excalidraw 다이어그램, YouTube 텍스트, GIF 검색, Pokémon 플레이어, Minecraft modpack 서버, OpenHue (Philips Hue), Google Workspace, Notion, PowerPoint, Obsidian, find-nearby, 40개+ MLOps skill

---

## 🔒 보안 및 안정성

### 보안 강화
- skill_view의 path traversal 수정 — 임의 파일 읽기 방지 ([#220](https://github.com/NousResearch/hermes-agent/issues/220)) — @Farukest
- sudo 패스워드 piping의 shell injection 방지 ([#65](https://github.com/NousResearch/hermes-agent/pull/65)) — @leonsgithub
- 위험 명령 감지: multiline 우회 수정 ([#233](https://github.com/NousResearch/hermes-agent/pull/233)) — @Farukest; tee/process 대체 패턴 ([#280](https://github.com/NousResearch/hermes-agent/pull/280)) — @dogiladeveloper
- skills_guard의 symlink 경계 검사 수정 ([#386](https://github.com/NousResearch/hermes-agent/pull/386)) — @Farukest
- macOS의 write deny list symlink 우회 수정 ([#61](https://github.com/NousResearch/hermes-agent/pull/61)) — @0xbyt4
- 다중 단어 prompt injection 우회 방지 ([#192](https://github.com/NousResearch/hermes-agent/pull/192)) — @0xbyt4
- Cron prompt injection 스캐너 우회 수정 ([#63](https://github.com/NousResearch/hermes-agent/pull/63)) — @0xbyt4
- 민감 파일에 0600/0700 파일 권한 강제 ([#757](https://github.com/NousResearch/hermes-agent/pull/757))
- .env 파일 권한이 owner-only로 제한 ([#529](https://github.com/NousResearch/hermes-agent/pull/529)) — @Himess
- `--force` 플래그가 위험 verdict override에서 정확히 차단 ([#388](https://github.com/NousResearch/hermes-agent/pull/388)) — @Farukest
- FTS5 쿼리 정화 + DB 연결 누수 수정 ([#565](https://github.com/NousResearch/hermes-agent/pull/565)) — @0xbyt4
- secret redaction 패턴 확장 + 비활성화용 config 토글
- 데이터 누출 방지를 위한 메모리 영구 allowlist ([#600](https://github.com/NousResearch/hermes-agent/pull/600)) — @alireza78a

### Atomic 쓰기 (데이터 손실 방지)
- sessions.json ([#611](https://github.com/NousResearch/hermes-agent/pull/611)) — @alireza78a
- Cron 작업 ([#146](https://github.com/NousResearch/hermes-agent/pull/146)) — @alireza78a
- .env config ([#954](https://github.com/NousResearch/hermes-agent/pull/954))
- 프로세스 체크포인트 ([#298](https://github.com/NousResearch/hermes-agent/pull/298)) — @aydnOktay
- Batch runner ([#297](https://github.com/NousResearch/hermes-agent/pull/297)) — @aydnOktay
- Skill 파일 ([#551](https://github.com/NousResearch/hermes-agent/pull/551)) — @aydnOktay

### 안정성
- systemd/headless 환경용 모든 print()를 OSError에 대해 가드 ([#963](https://github.com/NousResearch/hermes-agent/pull/963))
- run_conversation 시작 시 모든 retry 카운터 reset ([#607](https://github.com/NousResearch/hermes-agent/pull/607)) — @0xbyt4
- approval 콜백 타임아웃에 None 대신 deny 반환 ([#603](https://github.com/NousResearch/hermes-agent/pull/603)) — @0xbyt4
- 코드베이스 전반의 None 메시지 콘텐츠 크래시 수정 ([#277](https://github.com/NousResearch/hermes-agent/pull/277))
- 로컬 LLM 백엔드의 context overrun 크래시 수정 ([#403](https://github.com/NousResearch/hermes-agent/pull/403)) — @ch3ronsa
- 외부 API에 `_flush_sentinel` 누출 방지 ([#227](https://github.com/NousResearch/hermes-agent/pull/227)) — @Farukest
- caller의 conversation_history 변형 방지 ([#229](https://github.com/NousResearch/hermes-agent/pull/229)) — @Farukest
- systemd 재시작 루프 수정 ([#614](https://github.com/NousResearch/hermes-agent/pull/614)) — @voidborne-d
- fd 누수 방지를 위해 파일 핸들 및 socket 닫기 ([#568](https://github.com/NousResearch/hermes-agent/pull/568) — @alireza78a, [#296](https://github.com/NousResearch/hermes-agent/pull/296) — @alireza78a, [#709](https://github.com/NousResearch/hermes-agent/pull/709) — @memosr)
- 클립보드 PNG 변환의 데이터 손실 방지 ([#602](https://github.com/NousResearch/hermes-agent/pull/602)) — @0xbyt4
- 터미널 출력의 shell 노이즈 제거 ([#293](https://github.com/NousResearch/hermes-agent/pull/293)) — @0xbyt4
- prompt, cron, execute_code용 timezone 인지 now() ([#309](https://github.com/NousResearch/hermes-agent/pull/309)) — @areu01or00

### Windows 호환성
- POSIX 전용 프로세스 함수 가드 ([#219](https://github.com/NousResearch/hermes-agent/pull/219)) — @Farukest
- Git Bash 통한 Windows native 지원 + ZIP 기반 업데이트 fallback
- PTY 지원용 pywinpty ([#457](https://github.com/NousResearch/hermes-agent/pull/457)) — @shitcoinsherpa
- 모든 config/data 파일 I/O의 명시적 UTF-8 인코딩 ([#458](https://github.com/NousResearch/hermes-agent/pull/458)) — @shitcoinsherpa
- Windows 호환 path 처리 ([#354](https://github.com/NousResearch/hermes-agent/pull/354), [#390](https://github.com/NousResearch/hermes-agent/pull/390)) — @Farukest
- 드라이브 문자 path용 정규식 기반 검색 출력 파싱 ([#533](https://github.com/NousResearch/hermes-agent/pull/533)) — @Himess
- Windows용 Auth store 파일 lock ([#455](https://github.com/NousResearch/hermes-agent/pull/455)) — @shitcoinsherpa

---

## 🐛 주요 버그 수정

- DeepSeek V3 도구 호출 parser가 silently 다중 라인 JSON 인자 떨어뜨리는 문제 수정 ([#444](https://github.com/NousResearch/hermes-agent/pull/444)) — @PercyDikec
- offset 불일치로 인한 gateway transcript가 턴당 1개 메시지 손실 수정 ([#395](https://github.com/NousResearch/hermes-agent/pull/395)) — @PercyDikec
- /retry 명령이 silently agent 최종 응답 폐기 수정 ([#441](https://github.com/NousResearch/hermes-agent/pull/441)) — @PercyDikec
- think-block 제거 후 max-iterations retry가 빈 문자열 반환 수정 ([#438](https://github.com/NousResearch/hermes-agent/pull/438)) — @PercyDikec
- max-iterations retry가 하드코딩된 max_tokens 사용 수정 ([#436](https://github.com/NousResearch/hermes-agent/pull/436)) — @Farukest
- Codex 상태 dict key 불일치 수정 ([#448](https://github.com/NousResearch/hermes-agent/pull/448)) 및 visibility 필터 ([#446](https://github.com/NousResearch/hermes-agent/pull/446)) — @PercyDikec
- 최종 사용자 응답에서 \<think\> 블록 제거 ([#174](https://github.com/NousResearch/hermes-agent/pull/174)) — @Bartok9
- 모델이 태그를 literal하게 논의할 때 보이는 콘텐츠 제거하는 \<think\> 블록 정규식 수정 ([#786](https://github.com/NousResearch/hermes-agent/issues/786))
- assistant 메시지의 leftover finish_reason로 인한 Mistral 422 에러 수정 ([#253](https://github.com/NousResearch/hermes-agent/pull/253)) — @Sertug17
- 모든 코드 경로에서 OPENROUTER_API_KEY 해석 순서 수정 ([#295](https://github.com/NousResearch/hermes-agent/pull/295)) — @0xbyt4
- OPENAI_BASE_URL API key 우선순위 수정 ([#420](https://github.com/NousResearch/hermes-agent/pull/420)) — @manuelschipper
- Anthropic "prompt is too long" 400 에러가 context length 에러로 감지되지 않는 문제 수정 ([#813](https://github.com/NousResearch/hermes-agent/issues/813))
- SQLite 세션 transcript가 중복 메시지 누적 — 3-4x 토큰 인플레이션 수정 ([#860](https://github.com/NousResearch/hermes-agent/issues/860))
- 첫 설치 시 setup wizard가 API key prompt 스킵 수정 ([#748](https://github.com/NousResearch/hermes-agent/pull/748))
- Nous Portal용 setup wizard가 OpenRouter 모델 리스트 표시 수정 ([#575](https://github.com/NousResearch/hermes-agent/pull/575)) — @PercyDikec
- hermes model을 통한 전환 시 provider 선택이 영속화 안 되는 문제 수정 ([#881](https://github.com/NousResearch/hermes-agent/pull/881))
- macOS의 PATH에 docker가 없을 때 Docker 백엔드 실패 수정 ([#889](https://github.com/NousResearch/hermes-agent/pull/889))
- API endpoint 변경에 대한 ClawHub Skills Hub 어댑터 수정 ([#286](https://github.com/NousResearch/hermes-agent/pull/286)) — @BP602
- API key 있을 때 Honcho 자동 활성화 수정 ([#243](https://github.com/NousResearch/hermes-agent/pull/243)) — @Bartok9
- Python 3.11+의 중복 'skills' subparser 크래시 수정 ([#898](https://github.com/NousResearch/hermes-agent/issues/898))
- 콘텐츠가 섹션 sign 포함할 때 메모리 도구 항목 파싱 수정 ([#162](https://github.com/NousResearch/hermes-agent/pull/162)) — @aydnOktay
- 인터랙티브 prompt 실패 시 piped 설치가 silently abort 수정 ([#72](https://github.com/NousResearch/hermes-agent/pull/72)) — @cutepawss
- 재귀 삭제 감지의 거짓 양성 수정 ([#68](https://github.com/NousResearch/hermes-agent/pull/68)) — @cutepawss
- 코드베이스 전반의 Ruff lint 경고 수정 ([#608](https://github.com/NousResearch/hermes-agent/pull/608)) — @JackTheGit
- Anthropic native base URL fail-fast 수정 ([#173](https://github.com/NousResearch/hermes-agent/pull/173)) — @adavyas
- Node.js 디렉토리 이동 전 ~/.hermes 생성하는 install.sh 수정 ([#53](https://github.com/NousResearch/hermes-agent/pull/53)) — @JoshuaMart
- Ctrl+C의 atexit 정리 중 SystemExit traceback 수정 ([#55](https://github.com/NousResearch/hermes-agent/pull/55)) — @bierlingm
- 누락된 MIT 라이선스 파일 복원 ([#620](https://github.com/NousResearch/hermes-agent/pull/620)) — @stablegenius49

---

## 🧪 테스팅

- agent, gateway, 도구, cron, CLI 전반의 **3,289개 테스트**
- pytest-xdist로 병렬화된 테스트 스위트 ([#802](https://github.com/NousResearch/hermes-agent/pull/802)) — @OutThisLife
- 단위 테스트 batch 1: 8개 코어 모듈 ([#60](https://github.com/NousResearch/hermes-agent/pull/60)) — @0xbyt4
- 단위 테스트 batch 2: 8개 추가 모듈 ([#62](https://github.com/NousResearch/hermes-agent/pull/62)) — @0xbyt4
- 단위 테스트 batch 3: 8개 untested 모듈 ([#191](https://github.com/NousResearch/hermes-agent/pull/191)) — @0xbyt4
- 단위 테스트 batch 4: 5개 보안/로직 critical 모듈 ([#193](https://github.com/NousResearch/hermes-agent/pull/193)) — @0xbyt4
- AIAgent (run_agent.py) 단위 테스트 ([#67](https://github.com/NousResearch/hermes-agent/pull/67)) — @0xbyt4
- Trajectory compressor 테스트 ([#203](https://github.com/NousResearch/hermes-agent/pull/203)) — @0xbyt4
- Clarify 도구 테스트 ([#121](https://github.com/NousResearch/hermes-agent/pull/121)) — @Bartok9
- Telegram 형식 테스트 — italic/bold/code 렌더링용 43개 테스트 ([#204](https://github.com/NousResearch/hermes-agent/pull/204)) — @0xbyt4
- Vision 도구 type hint + 42개 테스트 ([#792](https://github.com/NousResearch/hermes-agent/pull/792))
- Compressor 도구 호출 경계 회귀 테스트 ([#648](https://github.com/NousResearch/hermes-agent/pull/648)) — @intertwine
- 테스트 구조 재구성 ([#34](https://github.com/NousResearch/hermes-agent/pull/34)) — @0xbyt4
- Shell 노이즈 제거 + 36개 테스트 실패 수정 ([#293](https://github.com/NousResearch/hermes-agent/pull/293)) — @0xbyt4

---

## 🔬 RL 및 평가 환경

- WebResearchEnv — 다단계 웹 리서치 RL 환경 ([#434](https://github.com/NousResearch/hermes-agent/pull/434)) — @jackx707
- 데드락 회피용 Modal 샌드박스 동시성 한도 ([#621](https://github.com/NousResearch/hermes-agent/pull/621)) — @voteblake
- Hermes-atropos-environments 번들된 skill ([#815](https://github.com/NousResearch/hermes-agent/pull/815))
- 평가용 로컬 vLLM 인스턴스 지원 — @dmahan93
- YC-Bench 장기 horizon agent 벤치마크 환경
- OpenThoughts-TBLite 평가 환경 및 스크립트

---

## 📚 문서

- 37개+ 페이지의 풀 문서 웹사이트 (Docusaurus)
- Telegram, Discord, Slack, WhatsApp, Signal, Email용 포괄적 플랫폼 setup 가이드
- AGENTS.md — AI 코딩 어시스턴트용 개발 가이드
- CONTRIBUTING.md ([#117](https://github.com/NousResearch/hermes-agent/pull/117)) — @Bartok9
- 슬래시 명령 참조 ([#142](https://github.com/NousResearch/hermes-agent/pull/142)) — @Bartok9
- 포괄적 AGENTS.md 정확도 감사 ([#732](https://github.com/NousResearch/hermes-agent/pull/732))
- Skin/theme 시스템 문서
- MCP 문서 및 예제
- 문서 정확도 감사 — 35개+ 수정
- 문서 오타 수정 ([#825](https://github.com/NousResearch/hermes-agent/pull/825), [#439](https://github.com/NousResearch/hermes-agent/pull/439)) — @JackTheGit
- CLI config 우선순위 및 용어 표준화 ([#166](https://github.com/NousResearch/hermes-agent/pull/166), [#167](https://github.com/NousResearch/hermes-agent/pull/167), [#168](https://github.com/NousResearch/hermes-agent/pull/168)) — @Jr-kenny
- Telegram 토큰 정규식 문서 ([#713](https://github.com/NousResearch/hermes-agent/pull/713)) — @VolodymyrBg

---

## 👥 기여자

이 릴리스를 가능하게 한 63명 기여자에게 감사합니다! 2주 남짓 만에 Hermes Agent 커뮤니티가 모여 비범한 양의 작업을 출시했습니다.

### Core
- **@teknium1** — 43 PR: 프로젝트 리드, 코어 아키텍처, provider router, 세션, skill, CLI, 문서

### Top 커뮤니티 기여자
- **@0xbyt4** — 40 PR: MCP 클라이언트, Home Assistant, 보안 수정 (symlink, prompt injection, cron), 광범위한 테스트 커버리지 (6 batch), ascii-art skill, shell 노이즈 제거, skills sync, Telegram 형식 등 수십 개
- **@Farukest** — 16 PR: 보안 강화 (path traversal, 위험 명령 감지, symlink 경계), Windows 호환 (POSIX 가드, path 처리), WhatsApp 수정, max-iterations retry, gateway 수정
- **@aydnOktay** — 11 PR: Atomic 쓰기 (프로세스 체크포인트, batch runner, skill 파일), Telegram, Discord, 코드 실행, transcription, TTS, skill 전반의 에러 처리 개선
- **@Bartok9** — 9 PR: CONTRIBUTING.md, 슬래시 명령 참조, Discord 채널 토픽, think-block 제거, TTS 수정, Honcho 수정, 세션 카운트 수정, clarify 테스트
- **@PercyDikec** — 7 PR: DeepSeek V3 parser 수정, /retry 응답 폐기, gateway transcript offset, Codex 상태/visibility, max-iterations retry, setup wizard 수정
- **@teyrebaz33** — 5 PR: Skills enable/disable 시스템, 빠른 명령, personality 커스터마이징, 조건부 skill 활성화
- **@alireza78a** — 5 PR: Atomic 쓰기 (cron, 세션), fd 누수 방지, 보안 allowlist, 코드 실행 socket 정리
- **@shitcoinsherpa** — 3 PR: Windows 지원 (pywinpty, UTF-8 인코딩, auth store lock)
- **@Himess** — 3 PR: Cron/HomeAssistant/Daytona 수정, Windows 드라이브 문자 파싱, .env 권한
- **@satelerd** — 2 PR: WhatsApp native 미디어, 다중 사용자 세션 격리
- **@rovle** — 1 PR: Daytona 클라우드 샌드박스 백엔드 (4 commit)
- **@erosika** — 1 PR: Honcho AI-native 메모리 통합
- **@dmahan93** — 1 PR: --fuck-it-ship-it 플래그 + RL 환경 작업
- **@SHL0MS** — 1 PR: ASCII video skill

### 모든 기여자
@0xbyt4, @BP602, @Bartok9, @Farukest, @FurkanL0, @Himess, @Indelwin, @JackTheGit, @JoshuaMart, @Jr-kenny, @OutThisLife, @PercyDikec, @SHL0MS, @Sertug17, @VencentSoliman, @VolodymyrBg, @adavyas, @alireza78a, @areu01or00, @aydnOktay, @batuhankocyigit, @bierlingm, @caentzminger, @cesareth, @ch3ronsa, @christomitov, @cutepawss, @deankerr, @dmahan93, @dogiladeveloper, @dragonkhoi, @erosika, @gamedevCloudy, @gizdusum, @grp06, @intertwine, @jackx707, @jdblackstar, @johnh4098, @kaos35, @kshitijk4poor, @leonsgithub, @luisv-1, @manuelschipper, @mehmetkr-31, @memosr, @PeterFile, @rewbs, @rovle, @rsavitt, @satelerd, @spanishflu-est1918, @stablegenius49, @tars90percent, @tekelala, @teknium1, @teyrebaz33, @tripledoublev, @unmodeled-tyler, @voidborne-d, @voteblake, @ygd58

---

**Full Changelog**: [v0.1.0...v2026.3.12](https://github.com/NousResearch/hermes-agent/compare/v0.1.0...v2026.3.12)
