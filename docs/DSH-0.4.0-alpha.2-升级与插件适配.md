# DSH 0.4.0-alpha.2 升级：CLI 插件对齐与桌面插件恢复

> 2026-12-26 实测。桌面版与 CLI（headless）宿主同步升到 `0.4.0-alpha.2` 后，
> CLI profile 的插件不会自动跟随，桌面 profile 的旧固定依赖与本机自研插件也会因接口变化失效。

## 一、结论

宿主升级 ≠ 插件升级。`dsh plugin --profile <name> list` 会按插件的 peer 依赖检查兼容性；
不匹配的插件仍留在 `node_modules` 里，但 profile 启动时会被拒绝加载。

本次两处修复：

| 位置 | 问题 | 修法 |
|---|---|---|
| headless profile | 10 个官方插件停在 `0.4.0-alpha.1`，8 个被拒载 | 全部升到 `0.4.0-alpha.2` |
| desktop profile | 5 个官方依赖仍固定在 `0.2.1-rc.2`，`dsh-subagent-codex` 被禁用 | 升到 `0.4.0-alpha.2` 后重新启用 |
| desktop 自研插件 `dsh-billing` | `timer` 服务已改名为 `std:timer`，插件卡在 `pending` | 改 `inject` 与定时器调用方式 |

## 二、CLI（headless）插件对齐

### 现象

宿主为 `0.4.0-alpha.2`，但 headless profile 的 10 个插件都还是 `0.4.0-alpha.1`。
启动检查报 8 个不兼容：`dsh-cua`、`dsh-cua-windows`、`dsh-mcp-client`、`dsh-skill-office`、
`dsh-subagent-codex`、`dsh-time-context`、`dsh-tool-document`、`dsh-tool-workspace-dependencies`。

### 升级

10 个包在 npm 上都有对应 `0.4.0-alpha.2`，一次性升级即可：

```powershell
# 如需代理，先设置 HTTP_PROXY / HTTPS_PROXY
$pkgs = "dsh-computer-use","dsh-cua","dsh-cua-windows","dsh-mcp-client","dsh-office-kit",
        "dsh-skill-office","dsh-subagent-codex","dsh-time-context",
        "dsh-tool-document","dsh-tool-workspace-dependencies" |
        ForEach-Object { "@deepseek-ai/$_@0.4.0-alpha.2" }
dsh plugin --profile headless add @pkgs
```

`cordis.patch.yml` 不需要改（本机 headless 的 CUA 段 `ui-cua` + `cua-runtime`、Office 段均保留）。

### 验证

```powershell
dsh plugin --profile headless list    # 应无 incompatible 警告
dsh --profile headless "只回答两个字：OK"
```

本次实测：依赖树 10 包全为 `0.4.0-alpha.2`；headless 启动正常；
`cua_run_code` 的 `getCapabilities()` 返回 `platform=windows`、`accessibility=true`、
`screenRecording=true`、`sessionLocked=false`；`document_render` 渲染 docx 第 1 页 **SUCCESS**。

备份：`package.json.bak-20261226-before-0.4.0-alpha.2` 与同名 `pnpm-lock.yaml` 备份。
回滚：恢复两个备份后执行 `dsh plugin --profile headless install`。

## 三、桌面 profile 插件失效

### 1. 官方依赖固定在旧版本

desktop profile 的 `package.json` 仍固定着：

- `dsh-client-ui-primitives`、`dsh-launch-environment`、`dsh-llm`、
  `dsh-subagent-codex`、`dsh-timeout`：`0.2.1-rc.2`
- `schemastery`：`3.18.4`

其中 `@deepseek-ai/dsh-subagent-codex@0.2.1-rc.2` 被兼容性检查拒绝，桌面端里该插件
`enabled=false, fiberPhase=null`，`subagent_codex` 工具随之不可用。

修法：

```powershell
dsh plugin --profile desktop add `
  "@deepseek-ai/dsh-client-ui-primitives@0.4.0-alpha.2" `
  "@deepseek-ai/dsh-launch-environment@0.4.0-alpha.2" `
  "@deepseek-ai/dsh-llm@0.4.0-alpha.2" `
  "@deepseek-ai/dsh-subagent-codex@0.4.0-alpha.2" `
  "@deepseek-ai/dsh-timeout@0.4.0-alpha.2" `
  "@deepseek-ai/schemastery@3.20.2-alpha.4"
```

升级后在插件管理里重新启用（或完全重启 DSH）。本次通过 `plugin_manager` 的
`set_plugin` 将 `include:subagent-codex` 置为 enabled，`list_plugins` 确认其恢复 `active`，
`dsh plugin --profile desktop list` 不再有兼容性警告。

备份：`package.json.bak-20261226-before-0.4.0-alpha.2`、`pnpm-lock.yaml` 同名备份、
`cordis.patch.yml.bak-20261226-before-fix-plugins`。

### 2. 自研插件 `dsh-billing` 卡在 `pending`

DSH 0.4.0 把 Cordis 的 timer 服务从 `timer` 改名为 `std:timer`，
并把 `timeout` / `interval` 等方法 mixin 到 `ctx` 上。旧代码仍声明

```js
const inject = ["webServer", "timer", "subprocess"];
// ...
ctx.timer.interval(() => { ensureFresh(ctx); }, 60000);
```

依赖解析不到名为 `timer` 的服务，因此插件 fiber 一直是 `pending`，
界面底部余额/今日消费一直显示占位符。

适配（仅改 timer 相关两处，token 仍走环境变量、不走命令行的安全实现保持不变）：

```js
const inject = ["webServer", "subprocess", "std:timer"];
// ...
ctx.interval(() => { ensureFresh(ctx); }, 60000);
```

改完后重载插件（`plugin_manager` 对 `include:dsh-billing` 做一次 disable → enable，
或重启 DSH）；状态恢复 `active`，界面底部重新显示充值余额与今日消费。

## 四、排查清单

1. 宿主升级后，桌面版与 CLI profile 分别执行 `dsh plugin --profile <name> list`，
   看是否有 `incompatible` 警告；只装最新宿主不会自动升级 profile 里钉住的插件。
2. `compatibility.json` 里的版本豁免只是风险接受，不是修复；优先升级到兼容版本。
3. 桌面 profile 里的旧依赖会与宿主内置版本并存，旧版本可能导致插件被拒载或行为异常。
4. 本机自研插件升级后若 `enabled=true` 但 `fiberPhase` 为 `pending`，优先检查
   `inject` 里引用的宿主服务是否改名（例如 `timer` → `std:timer`）。
5. 改动前备份 `package.json`、`pnpm-lock.yaml`、`cordis.patch.yml` 与本机插件源码。

## 五、本次涉及的本机插件备份

- `dsh-billing/lib/index.js.bak-20261226-before-0.4.0`（插件源码；仓库内 `plugins/dsh-billing` 已同步 timer 适配）
- 桌面 profile：`package.json.bak-20261226-before-0.4.0-alpha.2`、
  `pnpm-lock.yaml.bak-20261226-before-0.4.0-alpha.2`、
  `package.json.bak-20261226-before-fix-plugins`、
  `pnpm-lock.yaml.bak-20261226-before-fix-plugins`、
  `cordis.patch.yml.bak-20261226-before-fix-plugins`
- headless profile：`package.json.bak-20261226-before-0.4.0-alpha.2`、
  `pnpm-lock.yaml.bak-20261226-before-0.4.0-alpha.2`
