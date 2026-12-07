# Current Limitations & Verification Scope / 当前已知边界与限制

`QY Workspace` is an early **Public Beta**. Review every verified limitation before use:

1. **OS Verification Scope (`arm64` Only)**:
   - Compiled with minimum binary targets `macOS 13.0` (`WorkbenchApp`) / `macOS 11.0` (`python3.11`), for **Apple Silicon (`arm64`) only**.
   - **Physically verified only on `macOS 26.6` (`arm64`).** `macOS 13.0–15.x` and independent third-party Macs have **not** yet been physically verified.
2. **Ad-Hoc Signed (Not Apple-Notarized)**:
   - Public beta builds require one-time **System Settings → Privacy & Security → Open Anyway** authorization.
3. **Public Beta vs. Private Full Edition Cognitive Scope**:
   - To keep private R&D assets protected, public beta builds replace internal methodology masters with public-risk-acceptable guides (`11.50 / 12` vs `11.80 / 12` private control across 10 paired tasks, `0` critical fails).
   - QY Workspace makes no claim that locally stored starter assets inside `.app` are impossible to extract.
4. **External 5-Stranger Validation (`A17`) Remains `NOT_RUN`**.
5. **Bring Your Own Official AI CLI Accounts**:
   - Real AI turns depend on user-installed, user-paid official CLI accounts (`agy`, `codex`, `dsh`); network/proxy instability (such as HTTP/2 `EOF` errors from upstream endpoints) is governed by the user's CLI/network environment.
6. **Single-User Local Desktop Focus**:
   - Runs as a single-user local host (`127.0.0.1:8765`), not a multi-tenant cloud server.
