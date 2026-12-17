<p align="center">
  <img src="assets/brand/brand-icon.png" alt="QY Workspace" width="88" height="88">
</p>

<h1 align="center">QY WORKSPACE</h1>

<p align="center">
  <strong>An AI team for your one-person business</strong><br>
  Run the team on your Mac. Change the model for any role without rewriting its duties, skills or acceptance criteria.
</p>

<p align="center">
  English &nbsp;·&nbsp; <a href="README.zh-CN.md">简体中文</a>
</p>

Say you need a post introducing your product. You set the goal, a coordinator breaks down the work, and a researcher checks the sources. You can send just one step back for revision. Once you approve the work, an archivist saves it for reuse.

<p align="center">
  <a href="https://github.com/qy70/qy-workspace/releases/tag/v2.2.0-beta.1">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/brand/download-macos-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="assets/brand/download-macos-light.svg">
      <img src="assets/brand/download-macos-dark.svg" alt="Download QY Workspace v2.2.0-beta.1 for macOS Apple Silicon" width="360" height="62">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://ssrqy.cn/en/projects/agents/"><strong>Project page and screenshots</strong></a> &nbsp;·&nbsp;
  <a href="#quick-start">Verify and install</a>
</p>

<p align="center">
  <a href="https://github.com/qy70/qy-workspace/releases/tag/v2.2.0-beta.1"><img src="https://img.shields.io/badge/release-v2.2.0--beta.1-2f6fed?style=flat-square" alt="Release v2.2.0-beta.1"></a>
  <img src="https://img.shields.io/badge/verified%20on-macOS%2026.6%20(arm64%2C%20min%2013.0)-27272a?style=flat-square" alt="Verified on macOS 26.6 arm64">
  <a href="LICENSE.md"><img src="https://img.shields.io/badge/license-Free%20Public%20Beta%20(Proprietary)-27272a?style=flat-square" alt="License Free Public Beta"></a>
  <a href="https://ssrqy.cn/en/projects/agents/"><img src="https://img.shields.io/badge/website-ssrqy.cn-2f6fed?style=flat-square" alt="Website ssrqy.cn"></a>
</p>

<p align="center">
  <a href="#six-core-pillars">Six Pillars</a> &nbsp;·&nbsp;
  <a href="#real-business-workflows">Business Workflows</a> &nbsp;·&nbsp;
  <a href="#architecture">Architecture</a> &nbsp;·&nbsp;
  <a href="#verified-engineering-benchmarks">Benchmarks</a> &nbsp;·&nbsp;
  <a href="#development-timeline">R&amp;D Timeline</a> &nbsp;·&nbsp;
  <a href="#demos">Handoff and review demos</a> &nbsp;·&nbsp;
  <a href="#quick-start">Quick Start</a> &nbsp;·&nbsp;
  <a href="https://github.com/qy70/qy-workspace/discussions">Discussions</a>
</p>

**[Download v2.2.0-beta.1](https://github.com/qy70/qy-workspace/releases/tag/v2.2.0-beta.1)** · Free public beta for Apple Silicon Macs. The build targets macOS 13 or later. Testing on physical hardware covers macOS 26.6 (arm64) only. The app is ad-hoc signed and has no Apple notarization. The package contains public starter templates. Core source and private workspaces remain private.

Upgrading? [Back up the previous app, data directory and project files](docs/installation.md#upgrade) first. On first launch, choose **体验离线示例** (Try the offline example) to practice returning a draft, comparing changes and approving a revision without a model account.

### What’s new in v2.2

- **Pending work** brings reviews, permission requests and manual handoffs together. Select an item to open the relevant task.
- **Delivery Center** checks the approval record and file hashes. If one file changes, even under the same name, the entire delivery goes back for review. Sharing still needs separate authorization.
- **Main chat** shows how many preferences fit in the current prompt and which model the tool reported. Refresh the Codex model list after switching accounts.
- **Keyboard controls** let you send with Enter and insert a line with Shift + Enter on Home and in main chat. Use ⌘K to search and Esc to go back.

[Changelog](CHANGELOG.md) · [Compatibility](docs/limitations.md) · [Data and privacy](docs/privacy.md)

---

*The screenshots below show v2.1.0-beta.2. The current layout may differ.*

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/screenshots/workspace-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/screenshots/workspace-light.png">
    <img src="assets/screenshots/workspace-dark.png" alt="QY Workspace Console Interface — Read-Only Cognitive Center and Project Scoped Context" width="100%">
  </picture>
</p>

---

<h2 id="demos">Handoffs and human review</h2>

[**Technical walkthrough · 2:03 · Mandarin**](https://ssrqy.cn/projects/agents/demo/#tech) — See how the researcher's original report becomes part of the next role's planning brief.

The recording uses a v2.2 development build. The sample projects and interface may differ from the downloadable app. This isolated demo replays a scripted chat with the lead AI. An operator manually returns files for the first six steps. The post stays in final review, with no live model calls or automatic publishing.

[**Watch the 93-second recording**](https://ssrqy.cn/en/projects/agents/#agents-walkthrough)

A fictional maintenance ticket starts with a prepared draft. A reviewer overrides the decision in an isolated English workspace. The same request is then replayed once to check for duplicate actions. The recording shows local approval and a sequential retry. Concurrent requests and external dispatch are outside its scope.

---

<h2 id="six-core-pillars">Why QY Workspace? — From Using AI to Organizing AI</h2>

Most power users already subscribe to multiple AI tools, yet still work in scattered chat tabs—re-explaining project goals, watching models edit unintended files, and losing proven methods between tasks. QY Workspace turns individual models into a structured AI organization built on **six core pillars**:

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/architecture/pillars-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="assets/architecture/pillars-light.svg">
    <img src="assets/architecture/pillars-dark.svg" alt="Six Core Pillars: Cognitive Engineering, Digital Employees, Knowledge Engineering, Native Runtimes, Durable Execution, Trusted Delivery" width="100%">
  </picture>
</p>

| Traditional Scattered Prompts | QY Workspace AI Organization |
| --- | --- |
| Re-explaining background in every new tab | **Main AI Cognitive Center**: default read-only modes (**Smart Judge / Discuss / Research / Plan**) assemble bounded project drawers before any edit is authorized |
| Unverified generalist bots doing ad-hoc work | **Digital Employee Cultivation**: specialized roles paired with scoped Skill SOPs, 3-tier exam gates, isolated trial tasks, and published certification |
| Knowledge lost in ephemeral chat histories | **Knowledge Engineering**: permanently read-only `manual.md` redlines plus post-approval `notes.md` & `workflow_memory` compounding across rounds |
| Vendor lock-in & fragile background runs | **Decoupled Native Runtimes + Durable Engine**: coordinates BYO local tools (`agy`, `codex`, `dsh`, WorkBuddy handoff) over SQLite WAL leases and OS kernel `sandbox-exec` isolation |
| Drafts mistaken for finished deliverables | **Trusted Delivery Loop**: staging commits, `v1` rejection & targeted revision feedback, `v2` diff review, and SHA-256 terminal human sign-off |

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/screenshots/architecture-team-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/screenshots/architecture-team-light.png">
    <img src="assets/screenshots/architecture-team-dark.png" alt="Three-Tier Collaboration Model — User Goal, Main AI Cognitive Center, Certified Employees, and Human Approval" width="92%">
  </picture>
</p>

---

<h2 id="real-business-workflows">Three Built-In Business Workflow Patterns</h2>

### 1. Engineering Delivery & Regression Assurance
- **Scenario:** Delivering CLI tools, backend modules, or isolated patches without cross-repo drift.
- **Workflow Loop:** Main AI aligns scope read-only (`Plan`) → grants single-turn execution to stage workers running inside **OS kernel-enforced macOS Seatbelt (`sandbox-exec`)** → delivers code + `unittest` evidence into isolated staging → human reviews `v1` or rejects back to exact failing stage → round 2 reuses recorded specs in `notes.md` with zero rework.

### 2. Deep Industry & Competitive Research
- **Scenario:** Multi-source desktop/CLI intelligence gathering where freshness dates and source citations cannot be hallucinated.
- **Workflow Loop:** `midplatform-director` audits existing project knowledge and freshness windows first (skipping external search when sufficient) → emits self-contained search briefs (`search_brief.md`) → `cn-trend-researcher` returns dated primary findings (`research.md`) + effective search patterns → `retro-archivist` updates searchable project memory after sign-off.

### 3. Content & Operations Multi-Stage Production
- **Scenario:** Repeatable creative/editorial production with strict brand redlines (`manual.md`) and versioned human QA.
- **Workflow Loop:** Project draws brand tone and prohibited rules solely from read-only `manual.md` → drafting/visual workers produce `v1` → human reviewer sends pinpoint revision feedback (`target_stage`) without restarting upstream work → approved `v2` locks final SHA-256 receipt before archiving reusable templates.

---

<h2 id="architecture">Architecture & Native Tool Ecosystem</h2>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/architecture/architecture-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/architecture/architecture-light.svg">
    <img src="assets/architecture/architecture-dark.svg" alt="QY Workspace Four-Layer Architecture" width="100%">
  </picture>
</p>

1. **Native Desktop Shell (`WorkbenchApp`, Swift + WebKit)**: Lightweight `arm64` host window supervising the local loopback service (`127.0.0.1:8765`) with zero external CDN dependencies.
2. **Main AI Cognitive Assembly & Read-Only Guard**: Classifies task intent, enforces bounded prompt budgets, and prevents prompt-injection privilege escalation across project boundaries.
3. **Execution Engine & Approval State Machine (`SQLite` WAL + `FTS5` + Run Events)**: Manages fenced worker attempts, crash recovery, strict terminal completion (`_verify_real_task_final_completion`), and bidirectional directory containment checks (`HTTP 400`).
4. **OS Kernel Seatbelt Sandbox & Local BYOT Adapters**: Uses Apple's built-in **macOS Seatbelt (`sandbox-exec`)** at the OS kernel layer to block unauthorized reads/writes, while probing only local binary/login existence (never exfiltrating keys).

### Bring Your Own AI Tools (Zero Resold Subscriptions)
| Tool | Readiness Tier | Verified Integration Scope | User Setup Required |
| --- | --- | --- | --- |
| **Antigravity (`agy` / Gemini)** | `L3` Full Auto CLI | Read-only Main AI planning, real-time `stream-json`, Seatbelt-isolated worker execution | Official client installed & signed in locally |
| **Codex (`codex`)** | `L3` App Server & CLI | Background execution, cancellation, session stream (*App Server / CLI transport selectable*) | Official OpenAI Codex CLI installed & authenticated |
| **DeepSeek (`dsh`)** | `L2` CLI Auto Dispatch | Isolated stage dispatch and structured text delivery when local credentials exist | Official DeepSeek CLI configured locally |
| **WorkBuddy (CN Desktop)** | `L1` Manual Handoff | Exports sanitized project-scoped Markdown handoff bundles for manual return | Desktop app installed (no unattended sandbox CLI dispatch) |
| **Claude Code / Kimi / GLM** | `L0` Probe Ready | Local executable & login readiness cleanly surfaced; configure before dispatch | Official CLI installation & authentication required |

---

<h2 id="verified-engineering-benchmarks">Verified Benchmarks: Public Beta vs. Private Full Edition</h2>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/architecture/benchmarks-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/architecture/benchmarks-light.svg">
    <img src="assets/architecture/benchmarks-dark.svg" alt="Public Beta Cognitive Comparison and Private Edition Historical Benchmarks" width="100%">
  </picture>
</p>

The figures below cover the [v2.1.0-beta.2 comparison](docs/evaluation.md) and earlier internal tests. A new score for v2.2.0-beta.1 is unavailable.

| Suite & Edition | Scope & Conditions | Key Observed Results |
| --- | --- | --- |
| **Public Beta Cognitive Comparison** *(Public Beta Edition)* | `10` paired cases spanning all 6 cognitive/safety categories via `agy` (`gemini-4-hydrogen-medium`), blind-scored by `gemini-4-neon-medium` | **Private Full:** **`11.80 / 12`** (`10/10`, `0` critical fails)<br>**Public Beta:** **`11.50 / 12`** (`10/10`, **`0` critical fails**, Intent `2.0`, Control `2.0`, delta **`-0.30`**; initial 4-way batch hit 1 HTTP/2 EOF network error on `M01` giving `10.30/12`, `12/12` on HTTP/1.1 retry) |
| **Private Full C1/C2 Reference** *(Internal Full Edition Only)* | `agy 1.5.19` (`gemini-4-hydrogen-medium`), blind-scored (`12` dev + `8` unseen holdout tasks) | Dev mean: **`9.42 → 11.58 / 12`**; Unseen holdout: **`7.50 → 12.00 / 12`**; Critical violations: **`3 → 0`** |
| **F05 CLI Host Overhead Estimation** | `20` isolated `agy_cli` runs; difference-based estimation (reported tokens minus prompt budget) | Estimated host overhead **`P50 = 16,577` / `P90 = 20,206` tokens**; informs dynamic safety margins |
| **F06 OS Kernel Seatbelt & Recovery** | Apple Silicon Mac verifying `sandbox-exec`, daemon `SIGKILL` recovery, and cross-location restore | Unauthorized cross-dir read/write blocked (`Operation not permitted`); `2/2` crash recovery passed |
| **F07 Two-Round Reuse Loop** *(Private Baseline)* | Two isolated multi-stage projects, scripted human checkpoints | **Project A:** `68 → 92 → R2 90` (`0` rework, latency `-38.5%`, `-55%` input tokens)<br>**Project B:** `76 → pass → R2 95` (`0` rework, `16/16 unittest`) |

> **Honest Verification Boundaries:** **1)** **5-user external stranger usability testing (`A17`) remains `NOT_RUN`**. **2)** **Compatibility Scope:** Mach-O targets are built with `minos 13.0` (`WorkbenchApp`) / `minos 11.0` (`arm64`), and physically verified so far ONLY on **`macOS 26.6` (Apple Silicon `arm64`)**; **`macOS 13.0–15.x` and external third-party Macs remain physically untested**. **3)** **Local Assets:** Public-beta starter templates inside `.app/Contents/Resources/seed/` are written specifically for public release; local machine files can always be inspected on disk and QY Workspace makes no claim that local starter assets are unextractable.

---

<h2 id="development-timeline">Authentic R&amp;D Timeline</h2>

Internal R&amp;D dates below come directly from the engineering handoff ledger and are explicitly separated from the first public GitHub release date:

| Date | Phase | Milestone Summary |
| --- | --- | --- |
| `2026-11-29` | Internal R&amp;D (`V2.0`) | Independent architecture audit, 16 hard-gate fixes, OS kernel `sandbox-exec` agent confinement, Main AI 4-step progressive console |
| `2026-12-04` | Internal R&amp;D (`V2.0`) | Versioned artifact snapshots, isolated trial execution, single-task cross-location backup/restore |
| `2026-12-05` | Internal R&amp;D (`V2.0`) | Native macOS Swift+WebKit host (`WorkbenchApp`), persistent event ledger, interactive canvas |
| `2026-12-06` | Internal R&amp;D (`V2.1`) | Leased execution engine (`R01–R06`), 3-tier exam gates (`F01–F08`), blinded `V1.2` cognitive calibration (`C0–C4`), release quality hardening |
| `2026-12-07` *(AM)* | Internal R&amp;D (`P01-R3`) | 6-screen minimalist onboarding, 10-step offline interactive demo, bidirectional directory isolation (`HTTP 400`), frozen baseline `b811c9598aabf5b3` |
| `2026-12-07T07:15Z` | **First Public GitHub Release (`beta.1`)** | Created `qy70/qy-workspace` and published initial `v2.1.0-beta.1` pre-release; taken offline for R8/R9 starter-asset isolation & license audit |
| `2026-12-07T09:20Z` | **Public Beta `v2.1.0-beta.2` Live** | Rebuilt standalone `.dmg` (`26,388,060` B) with dual cognitive isolation, `general_delivery.json` fix, real-examined starter `_exams/`, unified `qy-hub` CLI callback, and bundled licenses; passed 10/10 verification |
| `2026-12-17` | **Public beta `v2.2.0-beta.1`** | Pending work, delivery checks, new project routing, Codex model refresh, preference counts and keyboard controls |

---

<h2 id="quick-start">Quick Start &amp; Verified Installation</h2>

1. Get `QY-Workspace-2.2.0-beta.1-arm64.dmg` and `SHA256SUMS.txt` from the [same release](https://github.com/qy70/qy-workspace/releases/tag/v2.2.0-beta.1). In their folder, run the command below. Check for the exact filename and `OK`.
   ```bash
   shasum -a 256 -c SHA256SUMS.txt
   ```
2. **Upgrading?** [Stop the services and back up](docs/installation.md#upgrade) the previous app, the entire `~/Library/Application Support/QY Workspace/` directory and any external project folders.
3. Open the DMG and drag **QY Workspace.app** into Applications. If macOS cannot verify the developer, check the source and checksum before using **System Settings → Privacy & Security → Open Anyway**.
4. Try the offline example. For real work, connect a signed-in local tool and choose a dedicated project folder.

See full guides: [Installation](docs/installation.md) · [Quick Start](docs/quick-start.md) · [Agent Setup](docs/agent-setup.md) · [Privacy](docs/privacy.md) · [Limitations](docs/limitations.md) · [Troubleshooting](docs/troubleshooting.md)

---

## License & Security

- **License:** Copyright © 2026 QY Workspace (`qy70`). Free Public Beta proprietary software ([LICENSE.md](LICENSE.md)); complete third-party component notices (`CPython 3.11.18`, `python-build-standalone 20261201`, OpenSSL `3.5.10`, SQLite `3.54.1`, Expat, bzip2, XZ, libffi, mpdecimal) in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
- **Security Reporting:** Report vulnerabilities privately via [SECURITY.md](SECURITY.md).
