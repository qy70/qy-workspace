<p align="center">
  <img src="assets/brand/brand-icon.png" alt="QY Workspace" width="88" height="88">
</p>

<h1 align="center">QY Workspace（协同工作台）</h1>

<p align="center">
  <strong>从使用 AI，到组织 AI —— 面向本地 AI 工具用户的 macOS Apple Silicon 桌面协同工作台。</strong>
</p>

<p align="center">
  <a href="README.md">English</a> &nbsp;·&nbsp; 简体中文
</p>

<p align="center">
  <a href="https://github.com/qy70/qy-workspace/releases/tag/v2.1.0-beta.1"><img src="https://img.shields.io/badge/版本-v2.1.0--beta.1-18181b?style=flat-square" alt="Release v2.1.0-beta.1"></a>
  <img src="https://img.shields.io/badge/平台-macOS%20Apple%20Silicon-27272a?style=flat-square" alt="macOS Apple Silicon">
  <a href="LICENSE.md"><img src="https://img.shields.io/badge/协议-免费公开测试版（专有软件）-27272a?style=flat-square" alt="Free Public Beta"></a>
  <a href="https://ssrqy.cn"><img src="https://img.shields.io/badge/官网-ssrqy.cn-2f6fed?style=flat-square" alt="ssrqy.cn"></a>
</p>

<p align="center">
  <a href="https://github.com/qy70/qy-workspace/releases">下载 macOS 公测版 (DMG)</a> &nbsp;·&nbsp;
  <a href="#快速上手">快速上手</a> &nbsp;·&nbsp;
  <a href="#技术架构">技术架构</a> &nbsp;·&nbsp;
  <a href="#实证工程指标">工程实证</a> &nbsp;·&nbsp;
  <a href="https://github.com/qy70/qy-workspace/discussions">社区讨论</a>
</p>

> **发行说明：** 本仓库为 **QY Workspace（协同工作台）** 的官方公开发行、文档与反馈仓库（免费公开测试版，核心软件为专有版权），**不公开应用核心源码及内部知识原料**。

---

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/screenshots/workspace-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/screenshots/workspace-light.png">
    <img src="assets/screenshots/workspace-dark.png" alt="QY Workspace 主 AI 总管界面 —— 只读规划与显式授权" width="100%">
  </picture>
</p>

---

## 为什么做 QY Workspace？—— 从使用 AI，到组织 AI

很多高阶用户已经同时订阅了多款 AI 工具，却仍不得不在多个聊天窗口之间反复复制粘贴背景材料、重讲规则、手工追踪版本，也不确定哪一版成果才算真正审定通过。

| 传统散点用法 | QY Workspace（协同工作台） |
| --- | --- |
| 窗口割裂 —— 每次新开对话都要重讲项目定位、规范与背景 | **项目作用域隔离** —— 按需加载项目抽屉与流程记忆（`manual.md` 永久只读受保护） |
| 隐式越权 —— 模型动辄扫描无关仓库或直接修改未授权文件 | **默认只读规划** —— 主 AI 先分析对齐方案；改文件与发起任务须用户单次弹窗授权 |
| 工具绑定 —— 提示词能力与单个模型供应商死锁在一起 | **岗位与运行时解耦** —— 经考评认证的专业员工与 Skill 可跨本机不同 AI 工具复用 |
| 假完成风险 —— 草稿、前置确认或运行中任务容易误判为交付完成 | **可审计的终审闭环** —— 暂存区提交、SHA-256 交付凭证与人类终审轮次严格绑定 |

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/screenshots/architecture-team-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/screenshots/architecture-team-light.png">
    <img src="assets/screenshots/architecture-team-dark.png" alt="三层协作架构 —— 用户目标、主 AI 总管、专业员工与终审沉淀" width="92%">
  </picture>
</p>

---

## 核心能力

### 1. 默认只读规划 + 单次显式执行授权
主 AI 总台所有对话默认锁定在只读认知模式（**智能判断 / 只读讨论 / 深度研究 / 方案规划**）。只有当用户主动切换至**授权执行**并确认二次授权弹窗后，系统才签发短时效执行合同，杜绝规划讨论悄悄修改工作区。

### 2. 专业员工、方法论（Skill）与底层模型解耦
工作台把**数字员工**（明确职责边界与三级考评依据）、**Skill 技能规范**（按需渐进装配）和**执行运行时**（你电脑里已安装的官方 CLI/客户端）拆分为独立层，换用不同模型无需重写整个团队流程。

### 3. macOS Seatbelt 内核级沙箱隔离与暂存区两阶段提交
后台阶段执行器通过 macOS `sandbox-exec` 在内核层限制读写范围——只允许写入当前任务的独立暂存与信箱目录，拒绝读取跨项目隐私内容与原始数据库文件。阶段产物校验 SHA-256 一致后才进入待审视图；只有终审通过后，复盘归档才按任务标记写入项目笔记。

### 4. 结构化跨工具交接包 + 三分钟零请求离线体验
支持生成脱敏且绑定项目域的 Markdown 交接包，方便与仅支持桌面客户端的工具配合。首次启动还内置 **10 步离线交互演练**（**零模型调用、零网络请求、零正式数据写入**），完整走一遍规划、退回修改、v1/v2 对比与终审确认。

---

<h2 id="技术架构">技术架构</h2>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/architecture/architecture-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/architecture/architecture-light.svg">
    <img src="assets/architecture/architecture-dark.svg" alt="QY Workspace 四层技术架构图" width="100%">
  </picture>
</p>

1. **原生桌面壳（`WorkbenchApp`，Swift + WebKit）**：轻量级 arm64 原生窗口托管本地服务与 Web 界面，零外部 CDN 依赖。
2. **认知装配与防注入层**：依据任务意图控制上下文预算与规范装载，阻断提示词绕过只读边界。
3. **可信执行与终审账本层（`SQLite` + Run Events）**：租约防并发、暂存两阶段提交、异常中断恢复、严苛单任务终审判定（`_verify_real_task_final_completion`）与双向目录防重叠检查。
4. **Seatbelt 沙箱与本地工具适配层**：仅只读探查工具可用性与登录状态（绝不读取或外传用户密钥），严格执行系统级目录边界。

---

## 本机 AI 工具兼容情况（用户自备官方工具）

QY Workspace 调度你电脑上已安装并登录的官方工具。**免费公测版不捆绑第三方模型，不转售个人订阅，也不承担任何模型 API/订阅调用费用。**

| 工具 | 连接等级 | 已验证协作范围 | 用户前提条件 |
| --- | --- | --- | --- |
| **Antigravity (`agy` / Gemini)** | `L3` 全自动直连 | 主 AI 只读规划、实时流式进度、后台沙箱阶段自动执行 | 需本机已安装官方客户端并完成登录 |
| **Codex (`codex`)** | `L3` 原生通道直连 | 全自动后台执行、中止与流式通道（支持切换 App Server / CLI） | 需本机已安装 Codex CLI 并完成官方认证 |
| **DeepSeek (`dsh`)** | `L2` CLI 自动派单 | 在本机配置并完成登录后支持隔离执行与文本产出 | 需本机已配置 DeepSeek CLI |
| **WorkBuddy（桌面版）** | `L1` 人工配合 | 生成脱敏、限定项目作用域的跨工具交接包人工转交 | 需本机已安装桌面客户端（不支持后台直调） |
| **Claude Code / Kimi / GLM** | `L0` 探测就绪态 | 支持自动探查本机安装与登录就绪状态 | 使用前需按官方指引完成安装与登录 |

---

<h2 id="实证工程指标">实证工程指标（附测试条件与边界）</h2>

以下数据均来自本工程隔离沙箱及独立核验套件的实测记录，并如实列出测试模型、样本量与边界条件，不夸大为跨所有第三方的通用承诺：

| 验证项目 | 实验范围与条件 | 实测结果摘要 |
| --- | --- | --- |
| **C1/C2 认知控制盲评实验** | 基于 `agy 1.5.19`（`gemini-4-hydrogen-medium`），由独立盲评模型 `gemini-4-neon-medium` 匿名评分（12 题开发集 + 8 题未见集） | 开发集均分 **`9.42 → 11.58 / 12`**，效率 **`1.08 → 1.92`**；未见集 **`7.50 → 12.00 / 12`**；跨仓严重越界 **`3 → 0`** |
| **F05 Token 宿主开销实测校准** | 20 次真实 `agy_cli` 隔离采样测量不可观察 CLI 宿主系统开销 | 实测宿主开销 **`P50 = 16,577` / `P90 = 20,206` tokens**，按此引入动态安全余量提示而非虚标严格全局上限 |
| **F06 Mac 实机 Seatbelt 隔离** | Apple Silicon 实机验证内核级 `sandbox-exec`、守护进程强杀恢复与异地备份还原 | 未授权读写触发内核 `Operation not permitted`；2 轮强杀恢复通过；异地还原一致性核验通过 |
| **F07 两轮持续成长闭环** | 2 个隔离多阶段项目（`overseas_ai_freelance` / `real_sw_delivery`），由自动化测试脚本代点终审卡点 | 第 2 轮返工率 **`1 → 0`**；项目 A 耗时 **`208.38s → 128.09s`**（`68 → 90` 分），项目 B 评分 **`76 → 95`** 且全量单测一次通过 |
| **P01-R3 候选冻结基线 (`b811c9598aabf5b3`)** | **18/18** 核心 Python 套件 + **9/9** 前端交互测试 + 真实 `gemini-4-hydrogen` 全链路任务 `T1207-133930-5b927e76beec` | 双向目录隔离（`HTTP 400`）、终审 SHA-256 绑定及终审后复盘写入 `notes.md` 端到端闭环实证通过 |

> *诚实边界说明：* **5 名外部陌生用户的独立盲测试用（`A17`）在公测版公开发行前仍为「待执行（NOT_RUN）」**，将在后续公测反馈期如实收集并更新记录。

---

<h2 id="快速上手">快速上手（macOS Apple Silicon）</h2>

### 系统要求
- **系统与架构**：仅支持 **macOS 13.0 (Ventura) 及以上版本**，且限 **Apple Silicon (`arm64`)** 芯片设备。
- **工具前提**：建议至少在本机安装并登录 **1 款** 受支持的 AI 工具；或先通过内置 **3 分钟离线交互体验**（零模型调用）熟悉全部工作流。

### 安装与校验（`v2.1.0-beta.1`）
1. 前往 [GitHub Releases](https://github.com/qy70/qy-workspace/releases/tag/v2.1.0-beta.1) 下载 `QY-Workspace-2.1.0-beta.1-arm64.dmg` 与 `SHA256SUMS.txt`。
2. 挂载镜像前先校验哈希摘要：
   ```bash
   shasum -a 256 -c SHA256SUMS.txt --ignore-missing
   ```
3. 打开 `.dmg`，将 **QY Workspace.app** 拖入 `/Applications/`（应用程序目录）。
4. 双击启动 **QY Workspace**：
   - 可先完整浏览 **6 屏极简品牌引导**（切换浅色/深色主题、检查本机工具就绪度），或直接点选 **「先体验离线示例（零模型调用）」**；
   - 建立首个真实项目时，选择一个独立于应用和系统目录之外的本地文件夹作为项目工作区。

> **Gatekeeper 首次启动提示（Ad-hoc 签名公测版）：** 本公测版采用本地 Ad-hoc 签名，**未配置付费 Apple 公证**。首次打开若提示无法验证开发者，请前往 **系统设置 → 隐私与安全性 → 仍要打开** 放行（严禁使用 `sudo` 或关闭系统安全保护）。详细步骤见 [docs/installation.md](docs/installation.md)。

---

## 隐私与本地优先说明

- **默认本地落盘**：项目知识库、SQLite 运行状态、任务档案与引导偏好均保存在本机用户应用支持目录，默认不开启远程统计遥测。
- **真实协作并非物理断网**：当你选择已连接 AI 工具并主动点击发送时，所选提示词与绑定项目的必要上下文会发送至对应 AI 服务商（遵守你的账号协议与额度计费）。
- **零凭据采集**：本机工具探针仅检查程序与登录态是否存在，绝不读取、存储或上传明文密码、API Key 与私有会话。
- **安全漏洞上报**：发现安全缺陷请勿直接发公开 Issue，请通过 [SECURITY.md](SECURITY.md) 中的私密渠道提交。

---

## 反馈渠道与官网

- **官方网站**：[ssrqy.cn](https://ssrqy.cn) *（QY Workspace 专属官网板块将在下阶段独立重构上线）*
- **缺陷与建议**：[GitHub Issues](https://github.com/qy70/qy-workspace/issues)
- **经验交流与问答**：[GitHub Discussions](https://github.com/qy70/qy-workspace/discussions)
- **已知局限与排障**：[docs/limitations.md](docs/limitations.md) · [docs/troubleshooting.md](docs/troubleshooting.md)

---

## 许可协议

Copyright © 2026 QY Workspace (`qy70`).  
**QY Workspace** 以 **免费公开测试专有协议（Free Public Beta Proprietary License）** 发布：测试期间允许个人及团队内部免费安装评估，禁止未经授权的再分发、逆向工程及商业转售。完整许可与第三方声明请查阅 [LICENSE.md](LICENSE.md) 与 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
