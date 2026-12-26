# DSH Extensions

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![secret-scan](https://github.com/furoute/dsh/actions/workflows/secret-scan.yml/badge.svg)](https://github.com/furoute/dsh/actions/workflows/secret-scan.yml)
[![DSH](https://img.shields.io/badge/DSH-0.4.0--alpha.2-4a9eff)](https://github.com/deepseek-ai)

> 基于 **DeepSeek Harness (DSH)** 桌面版的个人扩展集合：客户端插件、会话工具，
> 以及踩坑与调优沉淀的中文实践文档。

> ⚠️ **本仓库是个人扩展，非官方项目，与 DeepSeek 无任何隶属或背书关系。**
> 所有私有凭据在归档管线中已被剔除（见 [安全与脱敏](#安全与脱敏)）。
> 插件 `package.json` 沿用 `@deepseek-ai/*` 前缀，仅因宿主注入协议按包名识别；
> 这些包**均标记 `"private": true`，不会也不得发布到 npm 的 `@deepseek-ai` scope**
> （该 scope 属于官方，发布即构成冒用）。

## 目录

- [特性](#特性)
- [插件一览](#插件一览)
- [快速开始](#快速开始)
- [实践 Issues（已修复）](#实践-issues我们踩过并已修复的) —— 已归置 5 条：升级启动失败、CLI 凭证、资源管理器打开、自动更新回滚、0.4.0 插件失配
- [工具一览](#工具一览)
- [文档一览](#文档一览)
- [兼容性](#兼容性)
- [安全与脱敏](#安全与脱敏)
- [贡献](#贡献)
- [许可](#许可)

---

## 🟢 最近更新

**2026-12-26｜DSH 升级 `0.4.0-alpha.2`：CLI 插件对齐、桌面插件恢复**

宿主升到 `0.4.0-alpha.2` 后，headless profile 的 10 个官方插件仍停在 `0.4.0-alpha.1`（8 个被启动检查拒载）；桌面 profile 还固定着 5 个 `0.2.1-rc.2` 的官方依赖，`dsh-subagent-codex` 被禁用；本机自研插件 `dsh-billing` 因 Cordis 的 `timer` 服务改名为 `std:timer` 卡在 `pending`。

| 位置 | 改动 | 验证 |
|---|---|---|
| headless profile | 10 个官方插件升到 `0.4.0-alpha.2`，配置不动 | 无兼容性警告；CUA + Office 实测通过 |
| desktop profile | `client-ui-primitives` / `launch-environment` / `llm` / `subagent-codex` / `timeout` 升到 `0.4.0-alpha.2`，`schemastery` 升 `3.20.2-alpha.4` | `subagent-codex` 重新启用，状态 `active` |
| 自研 `dsh-billing` | `inject` 改为 `std:timer`，`ctx.timer.interval` → `ctx.interval` | 插件恢复 `active`，余额/消费重新显示 |

→ 完整记录：**[docs/DSH-0.4.0-alpha.2-升级与插件适配.md](docs/DSH-0.4.0-alpha.2-升级与插件适配.md)**

**教训**：宿主升级不会自动升级 profile 里钉住的插件；`enabled=true` 但 `fiberPhase=pending` 时，先查插件 `inject` 的宿主服务名是否随版本改名。

---

**2026-12-14｜DSH 升级 `0.3.0-rc.1`，7 个插件全部对齐**
宿主从 `0.2.2-rc.5` 自动升到 `0.3.0-rc.1` 后，headless profile 里的 7 个插件因版本不符被启动时拒绝加载（`it stays installed but profile startup denies it`）。逐一排查后：6 个直接升到 `0.3.0-rc.1`；第 7 个 `dsh-tool-office` 在 npm 上没有 0.3.0 版本，**根因是它已改名 `dsh-tool-document`**，换包即解决，无需版本豁免。

| 项目 | 改前 | 改后 |
|---|---|---|
| `dsh-mcp-client` | 0.2.2-rc.5 | 0.3.0-rc.1 |
| `dsh-office-kit` | 0.2.2-rc.5 | 0.3.0-rc.1 |
| `dsh-skill-office` | 0.2.2-rc.5 | 0.3.0-rc.1 |
| `dsh-subagent-codex` | 0.2.2-rc.5 | 0.3.0-rc.1 |
| `dsh-time-context` | 0.2.2-rc.5 | 0.3.0-rc.1 |
| `dsh-tool-workspace-dependencies` | 0.2.2-rc.5 | 0.3.0-rc.1 |
| `dsh-tool-office` → **`dsh-tool-document`** | 0.2.2-rc.5 | 0.3.0-rc.1 |

**三处改动**：`package.json` 换依赖、`cordis.patch.yml` 里插件项 `id: tool-office` → `tool-document`、`compatibility.json` 清空（换包后不需要豁免）。三份原件都留 `.bak-1214-before-tool-document`。

**验证**：依赖树 7 包全 `0.3.0-rc.1` 无警告；端到端实测 `document_render` 渲染 docx 第一页 **SUCCESS**。

**桌面版不用动**：`dsh-web-app@0.3.0-rc.1` 内置的就是 kit / skill / tool-document 三件套，与 headless 天然对齐。

**教训**：插件被拒载时先查 npm 有没有新版本，再查**是不是改名了**——`allow-version` 豁免是最后手段，不是第一选择。

---

**三大 Agent 框架横评（独立页面）** —— Codex / DSH / Antigravity 的长期对照表：推理强度能不能真调下来、同一道题的改动量与自测意识、成本结构、Antigravity 的三个坑。

→ **[docs/Agent-harness-comparison-Codex-DSH-Antigravity.md](docs/Agent-harness-comparison-Codex-DSH-Antigravity.md)**

| | Antigravity | DSH | Codex |
|---|---|---|---|
| 代码改动 | +25/−6 | +80/−10 | +45/−9 |
| 自测意识 | ★★ | ★★★★★ | ★★ |
| 成本效率 | ★★ | ★★★ | ★★★★★ |
| 可被 ACP 调度 | ⚠️ 条款禁止 | ✅ | ✅ |

---

**三方横评：Antigravity vs DSH vs Codex（单次实验记录）** —— 同一道题、同一基线、同一 selftest、同样 low 推理强度。
结论：三家都过线（82/0），差在 harness 让不让模型"多走一步"。DSH 写了 25 项自测 + 取舍说明；Codex 改动最小最精细；Antigravity 代码改对但报告被 5 分钟 print 超时截断。

→ **[docs/Tri-harness-benchmark-Antigravity-DSH-Codex.md](docs/Tri-harness-benchmark-Antigravity-DSH-Codex.md)**

| | 改动 | 自测 | 报告 |
|---|---|---|---|
| DSH | +80/−10 | 25 项 | 8,548 字符 |
| Codex | +45/−9 | 无 | 2,061 字符 |
| Antigravity | +25/−6 | 无 | 超时未生成 |

---

**headless 的推理强度默认是 `high`，不是 `low`** —— 桌面 profile 里写了 low，CLI 不会继承。
同样的问题，headless 的 token 能贵一倍。改法是在 headless 的 `cordis.patch.yml` 里显式钉 `reasoningEffort: low`。

→ **[docs/DSH-headless-reasoning-effort.md](docs/DSH-headless-reasoning-effort.md)**

| 关键字段 | 位置 |
|---|---|
| `reasoningEffort: low` | `agent-default-model` 的 `config` 里 |
| 验证方法 | 解压 `session.v4.jsonl.zstd`，搜实际请求头 |

---

**FreeHand vs DSH 两轮真实项目横评** —— 不用公开 benchmark，拿自己项目里的真缺陷做对照。两边跑同一个 `deepseek-flash`，同提示词、同基线。

**⇒ 结论：差距来自 harness 的上下文预算，不是模型。** FreeHand 快而省（便宜 2.2–2.7 倍），DSH 慢而全（防御、文档、测试护栏更完整）。FreeHand 目前是研究预览，只有单一 bash 工具，没有浏览器/ MCP / 多工具集。

→ **[docs/FreeHand-vs-DSH.md](docs/FreeHand-vs-DSH.md)**

| 题 | FreeHand | DSH |
|---|---|---|
| 第 1 题 加过滤 | 87 秒 / out 7.3K | 240 秒 / out 37.2K |
| 第 2 题 修穿越 | 167 秒 / out 20.6K | 4 分钟 / out 45.9K（2.2 倍） |

两题四份产出全部过线，无一返工。**附口径对齐纪律**（混口径会把 5.1 倍算成 25 倍）。

---

## 🔵 最近更新

**DeepSeek 发布「全家桶应用 API」**，11 项能力逐项实测全部通过 —— 每项带可直接复制的 `curl` 和请求字段。现有配置零改动。

→ **[docs/DeepSeek-toolkit-API-tests.md](docs/DeepSeek-toolkit-API-tests.md)**

| 能力 | 接口 |
|---|---|
| 网页搜索 | `POST /v1/tools/search` |
| 网页抓取 | `POST /v1/tools/fetch` |
| OCR 文字识别 | `POST /v1/tools/ocr` |
| 语音识别 ASR | `POST /v1/tools/asr` |
| 语音合成 TTS | `POST /v1/tools/tts` |
| 文件上传 | `POST /files` |
| 文件解析（对话引用） | `file_id` 引用 |
| 联网搜索（服务端工具） | `deepseek_web_search` |
| 阅读链接（服务端工具） | `deepseek_read_url` |
| 图像理解 | `image_url` |
| 模型内容安全 | `safety` |

> 价格不在本仓库列示，请以 [官方价格页](https://api-docs.deepseek.com/zh-cn/quick_start/pricing) 为准。

---

## 🔴 最近更新

**2026-11-12** · 桌面版自动更新「装完就退、版本没变」—— 根因是安装目录被句柄占用（`MoveFileExW` / error 32），更新回滚。判据看 `installer-logs`。→ [实践 Issues #4](#issue-4--桌面版自动更新装完就退版本没变2026-11-12) · [完整实录](docs/DSH-0.2.2-rc.2-桌面版自动更新失败与手动替换.md)

---

**2026-11-10 及之前** · super agent 全流程实录
→ **[docs/DSH-Superagent-Ubuntu-deployment-and-tests.md](docs/DSH-Superagent-Ubuntu-deployment-and-tests.md)**

  一次看完：Ubuntu 部署 → 两条通道 → 四个实测案例 → 结论。

  | 日期 | 更新了什么 |
  |---|---|
  | 2026-11-07 | 部署跑通：SSH、环境、CLI、profile、绑 127.0.0.1、GitHub 专用账号、三个配置块、四条规则 |
  | 2026-11-08 | 补两处「重启就丢」的坑（gh token 在 keyring、`~/.local/bin` 不在 PATH）；第三个实测（开放式研究）；私有仓库即白名单；与普通 DSH 的区别 |
  | 2026-11-09 | 飞书通道打通（八步 + 七个坑）；案例四（飞书下题 + 换 LightVela 模型）；全文重排精简（1238 → 659 行） |
  | 2026-11-10 | 文件改英文名（不再出现 `%E5%9F%BA` 转义）；合入三方复审：开机自启的判断从「不做」反转为「user 级 systemd + 群内自报」（固定税优先于偶发税，配置成本当初高估）；排障表补两条实测坑（`codex` 等 stdin、改配置不重启）；补「写放大」这笔账 |

  最容易卡住的三处：[为什么选 Ubuntu](docs/DSH-Superagent-Ubuntu-deployment-and-tests.md) ·
  [必须绑 127.0.0.1](docs/DSH-Superagent-Ubuntu-deployment-and-tests.md) ·
  [重启后自恢复](docs/DSH-Superagent-Ubuntu-deployment-and-tests.md)

## 🔴 更早更新（2026-11-05）

- **升级 0.2.2-rc.1 踩坑记录**：`tools.mode` 与 `llm-deepseek-account.models` 双双被废弃，
  上一版「把 mode 改成 native」的修法在这一版直接变成致命错误。
  新文档含崩溃日志定位法、插件恢复步骤、弯路清单。
- 兼容性基线待更新到 `0.2.2-rc.1`（插件 `subagent-codex` / `computer-use` 仍是 0.2.1-rc.2 包，
  peer 不满足但实测可用，属兼容性侥幸）。

## 🔴 历史更新（2026-10-18）

- 新增插件 [`dsh-work-mode`](plugins/dsh-work-mode/)：办公 / 代码模式**即时切换**（不重启会话）。
- 新增「实践 Issues」章节，归置 3 条已修复问题（升级启动失败、CLI 凭证、资源管理器打开）。

---

## 特性

- **即插即用** —— 复制到 `$DSH_HOME/local-plugins/`，重启 DSH 桌面版即可使用，无需 `npm install`。
- **纯本地运行** —— 插件在宿主 / 浏览器两端注入，无独立服务；全部外联端点见 [网络与外联](#网络与外联)。
- **中文实践文档** —— 每条经验都附排障过程与验证方法，不转述官方公告。
- **三道密钥闸门** —— 自研审计脚本 + gitleaks CI + 外部独立复核，实现互相独立。
- **持续跟进升级** —— 随 DSH 桌面版迭代同步验证（当前基线 `0.4.0-alpha.2`）。

---

## 插件一览

### 1. `dsh-billing` — 余额与消费显示

在聊天输入框下方常驻显示 **DeepSeek 平台充值余额**与**当前会话消费金额**。
通过宿主半侧 spawn 一个 Node 小助手进程请求平台接口，避免在渲染进程直接暴露凭据。

- 注入点：`dsh-client-ui-conversation`
- 凭据来源：插件目录下 `config.json`（**仓库内为空模板**）
- 安全：token 经**环境变量**传给子进程，**不走命令行参数**
  （Windows 上命令行可被同机其它进程通过 WMI/CIM 读取）
- 文件：[`plugins/dsh-billing/`](plugins/dsh-billing/)

> ⚠️ 使用前请把 `config.json` 的 `token` 换成你自己的平台登录令牌，**不要提交到任何仓库**。
> 该文件已被 `.gitignore` 排除。

### 2. `dsh-poetry` — 侧边栏诗泉

侧边栏常驻的小面板，从 `poetry.palemoky.com` 在线接口随机拉取一首中国古典诗词展示。

- 注入点：`dsh-client-ui-sidebar`
- 无需凭据
- 文件：[`plugins/dsh-poetry/`](plugins/dsh-poetry/)

### 3. `dsh-find` — 会话内查找

在会话里提供 **Ctrl+F 查找条**：高亮 + 上一处/下一处跳转。
基于 DOM 文本级匹配，**对中文分词友好**（不依赖浏览器原生 find）；
泰语等无空格语言同样可用（子串匹配，不走 FTS 分词器）。
范围是当前已加载会话，不做跨会话检索、不修 FTS 索引。

> **回应社区 #1999（泰语搜不到）**：问题出在 FTS 分词器的词边界假设，不是 dsh-find。
> 我们走 DOM 子串匹配、不经分词，这类文字天然可用 —— 0.2.0 补了回归测试与实机验证
> （正例命中，两个反例均为 0 条）。详见
> [dsh-find 泰语支持说明](docs/dsh-find-泰语支持说明.md)。
>
> **关于 #8713 里的 `/memory-search`**：那是跨会话检索（开发中，返回片段、无高亮跳转），
> 与 dsh-find 的会话内查找是并列关系，不是同一个工具。

- 注入点：`dsh-client-runtime`（纯客户端）
- 无需凭据
- 测试：在 `plugins/dsh-find/` 内跑 `npm test`（零依赖）
- 桌面版实机验证（0.2.2-rc.1）：泰语句 `ขนมจีนราดแกงกะทิไก่` 中搜 `กะทิ` 命中 1/2；
  搜句中不存在的 `กุ้ง` / `อาชญากรรม` 均 0 条 —— 确实是子串命中，不是「什么都匹配」
- 文件：[`plugins/dsh-find/`](plugins/dsh-find/)

### 4. `dsh-electron-env-sanitizer` — Electron 环境变量净化

**修复 DSH 桌面版一个真实缺陷**：宿主进程残留 `ELECTRON_RUN_AS_NODE=1`，
被 spawn 的子进程继承后，导致 VS Code / Cursor 等 Electron 系应用**以 Node 模式启动**，
表现为「用 VS Code 打开」报「操作失败，请重试」。

插件在宿主启动时从 `process.env` 删除该变量，恢复子进程正常 GUI 启动。

> 完整根因分析（含 `scrubbedParentEnv()` 为何漏掉此变量）见
> [`plugins/dsh-electron-env-sanitizer/lib/index.js`](plugins/dsh-electron-env-sanitizer/lib/index.js) 顶部注释。

- 文件：[`plugins/dsh-electron-env-sanitizer/`](plugins/dsh-electron-env-sanitizer/)

### 5. `dsh-work-mode` — 办公 / 代码工作模式切换

在输入框下方常驻一个模式胶囊，**点一下即可在「办公」与「代码」之间即时切换**，无需重启会话
（类似 Codex ↔ ChatGPT Work 的切换体验）；「设置 → 通用」里另有「办公 / 代码 / 两者」三选一行。

切换时同步写入四项偏好，宿主即时生效：

| 配置项 | 办公 | 代码 |
|---|---|---|
| `ui-chat.transcriptView` | `compact` | `standard` |
| `ui-chat.performanceUsage` | `compact` | `detailed` |
| `ui-settings.developerTools` | 关 | 开 |
| `ui-settings-account.purpose` | `office` | `development` / `both` |

> 这一项 `purpose` 正是 DSH 桌面版首次启动引导向导里「办公 / 代码」选择所写入的字段；
> 插件把它变成可随时切换的开关，避免引导选择在升级后丢失或无法更改。
> 切换只影响界面偏好（对话视图、用量显示、开发者工具），不影响模型能力与技能。

- 注入点：`conversation.composer.dock` + `settings.general.item`
- 无需凭据、无外联
- 文件：[`plugins/dsh-work-mode/`](plugins/dsh-work-mode/)

---

## 快速开始

### 环境要求

| 项 | 要求 |
|---|---|
| DSH | 桌面版（当前验证基线 `0.2.1-rc.2`） |
| 插件协议 | cordis `^4.0.1`、React 18（由 DSH 宿主提供） |
| 操作系统 | Windows（全部插件在 Windows 桌面版上验证） |

### 安装插件

**方式一：一键部署包（推荐）**

```powershell
# 以 dsh-billing 为例
cd deploy\dsh-billing-deploy
pwsh -File install.ps1
```

脚本会把 `package\` 内容复制到 `$env:USERPROFILE\.dsh\local-plugins\<插件名>\`。

**方式二：手动放置**

```powershell
Copy-Item -Recurse plugins\dsh-billing "$env:USERPROFILE\.dsh\local-plugins\dsh-billing"
```

放置后**重启 DSH 桌面版**生效。

> `dsh-work-mode` 需要注册进 profile 才会加载。放置后执行一次：
>
> ```powershell
> dsh plugin --profile desktop add "$env:USERPROFILE\.dsh\local-plugins\dsh-work-mode"
> ```
>
> 然后在该 profile 的 `cordis.patch.yml` 末尾追加：
>
> ```yaml
> - insert:
>     - id: dsh-work-mode
>       name: '@deepseek-ai/dsh-work-mode'
> ```
>
> 重启后输入框下方会出现模式胶囊。

### 验证

- 重启后打开一个会话，确认插件入口出现（如 `dsh-work-mode` 的模式胶囊、`dsh-billing` 的余额条）。
- 修改 `cordis.patch.yml` 后若未生效，先确认 DSH 是**完全退出再启动**（不是刷新页面）。
- 插件加载失败时查看 `%APPDATA%\@deepseek-ai\dsh-desktop\logs\` 下的最新日志。

---

## 实践 Issues（我们踩过并已修复的）

> 这里只收录**本仓库作者在真实环境中遇到、定位、修复并复测过**的问题。
> 每条都附完整排障记录（含走过的弯路与验证方法）；官方在后续版本已修复的，会注明版本与验证日期。
> 它不是官方公告的转述，而是我们自己的实践记录。

| # | 问题 | 根因（一句话） | 状态 | 详细记录 |
|---|---|---|---|---|
| 1 | 升级 `0.2.1-rc.2` 后 DSH 打不开 | 用户级环境变量 `DSH_TOOLS_MODE=both`，新版 `dsh-tools` 只认 `native` / `ptc` | ✅ 已修复并复测 | [升级事故与 DSH_TOOLS_MODE 排障](docs/DSH-0.2.1-rc.2-升级事故与DSH_TOOLS_MODE排障.md) |
| 2 | CLI（headless）报 `MISSING_CREDENTIAL` | `dsh-headless` bundle 把凭据服务设为 `disabled: true` | ✅ 已修复并复测 | 同上 |
| 3 | 「用文件资源管理器打开」打不开文件夹 | `runNativeCommand` 固定 `windowsHide: true`，`explorer.exe` 继承 `SW_HIDE` | ✅ 已修复（`0.2.0-rc.2` 官方已内置等价修复） | [部署与迁移总结 · 第八节](docs/桌面版DSH部署与迁移总结.md#八修复实录用文件资源管理器打开按钮打不开文件夹2026-09-28) |
| 4 | 桌面版自动更新「装完就退、版本没变」 | 更新要把旧目录重命名成 `.old-{GUID}`，那一刻目录被句柄占用（`MoveFileExW` / error 32） → 全量回滚 | ✅ 已修复并复测（改为手动替换 `pending` 中已下好的安装包） | [自动更新失败与手动替换](docs/DSH-0.2.2-rc.2-桌面版自动更新失败与手动替换.md) |

### Issue #1 · 升级 `0.2.1-rc.2` 后启动失败（2026-10-17）

**如果 DSH 桌面版升级到 `0.2.1-rc.2` 后打不开，弹出「插件全部加载失败」，先查这一条 —— 5 秒就能定位：**

```powershell
[Environment]::GetEnvironmentVariable('DSH_TOOLS_MODE','User')
```

**如果返回 `both`，就是它。** 新版 `dsh-tools` 只认 `native` / `ptc`，`both` 是老版本的值：

```powershell
[Environment]::SetEnvironmentVariable('DSH_TOOLS_MODE','native','User')
# 然后完全退出 DSH（进程全退）再启动
```

**要点三条：**

1. **报错框误导人** —— 它让你「禁用第三方插件」，但真凶是核心 `tools` 插件，第三方插件只是被牵连。
2. **真错误在崩溃日志里** —— `%APPDATA%\@deepseek-ai\dsh-desktop\logs\crash-*.log`，搜 `invalid config`。
3. **升级要连带升级 CLI** —— 桌面版新、全局 `dsh` 和 profile 依赖旧，会隐性错配。

### Issue #2 · CLI（headless）报 `MISSING_CREDENTIAL`（2026-10-17）

**桌面版好了，但用 SSH 唤醒 CLI（headless）仍然不通。** 原因不是 key 丢了，而是新版 `dsh-headless` bundle 把凭据服务禁用了：

```yaml
# dsh --profile headless --dump-config 里能看到
- id: credentials
  name: '@deepseek-ai/dsh-credentials-local'
  disabled: true
```

**修法** —— 追加到 `~/.dsh/profiles/headless/cordis.patch.yml`：

```yaml
- id: credentials
  disabled: false
```

```powershell
dsh --profile headless "只回复两个字：正常"   # 期望：正常（实测 5.7 秒）
```

> 顺带把 `mode` 也从环境变量搬进了三个 profile 的补丁层（`- id: tools` / `mode: native`），
> 然后删掉用户级 `DSH_TOOLS_MODE` —— 以后某个 profile 想切 `ptc` 不会连累其他两个。

📄 完整排障记录（含 6 个查错弯路清单 + CLI 凭证坑 + 环境变量治理）：**[docs/DSH-0.2.1-rc.2-升级事故与DSH_TOOLS_MODE排障.md](docs/DSH-0.2.1-rc.2-升级事故与DSH_TOOLS_MODE排障.md)**

### Issue #3 · 「用文件资源管理器打开」打不开文件夹（2026-09-28）

**现象**：点击会话右上角的「**用 文件资源管理器 打开**」（快捷键 `Ctrl+Alt+O`）后，文件夹窗口没有出现；
用窗口枚举看，`explorer.exe` 进程确实起来了、窗口也在，但 `WS_VISIBLE = 0`（不可见）。

**真根因**：`runNativeCommand()` 对所有命令固定 `windowsHide: true`。这个选项本意是给 `reg.exe` 这类
**控制台工具**「别闪黑框」，但 **`explorer.exe` 是 GUI 启动器**，它继承 `SW_HIDE` 后，窗口被创建出来却是隐藏的。
当时一度怀疑「前台窗口锁」「状态累积」，都被 A/B 对照否定了——任务栏里那个「隐形窗口」就是证据。

**修复**：本机当时对 `app.asar` 内的执行器做了等长原地修补（仅 GUI 启动器不隐藏，其余命令保持隐藏）。
**官方已在 `0.2.0-rc.2` 内置等价修复**（`windowsHide: window === "hidden"`，explorer 调用显式传 `visible`），
所以 9-28 的等长补丁随升级被覆盖，**无需重打**。

📄 完整实录（含 A/B 对照、窗口计数、`ELECTRON_RUN_AS_NODE` 同批发现与「危险修法」）：**[docs/桌面版DSH部署与迁移总结.md 第八节](docs/桌面版DSH部署与迁移总结.md#八修复实录用文件资源管理器打开按钮打不开文件夹2026-09-28)**

### Issue #4 · 桌面版自动更新「装完就退、版本没变」（2026-11-12）

**现象**：点更新 → 进度跑完 → 安装器自动退出 → 重开还是旧版；重启计算机也没用；反复点，反复一样。用户看到的是「更新没生效」，实际是**每次都在同一环失败并回滚**。

**先看安装器自己的日志，别猜**：

```powershell
$up = "$env:LOCALAPPDATA\@deepseek-aidsh-desktop-updater"
Get-ChildItem "$up\installer-logs" | Sort-Object LastWriteTime -Descending | Select-Object -First 3
type (Get-ChildItem "$up\installer-logs\*" | Sort-Object LastWriteTime -Descending | Select -First 1).FullName
```

看到这两行就是它：

```
Operation: MoveFileExW
Windows error: 32（另一个程序正在使用此文件，进程无法访问）
```

**真根因**：自动更新的顺序是「旧目录重命名 → 解包新版本 → 删 `.old`」。第①步需要**一个能重命名目录的窗口**，那一刻只要有句柄占着（杀软、索引服务、上一次没退干净的 Electron 子进程、开着该目录的资源管理器），重命名就失败，重试 10 次后整体回滚。

**修法（不用等官方修）** —— 安装包早在 `pending` 里下好了：

```powershell
# ① 清残留进程
taskkill /IM "DeepSeek Harness.exe" /F /T
# ② 确认目录能改名（能 ⇒ 句柄已释放）
Rename-Item "$env:LOCALAPPDATA\Programs\DeepSeek Harness" "DeepSeek Harness.old-backup"
# ③ 跑 pending 里的安装包（/S = 静默，实测约 25 秒）
$exe = Get-ChildItem "$env:LOCALAPPDATA\@deepseek-aidsh-desktop-updater\pending\*.exe" | Select -First 1
Start-Process $exe.FullName -ArgumentList '/S' -Wait
```

**⚠️ 验收别看 `version` 文件** —— 它写的是 Electron 版本（如 `44.7.0`），不是 DSH 版本。DH 版本看主程序的 `FileVersion`：

```powershell
(Get-Item "$env:LOCALAPPDATA\Programs\DeepSeek Harness\DeepSeek Harness.exe").VersionInfo.FileVersion   # 0.2.2-rc.2
dsh --version                                                                                              # 与桌面版一致才算收尾
```

📄 完整实录（含五条弯路清单与判据）：**[docs/DSH-0.2.2-rc.2-桌面版自动更新失败与手动替换.md](docs/DSH-0.2.2-rc.2-桌面版自动更新失败与手动替换.md)**

### Issue #5 · 升级 `0.4.0-alpha.2` 后 CLI 插件被拒载、桌面插件失效（2026-12-26）

**现象**：宿主已升到 `0.4.0-alpha.2`，但 headless 的 10 个插件仍在 `0.4.0-alpha.1`（8 个被拒载）；桌面版里 `subagent-codex` 不可用，自研 `dsh-billing` 余额栏显示占位符。

**原因与修法**：

1. headless profile 的 10 个包统一升到 `0.4.0-alpha.2`（`dsh plugin --profile headless add ...`），`cordis.patch.yml` 不动。
2. 桌面 profile 的旧固定依赖（`dsh-client-ui-primitives`、`dsh-launch-environment`、`dsh-llm`、`dsh-subagent-codex`、`dsh-timeout`）升到 `0.4.0-alpha.2`，`schemastery` 升到 `3.20.2-alpha.4`，然后重新启用 `subagent-codex`。
3. DSH 0.4.0 的 Cordis timer 服务从 `timer` 改名为 `std:timer`，方法 mixin 到 `ctx`：`dsh-billing` 的 `inject` 改为 `["webServer", "subprocess", "std:timer"]`，`ctx.timer.interval(...)` 改为 `ctx.interval(...)`，重载后恢复 `active`。

📄 完整记录：**[docs/DSH-0.4.0-alpha.2-升级与插件适配.md](docs/DSH-0.4.0-alpha.2-升级与插件适配.md)**

---

## 工具一览

| 工具 | 用途 |
|---|---|
| [`tools/dsh-session-search.js`](tools/dsh-session-search.js) | 跨会话检索实现 |
| [`tools/dsh-search.mjs`](tools/dsh-search.mjs) | 会话搜索 CLI |
| [`tools/dsh-search-window.js`](tools/dsh-search-window.js) | 搜索窗口 UI |
| [`tools/verify-fts-chinese.mjs`](tools/verify-fts-chinese.mjs) | 中文全文检索验证 |
| [`tools/asar/`](tools/asar/) | 解析 DSH `app.asar` 的轻量脚本 |

另有一份功能建议：[`tools/DSH会话搜索-功能建议.md`](tools/DSH会话搜索-功能建议.md)

---

## 文档一览

| 文档 | 内容 |
|---|---|
| [DeepSeek-toolkit-API-tests](docs/DeepSeek-toolkit-API-tests.md) | 11 项接口逐条实测 + curl 示例 + 官方链接 |
| [**三大 Agent 框架横评（长期维护）**](docs/Agent-harness-comparison-Codex-DSH-Antigravity.md) | Codex / DSH / Antigravity 对照表：推理强度实测、改动量与自测意识、成本结构、使用边界 |
| [**三方横评：Antigravity vs DSH vs Codex**](docs/Tri-harness-benchmark-Antigravity-DSH-Codex.md) | 同一道 ACP-lite 真缺口题，三家隔离副本。含 agy 远程调用的三个坑与可复用封装 |
| [**DSH headless 的推理强度**](docs/DSH-headless-reasoning-effort.md) | 默认 `high` 不是 `low`：桌面 profile 的配置传不到 CLI。含关键字段、改法、以及从会话记录核验实际值的脚本 |
| [**FreeHand vs DSH 两轮真实项目横评**](docs/FreeHand-vs-DSH.md) | **用自己项目的真缺陷做对照组**：两题两跑，模型、提示词、基线全同。结论是差距来自 harness 的上下文预算而非模型；附口径对齐纪律与六个踩坑 |
| [DSH-思维链中文配置记录](docs/DSH-思维链中文配置记录.md) | 让模型思考链输出中文的配置 |
| [DSH思维链中文化-复用步骤](docs/DSH思维链中文化-复用步骤.md) | 上述配置的可复用步骤 |
| [DSH-启用run_code-PTC模式-操作手册](docs/DSH-启用run_code-PTC模式-操作手册.md) | PTC 模式启用全过程 |
| [DSH-Computer-Use-安装与测评报告](docs/DSH-Computer-Use-安装与测评报告.md) | Computer Use 能力测评 |
| [DSH-Windows沙箱调研](docs/DSH-Windows沙箱调研.md) | Windows 沙箱机制调研 |
| [桌面版DSH部署与迁移总结](docs/桌面版DSH部署与迁移总结.md) | 部署与迁移完整记录 |
| [DSH-快速升级手册](docs/DSH-快速升级手册.md) | 版本升级流程 |
| [DSH-0.2.1-rc.2-升级事故与DSH_TOOLS_MODE排障](docs/DSH-0.2.1-rc.2-升级事故与DSH_TOOLS_MODE排障.md) | 升级后启动失败的真因：环境变量 `DSH_TOOLS_MODE=both`（含弯路清单）|
| [DSH-0.2.2-rc.1-升级事故与插件恢复](docs/DSH-0.2.2-rc.1-升级事故与插件恢复.md) | 升级后启动失败：`tools.mode` 与 `llm-deepseek-account.models` 双双废弃；含插件恢复与弯路清单 |
| [DSH-0.4.0-alpha.2-升级与插件适配](docs/DSH-0.4.0-alpha.2-升级与插件适配.md) | 宿主 0.4.0-alpha.2：headless 插件对齐、桌面旧依赖升级、`dsh-billing` 的 `std:timer` 适配 |
| [DSH-Superagent Ubuntu 部署与实测](docs/DSH-Superagent-Ubuntu-deployment-and-tests.md) | 固定文件名。部署 → GitHub / 飞书两条通道 → 四个实测案例 → 结论。更新日期见「最近更新」（截至 11-10） |
| [Agent产物归类方法](docs/Agent产物归类方法.md) | Agent 产物组织思路 |
| [dsh-security-architecture.svg](docs/dsh-security-architecture.svg) | 安全架构图 |
| [dsh-find 泰语支持说明](docs/dsh-find-泰语支持说明.md) | 无空格文字为什么能搜到：子串匹配 vs FTS 分词的边界，含 0.2.0 的测试与实机验证过程（可直接用于社区回复） |

### 定位 IP 会变的主机

DSH 常部署在 DHCP 的机器上（笔记本、台式机 IP 每次开机都可能不同）。找机器别写死 IP：

- **知道 MAC** → ACP-Lite 仓库的 [`lan-find.sh`](https://github.com/furoute/acp-lite/blob/main/lan-find.sh)
  （并发 ping 填满 ARP 表，一个 /24 一两秒）
- **只知道 hostname** → ACP-Lite 仓库的 [`host-find.sh`](https://github.com/furoute/acp-lite/blob/main/host-find.sh)
  （探 22 端口 + 比对 hostname，跨网段可用，不怕 MAC 随机化）

```bash
./lan-find.sh aa:bb:cc:dd:ee:ff              # → 192.168.1.42
./host-find.sh <hostname> <ssh-user> 192.168.0
```

> 这两个脚本维护在 ACP-Lite 里，不在这里重复放一份 —— 别让同一段代码在两处漂移。

---

## 兼容性

| 组件 | 版本 | 状态 |
|---|---|---|
| DSH 桌面版 | `0.4.0-alpha.2` | ✅ 当前验证基线（headless/桌面插件已对齐，`dsh-billing` 已适配 `std:timer`） |
| DSH 桌面版 | `0.2.1-rc.2` | 历史验证基线（旧版 `timer` 服务、旧插件依赖） |
| DSH 桌面版 | `0.2.0-rc.2` | 历史版本（「资源管理器」修复官方已内置） |
| cordis | `^4.0.1` | 插件客户端注入协议要求 |
| React | 18 | 由 DSH 宿主提供，无需单独安装 |

> 升级 DSH 后如遇插件异常，先查 [实践 Issues](#实践-issues我们踩过并已修复的) 与崩溃日志，再反馈。

---

## 安全与脱敏

本仓库的每一条内容都经过**归档管线**处理，而非手工挑选：白名单式取件（只收显式列出的文件，
不整目录搬运），再按规则表替换私有信息，最后过一道阻断式扫描，命中即拒绝推送。

管线的规则表公开在 [SECURITY.md](SECURITY.md#二脱敏规则)，
**发布工具本身属于维护者环境，不进仓库**——避免 clone 者误以为需要运行它们。

> 最初本仓库是用 GitHub REST API 推送的（开发机未装 git）。现已改用
> **标准 git 流程**维护，CI 闸门随每次 push 自动运行。

### 脱敏策略

| 类别 | 处理 |
|---|---|
| API Key / Token | 替换为 `<YOUR_...>` 占位符 |
| 本机用户名 | 替换为 `<USER>` |
| 用户目录绝对路径 | 替换为 `<USERPROFILE>` |
| 本机工作目录 | 替换为 `<DSH_ROOT>` |
| 本地代理端口 | 替换为 `<PORT>`，改为环境变量读取 |
| 依赖目录 / 备份 / 日志 / 缓存 | 整体排除，不进入归档 |

> 脱敏脚本**不硬编码任何真实用户名或路径**，一律运行时从
> `$env:USERNAME` / `$env:USERPROFILE` 取值——避免"脱敏工具自身成为泄露源"。

### 网络与外联

为了让使用者知情，这里显式列出全部外部端点：

| 插件 | 端点 | 用途 | 是否携带用户数据 |
|---|---|---|---|
| `dsh-billing` | `platform.deepseek.com` | 读取**你自己的**余额与会话消费 | 仅本人 token |
| `dsh-poetry` | `poetry.palemoky.com` | 随机取一首古诗词 | 否（纯 GET） |
| `dsh-work-mode` | 无外联 | 仅读写本机 DSH 设置（`configForms`） | 否 |

除此之外**没有任何其它外联**。

### 代理配置

若你的网络环境需要代理，请**通过环境变量**设置，程序不会硬编码任何端口：

```powershell
$env:HTTPS_PROXY = "http://127.0.0.1:<你的端口>"
$env:HTTP_PROXY  = "http://127.0.0.1:<你的端口>"
```

未设置则直连。`dsh-billing` 的 `config.json` 也支持 `proxy` 字段。

### 推送前校验

审计脚本对以下模式做**阻断式**检查（命中即拒绝推送）：

- `sk-*`、`gho_*` / `ghp_*`、`AKIA*`、`AIza*`、`xox*-*`
- PEM 私钥块、长 Bearer 令牌
- 形如 `api_key|secret|token|password = "<20+ 字符>"` 的赋值
- 残留的本机用户名与他人用户目录路径

**当前状态**：仓库内所有凭据均为占位符，**不含任何真实密钥**。

### 扫描闸门（三道，实现互相独立）

| 闸门 | 实现者 | 何时运行 |
|---|---|---|
| [`.gitleaks.toml`](.gitleaks.toml) + [GitHub Actions](.github/workflows/secret-scan.yml) | **第三方** gitleaks | **每次 push 自动** |
| 外部独立复核 | 其它 AI 智能体 | 阶段性人工发起 |

> **为什么强调"实现独立"**：本仓库实测过一个教训——作者自己写的扫描器，
> 扫不出作者自己制造的盲区。详见 [SECURITY.md](SECURITY.md#最重要的一条教训)。
> **扫描器的数量不解决问题，实现思路不同才解决。**

### 使用提示

- `plugins/dsh-billing/config.json` 需要你自己填 token，且**务必加入 `.gitignore`**（已预置）
- 文档中出现的 `<USER>` / `<USERPROFILE>` / `<DSH_ROOT>` / `<PORT>` 是脱敏占位符，
  按你的实际环境替换
- 网络需代理时，用环境变量设置（`HTTPS_PROXY` 等），代码中不硬编码任何端口

---

## 贡献

- **Bug / 建议**：欢迎提 Issue，请附上 DSH 版本、复现步骤与相关日志片段（注意先脱敏）。
- **Pull Request**：请保持插件 `package.json` 的 `"private": true`，不要提交任何凭据或本机绝对路径。
- **提交前自检**：仓库的 gitleaks CI 会在每次 push 时自动运行；本地也可以先跑一遍
  `gitleaks detect --source . --verbose`。

---

## 许可

本仓库内容采用 [MIT License](LICENSE)。

DeepSeek Harness 及其官方组件（`@deepseek-ai/*`）版权归其各自所有者，
本仓库仅归档个人扩展与文档，与官方无隶属关系。
