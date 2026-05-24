# Changelog

All notable changes to SOSA DevOps are documented here.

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