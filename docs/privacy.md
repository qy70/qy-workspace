# Privacy & Data Boundary / 隐私与数据边界

## 1. Local Storage on Your Mac
- **Application data directory:** `~/Library/Application Support/QY Workspace/`
  - Stores seeded starter config (`06_运行数据/config.json`), prompts/skills/pipelines (`03_智能体资产/`), SQLite database (`data/workbench.db`), task logs/briefs (`data/`), and local service logs (`_web.log`, `_daemon.log`).
- **Bound project folders:** Only the isolated directories you explicitly bind when creating projects.

## 2. Telemetry & Network Behavior
- **Zero built-in product telemetry or analytics** inside `QY Workspace`.
- **Offline 10-step walkthrough** runs with **zero model calls and zero network requests**.
- **Local Web UI** serves self-contained assets over `127.0.0.1:8765` with zero external CDN fetches.

## 3. Data Sent During Real AI Turns
- Selecting a connected AI tool and clicking Send in Main AI or running a workflow stage sends your prompt, assembled project context, and system cognitive rules via your local CLI (`agy`, `codex`, `dsh`, etc.) to that AI provider under **your own account and vendor terms**.
- Do not bind folders containing sensitive secrets for initial testing.

## 4. Credential Handling
- Tool readiness probes check executable existence and auth status markers only; plaintext API keys and OAuth tokens are never ingested into `workbench.db` or uploaded by QY Workspace.
