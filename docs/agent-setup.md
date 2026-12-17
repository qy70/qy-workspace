# AI Tool Setup & Compatibility / 本机工具接入说明

QY Workspace follows a **Bring Your Own Tools (BYOT)** architecture: it detects and coordinates official AI CLI or desktop tools you already install and authenticate locally. **Free Public Beta does not bundle vendor keys or resell subscriptions.**

## Supported Integration Matrix

| Tool | Readiness Tier | Verified Capabilities | Official Setup & Requirements |
| --- | --- | --- | --- |
| **Antigravity (`agy` / Gemini)** | `L3` Full Auto CLI | Read-only Main AI planning, real-time `stream-json` progress, Seatbelt-isolated stage execution | Official `agy` CLI installed & signed in locally |
| **Codex (`codex`)** | `L3` Full Auto (App Server / CLI) | Background stage dispatch, clean cancellation, streaming output (transport selectable in Settings) | Official OpenAI `codex` CLI installed & authenticated (`OPENAI_API_KEY` or official login) |
| **DeepSeek (`dsh`)** | `L2` CLI Auto Dispatch | Isolated stage execution & structured artifact output | Official `dsh` CLI configured & authenticated locally |
| **WorkBuddy (Desktop)** | `L1` Manual Handoff | Exports sanitized, project-scoped Markdown handoff bundles for copy/paste collaboration | Official desktop app installed (no unattended background CLI sandbox dispatch) |
| **Claude Code / Kimi / GLM** | `L0` Probe Ready | Local CLI path & login readiness detection surfaced clearly in Tool Settings | Requires installing & authenticating vendor CLI; manual handoff supported cleanly |

## Refresh the Codex model list / 刷新 Codex 模型列表

After changing accounts or updating the CLI, select **刷新 Codex 模型列表** on Home or in the main chat. The workbench asks the local Codex client for models available to your account. Discovery makes no inference request. If refresh fails, the app can display a cached or fallback list with a warning. Model names and available reasoning levels depend on the client and account.

更换账号或更新 CLI 后，在首页或主对话点击 **刷新 Codex 模型列表**。刷新失败时请留意缓存提示。模型和可用推理强度取决于本机客户端与账号权限。回执会分别列出请求的型号和工具实际回报的型号，未回报时无法据此确认实际使用的模型。

## Security Boundary for Tool Probing
- Probes **only** verify CLI executable presence, basic health/version output, and login-state existence (e.g., whether an auth store/env marker is present).
- Plaintext tokens, session cookies, and private auth directories are **never** ingested into QY Workspace project context or uploaded anywhere.
- If a tool reports detected (`L0`) without verified login or autonomous CLI support, QY Workspace stops cleanly with an actionable hint rather than silently falling back to another account or provider.
