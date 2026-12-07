# 三大 Agent 框架横评：Codex vs DSH vs Antigravity

> **最近更新：2026-12-07**

**⇒ 一句话：三家都能干活，但"能不能被管"和"让它多想一层的预算"差别很大。**

## 为什么做这个

不是跑公开 benchmark，**是拿自己项目的真缺口出题** —— 题目来自 [ACP-lite](https://github.com/furoute/acp-lite)。

**⇒ 目的：**回答三个实际问题：

```
① 每天用哪个？
② 什么时候换另一个？
③ 它们的代价到底差多少？
```

## 参赛者

| | Codex CLI | DSH (DeepSeek Harness) | Antigravity |
|---|---|---|---|
| 版本 | 0.171.0 | 0.2.2-rc.5 | 1.5.25 |
| 出品 | OpenAI | DeepSeek | Google |
| 形态 | 终端 CLI | 桌面 + CLI | 桌面 + CLI + IDE + SDK |
| 模型 | 可切 | 可切 | **绑定**（免费档只 Hydrogen） |
| 推理强度 | 可设 | 可设 | 可设（见下文实测） |
| 工具集 | 文件/命令/Git | 30+，含 office/MCP/委派 | 文件/命令/浏览器 |
| 超时限制 | 无硬限 | 无硬限 | **`--print` 硬限 5 分钟** |
| 第三方集成 | 可 | 可 | **条款禁止** |

## 一、推理强度：能不能真的调下来

**⇒ 为什么要查这个：**强度不调平，比出来的成本毫无意义。

### Antigravity：能调，而且效果明显

**⇒ 同一道题（解释 IMAP UID 为何失效），只改 `--effort`：**

| effort | output | thinking | input | 耗时 |
|---|---|---|---|---|
| low #1 | 348 | 205 | 11,317 | 15.0s |
| low #3（warm） | **203** | **70** | 11,313 | — |
| high | 747 | 606 | 2,049 | 14.1s |

**⇒ thinking token 差 8 倍多（70 vs 606）。**说明 `--effort` 是真生效的。

**⇒ 但要注意：**input 波动很大（11K vs 2K），**这是缓存命中差异，不是强度的差别。**

**⇒ 结论：**调强度用 `--effort low`，**但别指望 input 变小** —— 系统提示和工具定义那 11K 是固定的。

### DSH：默认 high，必须显式钉

**⇒ 桌面 profile 写了 `low`，headless 走 bundle 默认 = `high`。**

**⇒ 症状：**同样扫群任务，DSH 的 token 比 Codex 贵一截。

**⇒ 修法：**`~/.dsh/profiles/headless/cordis.patch.yml` 加 `agent-default-model` 段，写 `reasoningEffort: low`。

**⇒ 验证：**解压 `session.v4.jsonl.zstd`，搜 `reasoningEffort` 看实际值。

### Codex：配置里一直就是 low

```toml
model_reasoning_effort = "low"
```

**⇒ 没有坑，写什么就是什么。**

## 二、同一道题：给 `cmd_pull` 加增量水位

**⇒ 题意：**`scripts/acp_mail.py` 的 `cmd_pull()` 有三个真 bug：

```python
# 1. 只取最后 300 个 UID —— 一次堆积超 300 封就漏
for uid in uids[-300:]:

# 2. 完全不看 UIDVALIDITY —— 换服务器后静默重拉/全漏

# 3. seen_uids[-500:] 是字符串排序 —— "9" 排在 "10" 后面
state["seen_uids"] = seen_uids[-500:]
```

**⇒ 要求：**记 `UIDVALIDITY`、改 `last_uid` 水位、`seen_uids` 收窄、兼容旧状态、**不许动 `selftest.py`**。

**⇒ 条件：**同一个 commit、同一份提示词、各自独立副本、**全部 low 强度**。

### 结果

| | Antigravity | DSH | Codex |
|---|---|---|---|
| 通过验收 | ✅ 82/0 | ✅ 82/0 | ✅ 82/0 |
| 代码改动 | **+25 / −6** | +80 / −10 | +45 / −9 |
| 自己写测试 | ❌ | ✅ **25 项** | ❌ |
| 交付报告 | ⚠️ 超时未生成 | 8,548 字符 | 2,061 字符 |
| 墙钟 | 285s（超时） | ~2 分钟 | ~2 分钟 |
| output | 2,838 | — | — |
| 非缓存 in+out | 35,195 | — | — |

### 代码质量对比

**⇒ Antigravity（+25/−6）：最小改动**

```
✓ UIDVALIDITY + last_uid 水位都做了
✓ 兼容旧状态
不过：逻辑全嵌在 cmd_pull 里，没抽函数
     没写自测
     报告被 5 分钟硬超时截断（代码其实改完了）
```

**⇒ Codex（+45/−9）：迁移逻辑最细**

```
✓ 旧 seen_uids 取最大值初始化 last_uid（另两家没这么细）
✓ 过滤 * 边界返回的旧 UID
✓ 单封 FETCH 失败不越水位
不过：报告只有 2,061 字符，没写自测
```

**⇒ DSH（+80/−10）：最细致**

```
✓ 抽成独立函数 _uidvalidity_of(imap)
✓ 自测 25 项，FakeIMAP 打桩，覆盖四个场景
✓ 写了 5 条"实现要点与取舍"
✓ 指出 RFC 3501 的 n:* 边界坑
不过：改动量最大，代码最长
```

## 三、DSH 提的 5 条取舍（值得所有 harness 学）

**⇒ ①** `UID SEARCH n:*` 在 `n` 超过最大 UID 时**仍返回最后一封**（RFC 3501）→ 必须再 `uid > last_uid` 过滤一次。

**⇒ ②** fetch 失败**不能**推进水位（否则永久跳过）→ 打警告并 `break`，下轮重试。

**⇒ ③** 解析失败、无关邮件**要**推进水位（再拉结果一样，否则永远卡住）。

**⇒ ④** 拿不到 `UIDVALIDITY` 时**不猜** → 沿用旧水位，且不覆盖成空。

**⇒ ⑤** 旧状态缺 `uidvalidity` 时强制全量一次 —— 没这个字段就无法证明 UID 空间没变。

## 四、成本实测

### Antigravity（Gemini 4 Hydrogen，免费档）

```
一句话问答      in 11,303 / out 32   / thinking 30
三道题           in 32,357 / out 2,838 / cacheRead 37,458
写文件任务      in 12,481 / out 160  / cacheRead 8,248 / 4.9 秒
```

**⇒ 关键：**input 常年 11K 起步（系统提示 + 工具定义），**这是固定开销，不随任务变。**

**⇒ 免费档周额度按 token 成本算，**98% 剩余也经不起大量重活。

### DSH

**⇒ 没收集到本次的 usage**（headless 只在带 `--json` 时输出）。

**⇒ 但修完 `reasoningEffort` 后，**同类扫群任务应显著下降。

### Codex

**⇒ 本次没单独采集。**但配置写死 `low`，**且表现一直是三家最省的。**

## 五、Antigravity 的三个坑

**⇒ ① SSH 会话里认不到登录态**

```
Using file-based token storage because SSH session detected
→ 文件存储为空，报"未登录"
```

**⇒ 解法：**`schtasks /it` 投到交互会话，那里用系统凭据库（DPAPI）。

**⇒ ② headless 所有工具调用默认被拒**

```
jetski: no output produced — a tool required the "write_file"
permission that headless mode cannot prompt for, so it was auto-denied
```

**⇒ 必须加 `--dangerously-skip-permissions`。**

**⇒ ③ `--print` 有 5 分钟硬超时**

```
print timeout after 5m0s with the turn still in progress;
the response is partial; terminated <task>
status: DEADLINE_EXCEEDED
```

**⇒ 超时会终止后台任务，**返回部分输出。**长任务必须调大 `--print-timeout`。**

## 六、快照：三者能力对照

| 维度 | Codex | DSH | Antigravity |
|---|---|---|---|
| 代码改动精准度 | ★★★★ | ★★★ | ★★★★★（最少行数） |
| 自测意识 | ★★ | ★★★★★ | ★★ |
| 文档完整度 | ★★ | ★★★★★ | ★（被超时截断） |
| 工具丰富度 | ★★★ | ★★★★★ | ★★★ |
| 成本效率 | ★★★★★ | ★★★ | ★★ |
| 可被 ACP 调度 | ✅ | ✅ | ⚠️ **条款禁止** |
| 免费可用 | ❌ | 需 API key | ✅ 有免费档 |

## 七、结论

**⇒ 分工建议：**

```
每天主力、要能管、要文档   → DSH
要快、改动最小、成本敏感   → Codex
轻量问答、探索、免费试     → Antigravity
```

**⇒ 一个核心判断：**

> **三家模型都"够用"。真正的分水岭是 harness 让不让模型"多走一步"** ——
> 写自测、写取舍、写迁移说明，**不是模型聪明，是 harness 有预算并且提示了要做。**

**⇒ 反过来说：**题目简单、边界清楚时，**多出来的预算就是浪费**（第 3 题 Antigravity 用最少的代码就过了验收）。

## 八、可复现

**⇒ 隔离副本：**`D:\Work\tri3\{agy,dsh,codex}`（基线在 `_src`）

**⇒ 提示词原文：**`D:\Work\tri3\题目-task3.md`

**⇒ Antigravity 调用封装：**`%LOCALAPPDATA%\agy-cli.ps1`

```powershell
-Prompt   提示词
-Effort   low|medium|high|xhigh|max（默认 low）
-OutFormat text|json（json 带 usage）
-WorkDir  工作目录
-Danger   加 --dangerously-skip-permissions
```

**⇒ 调用方式：**SSH → 写 ps1 → `schtasks /it` 投递 → 读输出文件。

**⇒ 基线 selftest：**82 过 / 0 败（三个副本都验证过）

## 附：三条开源使用边界

**⇒ ①** Antigravity 官方 FAQ 明确禁止把 `agy` 包进第三方 agent（点名 OpenClaw、Claude Code、OpenCode），**违反可能封号。**

**⇒ ②** 免费档只有 Gemini 4 Hydrogen，**Carbon / Neon 需付费。**

**⇒ ③** 官网按**账号关联地区**判断可用性，**不看出口 IP** —— 换节点解决不了地区限制。
