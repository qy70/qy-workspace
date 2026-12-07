<p align="center">
  <img src="assets/brand/brand-icon.png" alt="QY Workspace" width="88" height="88">
</p>

<h1 align="center">QY Workspace</h1>

<p align="center">
  <strong>From Using AI to Organizing AI — a local-first macOS desktop workspace for your native AI CLI tools.</strong>
</p>

<p align="center">
  English &nbsp;·&nbsp; <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <a href="https://github.com/qy70/qy-workspace/releases/tag/v2.1.0-beta.1"><img src="https://img.shields.io/badge/release-v2.1.0--beta.1-18181b?style=flat-square" alt="Release v2.1.0-beta.1"></a>
  <img src="https://img.shields.io/badge/platform-macOS%20Apple%20Silicon-27272a?style=flat-square" alt="macOS Apple Silicon">
  <a href="LICENSE.md"><img src="https://img.shields.io/badge/license-Free%20Public%20Beta%20(Proprietary)-27272a?style=flat-square" alt="License Free Public Beta"></a>
  <a href="https://ssrqy.cn"><img src="https://img.shields.io/badge/website-ssrqy.cn-2f6fed?style=flat-square" alt="Website ssrqy.cn"></a>
</p>

<p align="center">
  <a href="https://github.com/qy70/qy-workspace/releases">Download macOS Beta (DMG)</a> &nbsp;·&nbsp;
  <a href="#quick-start">Quick Start</a> &nbsp;·&nbsp;
  <a href="#architecture">Architecture</a> &nbsp;·&nbsp;
  <a href="#verified-engineering-benchmarks">Benchmarks</a> &nbsp;·&nbsp;
  <a href="https://github.com/qy70/qy-workspace/discussions">Discussions</a>
</p>

> **Distribution Notice:** This repository hosts official public beta installers, architecture notes, documentation, and issue tracking for **QY Workspace** (Free Public Beta, proprietary core). It does not publish core source code or private knowledge assets.

---

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/screenshots/workspace-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/screenshots/workspace-light.png">
    <img src="assets/screenshots/workspace-dark.png" alt="QY Workspace Console Interface — Read-Only Planning and Explicit Dispatch" width="100%">
  </picture>
</p>

---

## Why QY Workspace? — From Using AI to Organizing AI

Most power users already pay for multiple AI tools, yet still waste time copying context across separate chat tabs, re-explaining project constraints, manually dispatching follow-ups, and losing track of which draft passed review.

| Traditional Ad-Hoc Usage | QY Workspace |
| --- | --- |
| Scattered tabs — re-explaining goals, rules, and context in every thread | **Project-scoped isolation** — structured knowledge drawers (`manual.md` permanently read-only) & workflow memory |
| Implicit mutations — agents read unrelated directories or edit files unprompted | **Read-only by default** — Main AI plans safely first; file edits & task dispatch require explicit one-turn confirmation |
| Agent–model lock-in — prompts, capabilities, and CLI tools tangled together | **Role–runtime decoupling** — certified specialist roles & Skills remain portable even when switching underlying models |
| Unverified completion — drafts or partial handoffs mistaken for finished work | **Auditable final approval** — every deliverable carries staging commits, SHA-256 receipts, and versioned human sign-off |

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/screenshots/architecture-team-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/screenshots/architecture-team-light.png">
    <img src="assets/screenshots/architecture-team-dark.png" alt="Three-Tier Collaboration Model — User, Main AI, Specialist Roles, and Human Approval" width="92%">
  </picture>
</p>

---

## Core Capabilities

### 1. Read-Only Planning & Single-Turn Execution Grants
Every conversation in Main AI defaults to read-only modes (**Smart Judge / Discuss / Research / Plan**). Switching to **Authorized Execution** opens an explicit confirmation modal before emitting a short-lived execution grant—ensuring planning conversations never silently alter project directories.

### 2. Certified Specialist Roles Decoupled from Runtimes
Instead of bundling prompts directly into one model vendor, QY Workspace separates **Digital Employees** (responsibility boundaries + evaluation records), **Skills** (reusable methodologies loaded on demand), and **Execution Runtimes** (your locally installed CLI tools).

### 3. Hardware-Enforced macOS Seatbelt Isolation & Staging Commits
Background stage workers run inside macOS `sandbox-exec` profiles (`confined_command`) that permit writes only within isolated task staging/outbox paths and block reads to unrelated private projects or raw SQLite internals. Approved files are verified by SHA-256 before moving into formal artifacts, with `notes.md` and `workflow_memory` updated only after `boss_review` sign-off.

### 4. Structured Cross-Tool Handoffs & 3-Minute Offline Walkthrough
When switching between automatic CLI tools and desktop-only assistants, QY Workspace generates desensitized Markdown handoff bundles scoped to your project. First-time users can also run a **10-step offline interactive demo** (**zero model calls, zero network fetches, zero writes to real projects**) covering planning, v1 rejection, diff review, v2 approval, and experience confirmation.

---

## Architecture

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/architecture/architecture-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/architecture/architecture-light.svg">
    <img src="assets/architecture/architecture-dark.svg" alt="QY Workspace Four-Layer Technical Architecture" width="100%">
  </picture>
</p>

1. **Native Desktop Shell (`WorkbenchApp`, Swift + WebKit)**: Lightweight arm64 host window launching and supervising the local service cleanly with zero external CDN dependencies.
2. **Cognitive Assembly & Methodology Layer**: Classifies task intent, respects controlled prompt budgets, and prevents prompt-injection privilege escalation.
3. **Execution Engine & Approval State Machine (`SQLite` + Run Events)**: Tracks fenced worker attempts, two-phase staging commits, crash recovery, strict single-task final approval (`_verify_real_task_final_completion`), and project directory bidirectional containment checks.
4. **Seatbelt Sandbox & Local Adapters**: Probes only tool readiness/login existence (never exfiltrating user credentials) and enforces strict OS-level directory boundaries.

---

## Supported Native AI Tools (Bring Your Own Tools)

QY Workspace connects to tools you already install and authenticate locally. **Free Public Beta does not bundle third-party models, resell subscriptions, or cover API usage fees.** All real turns run on your own accounts under vendor terms.

| Tool | Readiness Tier | Verified Integration Scope | User Setup Required |
| --- | --- | --- | --- |
| **Antigravity (`agy` / Gemini)** | `L3` Full Auto CLI | Read-only planning, streaming progress (`stream-json`), isolated stage worker execution | Official client installed & signed in locally |
| **Codex (`codex`)** | `L3` / App Server & CLI | Full-auto execution, interrupt, session stream (*App Server / CLI transport selectable*) | Official OpenAI Codex CLI installed & authenticated |
| **DeepSeek (`dsh`)** | `L2` CLI Auto Dispatch | Isolated task dispatch and text execution when credentials are present | Official DeepSeek CLI configured locally |
| **WorkBuddy (CN Desktop)** | `L1` Manual Handoff | Generates desensitized project-scoped handoff packets for manual paste/return | Desktop app installed (no auto sandbox CLI dispatch) |
| **Claude Code / Kimi / GLM** | `L0` Probe Ready | Local installation & login detection cleanly displayed; configure before dispatch | Requires official CLI installation & authentication |

---

## Verified Engineering Benchmarks

All figures below come from isolated synthetic/sandbox evaluation runs recorded in our test suites and verification reports—presented strictly with their test conditions so evaluators can judge both gains and limits honestly.

| Suite | Scope & Conditions | Key Observed Results |
| --- | --- | --- |
| **C1/C2 Blinded Cognitive Eval** | `agy 1.5.19` (`gemini-4-hydrogen-medium`), blind-scored by independent `gemini-4-neon-medium` on 12 dev + 8 unseen holdout tasks | Dev score: **`9.42 -> 11.58 / 12`**, efficiency **`1.08 -> 1.92`**; Unseen holdout: **`7.50 -> 12.00 / 12`**; Critical cross-repo violations: **`3 -> 0`** |
| **F05 Token Calibration** | 20 real sandboxed `agy_cli` runs measuring uncontrollable CLI host system overhead | Observed CLI host overhead **`P50 = 16,577` / `P90 = 20,206` tokens** (safety margins adjusted dynamically rather than claiming hard global token caps) |
| **F06 Mac Hardware Seatbelt** | Physical Apple Silicon host verifying `sandbox-exec`, daemon hard-kill recovery, and backup portability | Kernel `Operation not permitted` confirmed on unauthorized read/write; 2/2 crash recovery; cross-location restore integrity verified |
| **F07 Two-Round Reuse Loop** | Two isolated multi-stage projects (`overseas_ai_freelance` & `real_sw_delivery`), automated trial approval script | Rework count **`1 -> 0`** in Round 2; Project A latency **`208.38s -> 128.09s`** (score `68 -> 90`), Project B score **`76 -> 95`** with full `unittest` pass |
| **P01-R3 E2E Baseline (`b811c9598aabf5b3`)** | **18/18** core Python suites + **9/9** JS UI tests + real isolated `gemini-4-hydrogen` task (`T1207-133930-5b927e76beec`) | Strict directory isolation (`HTTP 400`), real approval + SHA-256 binding, and post-approval retro archive (`notes.md`) verified end-to-end |

> *Honest limitation:* Controlled benchmarks reflect single-CLI test conditions rather than universal guarantees across third-party model versions. **Independent external stranger trials (`A17` / 5 users) remain `NOT_RUN` prior to public beta launch.**

---

<h2 id="quick-start">Quick Start (macOS Apple Silicon)</h2>

### Requirements
- **OS & Architecture**: **macOS 13.0 Ventura or later** on **Apple Silicon (`arm64`)** only
- **Tools**: At least **one** supported official AI CLI tool installed & signed in locally (or explore immediately via the **3-minute offline interactive walkthrough** with zero model calls)

### Install & Verify (`v2.1.0-beta.1`)
1. Download `QY-Workspace-2.1.0-beta.1-arm64.dmg` and `SHA256SUMS.txt` from [GitHub Releases](https://github.com/qy70/qy-workspace/releases/tag/v2.1.0-beta.1).
2. Verify checksum integrity before mounting:
   ```bash
   shasum -a 256 -c SHA256SUMS.txt --ignore-missing
   ```
3. Open the DMG and drag **QY Workspace.app** into `/Applications/`.
4. Launch **QY Workspace**:
   - Step through the **6-screen onboarding** (choose Light/Dark theme and probe local CLI readiness), **or** click **Try Offline Walkthrough (Zero Model Calls)**.
   - Bind an isolated folder outside internal app directories when creating your first real project.

> **Gatekeeper Note (Ad-Hoc Signed Public Beta):** This beta binary uses local ad-hoc signing (`codesign --sign -`) and is **not Apple-notarized**. On first open, open **System Settings → Privacy & Security → Open Anyway** for **QY Workspace** (do **not** use `sudo` or disable Gatekeeper). See [docs/installation.md](docs/installation.md) for step-by-step instructions.

---

## Privacy & Local-First Boundary

- **Local Storage by Default**: Project knowledge bases, SQLite state, task history, and onboarding preferences stay on your Mac under standard user application support directories—no remote telemetry is enabled by default.
- **Not Strictly Offline During Real AI Turns**: Selecting a connected tool and clicking **Send** transmits your selected prompt and bound project context to that external AI vendor under your own account terms.
- **Zero Credential Harvesting**: Tool probes check only local binary/auth existence—plain credentials, tokens, and session secrets are never collected or uploaded.
- **Vulnerability Disclosure**: Please do **not** open public Issues for security bugs or log snippets containing secrets. See [SECURITY.md](SECURITY.md) for private reporting.

---

## Feedback, Roadmap & Website

- **Website**: [ssrqy.cn](https://ssrqy.cn) *(dedicated QY Workspace showcase & download hub coming next phase)*
- **Bug Reports & Feature Requests**: [GitHub Issues](https://github.com/qy70/qy-workspace/issues)
- **Community Q&A & Workflows**: [GitHub Discussions](https://github.com/qy70/qy-workspace/discussions)
- **Known Limitations**: [docs/limitations.md](docs/limitations.md) · **Troubleshooting**: [docs/troubleshooting.md](docs/troubleshooting.md)

---

## License

Copyright © 2026 QY Workspace (`qy70`).  
**QY Workspace** is distributed under a **Free Public Beta proprietary license** — free to install and evaluate during Public Beta, with redistribution, reverse engineering, and unauthorized commercial resale prohibited. Optional examples and third-party notices are documented separately in [LICENSE.md](LICENSE.md) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
