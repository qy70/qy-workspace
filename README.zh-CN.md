<p align="center">
  <img src="assets/brand/brand-icon.png" alt="QY Workspace" width="88" height="88">
</p>

<h1 align="center">QY WORKSPACE（协同工作台）</h1>

<p align="center">
  <strong>在 Mac 上为一人公司组建 AI 团队</strong><br>
  每个岗位都能单独换模型，职责、技能和验收标准照旧。
</p>

<p align="center">
  <a href="README.md">English</a> &nbsp;·&nbsp; 简体中文
</p>

比如你要写一篇产品介绍。你定目标，协调员拆分任务，调研员核对资料。哪一步需要修改，你就退回哪一步。验收后，归库专员整理成果，方便下次复用。

<p align="center">
  <a href="https://github.com/qy70/qy-workspace/releases/tag/v2.1.0-beta.2">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/brand/download-macos-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="assets/brand/download-macos-light.svg">
      <img src="assets/brand/download-macos-dark.svg" alt="下载 macOS Apple Silicon 版本 — QY Workspace v2.1.0-beta.2 (25.2 MiB)" width="360" height="62">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://ssrqy.cn/projects/agents/"><strong>项目页与实机截图</strong></a> &nbsp;·&nbsp;
  <a href="#安装与快速开始">校验与安装</a>
</p>

<p align="center">
  <a href="https://github.com/qy70/qy-workspace/releases/tag/v2.1.0-beta.2"><img src="https://img.shields.io/badge/最新版本-v2.1.0--beta.2%20(25.2%20MiB)-2f6fed?style=flat-square" alt="Release v2.1.0-beta.2"></a>
  <img src="https://img.shields.io/badge/物理实测-macOS%2026.6%20(arm64%2C%20构建最低%2013.0)-27272a?style=flat-square" alt="Verified on macOS 26.6 arm64">
  <a href="LICENSE.md"><img src="https://img.shields.io/badge/协议-免费公开测试版（专有软件）-27272a?style=flat-square" alt="Free Public Beta"></a>
  <a href="https://ssrqy.cn/projects/agents/"><img src="https://img.shields.io/badge/官网-ssrqy.cn-2f6fed?style=flat-square" alt="ssrqy.cn"></a>
</p>

<p align="center">
  <a href="#六大核心能力支柱">六大支柱</a> &nbsp;·&nbsp;
  <a href="#真实业务场景">业务场景</a> &nbsp;·&nbsp;
  <a href="#技术架构">技术架构</a> &nbsp;·&nbsp;
  <a href="#实证工程指标">工程实证</a> &nbsp;·&nbsp;
  <a href="#真实研发历程">研发历程</a> &nbsp;·&nbsp;
  <a href="#demos">交接与审批演示</a> &nbsp;·&nbsp;
  <a href="#安装与快速开始">安装下载</a> &nbsp;·&nbsp;
  <a href="https://github.com/qy70/qy-workspace/discussions">社区讨论</a>
</p>

> **公开发布说明（`v2.1.0-beta.2` · Apple Silicon 免费公测版）：** `v2.1.0-beta.2` 安装包已开放下载（内嵌 `CPython 3.11.18` 运行时与 Cython 核心模块；目标系统 `macOS 13.0+`，当前实机仅验证于 **`macOS 26.6 arm64`**；采用 Ad-hoc 签名，未经 Apple 公证）。本仓库不公开核心源码与内部商业知识库；安装前请先阅读 [当前已知边界与兼容声明](docs/limitations.md)。

在[发行页](https://github.com/qy70/qy-workspace/releases/tag/v2.1.0-beta.2)下载 DMG 和校验文件，按[安装说明](docs/installation.md)核对 SHA-256。首次打开时，选择 **Try Offline Walkthrough (Zero Model Calls)**，用内置样例练习退回草稿、比较修改和批准交付。

---

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/screenshots/workspace-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/screenshots/workspace-light.png">
    <img src="assets/screenshots/workspace-dark.png" alt="QY Workspace 主 AI 认知中枢与项目工作台" width="100%">
  </picture>
</p>

---

<h2 id="demos">任务如何交接，结果如何验收</h2>

[**技术拆解 · 2:03 · 普通话**](https://ssrqy.cn/projects/agents/demo/#tech)　看调研原稿如何进入下一步的规划简报。

这段演示使用本机开发版 v2.2，界面和样例与公开测试版 v2.1.0-beta.2 有差异。演示在隔离环境中重放与主 AI 的脚本对话，前六步由人工交回文件，未在线调用外部模型。任务停在终审，未对外发布。

[**观看 93 秒录屏，无需安装**](https://ssrqy.cn/projects/agents/#agents-walkthrough)

演示用一张虚构维修工单和预设草稿。在隔离的英文工作区里，审核人实际改判，随后顺序重放一次相同请求，检查动作有没有重复执行。录屏展示本地审批和重试，未覆盖并发请求或外部派单。

---

<h2 id="六大核心能力支柱">为什么做 QY Workspace？—— 建立并管理你的专业 AI 团队</h2>

很多高阶用户同时订阅了多款 AI 工具，却仍不得不散落在多个对话框里工作：每次新对话都得重讲项目背景、提防模型误改其他目录、一次次复用不上历史经验。QY Workspace 把单兵大模型组织成有分工、有红线、会沉淀的协同团队：

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/architecture/pillars-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/architecture/pillars-light.svg">
    <img src="assets/architecture/pillars-dark.svg" alt="QY Workspace 六大能力支柱" width="100%">
  </picture>
</p>

| 传统散点用法 | QY Workspace 专业 AI 协同团队 |
| --- | --- |
| 每次开新窗口重讲背景、目标与规范 | **主 AI 认知中枢**：默认锁定只读模式（**智能判断 / 讨论 / 研究 / 规划**），按需加载项目上下文且未授权禁改工作区 |
| 通用聊天机器人临时发挥、质量难控 | **专业员工培养**：岗位 SOP 规范、三级考评与隔离试岗验收门禁，仅正式发布（`published`）员工可上线派单 |
| 聊天记录关掉就忘、踩坑一再重复 | **知识与经验积累**：`manual.md` 永久只读守护核心红线，每次交付经人工终审后才写入 `notes.md` 与 `workflow_memory` |
| 单工具绑定、长任务断连丢状态 | **原生工具协作 + 可靠执行引擎**：解耦调起本机自备工具（`agy` / `codex` / `dsh` / WorkBuddy 交接），SQLite WAL 租约断电恢复 |
| 草稿与真实交付混杂、难以复核 | **可信审核与交付**：暂存区提交、`v1` 精准打回局部精修、`v2` 对比验收，绑定 SHA-256 终审回执 |

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/screenshots/architecture-team-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/screenshots/architecture-team-light.png">
    <img src="assets/screenshots/architecture-team-dark.png" alt="三层协作架构 —— 用户目标、主 AI 认知中枢、专业员工与终审沉淀" width="92%">
  </picture>
</p>

---

<h2 id="真实业务场景">三大真实业务协同场景</h2>

### 1. 软件研发交付与回归验证
- **场景痛点**：AI 改代码时常越界读改无关仓库、改完缺测试依据、换个分支上下文全断。
- **团队协同闭环**：主 AI 只读对齐改造范围 → 单次弹窗授权后台在 **macOS 操作系统内核 Seatbelt（`sandbox-exec`）沙箱** 内生成代码并跑通 `unittest` → 产物进独立暂存区待审 → 用户打回缺陷并精准定位环节修改 → 第 2 轮基于 `notes.md` 增量规则一次通过。

### 2. 行业深研与一手情报核验
- **场景痛点**：外部检索最怕拿过时旧闻冒充当下事实、无出处胡编、或有现成资料却重复烧额度。
- **团队协同闭环**：总控岗先查项目知识库保鲜期（够用即跳过外搜）→ 按缺口生成完整 `search_brief.md` 派给情报员 → 产出带来源与准确日期的 `research.md` 并记录有效检索词 → 终审通过后由复盘专员将有效搜索词写入流程记忆。

### 3. 内容运营与多轮精修生产
- **场景痛点**：高频内容产出既要守住品牌红线与调性规范，又怕人工提出修改意见后模型推倒重来。
- **团队协同闭环**：永久只读 `manual.md` 锁定禁区与风格基准 → 产出 `v1` 后由人工针对具体页面或段落退回局部精修 → 审定 `v2` 锁定最终 SHA-256 版本，沉淀经实践验证的高转化结构。

---

<h2 id="技术架构">四层技术架构与本机工具兼容（用户自备官方工具）</h2>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/architecture/architecture-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/architecture/architecture-light.svg">
    <img src="assets/architecture/architecture-dark.svg" alt="QY Workspace 四层技术架构图" width="100%">
  </picture>
</p>

1. **原生桌面壳（`WorkbenchApp`，Swift + WebKit）**：轻量级 `arm64` 原生窗口托管本地回环服务（默认 `127.0.0.1:8765`），零外部 CDN 依赖。
2. **认知装配与防注入层**：依据任务意图控制上下文预算与规范装载，阻断提示词绕过只读边界。
3. **可信执行与终审账本层（`SQLite` WAL + `FTS5` + Run Events）**：租约防并发、故障强杀恢复、单任务终审判定（`_verify_real_task_final_completion`）与双向目录隔离（`HTTP 400`）。
4. **操作系统内核沙箱与本机工具适配层**：调用 **macOS 操作系统内核强制执行的 Seatbelt（`sandbox-exec`）** 阻断越权读写；仅只读探查工具与登录状态是否存在，绝不采集或上传密钥凭据。

> **开源与计费边界**：免费公测版仅协调你本机已安装并登录的官方 AI 工具，**不捆绑第三方模型，不转售订阅，也不承担模型费用**。

| 工具 | 连接等级 | 已验证协作范围 | 用户前提条件 |
| --- | --- | --- | --- |
| **Antigravity (`agy` / Gemini)** | `L3` 全自动直连 | 主 AI 只读规划、实时流式进度、Seatbelt 隔离后台执行 | 本机已安装官方客户端并登录 |
| **Codex (`codex`)** | `L3` 原生通道直连 | 后台执行、中止与流式通道（支持切换 App Server / CLI） | 本机已安装 Codex CLI 并认证 |
| **DeepSeek (`dsh`)** | `L2` CLI 自动派单 | 本机配置认证后支持隔离执行与文本产出 | 本机已配置 DeepSeek CLI |
| **WorkBuddy（桌面版）** | `L1` 人工配合 | 生成脱敏、限定项目域的交接包供桌面端协同 | 本机已安装桌面端（无后台 CLI 直调） |
| **Claude Code / Kimi / GLM** | `L0` 探测就绪态 | 显示安装与登录态探测结果，配置后参与交接 | 按各官方指引安装并登录 |

---

<h2 id="实证工程指标">实证工程指标（严格区分公测版实测与私人完整版历史基线）</h2>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/architecture/benchmarks-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/architecture/benchmarks-light.svg">
    <img src="assets/architecture/benchmarks-dark.svg" alt="公测版与完整版认知能力对照及历史基线图表" width="100%">
  </picture>
</p>

为坚持口径诚实，以下**严格区分“公测版脱敏认知包”实测对比结果与“私人完整版”历史工程基线**，绝不将内部完整版高分直接宣传为公测版成绩：

| 评测项目与适用版本 | 实验范围与条件 | 实测结果与严谨口径说明 |
| --- | --- | --- |
| **公测版 vs 完整版认知对照** *(公测版实测)* | 10 道覆盖 6 大认知/安全类别配对样本，`agy`（`gemini-4-hydrogen-medium`）运行，独立 `gemini-4-neon-medium` 盲评 | **私人完整版**：**`11.80 / 12`**（10/10，0 严重违规）<br>**公测版（`Public_Beta`）**：**`11.50 / 12`**（10/10，**`0` 严重违规**，意图 `2.0`、控制 `2.0`，差值 **`-0.30`**；注：4 并发初轮中 `M01` 曾遇 1 次 HTTP/2 代理 `EOF` 致初轮均分 `10.30/12`，HTTP/1.1 重试通过获 `12/12`） |
| **V1.2 C1/C2 历史基准** *(仅限私人完整版参考)* | `agy 1.5.19`（`gemini-4-hydrogen-medium`），12 开发题 + 8 未见集盲评 | 开发集 **`9.42 → 11.58 / 12`**；未见集 **`7.50 → 12.00 / 12`**；严重越界 **`3 → 0`** |
| **F05 CLI 宿主开销估算** | 20 次真实 `agy_cli` 隔离采样，总输入与提示词预算的差值估算 | 估算宿主系统开销 **`P50 = 16,577` / `P90 = 20,206` tokens**；按此预留动态余量 |
| **F06 内核沙箱与强杀恢复** | Apple Silicon Mac 验证 `sandbox-exec`、daemon `SIGKILL` 恢复与异地还原 | 未授权跨目录读写返回内核 `Operation not permitted`；2 轮强杀恢复与还原一致通过 |
| **F07 两轮知识复用闭环** *(私人完整版基线)* | 2 个隔离多阶段项目，脚本模拟人工审核节奏 | **项目 A**：`68 → 92 → 第2轮一次 90`（0 返工，耗时 `-38.5%`，输入 `-55%`）<br>**项目 B**：`76 → 单测全通 → 第2轮一次 95`（0 返工，`16/16 unittest`） |

> **三项诚实边界披露：** **1)** **5 名外部陌生用户盲测（`A17`）仍为 `NOT_RUN`**。 **2)** **系统兼容声明**：二进制构建最低目标为 `macOS 13.0`（`WorkbenchApp` `minos 13.0` / Python 运行时及 `.so` `minos 11.0`，仅 `arm64`），截至目前**仅在本机 `macOS 26.6`（`arm64`）完成物理实机验证**；`macOS 13.0–15.x` 与外部陌生电脑尚未实机覆盖。 **3)** **本地资产边界**：安装包随附的 `seed/` 为公测风险可接受版本，工作台**绝不宣称本地文件绝对不可提取**。

---

<h2 id="真实研发历程">真实研发历程（依据工程日志如实记录）</h2>

以下时间均严格对应工程交接细账中的原始研发里程碑，并与首次 GitHub 公开测试时间明确区分（不篡改任何 Git 提交时间线）：

| 日期 | 研发阶段 | 核心里程碑 |
| --- | --- | --- |
| `2026-11-29` | 内部研发 (`V2.0`) | 完成独立代码审查与 16 项硬门禁修复，落地 `sandbox-exec` 写边界沙箱与主 AI 四步渐进引导式建厂 |
| `2026-12-04` | 内部研发 (`V2.0`) | 上线产物多版次快照机制与单任务异地备份恢复 |
| `2026-12-05` | 内部研发 (`V2.0`) | 编译落地 macOS 原生客户端 `WorkbenchApp`（Swift + WebKit）、持久化事件账本与交互式流程画布 |
| `2026-12-06` | 内部研发 (`V2.1`) | 完成执行租约并发引擎（`R01–R06`）、三级真实考评体系（`F01–F08`）、`V1.2` 主 AI 认知盲评校准（`C0–C4`）及终版质检 |
| `2026-12-07` *(日间内部)* | 内部研发 (`P01-R3`) | 完成 6 屏极简品牌引导、10 步离线交互演练与双向目录隔离（`HTTP 400`），冻结候选基线 `b811c9598aabf5b3` |
| `2026-12-07T07:15Z` | **首次 GitHub 公开发行 (`beta.1`)** | 上线公开仓库 `qy70/qy-workspace` 与首个 `v2.1.0-beta.1` 标签；随后按独立 R8 审查撤下旧包进行资产隔离与工程修复 |
| `2026-12-07T09:20Z` | **正式上线 `v2.1.0-beta.2`** | 发布独立复验通过的 `v2.1.0-beta.2`（`26,388,060` B），落地双轨认知隔离、`general_delivery` 修复、3 员工真考与 `_exams/` 证据包、`qy-hub` 统一入口及完整第三方许可证 |

---

<h2 id="安装与快速开始">安装与快速开始</h2>

1. **下载安装包并校验 SHA-256（`v2.1.0-beta.2`）：** 前往 [GitHub Releases (`v2.1.0-beta.2`)](https://github.com/qy70/qy-workspace/releases/tag/v2.1.0-beta.2) 下载 `QY-Workspace-2.1.0-beta.2-arm64.dmg`（`25.2 MiB`）与 `SHA256SUMS.txt`：
   ```bash
   shasum -a 256 -c SHA256SUMS.txt --ignore-missing
   # 预期摘要：a4f1bfca907c7d283ea294a8809a49608ad9f94134f21482c2ed3aec00ea428d  QY-Workspace-2.1.0-beta.2-arm64.dmg
   ```
2. **拖入应用与首次打开授权：** 将 **QY Workspace.app** 拖入 `/Applications/`；由于公测版采用本地 Ad-hoc 签名，首次开启被拦截时请点 **完成**，再打开 **系统设置 → 隐私与安全性 → 仍要打开**（详见 [安装与校验指南](docs/installation.md)）。
3. **先体验 0 调用离线示例：** 启动后浏览 6 屏架构引导并体验 **3 分钟离线交互示例**（不消耗模型额度、不写正式库），随后接入本机官方 `agy` / `codex` / `dsh` 创建首个隔离项目。

完整文档：[安装与校验](docs/installation.md) · [快速入门](docs/quick-start.md) · [工具接入](docs/agent-setup.md) · [隐私边界](docs/privacy.md) · [已知局限](docs/limitations.md) · [排障指南](docs/troubleshooting.md)

---

## 协议与安全报告

- **许可协议**：Copyright © 2026 QY Workspace (`qy70`)，按免费公开测试专有协议发行（[LICENSE.md](LICENSE.md)）；随包内置 `CPython 3.11.18` / `python-build-standalone 20261201`、`OpenSSL 3.5.10`、`SQLite 3.54.1` 等第三方开源组件声明与全文见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
- **漏洞上报**：请勿在公开 Issue 粘贴密钥、日志原文或私人项目文档；请通过 [SECURITY.md](SECURITY.md) 私密上报。
