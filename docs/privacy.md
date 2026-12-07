# Privacy & Data Handling / 隐私与数据边界说明

## 1. Local Data Directories on Your Mac
When you run **QY Workspace**, all configuration, databases, and logs created by the app reside locally under your user account:
- `~/Library/Application Support/QY Workspace/`
  - `06_运行数据/config.json` — tool settings & workspace layout references
  - `06_运行数据/项目注册/` — registered project manifests
  - `03_智能体资产/` — starter Skills, workflow definitions, prompts
  - `data/workbench.db` — local SQLite WAL ledger (`runs`, `approvals`, `run_events`, knowledge index)
  - `data/_web.log`, `data/_daemon.log` — local loopback service logs
- **Bound Project Directories**: Only the isolated folders you explicitly register when creating projects.

## 2. Telemetry & Network Requests
- **No remote product telemetry or analytics** are built into `QY Workspace` (`v2.1.0-beta.1`).
- **Offline Walkthrough Mode:** Makes **zero** model calls and **zero** external network requests.
- **Web UI:** Served exclusively over `http://127.0.0.1:8765` with zero external CDN/font/script fetches.

## 3. Data Shared During Real AI Execution Turns
- Launching a real AI turn (Main AI chat or executing a workflow stage) is **not** offline: **QY Workspace** passes your selected prompt, stage instructions, and bounded project context files to whichever external AI tool (`agy`, `codex`, `dsh`, etc.) you chose to invoke on that turn.
- Data transmitted to that vendor is governed by your own account, plan, and vendor privacy policy.
- Always authorize tool execution intentionally and avoid binding folders containing sensitive secrets or unrelated personal data.

## 4. Credential Safety & Logs
- Tool probes inspect executable existence and auth status flags only—plaintext API keys, passwords, and raw OAuth credentials are **never** collected, persisted in `workbench.db`, or uploaded.
- Before sharing any diagnostic snippet on GitHub Issues, redact `/Users/<username>` paths and inspect for accidental workspace text.
