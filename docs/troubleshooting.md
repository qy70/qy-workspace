# Troubleshooting / 常见问题排查

## 1. "QY Workspace cannot be opened because the developer cannot be verified"
This is expected on first launch because `v2.2.0-beta.1` is ad-hoc signed without paid Apple notarization:
- Click **Done** on the warning dialog.
- Open **System Settings → Privacy & Security**, scroll down, and click **Open Anyway** next to **QY Workspace**.
- Do **not** disable SIP or Gatekeeper globally (`sudo spctl --master-disable` is unsafe and unnecessary).

## 2. "端口 8765 正由另一个工作台实例占用" / Port 8765 Conflict
- Only one **QY Workspace** backend should listen on `127.0.0.1:8765` at a time.
- Wait for current work to finish. Quit the previous instance, then [stop its background services](installation.md#upgrade) before reopening **QY Workspace.app**. Leave unrelated services alone.
- Advanced / QA testing only: set `QY_WORKBENCH_PORT=<free_port>` in environment before invoking `Contents/MacOS/launch --services-only`.

## 3. Project Creation Returns `HTTP 400` ("Directory Overlap / Containment Rejected")
- **Intentional security guard:** QY Workspace blocks binding any project workspace that overlaps with internal application storage (`~/Library/Application Support/QY Workspace/`), another registered project, or the shared read-only knowledge base (either subdirectories **or** parent directories containing them).
- Pick a clean, dedicated folder such as `~/Documents/Projects/my-first-project`.

## 4. Connected AI Tool Shows Detected (`L0`) or Missing Credentials
- A detected CLI binary on `PATH` does not guarantee active login or valid quota.
- Open the vendor's official CLI directly in Terminal (e.g., check `agy` or `codex` login status) and re-click **Probe Tools** in **QY Workspace**.

## 5. Logs & Safe Diagnostics Reporting
- Runtime logs live inside `~/Library/Application Support/QY Workspace/data/_web.log` and `_daemon.log`.
- Before posting logs to [GitHub Issues](https://github.com/qy70/qy-workspace/issues), strip your local macOS username paths (`/Users/<name>`) and verify no confidential files appear.
