# Architecture Overview / 技术架构概览

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/architecture/architecture-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="../assets/architecture/architecture-light.svg">
    <img src="../assets/architecture/architecture-dark.svg" alt="QY Workspace Architecture" width="100%">
  </picture>
</p>

## Layered Design

1. **Native Host Shell (`WorkbenchApp` — Swift + WebKit, `arm64`)**
   - Manages the single-window macOS desktop host and local loopback lifecycle (`127.0.0.1:8765` by default).
   - Serves bundled HTML/CSS/JavaScript assets locally with zero external CDN dependencies.
2. **Cognitive Assembly & Mode Isolation Layer**
   - Enforces read-only Main AI modes (`Smart Judge / Discuss / Research / Plan`) by default.
   - Emits explicit short-lived outbox grants only when the user confirms single-turn **Authorized Execution**.
   - Assembles bounded project drawers (`profile.md`, read-only `manual.md`, `notes.md`, task brief) and role Skills without exposing unrelated project folders.
3. **Trusted Execution & Approval State Machine (`SQLite` WAL + `FTS5` + Run Events)**
   - Uses fenced worker leases (`attempt_id` + `fencing_token`), persistent `external_intents`, and two-phase staging-to-formal artifact commits.
   - Enforces strict project path bidirectional containment (`HTTP 400` on shared read-only knowledge or internal directory overlap).
   - Verifies single-task terminal completion (`_verify_real_task_final_completion`): binds deliverable SHA-256 digests, active revision, and terminal `boss_review` approval before allowing retrospective knowledge commits.
4. **OS Sandbox & Local Tool Adapters (`sandbox-exec`)**
   - Confines background stage worker processes using macOS Seatbelt (`confined_command`), allowing writes strictly within task staging/outbox scopes while blocking cross-project reads and `manual.md` writes at the kernel boundary.

*Note: This document describes the verified conceptual architecture and safety boundaries implemented in `v2.1.0-beta.1` (built from baseline `b811c9598aabf5b3`). Proprietary source code, prompts, and internal cognitive packs are not disclosed in this public repository.*
