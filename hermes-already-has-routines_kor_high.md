# Hermes Agent에는 이미 3월부터 "Routines"가 있었다

Anthropic이 방금 [Claude Code Routines](https://claude.com/blog/introducing-routines-in-claude-code)를 발표했습니다 — 스케줄링된 작업, GitHub 이벤트 트리거, 그리고 API로 트리거되는 에이전트 실행. 프롬프트 + 저장소(repo) + 커넥터(connector)를 번들로 묶어 Anthropic 인프라 위에서 돌리는 방식입니다.

괜찮은 기능입니다. 그런데 저희는 이미 두 달 전에 출시했습니다.

---

## 세 가지 트리거 타입 — 나란히 비교

Claude Code Routines는 자동화를 트리거하는 세 가지 방법을 제공합니다:

**1. 스케줄링 (cron)**
> "매일 새벽 2시에: Linear에서 가장 우선순위 높은 버그를 가져와, 수정 시도 후 draft PR을 연다."

Hermes 대응 — 오늘 바로 동작합니다:
```bash
hermes cron create "0 2 * * *" \
  "Pull the top bug from the issue tracker, attempt a fix, and open a draft PR." \
  --name "Nightly bug fix" \
  --deliver telegram
```

**2. GitHub 이벤트 (webhook)**
> "/auth-provider 모듈에 영향을 주는 PR을 플래그(flag) 처리하고 #auth-changes 채널에 게시한다."

Hermes 대응 — 오늘 바로 동작합니다:
```bash
hermes webhook subscribe auth-watch \
  --events "pull_request" \
  --prompt "PR #{pull_request.number}: {pull_request.title} by {pull_request.user.login}. Check if it touches the auth-provider module. If yes, summarize the changes." \
  --deliver slack
```

**3. API 트리거**
> "alert 페이로드(payload)를 읽어 담당 서비스(owning service)를 찾고, #oncall 채널에 트리아지(triage) 요약을 게시한다."

Hermes 대응 — 오늘 바로 동작합니다:
```bash
hermes webhook subscribe alert-triage \
  --prompt "Alert: {alert.name} — Severity: {alert.severity}. Find the owning service, investigate, and post a triage summary with proposed first steps." \
  --deliver slack
```

Anthropic 블로그 포스트에 나오는 모든 유즈케이스(usecase) — 백로그(backlog) 트리아지, 문서 드리프트(docs drift) 감지, 배포 검증(deploy verification), alert 상관 분석, 라이브러리 포팅(porting), 맞춤형 PR 리뷰 — 는 이미 Hermes에서 동작하는 구현이 존재합니다. 새 기능을 추가할 필요가 없습니다. 2026년 3월부터 출시되어 계속 돌아가고 있습니다.

---

## 무엇이 다른가

| | Claude Code Routines | Hermes Agent |
|---|---|---|
| **스케줄링된 작업** | ✅ 스케줄 기반 | ✅ 모든 cron 표현식(expression) + 사람이 읽기 쉬운 인터벌(interval) |
| **GitHub 트리거** | ✅ PR, issue, push 이벤트 | ✅ webhook 구독을 통한 모든 GitHub 이벤트 |
| **API 트리거** | ✅ 고유 endpoint로 POST | ✅ HMAC 인증이 적용된 webhook 라우트로 POST |
| **MCP 커넥터** | ✅ 네이티브 커넥터 | ✅ MCP 클라이언트 풀(full) 지원 |
| **스크립트 사전처리(pre-processing)** | ❌ | ✅ 에이전트 실행 전에 Python 스크립트를 돌려 컨텍스트 주입 가능 |
| **스킬 체이닝(Skill chaining)** | ❌ | ✅ 자동화 한 건에 여러 스킬 로드 가능 |
| **일일 제한** | 5 ~ 25회/일 | **무제한** |
| **모델 선택** | Claude만 | **모든 모델** — Claude, GPT, Gemini, DeepSeek, Qwen, 로컬 모델 |
| **전송(delivery) 대상** | GitHub 댓글 | Telegram, Discord, Slack, SMS, email, GitHub 댓글, webhook, 로컬 파일 |
| **인프라** | Anthropic 서버 | **여러분의 인프라** — VPS, 홈 서버, 노트북 |
| **데이터 거주(Data residency)** | Anthropic 클라우드 | **여러분의 머신** |
| **비용** | Pro/Max/Team/Enterprise 구독 | 여러분의 API 키, 여러분의 요금제 |
| **오픈소스** | ❌ | ✅ **MIT 라이선스** |

---

## Hermes만 할 수 있는 것들

### 스크립트 주입 (Script Injection)

에이전트가 실행되기 *전에* Python 스크립트를 돌릴 수 있습니다. 스크립트의 stdout이 그대로 컨텍스트가 됩니다. 스크립트는 기계적인 일(데이터 가져오기, diff, 계산)을 처리하고, 에이전트는 추론(reasoning)에만 집중합니다.

```bash
hermes cron create "every 1h" \
  "If CHANGE DETECTED, summarize what changed. If NO_CHANGE, respond with [SILENT]." \
  --script ~/.hermes/scripts/watch-site.py \
  --name "Pricing monitor" \
  --deliver telegram
```

`[SILENT]` 패턴 덕분에 실제로 변화가 있을 때만 알림을 받습니다. 스팸도 없습니다.

### 멀티-스킬 워크플로우

특화된 스킬들을 체인처럼 엮어 사용할 수 있습니다. 각 스킬은 에이전트에게 특정 능력을 가르치고, 프롬프트가 이들을 하나의 흐름으로 묶어줍니다.

```bash
hermes cron create "0 8 * * *" \
  "Search arXiv for papers on language model reasoning. Save the top 3 as Obsidian notes." \
  --skills "arxiv,obsidian" \
  --name "Paper digest"
```

### 어디로든 전송

자동화 하나로 어떤 목적지든 보낼 수 있습니다:

```bash
--deliver telegram                      # Telegram 홈 채널
--deliver discord                       # Discord 홈 채널  
--deliver slack                         # Slack 채널
--deliver sms:+15551234567              # 문자 메시지
--deliver telegram:-1001234567890:42    # 특정 Telegram 포럼 토픽
--deliver local                         # 파일로 저장, 알림 없음
```

### 모델에 구애받지 않음 (Model-Agnostic)

야간 트리아지는 Claude로, 배포 검증은 GPT로, 비용에 민감한 모니터링은 DeepSeek 또는 로컬 모델로. 같은 자동화 시스템 안에서 어떤 백엔드든 사용할 수 있습니다.

---

## 한도(limit)가 모든 것을 말해준다

Claude Code Routines: Pro에서 **하루 routine 5개**, **Enterprise에서 25개**. 거기가 한계입니다.

Hermes에는 일일 제한이 없습니다. 원한다면 하루에 자동화를 500개도 돌리세요. 유일한 제약은 여러분의 API 예산이며, 어떤 작업에 어떤 모델을 쓸지도 여러분이 직접 선택합니다.

Sonnet으로 야간 백로그 트리아지를 돌리는 비용은 대략 $0.02 ~ $0.05입니다. DeepSeek으로 모니터링 체크를 돌리면 1센트도 안 됩니다. 비용 구조를 여러분이 직접 통제할 수 있습니다.

---

## 시작하기

Hermes Agent는 오픈소스이며 무료입니다. 자동화 인프라 — cron 스케줄러, webhook 플랫폼, 스킬 시스템, 멀티 플랫폼 전송 — 가 모두 내장되어 있습니다.

```bash
pip install hermes-agent
hermes setup
```

스케줄링된 작업을 30초 만에 설정:
```bash
hermes cron create "0 9 * * 1" \
  "Generate a weekly AI news digest. Search the web for major announcements, trending repos, and notable papers. Keep it under 500 words with links." \
  --name "Weekly digest" \
  --deliver telegram
```

GitHub webhook을 60초 만에 설정:
```bash
hermes gateway setup    # webhook 활성화
hermes webhook subscribe pr-review \
  --events "pull_request" \
  --prompt "Review PR #{pull_request.number}: {pull_request.title}" \
  --skills "github-code-review" \
  --deliver github_comment
```

전체 자동화 템플릿 갤러리: [hermes-agent.nousresearch.com/docs/guides/automation-templates](https://hermes-agent.nousresearch.com/docs/guides/automation-templates)

문서: [hermes-agent.nousresearch.com](https://hermes-agent.nousresearch.com)

GitHub: [github.com/NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

---

*Hermes Agent는 [Nous Research](https://nousresearch.com)가 만들었습니다. 오픈소스, 모델 무관, 여러분의 인프라에서 동작합니다.*
