# Quick Start / 快速上手指南

## Option A — 3-Minute Offline Interactive Walkthrough (Recommended First)
No AI tool login, API quota, or real project folder is needed:
1. Open **QY Workspace** after installation.
2. Choose **Light** or **Dark** theme during the welcome tour, or click **"Try Offline Walkthrough (Zero Model Calls)"** directly on Screen 1.
3. Walk through all **10 synthetic steps**:
   - Inspect planning boundaries vs explicit authorization
   - Dispatch a simulated stage task
   - Review deliverable `v1` and practice **Reject with targeted revision feedback**
   - Compare `v1` vs `v2`, inspect verification metadata, and execute **Final Approval**
   - Review the post-approval experience candidate before marking completion (`completed_full`)
4. You can pause, reset, or reopen the walkthrough anytime from the **Module Guides / 新手引导** panel inside the top toolbar.

## Option B — Running Your First Real Project Task
1. **Connect one supported AI tool**: Install & authenticate at least one supported tool locally (see [agent-setup.md](agent-setup.md)), then click **Probe Tools** in **Tools & Connection**.
2. **Bind an isolated project directory**: Create or select a dedicated writable folder (outside `/Applications`, `~/Library/Application Support/QY Workspace/`, or shared read-only knowledge roots).
3. **Plan first in read-only mode**: Discuss requirements with Main AI in **Smart Judge / Discuss / Plan** mode. Main AI cannot mutate your workspace or launch tasks without confirmation.
4. **Authorize execution explicitly**: Toggle to **Authorized Execution**, confirm the one-turn permission dialog, and wait for stage workers to produce artifacts in isolated staging.
5. **Inspect & sign off**: Review staged files in the workspace diff/preview pane and approve only the exact deliverable revision you intend to accept. Only terminal `boss_review` sign-off unlocks post-approval experience archival (`notes.md`).

> Real execution turns invoke your locally authenticated AI CLI tools and incur your own third-party quota/usage costs. Avoid starting your very first real trial on irreplaceable production data.
