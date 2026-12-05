# DSH headless 的推理强度：默认 high，必须显式钉 low

> **最近更新：2026-12-05**

**⇒ 一句话问题：**`dsh --profile headless` 的 `reasoningEffort` **默认是 `high`**，
即使桌面版 profile 里写了 `low`，**CLI 也不会继承。**

**⇒ 后果：**同样的问题，headless 的 token 消耗能比桌面版**翻倍甚至更多。**

---

## 一、关键字段

**⇒ 真正决定强度的就这一个：**

```yaml
reasoningEffort: low      # low | high | off
```

**⇒ 它写在 `agent-default-model` 的 config 里：**

```yaml
- id: agent-default-model
  name: "@deepseek-ai/dsh-agent-default-model"
  config:
    provider: deepseek-official
    model: deepseek-flash
    reasoningEffort: low          # ← 关键字段
```

**⇒ 另外注意：**DSH 报的 token 里有四种口径，**别看到 `totalTokens` 大就以为贵：**

```
inputTokens       新输入
outputTokens      生成（受 reasoningEffort 影响最大）
cacheReadTokens   缓存命中读取（单价低得多）
totalTokens       含 cacheRead，不能直接当成本
```

**⇒ 比成本用 `outputToken` 或「非缓存 input+output」。**

---

## 二、现象

**⇒ 同一台机器、同一个模型，两条命令，花的钱差一截：**

```
Codex CLI     config.toml: model_reasoning_effort = "low"    ← 一直是 low
DSH headless  实际跑成 reasoningEffort = "high"              ← 默认值
```

**⇒ 桌面版 profile 里明明写了：**

```yaml
- id: agent-default-model
  config:
    provider: deepseek-official
    model: deepseek-flash
    reasoningEffort: low
```

**⇒ 但 headless 是另一套 profile，**它**根本没覆盖这一项。**

---

## 三、根因

**⇒ DSH 的配置是分层叠的：**

```
bundle 层（随包发布）  →  用户补丁层（profile 里的 cordis.patch.yml）
                            ↑ 优先级更高，可以覆盖 bundle
```

**⇒ headless 的用户补丁层里只有这几样：**

```
credentials        （让 CLI 复用桌面版凭据）
sandbox-policy     （danger-full-access）
approval.policy    （never）
time-context       （时区）
office / subagent-codex / mcp-client / ...
```

**⇒ 没有 `agent-default-model`。**

**⇒ 于是 `reasoningEffort` 走了 bundle 默认值 = `high`。**

**⇒ 桌面版 profile 里写了 low，**但那是**另一份文件**，**headless 读不到。**

---

## 四、怎么改

**⇒ 在 `~/.dsh/profiles/headless/cordis.patch.yml` 末尾加：**

```yaml
- id: agent-default-model
  name: "@deepseek-ai/dsh-agent-default-model"
  config:
    provider: deepseek-official
    model: deepseek-flash
    reasoningEffort: low
```

**⇒ 改之前先备份：**

```powershell
Copy-Item cordis.patch.yml "cordis.patch.yml.bak-$(Get-Date -f yyyyMMdd-HHmmss)-before-effort-low"
```

**⇒ 不用重启任何服务，**下次起会话就生效。

---

## 五、怎么确认真的生效（重要）

**⇒ 不要信配置，**要读**实际请求头。**

**⇒ DSH 的会话记录在：**

```
~/.dsh/sessions/<项目目录>/<session-id>/session.v4.jsonl.zstd
```

**⇒ 是 zstd 压缩的 jsonl，**解压后搜 `reasoningEffort`：

```python
import glob, io, os, re, zstandard as zstd
from collections import Counter

h = os.path.expandvars(r"C:\Users\Tian_Tian\.dsh\sessions")
s = sorted(glob.glob(os.path.join(h, "**", "*.jsonl.zstd"), recursive=True),
           key=os.path.getmtime, reverse=True)[0]
dctx = zstd.ZstdDecompressor()
t = dctx.stream_reader(io.BytesIO(open(s, "rb").read())).read().decode("utf-8", "replace")
print(Counter(re.findall(r'"reasoningEffort"\s*:\s*"([^"]+)"', t)))
```

**⇒ 改之前输出：**

```
{'high': 1, 'off': 1}
```

**⇒ 改之后输出：**

```
{'low': 1, 'off': 1}
```

**⇒ 里面那条 `off` 是另一个用途，**不影响。

**⇒ 请求头的完整样子：**

```json
{"type":"request/header","data":{"header":{"config":{
  "provider":"deepseek-official",
  "model":"deepseek-flash",
  "reasoningEffort":"low",
  "maxTokens":256000}}}}
```

---

## 六、为什么这个坑隐蔽

**⇒ ① 桌面版和 CLI 看起来是「同一个 DSH」**

**⇒ 但配置是两套，**profile 各管各的。

**⇒ ② 桌面版改了 low，**CLI 不会跟着变。

**⇒ ③ 从外面看**没有任何报错，**只是账单悄悄变高。**

**⇒ 判断办法：**翻会话记录的实际请求头，**看 `reasoningEffort` 到底是什么。**

---

## 七、其他同类隐患

**⇒ 同样的逻辑适用于任何「bundle 有默认值、桌面 profile 覆盖了、headless 没覆盖」的项：**

```
tools.mode
sandbox-policy.mode
approval.policy
workspaceRoot
```

**⇒ 判断原则：**只要桌面 profile 里手动写过某一项，
**就要检查 headless profile 有没有对应覆盖。**

---

## 八、一行速查

```
症状    headless 的 token 比预期高一截，比同类 CLI 贵
根因    reasoningEffort 走 bundle 默认 high，桌面 profile 的 low 传不过去
修法    headless 的 cordis.patch.yml 加 agent-default-model 段，写 low
验证    解压 session.v4.jsonl.zstd，搜 reasoningEffort 看实际值
```
