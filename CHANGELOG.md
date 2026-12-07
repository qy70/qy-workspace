# Changelog

All notable releases and verified engineering milestones for **QY Workspace (`qy-workspace`)** are recorded here.

## `v2.1.0-beta.1` — 2026-12-07 (Pre-release / macOS Apple Silicon Public Beta)

Based on frozen engineering baseline `b811c9598aabf5b3` (`P01-R3` final sign-off).

### Highlights
- **Standalone macOS Apple Silicon `.dmg` (`QY-Workspace-2.1.0-beta.1-arm64.dmg`)**:
  - Bundles self-contained CPython `3.11.18` (`astral-sh/python-build-standalone 20261201`) + Cython-compiled arm64 Mach-O engine binaries (`*.cpython-311-darwin.so`), zero Xcode CLI Tools or system Python required on target Macs.
  - Native Swift + WebKit desktop wrapper (`QY Workspace.app`, `macOS 13.0+`) storing writable user data safely inside `~/Library/Application Support/QY Workspace/`.
  - Ships with clean generic starter pack (`3` digital employees: `midplatform-director`, `cn-trend-researcher`, `retro-archivist`; `new_project` and `general_delivery` pipelines).
- **Onboarding & Safety Foundations (from P01-R3)**:
  - 6-screen minimalist onboarding with Dark/Light theme switcher, CLI readiness probe, and **10-step offline interactive walkthrough** (zero model calls).
  - Read-only Main AI modes by default (`Smart Judge / Discuss / Research / Plan`) + single-turn execution authorization modal.
  - Bidirectional directory containment checks rejecting parent/child overlaps with shared read-only knowledge or internal app directories (`HTTP 400`).
  - Strict single-task final completion verification (`_verify_real_task_final_completion`) binding formal artifact SHA-256 digests and terminal `boss_review` approvals before updating experience notes.

### Known Limitations
- **Ad-hoc signed only (`D1`)**: Not notarized with Apple Developer ID; first open requires **System Settings → Privacy & Security → Open Anyway**.
- **Apple Silicon (`arm64`) only** (`macOS 13.0+`). Intel Macs, Windows, and Linux are unsupported in this beta.
- **5-user external stranger validation (`A17`)**: Still `NOT_RUN` prior to public beta launch; usability feedback is actively collected via Discussions/Issues.
