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
   - Supervises local loopback `http://127.0.0.1:8765` and bundles UI assets locally with zero external CDN requests.
2. **Main AI Cognitive Assembly & Mode Isolation Layer**
   - Locks Main AI conversations in read-only cognitive modes (`Smart Judge / Discuss / Research / Plan`) by default; file mutations and task dispatches require explicit single-turn confirmation.
   - Assembles bounded project drawers (`profile.md`, read-only `manual.md`, `notes.md`) and certified employee SOPs/Skills without leaking unrelated folders.
3. **Trusted Execution & Approval Ledger (`SQLite` WAL + `FTS5` + Run Events)**
   - Fenced worker leases (`attempt_id` + `fencing_token`), daemon crash (`SIGKILL`) auto-recovery, two-phase staging commits, and bidirectional project directory containment (`HTTP 400`).
   - Terminal completion verification (`_verify_real_task_final_completion`) binds deliverable SHA-256 digests and final human review before writing post-approval retrospective notes.
4. **OS Kernel Sandbox & Local BYOT Adapters (`sandbox-exec`)**
   - Uses Apple's **OS kernel-enforced macOS Seatbelt (`sandbox-exec`)** profiles (`confined_command`) so background workers can write strictly inside authorized task staging/outbox paths and cannot read unrelated private folders or mutate `manual.md`.

## Changes in v2.2

Home and project pages share pending items. Delivery Center checks each batch against the accepted revision, review receipt and file digests. A mismatch puts the batch on hold. External sharing has a separate authorization step.

The system audit checks the database without resuming paused work. Restore verification checks file integrity and reports a separate startup result in an isolated directory.

The diagram illustrates the v2.1.0-beta.2 architecture. It carries no external security certification.
