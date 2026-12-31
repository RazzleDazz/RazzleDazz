# Lester Ledezma

**Cybersecurity & Edge Automation Engineer** · Founder, **Numuna Ghost Cyberworks LLC (DBA Zero.Day)**  
Oklahoma City, OK (Open to Remote) · [zerodayfixes.com](https://zerodayfixes.com) · [Live Project Site](https://razzledazz.github.io/Ghost/)

---

### Focus Areas
- **Mobile & Linux Endpoint Security:** Rootless telemetry on Android 15 ARM64 (Termux) and Linux, SELinux-resilient network inspection, and bounded flash/disk hygiene.
- **Tamper-Evident Auditing & Data Integrity:** SQLite WAL storage with deterministic SHA-256 hash-chained audit logs, baseline drift detection, and atomic state persistence.
- **Safe Local AI Tool Orchestration:** Structured Gemini API function calling with strict read-only/maintenance tool allowlists, runtime schema validation, header-only key delivery, recursive secret redaction, and zero raw LLM shell execution.
- **Zero Trust & CI/CD:** Loopback-only service hardening behind Cloudflare Tunnel + Zero Trust Access, automated edge verification, static Python AST safety scanning, and offline mocked `pytest` suites across Python 3.10 / 3.12 / 3.14.

---

### Featured Project — [`RazzleDazz/Ghost`](https://github.com/RazzleDazz/Ghost) (`v0.4.0`)

A zero-dependency Python security auditor and structured AI bridge engineered for Android ARM64 (Termux) and Linux:

| Capability | Implementation |
|---|---|
| **Tamper-Evident Audit Log** | SQLite WAL + SHA-256 hash chain (`agent.py --verify-chain`) |
| **Android 15 Resilience** | Rootless `/proc/net` + privacy-safe `ip`/`ifconfig` fallback & battery throttling |
| **Baseline Drift & Digests** | Configuration diffing (`--diff-baseline`) + Markdown/JSON digests (`maintenance.py`) |
| **Allowlisted AI Bridge** | 7 read-only/maintenance tools via Gemini API or 100% offline local Ollama (`autonomous_bridge.py`) |
| **Zero Trust Edge Check** | Loopback-only `127.0.0.1:8787` receiver + Cloudflare Access edge probe (`zero_trust_check.py`) |
| **Offline CI & Release Kit** | 48 mocked `pytest` tests across Python 3.10 / 3.12 / 3.14, 0-finding AST scan, automated `.tar.gz` + `SHA256SUMS` releases |

---

### Core Stack
`Python` · `SQL / SQLite (WAL)` · `Linux / Bash` · `Android / Termux ARM64` · `GitHub Actions CI/CD` · `pytest` · `Cloudflare Zero Trust` · `Gemini Function Calling` · `HTML / CSS / JS`

---

### Connect
- **Portfolio & Services:** [zerodayfixes.com](https://zerodayfixes.com) · [Zero.Day Live Site](https://razzledazz.github.io/Ghost/)
- **Email:** `Lesterbenefield@gmail.com`
