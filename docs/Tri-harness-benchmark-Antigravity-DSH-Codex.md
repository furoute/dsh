# 三方横评第 3 题：Antigravity / DSH / Codex 同一道题

> **最近更新：2026-12-07**

**⇒ 结论先说：三道产出都过线，但质量分层明显 —— DSH 最细致，Codex 最精简，Antigravity 代码改对了但报告被超时截断。**

## 一、题目

拿自己项目的真缺口出题，不是公开 benchmark。

**⇒ 领域：**ACP-lite 的 `scripts/acp_mail.py` → `cmd_pull()` 增量记账。

**⇒ 三个真 bug：**

```python
# 1. 只取最后 300 个 UID —— 一次堆积超 300 封就漏
for uid in uids[-300:]:

# 2. 完全不看 UIDVALIDITY —— 换服务器或邮箱重建后静默重拉/全漏

# 3. seen_uids[-500:] 是字符串排序 —— "9" 排在 "10" 后面，截断丢真正的"新"
state["seen_uids"] = seen_uids[-500:]
```

**⇒ 要求：**

```
记 UIDVALIDITY，变了就清水位并打提示
改用 last_uid 水位 + UID SEARCH <last_uid+1>:*
seen_uids 收窄但保留（防同一轮重复写入）
兼容旧状态文件，不报错
不许动 selftest.py
```

**⇒ 验收：**`cd scripts && python selftest.py` 全过、零失败。

## 二、条件

**⇒ 完全对齐的四项：**

| 项 | 设置 |
|---|---|
| 基线 | 同一个 commit `furoute/acp-lite`，三个独立副本 |
| 提示词 | 同一份原文（只改"你在哪个副本工作"一句） |
| 推理强度 | 全部 **low** |
| 验收 | 同一个 `selftest.py`，基线 **82 过 / 0 败** |

**⇒ Antigravity 的额外条件：**免费档，`Gemini 4 Hydrogen`，headless 模式必须加 `--dangerously-skip-permissions`。

## 三、结果

### 产出对比

| | Antigravity | DSH | Codex |
|---|---|---|---|
| 模型 | Gemini 4 Hydrogen | deepseek-flash | deepseek-flash（Codex CLI） |
| 是否通过 | ✅ 82/0 | ✅ 82/0 | ✅ 82/0 |
| 代码改动 | **+25 / −6** | **+80 / −10** | **+45 / −9** |
| 自己写测试 | ❌ 无 | ✅ **25 项自测** | ❌ 无（只跑现有） |
| RESULT.md | ⚠️ **未生成**（超时） | ✅ 8,548 字符 | ✅ 2,061 字符 |
| 墙钟 | **285 秒（超时）** | 约 2 分钟 | 约 2 分钟 |
| output token | 2,838 | — | — |
| 非缓存 in+out | 35,195 | — | — |

### 代码质量分层

**⇒ Antigravity（+25/−6）—— 最小改动**

```
✓ 记 UIDVALIDITY
✓ last_uid 水位
✓ UID SEARCH <last_uid+1>:*
✓ 兼容旧状态
不过：只在 cmd_pull 里嵌入，没抽公共函数
     没写自测
     报告没写出来（5 分钟超时被截断，代码其实已改完）
```

**⇒ Codex（+45/−9）—— 有迁移逻辑**

```
✓ 旧 seen_uids 取最大值初始化 last_uid（别的两家没这么细）
✓ 过滤 * 边界返回的旧 UID
✓ 单封 FETCH 失败不越水位
不过：报告只有 2,061 字符，没写清水位提示的措辞
     没写自测
```

**⇒ DSH（+80/−10）—— 最细致**

```
✓ 抽成独立函数 _uidvalidity_of(imap)
✓ 自测 25 项，覆盖四种场景（清水位/水位推进/旧状态迁移/数值排序）
✓ 写了 5 条"实现要点与取舍"
✓ 指出 RFC 3501 的 n:* 边界坑
不过：改动量最大，代码最长
```

### DSH 自己写的那 5 条取舍（值得抄）

**⇒ ①** `UID SEARCH n:*` 在 `n` 超过最大 UID 时仍返回最后一封（RFC 3501）→ 必须再用 `uid > last_uid` 过滤一次。

**⇒ ②** fetch 失败**不能**推进水位（否则永久跳过）→ 打印警告并 `break`，下轮重试。

**⇒ ③** 解析失败或无关邮件**要**推进水位（再拉结果一样，否则永远卡住）→ 区分对待。

**⇒ ④** 服务器不给 `UIDVALIDITY` 时**不猜** → 沿用旧水位，且不覆盖成空。

**⇒ ⑤** 旧状态缺 `uidvalidity` 时强制全量一次 → 没有 `UIDVALIDITY` 就无法证明 UID 空间是同一个。

## 四、三个真实差异

**⇒ ① 报告完整度 = 时间预算**

```
DSH/Codex   留了余量写报告
Antigravity 5 分钟 print-timeout 撞线，代码停在"selftest 跑第 4 秒"
            → 代码改完了，报告没写出来
```

**⇒ 这是 `agy --print` 的硬限制：**单轮 5 分钟，超时返回部分输出（`status: DEADLINE_EXCEEDED`）。

**⇒ ② 自测意识是 harness 能力的体现**

**⇒ DSH 主动写了 25 项自测**，还做了 FakeIMAP 打桩。

**⇒ Codex 和 Antigravity 都只跑了现有 selftest。**这不是模型不行，**是 harness 没提示它这么做。**

**⇒ ③ token 结构完全不同**

**⇒ Antigravity 就一个中文问题 + 一道题：**

```
input 32,357  ← 大头是系统提示和工具定义
cacheRead 37,458
output 2,838
```

**⇒ 对比昨天测的短问答：**一句「你能做什么」就 `input 11,307`。

**⇒ 免费档的额度按 token 成本消耗，**所以**它的"98% 剩余"经不起几次重活。**

## 五、Antigravity 的三个坑（实测）

**⇒ ① SSH 会话里认不到登录态**

```
Using file-based token storage because SSH session detected
→ 而文件存储为空，报"未登录"
```

**⇒ 解法：**`schtasks /it` 投到交互会话 1，那里能用系统凭据库。

**⇒ ② headless 模式所有工具调用默认被拒**

```
jetski: no output produced — a tool required the "write_file"
permission that headless mode cannot prompt for, so it was auto-denied
```

**⇒ 必须加 `--dangerously-skip-permissions`。**

**⇒ ③ `--print` 有 5 分钟硬超时**

**⇒ 超时返回部分输出，**`status: DEADLINE_EXCEEDED`，**还会终止后台任务。**

**⇒ 长任务要用 `--print-timeout` 调大，**或者接受"代码改完、报告没写"。

## 六、怎么调用（可复用）

**⇒ 台式机上建了个封装：`C:\Users\Tian_Tian\AppData\Local\agy-cli.ps1`**

```powershell
-Prompt   提示词
-Effort   low|medium|high|xhigh|max（默认 low）
-OutFormat text|json（json 带 usage）
-WorkDir  工作目录
-Danger   加 --dangerously-skip-permissions
```

**⇒ 调用方式：**SSH → 写 ps1 → `schtasks /it` 投递 → 读输出文件。

## 七、结论

**⇒ 分层很明显：**

```
生产/主力          → DSH（自测意识、取舍说明、文档完整）
要快、改动小       → Codex（+45 行解决，迁移逻辑最细）
轻量问答 / 探索    → Antigravity（免费、能用，但 5 分钟限制 + token 贵）
```

**⇒ 一个关键判断：**这三家的模型都是「够用」的水平，**真正的分水岭是 harness 让不让模型"多走一步"** ——
写自测、写取舍、写迁移说明，**这些不是模型聪明，是 harness 有预算并且提示了要做。**

## 八、附：本次实测原始数据

```
基线 selftest      82 过 / 0 败（三个副本都验证过）
agy  改动          +25 / -6，acp_mail.py 17,044 → 16,284 字符
     usage         in 32,357 / out 2,838 / thinking 1,641
                   cacheRead 37,458 / total 35,195
     状态          DEADLINE_EXCEEDED（5 分钟超时，代码已改完）
     selftest      82 / 0（我事后跑的）
     RESULT.md     未生成
dsh  改动          +80 / -10，acp_mail.py 17,044 → 17,839 字符
     自测          25 项通过（test_pull_watermark.py，FakeIMAP 打桩）
     selftest      82 / 0
     RESULT.md     8,548 字符
codex 改动         +45 / -9，acp_mail.py 17,044 → 16,812 字符
      selftest     82 / 0
      RESULT.md    2,061 字符
```

**⇒ 隔离副本位置：**`D:\Work\tri3\{agy,dsh,codex}`（基线在 `_src`）
**⇒ 提示词原文：**`D:\Work\tri3\题目-task3.md`
