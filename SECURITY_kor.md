# Hermes Agent 보안 정책 (Security Policy)

이 문서는 **Hermes Agent** 프로젝트의 보안 프로토콜, 신뢰 모델(Trust Model), 그리고 배포 시 보안 강화(Hardening) 가이드라인을 설명합니다.

## 1. 취약점 보고 (Vulnerability Reporting)

Hermes Agent는 버그 바운티 프로그램을 운영하지 **않습니다**. 보안 이슈는 [GitHub Security Advisories (GHSA)](https://github.com/NousResearch/hermes-agent/security/advisories/new)를 통해 보고하거나 **security@nousresearch.com**으로 이메일을 보내주세요. 보안 취약점에 대해 공개 이슈(public issue)를 열지 마십시오.

### 보고 시 필수 항목
- **제목 및 심각도(Severity):** 간결한 설명과 CVSS 점수/등급.
- **영향받는 컴포넌트:** 정확한 파일 경로 및 라인 범위 (예: `tools/approval.py:120-145`).
- **환경 정보:** `hermes version` 출력, 커밋 SHA, OS, Python 버전.
- **재현 방법(Reproduction):** `main` 브랜치 또는 최신 릴리스에 대한 단계별 PoC(Proof-of-Concept).
- **영향(Impact):** 어떤 신뢰 경계(trust boundary)가 침해되었는지에 대한 설명.

---

## 2. 신뢰 모델 (Trust Model)

핵심 전제는 Hermes가 신뢰된 단일 운영자(operator)를 가진 **개인용 에이전트(personal agent)**라는 것입니다.

### 운영자 및 세션 신뢰 (Operator & Session Trust)
- **단일 테넌트(Single Tenant):** 시스템은 LLM의 동작으로부터 운영자를 보호하는 것을 목표로 하며, 악의적인 공동 테넌트(co-tenant)로부터 보호하지는 않습니다. 다중 사용자(multi-user) 격리는 OS/호스트 레벨에서 처리되어야 합니다.
- **게이트웨이 보안(Gateway Security):** 인증된 호출자(Telegram, Discord, Slack 등)는 동등한 신뢰 수준을 부여받습니다. 세션 키(session key)는 라우팅 용도이며, 권한 부여(authorization) 경계로 사용되지 않습니다.
- **실행(Execution):** 기본값은 `terminal.backend: local`(호스트에서 직접 실행)입니다. 컨테이너 격리(Docker, Modal, Daytona)는 샌드박싱(sandboxing)을 위한 옵션(opt-in)으로 제공됩니다.

### 위험한 명령어 승인 (Dangerous Command Approval)
승인 시스템(`tools/approval.py`)은 핵심 보안 경계입니다. 터미널 명령어, 파일 작업, 그 외 잠재적으로 파괴적인 동작들은 실행 전에 사용자의 명시적 확인(confirmation)을 거치도록 게이팅됩니다. 승인 모드(approval mode)는 `config.yaml`의 `approvals.mode`에서 설정 가능합니다:
- `"on"` (기본값) — 위험 명령어에 대해 사용자에게 승인 프롬프트를 표시합니다.
- `"auto"` — 설정된 지연 시간(delay) 후 자동 승인합니다.
- `"off"` — 게이트를 완전히 비활성화합니다 (break-glass; 3절 참조).

### 출력 리댁션 (Output Redaction)
`agent/redact.py`는 모든 표시 출력(display output)이 터미널 또는 게이트웨이 플랫폼에 도달하기 전에, 비밀에 해당하는 패턴(API 키, 토큰, 자격 증명)을 제거합니다. 이를 통해 채팅 로그, 도구 미리보기(tool preview), 응답 텍스트에서 자격 증명이 우발적으로 유출되는 것을 방지합니다. 리댁션은 디스플레이 레이어에서만 동작하며, 내부 에이전트 동작에 사용되는 원본 값은 그대로 유지됩니다.

### 스킬(Skills) vs MCP 서버
- **설치된 스킬(Installed Skills):** 높은 신뢰 수준. 로컬 호스트 코드와 동등하며, 스킬은 환경 변수를 읽고 임의의 명령어를 실행할 수 있습니다.
- **MCP 서버(MCP Servers):** 낮은 신뢰 수준. MCP 서브프로세스는 필터링된 환경(`tools/mcp_tool.py`의 `_build_safe_env()`)을 받습니다 — 안전한 베이스라인 변수(`PATH`, `HOME`, `XDG_*`)와 서버의 `env` 설정 블록에 명시적으로 선언된 변수만 전달됩니다. 호스트 자격 증명은 기본적으로 제거됩니다. 또한 `npx`/`uvx`로 호출되는 패키지는 스폰(spawn) 전에 OSV 멀웨어 데이터베이스를 통해 점검됩니다.

### 코드 실행 샌드박스 (Code Execution Sandbox)
`execute_code` 도구(`tools/code_execution_tool.py`)는 LLM이 생성한 Python 스크립트를 자식 프로세스(child process)에서 실행하며, 자격 증명 유출(credential exfiltration)을 방지하기 위해 환경에서 API 키와 토큰을 제거합니다. 로드된 스킬이 `env_passthrough`를 통해 명시적으로 선언했거나, 사용자가 `config.yaml`의 `terminal.env_passthrough`에 선언한 환경 변수만 전달됩니다. 자식 프로세스는 직접 API 호출이 아닌 RPC를 통해 Hermes 도구에 접근합니다.

### 서브에이전트 (Subagents)
- **재귀 위임 금지(No recursive delegation):** `delegate_task` 도구는 자식 에이전트에서 비활성화됩니다.
- **깊이 제한(Depth limit):** `MAX_DEPTH = 2` — 부모(depth 0)는 자식(depth 1)을 생성할 수 있지만, 손자 에이전트(grandchild)는 거부됩니다.
- **메모리 격리(Memory isolation):** 서브에이전트는 `skip_memory=True`로 실행되며 부모의 영구 메모리 프로바이더(persistent memory provider)에 접근할 수 없습니다. 부모는 작업 프롬프트(task prompt)와 최종 응답만을 관찰값(observation)으로 받습니다.

---

## 3. 보안 범위 외 사항 (Out of Scope - 취약점이 아닌 경우)

다음 시나리오는 보안 침해(security breach)로 **간주되지 않습니다**:
- **프롬프트 인젝션(Prompt Injection):** 승인 시스템, 툴셋(toolset) 제한, 또는 컨테이너 샌드박스를 구체적으로 우회한 결과를 초래하지 않는 경우.
- **공개 노출(Public Exposure):** 외부 인증이나 네트워크 보호 없이 게이트웨이를 공용 인터넷(public internet)에 배포하는 행위.
- **신뢰된 상태 접근(Trusted State Access):** `~/.hermes/`, `.env`, 또는 `config.yaml`에 대한 사전 쓰기 권한이 필요한 보고 (이 파일들은 운영자가 소유함).
- **기본 동작(Default Behavior):** `terminal.backend`가 `local`로 설정되어 있을 때의 호스트 레벨 명령어 실행 — 이는 문서화된 기본값이며 취약점이 아닙니다.
- **설정 트레이드오프(Configuration Trade-offs):** 의도적인 break-glass 설정 (예: 프로덕션에서의 `approvals.mode: "off"` 또는 `terminal.backend: local`).
- **도구 레벨 읽기/접근 제한(Tool-level read/access restrictions):** 에이전트는 설계상 `terminal` 도구를 통해 제한 없는 셸 접근 권한을 가집니다. 특정 도구(예: `read_file`)가 어떤 리소스에 접근할 수 있다는 보고는, 동일한 접근이 `terminal`을 통해서도 가능하다면 취약점이 아닙니다. 도구 레벨 차단 목록(deny list)은 터미널 측의 동등한 제한과 짝을 이룰 때만 의미 있는 보안 경계가 됩니다 (쓰기 작업의 경우 `WRITE_DENIED_PATHS`가 위험 명령어 승인 시스템과 짝을 이루는 것처럼).

---

## 4. 배포 보안 강화 및 모범 사례 (Deployment Hardening & Best Practices)

### 파일 시스템 및 네트워크
- **프로덕션 샌드박싱:** 신뢰할 수 없는 워크로드(workload)에는 `local` 대신 컨테이너 백엔드(`docker`, `modal`, `daytona`)를 사용하세요.
- **파일 권한:** 비루트(non-root)로 실행하세요 (Docker 이미지는 UID 10000을 사용함). 로컬 설치 시 `chmod 600 ~/.hermes/.env`로 자격 증명을 보호하세요.
- **네트워크 노출:** VPN, Tailscale, 또는 방화벽(firewall) 보호 없이 게이트웨이나 API 서버를 공용 인터넷에 노출하지 마십시오. SSRF 보호는 모든 게이트웨이 플랫폼 어댑터(Telegram, Discord, Slack, Matrix, Mattermost 등)에서 리다이렉트 검증과 함께 기본적으로 활성화되어 있습니다. 참고: 로컬 터미널 백엔드는 신뢰된 운영자 환경 내에서 동작하므로 SSRF 필터링을 적용하지 않습니다.

### 스킬 및 공급망 (Skills & Supply Chain)
- **스킬 설치:** 서드파티 스킬을 설치하기 전에 Skills Guard 보고서(`tools/skills_guard.py`)를 검토하세요. `~/.hermes/skills/.hub/audit.log`의 감사 로그(audit log)는 모든 설치 및 제거를 추적합니다.
- **MCP 안전성:** OSV 멀웨어 검사는 MCP 서버 프로세스가 스폰되기 전에 `npx`/`uvx` 패키지에 대해 자동으로 실행됩니다.
- **CI/CD:** GitHub Actions는 전체 커밋 SHA에 핀(pin)되어 있습니다. `supply-chain-audit.yml` 워크플로우는 `.pth` 파일이나 의심스러운 `base64`+`exec` 패턴을 포함한 PR을 차단합니다.

### 자격 증명 저장 (Credential Storage)
- API 키와 토큰은 오직 `~/.hermes/.env`에만 저장되어야 하며, 절대 `config.yaml`이나 버전 관리(version control)에 체크인되어서는 안 됩니다.
- 자격 증명 풀 시스템(`agent/credential_pool.py`)이 키 로테이션과 폴백(fallback)을 처리합니다. 자격 증명은 환경 변수에서 해석되며, 평문 데이터베이스에 저장되지 않습니다.

---

## 5. 공개 절차 (Disclosure Process)

- **조정된 공개(Coordinated Disclosure):** 90일 기한 또는 수정사항(fix) 릴리스 시점 중 빠른 시점까지.
- **커뮤니케이션:** 모든 업데이트는 GHSA 스레드 또는 security@nousresearch.com과의 이메일을 통해 진행됩니다.
- **크레딧:** 익명 처리를 요청하지 않는 한, 보고자는 릴리스 노트에 크레딧으로 등재됩니다.
