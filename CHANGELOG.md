# Changelog

All notable changes to SOSA DevOps are documented here.

---

## v1.1.0 — 2026-06-01

**External providers + regional PII.**

### Added

- **Nine new external chat providers** (12 total) — OpenAI, Mistral AI, Together AI, Cerebras, Google AI Studio, xAI, NVIDIA Build, OpenRouter, Groq.

### Improved

- **Thailand and Singapore regional models upgraded to v1.1.0** — improved national-ID and tax-ID detection.
- **Norway national ID** — Modulus-11 checksum filter removes format-valid-but-invalid false positives.
- **UAE TRN** — 15-digit format filter removes alphanumeric and wrong-length false positives.

### Notes

- Country layers remain **off by default**. This update improves accuracy when they are enabled.

---

## v1.0.1 — 2026-05-26

**Privacy Filter: multilingual PII hardening.**

### Fixed

- **UAE Arabic detection gap** — In a live UAE support-ticket workflow, only `EMAIL` was being detected in a prompt containing six distinct PII items written in Arabic. Root cause: Arabic label grammar in the UAE detector regexes did not match natural Arabic sentence structures. All five affected UAE detectors now handle real-world Arabic phrasing:
  - Emirates ID: detects `هوية الموظف برقم <ID>` (natural employee ID phrasing)
  - UAE mobile phone: detects `مقدم الطلب على رقم <number>` (applicant phone phrasing)
  - UAE office/fixed phone: detects `رقم هاتف المكتب هو <number>` (office phone phrasing)
  - TRN and TIN: now tolerate the Arabic connector `هو` between label and value

- **Build tooling** — `package.json` scripts and `tauri.conf.json` build commands now invoke Vite and TypeScript via `node` directly, removing dependence on `.cmd` shims that may be absent on some Windows environments.

### Added

- Native-language regression tests for UAE (Arabic), Norway (Norwegian Bokmål/Nynorsk), and Thailand (Thai) country layers — so detector gaps in those languages surface in the test suite before reaching production.

### Notes

- Country layers remain **off by default**. This update improves accuracy when they are enabled; it does not change default behaviour for users who have not opted in.

---

## v1.0.0 — 2026-05-23

**Initial public release.**

### Features

- **Local AI runtime** — Ollama-backed inference, run open-weight models on your own hardware (CPU or GPU)
- **Privacy Filter** — on-device PII detection and redaction using GLiNER + Presidio before any prompt touches a model or external route
- **Audit Vault (Vault A)** — tamper-evident SHA-256 chain-sealed event log with PDF export and integrity certificate
- **Interaction Log (Vault B)** — full session history in structured JSONL; browse, search, export (PDF / TXT / JSONL), delete per session with type-to-confirm gate
- **External provider routing** — Claude, Kimi, DeepSeek (chat); Brave Search, Tavily (web search); all outbound requests pass Privacy Filter first
- **RAG engine** — local document indexing (PDF, DOCX, TXT, XLSX, and more) with Ollama embeddings and SQLite vector search
- **Persona system** — named AI personas with configurable system prompts and per-session overrides
- **Session management** — create, rename, archive, restore, export
- **Auto-updater** — Ed25519-signed updates via Cloudflare R2; update check is off by default
- **EU AI Act compliance** — consent overlay, risk-tier action tagging, tamper-evident audit trail, AI disclosure documentation
- **Thailand PDPA alignment** — local processing by default, no outbound data transfer without explicit consent
- **21-language UI** — English, Thai, Chinese (Simplified + Traditional), Hindi, Japanese, Korean, German, French, Portuguese, Italian, Dutch, Danish, Norwegian, Swedish, Hungarian, Polish, Spanish, Indonesian, Vietnamese, Arabic, Hebrew

### Platforms

- Windows 10 / 11 (64-bit)
- Linux x64: `.deb` (Ubuntu / Debian), `.rpm` (Fedora / RHEL), `.AppImage` (portable)

### Known issues

- Windows SmartScreen warning on first run — EV code signing certificate pending company registration. Click **More info → Run anyway**.
- Non-Latin script fonts require manual install on minimal Linux systems (see README).
- Temperature sensor reading unavailable on Windows via CIM provider — shows `--` in telemetry HUD. Optional hardware monitor provider planned for v1.1.
- macOS: no build available. macOS support planned for v1.2.