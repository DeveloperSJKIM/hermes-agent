# Hermes Agent v0.3.0 (v2026.3.17)

**릴리즈 날짜:** 2026년 3월 17일

> 스트리밍, 플러그인, 그리고 프로바이더(provider) 릴리즈 — 통합된 실시간 토큰 전송, 일급 플러그인 아키텍처, Vercel AI Gateway로 재구축된 프로바이더 시스템, 네이티브 Anthropic 프로바이더, 스마트 승인(approval), 라이브 Chrome CDP 브라우저 연결, ACP IDE 연동, Honcho 메모리, 보이스 모드, 영속(persistent) 셸, 그리고 모든 플랫폼에 걸친 50개 이상의 버그 수정.

---

## ✨ 하이라이트

- **통합 스트리밍 인프라** — CLI와 모든 게이트웨이 플랫폼에서 토큰 단위(token-by-token) 실시간 전송. 응답이 한 덩어리(block)로 도착하는 대신 생성되는 즉시 스트리밍됩니다. ([#1538](https://github.com/NousResearch/hermes-agent/pull/1538))

- **일급 플러그인 아키텍처** — `~/.hermes/plugins/`에 Python 파일을 떨어뜨려 Hermes를 커스텀 도구, 명령어, 그리고 훅(hook)으로 확장할 수 있습니다. 포크(fork) 불필요. ([#1544](https://github.com/NousResearch/hermes-agent/pull/1544), [#1555](https://github.com/NousResearch/hermes-agent/pull/1555))

- **네이티브 Anthropic 프로바이더** — Claude Code 자격 증명 자동 발견(auto-discovery), OAuth PKCE 플로우, 그리고 네이티브 prompt caching까지 포함된 직접 Anthropic API 호출. OpenRouter 같은 중간 매개체가 필요 없습니다. ([#1097](https://github.com/NousResearch/hermes-agent/pull/1097))

- **스마트 승인 + /stop 명령어** — 어떤 명령어가 안전한지 학습하고 사용자의 선호를 기억하는 Codex에서 영감을 받은 승인 시스템. `/stop`은 현재 진행 중인 에이전트 실행을 즉시 종료시킵니다. ([#1543](https://github.com/NousResearch/hermes-agent/pull/1543))

- **Honcho 메모리 통합** — 비동기 메모리 쓰기, 설정 가능한 회상(recall) 모드, 세션 타이틀 통합, 그리고 게이트웨이 모드에서의 다중 사용자 격리. @erosika 기여. ([#736](https://github.com/NousResearch/hermes-agent/pull/736))

- **보이스 모드** — CLI에서 push-to-talk, Telegram/Discord에서 음성 노트, Discord 음성 채널 지원, 그리고 faster-whisper를 통한 로컬 Whisper transcription. ([#1299](https://github.com/NousResearch/hermes-agent/pull/1299), [#1185](https://github.com/NousResearch/hermes-agent/pull/1185), [#1429](https://github.com/NousResearch/hermes-agent/pull/1429))

- **동시(Concurrent) 도구 실행** — 독립적인 여러 도구 호출(tool call)이 이제 ThreadPoolExecutor를 통해 병렬로 실행되어, 다중 도구 턴(multi-tool turn)의 지연 시간이 상당히 줄어듭니다. ([#1152](https://github.com/NousResearch/hermes-agent/pull/1152))

- **PII 리덕션(Redaction)** — `privacy.redact_pii`가 활성화되면, 컨텍스트를 LLM 프로바이더에게 보내기 전에 개인 식별 정보가 자동으로 스크럽(scrub)됩니다. ([#1542](https://github.com/NousResearch/hermes-agent/pull/1542))

- **CDP를 통한 `/browser connect`** — Chrome DevTools Protocol을 통해 브라우저 도구를 라이브 Chrome 인스턴스에 연결합니다. 이미 열려 있는 페이지를 디버그하고, 검사하고, 상호작용하세요. ([#1549](https://github.com/NousResearch/hermes-agent/pull/1549))

- **Vercel AI Gateway 프로바이더** — Vercel의 AI Gateway를 통해 Hermes를 라우팅하여 그들의 모델 카탈로그와 인프라에 접근합니다. ([#1628](https://github.com/NousResearch/hermes-agent/pull/1628))

- **중앙화된 프로바이더 라우터** — `call_llm` API, 통합된 `/model` 명령어, 모델 전환 시 프로바이더 자동 감지, 그리고 보조(auxiliary)/위임(delegation) 클라이언트를 위한 직접 엔드포인트 오버라이드(override)로 재구축된 프로바이더 시스템. ([#1003](https://github.com/NousResearch/hermes-agent/pull/1003), [#1506](https://github.com/NousResearch/hermes-agent/pull/1506), [#1375](https://github.com/NousResearch/hermes-agent/pull/1375))

- **ACP 서버 (IDE 연동)** — VS Code, Zed, JetBrains이 이제 풀(full) 슬래시 커맨드 지원과 함께 Hermes를 에이전트 백엔드로 연결할 수 있습니다. ([#1254](https://github.com/NousResearch/hermes-agent/pull/1254), [#1532](https://github.com/NousResearch/hermes-agent/pull/1532))

- **영속 셸 모드** — 로컬 및 SSH 터미널 백엔드가 도구 호출(tool call) 사이에 셸 상태를 유지할 수 있습니다 — cd, 환경 변수, 별칭(alias)이 영속됩니다. @alt-glitch 기여. ([#1067](https://github.com/NousResearch/hermes-agent/pull/1067), [#1483](https://github.com/NousResearch/hermes-agent/pull/1483))

- **Agentic On-Policy Distillation (OPD)** — 에이전트 정책 증류(distillation)를 위한 새로운 RL 학습 환경. Atropos 학습 생태계를 확장. ([#1149](https://github.com/NousResearch/hermes-agent/pull/1149))

---

## 🏗️ 코어 에이전트 & 아키텍처

### 프로바이더 & 모델 지원
- **중앙화된 프로바이더 라우터** — `call_llm` API와 통합된 `/model` 명령어 — 모델과 프로바이더를 매끄럽게 전환 ([#1003](https://github.com/NousResearch/hermes-agent/pull/1003))
- **Vercel AI Gateway** 프로바이더 지원 ([#1628](https://github.com/NousResearch/hermes-agent/pull/1628))
- **프로바이더 자동 감지** — `/model`로 모델 전환 시 ([#1506](https://github.com/NousResearch/hermes-agent/pull/1506))
- **직접 엔드포인트 오버라이드** — 보조(auxiliary) 및 위임(delegation) 클라이언트용 — 비전(vision)/서브에이전트(subagent) 호출을 특정 엔드포인트로 지정 ([#1375](https://github.com/NousResearch/hermes-agent/pull/1375))
- **네이티브 Anthropic 보조 비전** — OpenAI 호환 엔드포인트로 라우팅하는 대신 Claude의 네이티브 vision API 사용 ([#1377](https://github.com/NousResearch/hermes-agent/pull/1377))
- Anthropic OAuth 플로우 개선 — `claude setup-token` 자동 실행, 재인증, PKCE 상태 영속화, 신원(identity) 핑거프린팅 ([#1132](https://github.com/NousResearch/hermes-agent/pull/1132), [#1360](https://github.com/NousResearch/hermes-agent/pull/1360), [#1396](https://github.com/NousResearch/hermes-agent/pull/1396), [#1597](https://github.com/NousResearch/hermes-agent/pull/1597))
- Claude 4.6 모델에서 `budget_tokens` 없이 적응형 사고(adaptive thinking) 수정 — @ASRagab 기여 ([#1128](https://github.com/NousResearch/hermes-agent/pull/1128))
- 어댑터를 통한 Anthropic 캐시 마커 수정 — @brandtcormorant 기여 ([#1216](https://github.com/NousResearch/hermes-agent/pull/1216))
- Anthropic 429/529 에러 재시도 및 사용자에게 세부 내용 노출 — @0xbyt4 기여 ([#1585](https://github.com/NousResearch/hermes-agent/pull/1585))
- Anthropic 어댑터 max_tokens, fallback 크래시, proxy base_url 수정 — @0xbyt4 기여 ([#1121](https://github.com/NousResearch/hermes-agent/pull/1121))
- 다중 병렬 도구 호출을 누락하던 DeepSeek V3 파서 수정 — @mr-emmett-one 기여 ([#1365](https://github.com/NousResearch/hermes-agent/pull/1365), [#1300](https://github.com/NousResearch/hermes-agent/pull/1300))
- 미등록 모델은 거부하는 대신 경고와 함께 수용 ([#1047](https://github.com/NousResearch/hermes-agent/pull/1047), [#1102](https://github.com/NousResearch/hermes-agent/pull/1102))
- 미지원 OpenRouter 모델에 대한 reasoning 파라미터 건너뛰기 ([#1485](https://github.com/NousResearch/hermes-agent/pull/1485))
- MiniMax Anthropic API 호환성 수정 ([#1623](https://github.com/NousResearch/hermes-agent/pull/1623))
- 커스텀 엔드포인트 `/models` 검증 및 `/v1` base URL 제안 ([#1480](https://github.com/NousResearch/hermes-agent/pull/1480))
- `custom_providers` config에서 위임(delegation) 프로바이더 해석 ([#1328](https://github.com/NousResearch/hermes-agent/pull/1328))
- Kimi 모델 추가 및 User-Agent 수정 ([#1039](https://github.com/NousResearch/hermes-agent/pull/1039))
- Mistral 호환성을 위해 `call_id`/`response_item_id` 제거 ([#1058](https://github.com/NousResearch/hermes-agent/pull/1058))

### 에이전트 루프 & 대화
- **Anthropic Context Editing API** 지원 ([#1147](https://github.com/NousResearch/hermes-agent/pull/1147))
- 컨텍스트 압축(compaction) 핸드오프 요약 개선 — 컴프레서가 더 많은 실행 가능한(actionable) 상태를 보존 ([#1273](https://github.com/NousResearch/hermes-agent/pull/1273))
- 런(run) 도중의 컨텍스트 압축 후 session_id 동기화 ([#1160](https://github.com/NousResearch/hermes-agent/pull/1160))
- 더 능동적인 압축을 위해 세션 위생(hygiene) 임계값을 50%로 튜닝 ([#1096](https://github.com/NousResearch/hermes-agent/pull/1096), [#1161](https://github.com/NousResearch/hermes-agent/pull/1161))
- `--pass-session-id` 플래그를 통한 시스템 프롬프트에 세션 ID 포함 ([#1040](https://github.com/NousResearch/hermes-agent/pull/1040))
- 재시도(retry) 간 닫힌 OpenAI 클라이언트 재사용 방지 ([#1391](https://github.com/NousResearch/hermes-agent/pull/1391))
- 채팅 페이로드 sanitize 및 프로바이더 우선순위 ([#1253](https://github.com/NousResearch/hermes-agent/pull/1253))
- Codex와 로컬 백엔드의 dict 형 도구 호출(tool call) 인자 처리 ([#1393](https://github.com/NousResearch/hermes-agent/pull/1393), [#1440](https://github.com/NousResearch/hermes-agent/pull/1440))

### 메모리 & 세션
- **메모리 우선순위 개선** — 사용자 선호와 교정(correction)이 절차적(procedural) 지식보다 높게 가중치됨 ([#1548](https://github.com/NousResearch/hermes-agent/pull/1548))
- 시스템 프롬프트의 메모리 및 세션 회상(recall) 가이던스를 더 빡빡하게 ([#1329](https://github.com/NousResearch/hermes-agent/pull/1329))
- `/insights`를 위해 CLI 토큰 카운트를 세션 DB에 영속화 ([#1498](https://github.com/NousResearch/hermes-agent/pull/1498))
- Honcho 회상(recall)을 캐싱된 시스템 prefix에서 제외 ([#1201](https://github.com/NousResearch/hermes-agent/pull/1201))
- `seed_ai_identity`가 `session.add_messages()`를 사용하도록 교정 ([#1475](https://github.com/NousResearch/hermes-agent/pull/1475))
- 다중 사용자 게이트웨이를 위한 Honcho 세션 라우팅 격리 ([#1500](https://github.com/NousResearch/hermes-agent/pull/1500))

---

## 📱 메시징 플랫폼 (게이트웨이)

### 게이트웨이 코어
- **시스템 게이트웨이 서비스 모드** — 사용자 레벨이 아닌 시스템 레벨 systemd 서비스로 실행 ([#1371](https://github.com/NousResearch/hermes-agent/pull/1371))
- **게이트웨이 설치 스코프 프롬프트** — 셋업(setup) 중 user vs system 스코프 선택 ([#1374](https://github.com/NousResearch/hermes-agent/pull/1374))
- **Reasoning 핫 리로드(hot reload)** — 게이트웨이 재시작 없이 reasoning 설정 변경 ([#1275](https://github.com/NousResearch/hermes-agent/pull/1275))
- 그룹 세션 기본을 사용자별 격리로 — 그룹 채팅에서 사용자 간 공유 상태 더 이상 없음 ([#1495](https://github.com/NousResearch/hermes-agent/pull/1495), [#1417](https://github.com/NousResearch/hermes-agent/pull/1417))
- 게이트웨이 재시작 복구 강화 ([#1310](https://github.com/NousResearch/hermes-agent/pull/1310))
- 셧다운 중 활성 런(run) 취소 ([#1427](https://github.com/NousResearch/hermes-agent/pull/1427))
- NixOS 및 비표준 시스템을 위한 SSL 인증서 자동 감지 ([#1494](https://github.com/NousResearch/hermes-agent/pull/1494))
- 헤드리스 서버에서 `systemctl --user`를 위한 D-Bus 세션 버스 자동 감지 ([#1601](https://github.com/NousResearch/hermes-agent/pull/1601))
- 헤드리스 서버에서 게이트웨이 설치 중 systemd linger 자동 활성화 ([#1334](https://github.com/NousResearch/hermes-agent/pull/1334))
- `hermes`가 PATH에 없을 때 모듈 진입점(entrypoint)으로 폴백 ([#1355](https://github.com/NousResearch/hermes-agent/pull/1355))
- `hermes update` 후 macOS launchd에서 이중 게이트웨이 수정 ([#1567](https://github.com/NousResearch/hermes-agent/pull/1567))
- systemd 유닛에서 재귀적 ExecStop 제거 ([#1530](https://github.com/NousResearch/hermes-agent/pull/1530))
- 게이트웨이 모드에서 로깅 핸들러 누적 방지 ([#1251](https://github.com/NousResearch/hermes-agent/pull/1251))
- 재시도 가능한 시작 실패에 대해 재시작 — @jplew 기여 ([#1517](https://github.com/NousResearch/hermes-agent/pull/1517))
- 에이전트 런(run) 후 게이트웨이 세션에 모델 백필(backfill) ([#1306](https://github.com/NousResearch/hermes-agent/pull/1306))
- PID 기반 게이트웨이 kill 및 지연된(deferred) config 쓰기 ([#1499](https://github.com/NousResearch/hermes-agent/pull/1499))

### Telegram
- 사진 폭주(burst)로부터의 자가 인터럽트(self-interruption) 방지를 위한 미디어 그룹 버퍼링 ([#1341](https://github.com/NousResearch/hermes-agent/pull/1341), [#1422](https://github.com/NousResearch/hermes-agent/pull/1422))
- 연결 및 전송 중 일시적 TLS 실패에 대한 재시도 ([#1535](https://github.com/NousResearch/hermes-agent/pull/1535))
- 폴링(polling) 충돌 처리 강화 ([#1339](https://github.com/NousResearch/hermes-agent/pull/1339))
- MarkdownV2에서 청크 인디케이터(chunk indicator)와 인라인 코드 이스케이프 ([#1478](https://github.com/NousResearch/hermes-agent/pull/1478), [#1626](https://github.com/NousResearch/hermes-agent/pull/1626))
- 연결 해제(disconnect) 전 updater/app 상태 확인 ([#1389](https://github.com/NousResearch/hermes-agent/pull/1389))

### Discord
- `auto_thread` config와 미디어 메타데이터 수정을 포함한 `/thread` 명령어 ([#1178](https://github.com/NousResearch/hermes-agent/pull/1178))
- @멘션 시 자동 스레드, 봇 스레드에서는 멘션 텍스트 건너뛰기 ([#1438](https://github.com/NousResearch/hermes-agent/pull/1438))
- 시스템 메시지에 대한 회신 참조(reply reference) 없이 재시도 ([#1385](https://github.com/NousResearch/hermes-agent/pull/1385))
- 네이티브 문서 및 비디오 첨부 지원 보존 ([#1392](https://github.com/NousResearch/hermes-agent/pull/1392))
- 옵셔널 import 크래시 회피를 위해 discord 어댑터 어노테이션(annotation) 지연 ([#1314](https://github.com/NousResearch/hermes-agent/pull/1314))

### Slack
- 스레드 처리 정비(overhaul) — 진행 메시지, 응답, 그리고 세션 격리가 모두 스레드를 존중함 ([#1103](https://github.com/NousResearch/hermes-agent/pull/1103))
- 포맷팅, 리액션, 사용자 해석(resolution), 그리고 명령어 개선 ([#1106](https://github.com/NousResearch/hermes-agent/pull/1106))
- MAX_MESSAGE_LENGTH 3900 → 39000 수정 ([#1117](https://github.com/NousResearch/hermes-agent/pull/1117))
- 파일 업로드 폴백이 스레드 컨텍스트 보존 — @0xbyt4 기여 ([#1122](https://github.com/NousResearch/hermes-agent/pull/1122))
- 셋업 가이던스 개선 ([#1387](https://github.com/NousResearch/hermes-agent/pull/1387))

### Email
- IMAP UID 추적 및 SMTP TLS 검증 수정 ([#1305](https://github.com/NousResearch/hermes-agent/pull/1305))
- config.yaml을 통한 `skip_attachments` 옵션 추가 ([#1536](https://github.com/NousResearch/hermes-agent/pull/1536))

### Home Assistant
- 이벤트 필터링 기본값 닫힘 ([#1169](https://github.com/NousResearch/hermes-agent/pull/1169))

---

## 🖥️ CLI & 사용자 경험

### 인터랙티브 CLI
- **영속 CLI 상태 바(status bar)** — 항상 보이는 모델, 프로바이더, 그리고 토큰 카운트 ([#1522](https://github.com/NousResearch/hermes-agent/pull/1522))
- 입력 프롬프트에서 **파일 경로 자동 완성** ([#1545](https://github.com/NousResearch/hermes-agent/pull/1545))
- **`/plan` 명령어** — spec으로부터 구현 계획 생성 ([#1372](https://github.com/NousResearch/hermes-agent/pull/1372), [#1381](https://github.com/NousResearch/hermes-agent/pull/1381))
- **대규모 `/rollback` 개선** — 더 풍부한 체크포인트 이력, 더 명확한 UX ([#1505](https://github.com/NousResearch/hermes-agent/pull/1505))
- **CLI 스킬 사전 로드(preload)** — 첫 프롬프트 전에 스킬 준비 완료 ([#1359](https://github.com/NousResearch/hermes-agent/pull/1359))
- **중앙화된 슬래시 명령어 레지스트리** — 모든 명령어를 한 번 정의하고 어디서나 소비 ([#1603](https://github.com/NousResearch/hermes-agent/pull/1603))
- `/background`의 별칭(alias) `/bg` ([#1590](https://github.com/NousResearch/hermes-agent/pull/1590))
- 슬래시 명령어 프리픽스(prefix) 매칭 — `/mod`이 `/model`로 해석됨 ([#1320](https://github.com/NousResearch/hermes-agent/pull/1320))
- `/new`, `/reset`, `/clear`이 이제 진정으로 새로운(genuinely fresh) 세션을 시작 ([#1237](https://github.com/NousResearch/hermes-agent/pull/1237))
- 세션 액션을 위한 세션 ID 프리픽스 수용 ([#1425](https://github.com/NousResearch/hermes-agent/pull/1425))
- TUI 프롬프트와 액센트 출력이 이제 활성 스킨(active skin)을 존중 ([#1282](https://github.com/NousResearch/hermes-agent/pull/1282))
- 레지스트리에서 도구 이모지 메타데이터 중앙화 + 스킨 통합 ([#1484](https://github.com/NousResearch/hermes-agent/pull/1484))
- "전체 명령어 보기" 옵션을 위험한 명령어 승인에 추가 — 커뮤니티 디자인을 기반으로 @teknium1 기여 ([#887](https://github.com/NousResearch/hermes-agent/pull/887))
- 비차단(non-blocking) 시작 시 업데이트 체크와 배너 중복 제거 ([#1386](https://github.com/NousResearch/hermes-agent/pull/1386))
- `/reasoning` 명령어 출력 순서 및 인라인 thinking 추출 수정 ([#1031](https://github.com/NousResearch/hermes-agent/pull/1031))
- Verbose 모드는 잘리지 않은(untruncated) 전체 출력 표시 ([#1472](https://github.com/NousResearch/hermes-agent/pull/1472))
- 라이브 상태와 토큰을 보고하도록 `/status` 수정 ([#1476](https://github.com/NousResearch/hermes-agent/pull/1476))
- 기본 글로벌 SOUL.md 시드(seed) ([#1311](https://github.com/NousResearch/hermes-agent/pull/1311))

### 셋업 & 구성
- 첫 셋업 동안 **OpenClaw 마이그레이션** — @kshitijk4poor 기여 ([#981](https://github.com/NousResearch/hermes-agent/pull/981))
- `hermes claw migrate` 명령어 + 마이그레이션 문서 ([#1059](https://github.com/NousResearch/hermes-agent/pull/1059))
- 사용자가 선택한 프로바이더를 존중하는 스마트 vision 셋업 ([#1323](https://github.com/NousResearch/hermes-agent/pull/1323))
- 헤드리스(headless) 셋업 플로우를 엔드 투 엔드로 처리 ([#1274](https://github.com/NousResearch/hermes-agent/pull/1274))
- setup.py에서 `simple_term_menu`보다 curses 선호 ([#1487](https://github.com/NousResearch/hermes-agent/pull/1487))
- `/status`에서 효과적인(effective) 모델과 프로바이더 표시 ([#1284](https://github.com/NousResearch/hermes-agent/pull/1284))
- Config set 예시는 placeholder 문법 사용 ([#1322](https://github.com/NousResearch/hermes-agent/pull/1322))
- 오래된(stale) 셸 오버라이드보다 .env를 다시 로드 ([#1434](https://github.com/NousResearch/hermes-agent/pull/1434))
- is_coding_plan NameError 크래시 수정 — @0xbyt4 기여 ([#1123](https://github.com/NousResearch/hermes-agent/pull/1123))
- setuptools config에 누락된 패키지 추가 — @alt-glitch 기여 ([#912](https://github.com/NousResearch/hermes-agent/pull/912))
- 인스톨러: 매 프롬프트마다 sudo가 왜 필요한지 명확화 ([#1602](https://github.com/NousResearch/hermes-agent/pull/1602))

---

## 🔧 도구 시스템

### 터미널 & 실행
- 로컬 및 SSH 백엔드를 위한 **영속 셸 모드** — 도구 호출 간 셸 상태 유지 — @alt-glitch 기여 ([#1067](https://github.com/NousResearch/hermes-agent/pull/1067), [#1483](https://github.com/NousResearch/hermes-agent/pull/1483))
- **Tirith 사전 실행(pre-exec) 명령어 스캐닝** — 실행 전 명령어를 분석하는 보안 레이어 ([#1256](https://github.com/NousResearch/hermes-agent/pull/1256))
- 모든 서브프로세스 환경에서 Hermes 프로바이더 환경 변수 제거 ([#1157](https://github.com/NousResearch/hermes-agent/pull/1157), [#1172](https://github.com/NousResearch/hermes-agent/pull/1172), [#1399](https://github.com/NousResearch/hermes-agent/pull/1399), [#1419](https://github.com/NousResearch/hermes-agent/pull/1419)) — 초기 수정 @eren-karakus0 기여
- SSH preflight 체크 ([#1486](https://github.com/NousResearch/hermes-agent/pull/1486))
- Docker 백엔드: cwd 워크스페이스 마운트를 명시적 opt-in으로 ([#1534](https://github.com/NousResearch/hermes-agent/pull/1534))
- execute_code 샌드박스의 PYTHONPATH에 프로젝트 루트 추가 ([#1383](https://github.com/NousResearch/hermes-agent/pull/1383))
- 게이트웨이 플랫폼에서 execute_code 진행 스팸 제거 ([#1098](https://github.com/NousResearch/hermes-agent/pull/1098))
- 더 명확한 docker 백엔드 preflight 에러 ([#1276](https://github.com/NousResearch/hermes-agent/pull/1276))

### 브라우저
- **`/browser connect`** — CDP를 통해 브라우저 도구를 라이브 Chrome 인스턴스에 연결 ([#1549](https://github.com/NousResearch/hermes-agent/pull/1549))
- 브라우저 정리, 로컬 브라우저 PATH 셋업, 그리고 스크린샷 복구 개선 ([#1333](https://github.com/NousResearch/hermes-agent/pull/1333))

### MCP
- 유틸리티 정책을 가진 **선택적 도구 로딩** — 어떤 MCP 도구가 사용 가능한지 필터링 ([#1302](https://github.com/NousResearch/hermes-agent/pull/1302))
- 재시작 없이 `mcp_servers` config가 변경되면 MCP 도구 자동 리로드 ([#1474](https://github.com/NousResearch/hermes-agent/pull/1474))
- npx stdio 연결 실패 해결 ([#1291](https://github.com/NousResearch/hermes-agent/pull/1291))
- 플랫폼 도구 config 저장 시 MCP 툴셋 보존 ([#1421](https://github.com/NousResearch/hermes-agent/pull/1421))

### Vision
- Vision 백엔드 게이팅(gating) 통합 ([#1367](https://github.com/NousResearch/hermes-agent/pull/1367))
- 일반적인 메시지 대신 실제 에러 사유 표면화 ([#1338](https://github.com/NousResearch/hermes-agent/pull/1338))
- Claude 이미지 처리가 엔드 투 엔드로 동작하도록 ([#1408](https://github.com/NousResearch/hermes-agent/pull/1408))

### Cron
- **cron 관리를 한 도구로 압축** — 단일 `cronjob` 도구가 여러 명령어를 대체 ([#1343](https://github.com/NousResearch/hermes-agent/pull/1343))
- 자동 전달 대상에 대한 중복 cron 전송 억제 ([#1357](https://github.com/NousResearch/hermes-agent/pull/1357))
- cron 세션을 SQLite에 영속화 ([#1255](https://github.com/NousResearch/hermes-agent/pull/1255))
- Job별 런타임 오버라이드 (provider, model, base_url) ([#1398](https://github.com/NousResearch/hermes-agent/pull/1398))
- 크래시 시 데이터 손실 방지를 위해 `save_job_output`에 atomic write ([#1173](https://github.com/NousResearch/hermes-agent/pull/1173))
- `deliver=origin`을 위한 스레드 컨텍스트 보존 ([#1437](https://github.com/NousResearch/hermes-agent/pull/1437))

### 패치 도구
- V4A 패치 적용 시 파이프 문자(pipe char) 손상 회피 ([#1286](https://github.com/NousResearch/hermes-agent/pull/1286))
- 관대한(permissive) `block_anchor` 임계값 및 unicode 정규화 ([#1539](https://github.com/NousResearch/hermes-agent/pull/1539))

### 위임(Delegation)
- 서브에이전트 결과에 관측성(observability) 메타데이터 추가 (model, tokens, duration, tool trace) ([#1175](https://github.com/NousResearch/hermes-agent/pull/1175))

---

## 🧩 스킬 생태계

### 스킬 시스템
- ClawHub와 함께 허브 소스로 **skills.sh 통합** ([#1303](https://github.com/NousResearch/hermes-agent/pull/1303))
- 로드 시 안전한 스킬 환경 셋업 ([#1153](https://github.com/NousResearch/hermes-agent/pull/1153))
- 위험(dangerous) 판정에 대한 정책 테이블 존중 ([#1330](https://github.com/NousResearch/hermes-agent/pull/1330))
- ClawHub 스킬 검색 정확 매칭 강화 ([#1400](https://github.com/NousResearch/hermes-agent/pull/1400))
- ClawHub 스킬 설치 수정 — `/download` ZIP 엔드포인트 사용 ([#1060](https://github.com/NousResearch/hermes-agent/pull/1060))
- 로컬 스킬을 builtin으로 잘못 라벨링하는 것 회피 — @arceus77-7 기여 ([#862](https://github.com/NousResearch/hermes-agent/pull/862))

### 새로운 스킬
- **Linear** 프로젝트 관리 ([#1230](https://github.com/NousResearch/hermes-agent/pull/1230))
- x-cli를 통한 **X/Twitter** ([#1285](https://github.com/NousResearch/hermes-agent/pull/1285))
- **Telephony** — Twilio, SMS, 그리고 AI 콜(call) ([#1289](https://github.com/NousResearch/hermes-agent/pull/1289))
- **1Password** — @arceus77-7 기여 ([#883](https://github.com/NousResearch/hermes-agent/pull/883), [#1179](https://github.com/NousResearch/hermes-agent/pull/1179))
- **NeuroSkill BCI** 통합 ([#1135](https://github.com/NousResearch/hermes-agent/pull/1135))
- 3D 모델링을 위한 **Blender MCP** ([#1531](https://github.com/NousResearch/hermes-agent/pull/1531))
- **OSS 보안 포렌식(Forensics)** ([#1482](https://github.com/NousResearch/hermes-agent/pull/1482))
- **Parallel CLI** 리서치 스킬 ([#1301](https://github.com/NousResearch/hermes-agent/pull/1301))
- **OpenCode** CLI 스킬 ([#1174](https://github.com/NousResearch/hermes-agent/pull/1174))
- **ASCII Video** 스킬 리팩토링 — @SHL0MS 기여 ([#1213](https://github.com/NousResearch/hermes-agent/pull/1213), [#1598](https://github.com/NousResearch/hermes-agent/pull/1598))

---

## 🎙️ 보이스 모드

- 보이스 모드 기반 — push-to-talk CLI, Telegram/Discord 음성 노트 ([#1299](https://github.com/NousResearch/hermes-agent/pull/1299))
- faster-whisper를 통한 무료 로컬 Whisper transcription ([#1185](https://github.com/NousResearch/hermes-agent/pull/1185))
- Discord 음성 채널 안정성 수정 ([#1429](https://github.com/NousResearch/hermes-agent/pull/1429))
- 게이트웨이 음성 노트를 위한 로컬 STT 폴백 복원 ([#1490](https://github.com/NousResearch/hermes-agent/pull/1490))
- 게이트웨이 transcription 전반에서 `stt.enabled: false` 존중 ([#1394](https://github.com/NousResearch/hermes-agent/pull/1394))
- Telegram 음성 노트의 잘못된 무능력(incapability) 메시지 수정 (Issue [#1033](https://github.com/NousResearch/hermes-agent/issues/1033))

---

## 🔌 ACP (IDE 연동)

- ACP 서버 구현 복원 ([#1254](https://github.com/NousResearch/hermes-agent/pull/1254))
- ACP 어댑터에서 슬래시 명령어 지원 ([#1532](https://github.com/NousResearch/hermes-agent/pull/1532))

---

## 🧪 RL 학습

- **Agentic On-Policy Distillation (OPD)** 환경 — 에이전트 정책 증류를 위한 새로운 RL 학습 환경 ([#1149](https://github.com/NousResearch/hermes-agent/pull/1149))
- tinker-atropos RL 학습을 완전히 옵셔널로 ([#1062](https://github.com/NousResearch/hermes-agent/pull/1062))

---

## 🔒 보안 & 신뢰성

### 보안 강화
- **Tirith 사전 실행 명령어 스캐닝** — 실행 전 터미널 명령어의 정적 분석 ([#1256](https://github.com/NousResearch/hermes-agent/pull/1256))
- `privacy.redact_pii`가 활성화될 때 **PII 리덕션** ([#1542](https://github.com/NousResearch/hermes-agent/pull/1542))
- 모든 서브프로세스 환경에서 Hermes provider/gateway/tool 환경 변수 제거 ([#1157](https://github.com/NousResearch/hermes-agent/pull/1157), [#1172](https://github.com/NousResearch/hermes-agent/pull/1172), [#1399](https://github.com/NousResearch/hermes-agent/pull/1399), [#1419](https://github.com/NousResearch/hermes-agent/pull/1419))
- Docker cwd 워크스페이스 마운트가 이제 명시적 opt-in — 호스트 디렉토리를 자동 마운트하지 않음 ([#1534](https://github.com/NousResearch/hermes-agent/pull/1534))
- fork bomb 정규식 패턴에서 괄호와 중괄호 이스케이프 ([#1397](https://github.com/NousResearch/hermes-agent/pull/1397))
- `.worktreeinclude` 경로 봉쇄(containment) 강화 ([#1388](https://github.com/NousResearch/hermes-agent/pull/1388))
- 승인 충돌 방지를 위해 description을 `pattern_key`로 사용 ([#1395](https://github.com/NousResearch/hermes-agent/pull/1395))

### 신뢰성
- 초기화 시 stdio 쓰기 가드 ([#1271](https://github.com/NousResearch/hermes-agent/pull/1271))
- 세션 로그 쓰기가 공유 atomic JSON 헬퍼 재사용 ([#1280](https://github.com/NousResearch/hermes-agent/pull/1280))
- 인터럽트(interrupt) 시 atomic temp 정리 보호 ([#1401](https://github.com/NousResearch/hermes-agent/pull/1401))

---

## 🐛 주목할 만한 버그 수정

- **`/status`가 항상 0 토큰 표시** — 이제 라이브 상태 보고 (Issue [#1465](https://github.com/NousResearch/hermes-agent/issues/1465), [#1476](https://github.com/NousResearch/hermes-agent/pull/1476))
- **커스텀 모델 엔드포인트 동작하지 않음** — config 저장된 엔드포인트 해석 복원 (Issue [#1460](https://github.com/NousResearch/hermes-agent/issues/1460), [#1373](https://github.com/NousResearch/hermes-agent/pull/1373))
- **재시작까지 MCP 도구가 보이지 않음** — config 변경 시 자동 리로드 (Issue [#1036](https://github.com/NousResearch/hermes-agent/issues/1036), [#1474](https://github.com/NousResearch/hermes-agent/pull/1474))
- **`hermes tools`가 MCP 도구를 제거** — 저장 시 MCP 툴셋 보존 (Issue [#1247](https://github.com/NousResearch/hermes-agent/issues/1247), [#1421](https://github.com/NousResearch/hermes-agent/pull/1421))
- **터미널 서브프로세스가 `OPENAI_BASE_URL` 상속**으로 외부 도구 깨짐 (Issue [#1002](https://github.com/NousResearch/hermes-agent/issues/1002), [#1399](https://github.com/NousResearch/hermes-agent/pull/1399))
- **게이트웨이 재시작 시 백그라운드 프로세스 손실** — 복구 개선 (Issue [#1144](https://github.com/NousResearch/hermes-agent/issues/1144))
- **Cron job이 상태를 영속화하지 않음** — 이제 SQLite에 저장됨 (Issue [#1416](https://github.com/NousResearch/hermes-agent/issues/1416), [#1255](https://github.com/NousResearch/hermes-agent/pull/1255))
- **Cronjob `deliver: origin`이 스레드 컨텍스트를 보존하지 않음** (Issue [#1219](https://github.com/NousResearch/hermes-agent/issues/1219), [#1437](https://github.com/NousResearch/hermes-agent/pull/1437))
- **게이트웨이 systemd 서비스가 자동 재시작 실패** — 브라우저 프로세스가 고아(orphan)가 될 때 (Issue [#1617](https://github.com/NousResearch/hermes-agent/issues/1617))
- **`/background` 완료 보고가 Telegram에서 잘림** (Issue [#1443](https://github.com/NousResearch/hermes-agent/issues/1443))
- **모델 전환이 적용되지 않음** (Issue [#1244](https://github.com/NousResearch/hermes-agent/issues/1244), [#1183](https://github.com/NousResearch/hermes-agent/pull/1183))
- **`hermes doctor`가 cronjob을 사용 불가로 보고** (Issue [#878](https://github.com/NousResearch/hermes-agent/issues/878), [#1180](https://github.com/NousResearch/hermes-agent/pull/1180))
- **모바일에서 WhatsApp 브릿지 메시지가 수신되지 않음** (Issue [#1142](https://github.com/NousResearch/hermes-agent/issues/1142))
- **헤드리스 SSH에서 셋업 마법사가 hang** (Issue [#905](https://github.com/NousResearch/hermes-agent/issues/905), [#1274](https://github.com/NousResearch/hermes-agent/pull/1274))
- **로그 핸들러 누적**으로 게이트웨이 성능 저하 (Issue [#990](https://github.com/NousResearch/hermes-agent/issues/990), [#1251](https://github.com/NousResearch/hermes-agent/pull/1251))
- **DB에서 게이트웨이 NULL 모델** (Issue [#987](https://github.com/NousResearch/hermes-agent/issues/987), [#1306](https://github.com/NousResearch/hermes-agent/pull/1306))
- **엄격한(strict) 엔드포인트가 재생된(replayed) tool_calls 거부** (Issue [#893](https://github.com/NousResearch/hermes-agent/issues/893))
- **남은 하드코딩 `~/.hermes` 경로** — 모두 이제 `HERMES_HOME` 존중 (Issue [#892](https://github.com/NousResearch/hermes-agent/issues/892), [#1233](https://github.com/NousResearch/hermes-agent/pull/1233))
- **위임(Delegate) 도구가 커스텀 인퍼런스(inference) 프로바이더와 동작하지 않음** (Issue [#1011](https://github.com/NousResearch/hermes-agent/issues/1011), [#1328](https://github.com/NousResearch/hermes-agent/pull/1328))
- **Skills Guard가 공식 스킬을 차단** (Issue [#1006](https://github.com/NousResearch/hermes-agent/issues/1006), [#1330](https://github.com/NousResearch/hermes-agent/pull/1330))
- **셋업이 모델 선택 전에 프로바이더 작성** (Issue [#1182](https://github.com/NousResearch/hermes-agent/issues/1182))
- **`GatewayConfig.get()` AttributeError**로 모든 메시지 처리 크래시 (Issue [#1158](https://github.com/NousResearch/hermes-agent/issues/1158), [#1287](https://github.com/NousResearch/hermes-agent/pull/1287))
- **`/update`가 "command not found"로 하드 실패** (Issue [#1049](https://github.com/NousResearch/hermes-agent/issues/1049))
- **이미지 분석이 조용히 실패** (Issue [#1034](https://github.com/NousResearch/hermes-agent/issues/1034), [#1338](https://github.com/NousResearch/hermes-agent/pull/1338))
- **`'dict'` 객체에 `'strip'` 속성 없음으로부터 API `BadRequestError`** (Issue [#1071](https://github.com/NousResearch/hermes-agent/issues/1071))
- **슬래시 명령어가 정확한 전체 이름을 요구** — 이제 prefix 매칭 사용 (Issue [#928](https://github.com/NousResearch/hermes-agent/issues/928), [#1320](https://github.com/NousResearch/hermes-agent/pull/1320))
- **헤드리스에서 터미널 닫혔을 때 게이트웨이가 응답 중단** (Issue [#1005](https://github.com/NousResearch/hermes-agent/issues/1005))

---

## 🧪 테스팅

- 비어있는 캐시된 Anthropic 도구 호출 턴 커버 ([#1222](https://github.com/NousResearch/hermes-agent/pull/1222))
- 파서 및 quick-command 커버리지의 오래된 CI 가정 수정 ([#1236](https://github.com/NousResearch/hermes-agent/pull/1236))
- 암묵적 이벤트 루프 없이 게이트웨이 async 테스트 수정 ([#1278](https://github.com/NousResearch/hermes-agent/pull/1278))
- 게이트웨이 async 테스트를 xdist-safe하게 ([#1281](https://github.com/NousResearch/hermes-agent/pull/1281))
- cron의 시간대 횡단(cross-timezone) 순진(naive) 타임스탬프 회귀 ([#1319](https://github.com/NousResearch/hermes-agent/pull/1319))
- 로컬 환경에서 codex 프로바이더 테스트 격리 ([#1335](https://github.com/NousResearch/hermes-agent/pull/1335))
- 재시도 교체(replacement) 의미론(semantics) 잠금 ([#1379](https://github.com/NousResearch/hermes-agent/pull/1379))
- 세션 검색 도구의 에러 로깅 개선 — @aydnOktay 기여 ([#1533](https://github.com/NousResearch/hermes-agent/pull/1533))

---

## 📚 문서

- 종합적인 SOUL.md 가이드 ([#1315](https://github.com/NousResearch/hermes-agent/pull/1315))
- 보이스 모드 문서 ([#1316](https://github.com/NousResearch/hermes-agent/pull/1316), [#1362](https://github.com/NousResearch/hermes-agent/pull/1362))
- 프로바이더 기여 가이드 ([#1361](https://github.com/NousResearch/hermes-agent/pull/1361))
- ACP 및 내부 시스템 구현 가이드 ([#1259](https://github.com/NousResearch/hermes-agent/pull/1259))
- CLI, 도구, 스킬, 그리고 스킨에 걸친 Docusaurus 커버리지 확장 ([#1232](https://github.com/NousResearch/hermes-agent/pull/1232))
- 터미널 백엔드 및 Windows 트러블슈팅 ([#1297](https://github.com/NousResearch/hermes-agent/pull/1297))
- 스킬 허브 레퍼런스 섹션 ([#1317](https://github.com/NousResearch/hermes-agent/pull/1317))
- 체크포인트, /rollback, 그리고 git worktree 가이드 ([#1493](https://github.com/NousResearch/hermes-agent/pull/1493), [#1524](https://github.com/NousResearch/hermes-agent/pull/1524))
- CLI 상태 바 및 /usage 레퍼런스 ([#1523](https://github.com/NousResearch/hermes-agent/pull/1523))
- 폴백 프로바이더 + /background 명령어 문서 ([#1430](https://github.com/NousResearch/hermes-agent/pull/1430))
- 게이트웨이 서비스 스코프 문서 ([#1378](https://github.com/NousResearch/hermes-agent/pull/1378))
- Slack 스레드 회신 동작 문서 ([#1407](https://github.com/NousResearch/hermes-agent/pull/1407))
- Nous 블루 팔레트로 랜딩 페이지 재디자인 — @austinpickett 기여 ([#974](https://github.com/NousResearch/hermes-agent/pull/974))
- 여러 문서 오타 수정 — @JackTheGit 기여 ([#953](https://github.com/NousResearch/hermes-agent/pull/953))
- 웹사이트 다이어그램 안정화 ([#1405](https://github.com/NousResearch/hermes-agent/pull/1405))
- README의 CLI vs 메시징 빠른 레퍼런스 ([#1491](https://github.com/NousResearch/hermes-agent/pull/1491))
- Docusaurus에 검색 추가 ([#1053](https://github.com/NousResearch/hermes-agent/pull/1053))
- Home Assistant 통합 문서 ([#1170](https://github.com/NousResearch/hermes-agent/pull/1170))

---

## 👥 기여자

### 코어
- **@teknium1** — 코드베이스의 모든 영역에 걸친 220개 이상의 PR

### 주요 커뮤니티 기여자

- **@0xbyt4** (4 PRs) — Anthropic 어댑터 수정 (max_tokens, fallback 크래시, 429/529 재시도), Slack 파일 업로드 스레드 컨텍스트, 셋업 NameError 수정
- **@erosika** (1 PR) — Honcho 메모리 통합: async 쓰기, 메모리 모드, 세션 타이틀 통합
- **@SHL0MS** (2 PRs) — ASCII video 스킬 디자인 패턴과 리팩토링
- **@alt-glitch** (2 PRs) — 로컬/SSH 백엔드를 위한 영속 셸 모드, setuptools 패키징 수정
- **@arceus77-7** (2 PRs) — 1Password 스킬, 스킬 목록 잘못 라벨링 수정
- **@kshitijk4poor** (1 PR) — 셋업 마법사 동안 OpenClaw 마이그레이션
- **@ASRagab** (1 PR) — Claude 4.6 모델을 위한 적응형 사고 수정
- **@eren-karakus0** (1 PR) — 서브프로세스 환경에서 Hermes 프로바이더 환경 변수 제거
- **@mr-emmett-one** (1 PR) — DeepSeek V3 파서 다중 도구 호출 지원 수정
- **@jplew** (1 PR) — 재시도 가능한 시작 실패에 대한 게이트웨이 재시작
- **@brandtcormorant** (1 PR) — 빈 텍스트 블록을 위한 Anthropic 캐시 컨트롤 수정
- **@aydnOktay** (1 PR) — 세션 검색 도구의 에러 로깅 개선
- **@austinpickett** (1 PR) — Nous 블루 팔레트로 랜딩 페이지 재디자인
- **@JackTheGit** (1 PR) — 문서 오타 수정

### 모든 기여자

@0xbyt4, @alt-glitch, @arceus77-7, @ASRagab, @austinpickett, @aydnOktay, @brandtcormorant, @eren-karakus0, @erosika, @JackTheGit, @jplew, @kshitijk4poor, @mr-emmett-one, @SHL0MS, @teknium1

---

**전체 변경 이력**: [v2026.3.12...v2026.3.17](https://github.com/NousResearch/hermes-agent/compare/v2026.3.12...v2026.3.17)
