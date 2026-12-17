# Privacy & Data Boundary / 隐私与数据边界

## 1. Local Storage on Your Mac
- **Application data directory:** `~/Library/Application Support/QY Workspace/`
  - Stores seeded starter config (`06_运行数据/config.json`), prompts/skills/pipelines (`03_智能体资产/`), SQLite database (`data/workbench.db`), task logs/briefs (`data/`), and local service logs (`_web.log`, `_daemon.log`).
- **Bound project folders:** Only the isolated directories you explicitly bind when creating projects.

## 2. Telemetry & Network Behavior
- **Zero built-in product telemetry or analytics** inside `QY Workspace`.
- **Offline 10-step walkthrough** uses a local example and makes no model calls. A connected Codex client can separately request a list of available models.
- **Local Web UI** serves self-contained assets over `127.0.0.1:8765` with zero external CDN fetches.

## 3. Data Sent During Real AI Turns
- Selecting a connected AI tool and clicking Send in Main AI or running a workflow stage sends your prompt, assembled project context, and system cognitive rules via your local CLI (`agy`, `codex`, `dsh`, etc.) to that AI provider under **your own account and vendor terms**.
- Chat turns can include workspace preferences and, when bound to a project, that project’s preferences. The app shows how many entries fit in the prompt. A long request may leave room for fewer preferences. The public package includes a generic starter template.
- Chat prompts may remain in local session records. Keep credentials and sensitive data out of projects, preferences, prompts and shared diagnostics.
- 发送时，工作台会把本轮选中的通用偏好和当前项目偏好随提示交给所选工具。侧栏显示实际带入的条数。提示可能保留在本机会话记录里，请勿将凭据写入偏好或对话。

## 4. Credential Handling
- Tool readiness probes check executable existence and auth status markers only; plaintext API keys and OAuth tokens are never ingested into `workbench.db` or uploaded by QY Workspace.
