# Hi, I'm endfew (`endfew-ai`)

Open-source developer building **deterministic cultural computation engines**, **Traditional Chinese (`zh-TW`) developer tooling**, and **local-first AI-guardrailed applications**.

---

### Featured Open-Source Projects

| Project | Stack | Focus |
| --- | --- | --- |
| [**meihua-yishu**](https://github.com/endfew-ai/meihua-yishu) | Python · Django · MCP · Docker | Deterministic Mei Hua Yi Shu & East-Asian lunar chronology engine (`v1.0.0` Python SDK, CLI, stdio MCP server) with immutability guardrails for AI narrators ([Docs](https://github.com/endfew-ai/meihua-yishu/blob/main/docs/architecture.md)) |
| [**zh-tw-lint**](https://github.com/endfew-ai/zh-tw-lint) | Python · GitHub Actions | Zero-dependency linter & auto-fixer checking Traditional Chinese documentation for Mainland/Simplified terminology drift against Taiwan usage |
| [**iching-game**](https://github.com/endfew-ai/iching-game) | JavaScript · Web | Interactive 64-hexagram recognition & training app ([Live](https://endfew-ai.github.io/iching-game/)) |
| [**e-shidai-life-code**](https://github.com/endfew-ai/e-shidai-life-code) | JavaScript · Web | Traditional Chinese numerology & Jing Fang eight-palace hexagram reflection tool ([Live](https://endfew-ai.github.io/e-shidai-life-code/)) |

---

### Engineering Principles

- **Deterministic Core, Guardrailed AI**: Symbolic math, modular indexing, and calendar boundary conversions should never be delegated to probabilistic LLM outputs. AI models act strictly as read-only narrators verified against deterministic `rule_trace` proofs.
- **Reproducible Self-Hosting**: Clean Docker/SQLite/PostgreSQL packaging with explicit environment boundaries and zero hidden external dependencies.
- **Traditional Chinese (`zh-TW`) Quality**: Consistent localization standards across codebases, technical documentation, and AI-assisted PR workflows.
