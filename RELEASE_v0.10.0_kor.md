# Hermes Agent v0.10.0 (v2026.4.16)

**릴리스 날짜:** 2026년 4월 16일

> Tool Gateway 릴리스 — 유료 Nous Portal 구독자가 별도의 API 키 없이 기존 구독을 통해 web search, image generation, text-to-speech, browser automation을 사용할 수 있게 됩니다.

---

## ✨ 주요 기능

- **Nous Tool Gateway** — 유료 [Nous Portal](https://portal.nousresearch.com) 구독자는 이제 기존 구독을 통해 **web search**(Firecrawl), **image generation**(FAL / FLUX 2 Pro), **text-to-speech**(OpenAI TTS), **browser automation**(Browser Use)에 자동으로 접근할 수 있습니다. 별도 API 키 불필요 — `hermes model`을 실행하고 Nous Portal을 선택해 사용할 도구를 고르기만 하면 됩니다. `use_gateway` config로 도구별 opt-in이 가능하며, `hermes tools`와 `hermes status`에 완전히 통합되어 있고, 직접 API 키가 있어도 런타임이 gateway를 우선 사용합니다. 기존의 숨겨진 `HERMES_ENABLE_NOUS_MANAGED_TOOLS` env var를 깔끔한 구독 기반 감지로 교체했습니다. ([#11206](https://github.com/NousResearch/hermes-agent/pull/11206), based on work by @jquesnelle; docs: [#11208](https://github.com/NousResearch/hermes-agent/pull/11208))

---

## 🐛 버그 수정 및 개선

이번 릴리스는 180개 이상의 commit으로 agent core, gateway, CLI, tool system 전반에 걸쳐 다수의 버그 수정, 플랫폼 개선, 안정성 향상을 포함합니다. 전체 내용은 v0.11.0 changelog에 게시될 예정입니다.

---

## 👥 기여자

- **@jquesnelle** (emozilla) — 원본 Tool Gateway 구현 ([#10799](https://github.com/NousResearch/hermes-agent/pull/10799)), 이번 릴리스에서 salvage되어 출시

---

**Full Changelog**: [v2026.4.13...v2026.4.16](https://github.com/NousResearch/hermes-agent/compare/v2026.4.13...v2026.4.16)
