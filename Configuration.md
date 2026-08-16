# Configuration · 配置项

All options are optional. Set them in your profile's plugin configuration for `dsh-ci-doctor`.
所有配置项都是可选的，在 profile 的 `dsh-ci-doctor` 插件配置中设置。

| Option | Default | Min | Meaning |
| --- | --- | --- | --- |
| `pollIntervalSeconds` | `30` | 5 | Seconds between watch polls · 监视轮询间隔秒数 |
| `watchTimeoutMinutes` | `60` | 1 | Wall-clock lifetime of one watch · 单个监视的存活分钟数 |
| `maxLogLines` | `200` | 20 | Per-job log excerpt budget · 每个作业的日志摘录行数预算 |
| `ghBin` | `gh` | — | GitHub CLI executable (path or name) · GitHub CLI 可执行文件（路径或名称） |
| `ledgerEnabled` | `true` | — | Record signatures into the ledger · 是否把签名记入账本 |

## Validation rules · 校验规则

Config parsing is defensive — invalid values fall back to defaults instead of crashing or producing nonsense behavior:
配置解析是防御式的 —— 非法值回退到默认值，而不是崩溃或产生荒谬行为：

- Non-finite numbers (`NaN`, `Infinity`) or values below the minimum → default. · 非有限数值或低于最小值 → 回退默认。
- Blank-string `ghBin` → `gh`. · 空白字符串的 `ghBin` → `gh`。

## Examples · 示例

Poll faster and keep more log context:
更频繁轮询、保留更多日志上下文：

```json
{
  "pollIntervalSeconds": 15,
  "maxLogLines": 400
}
```

Use a `gh` binary at a custom path (paths with spaces are shell-quoted safely):
使用自定义路径的 `gh`（带空格的路径会被安全地 shell 引用）：

```json
{
  "ghBin": "/opt/my tools/gh"
}
```

Disable the signature ledger (diagnosis still works; `seen N×` history is lost):
关闭签名账本（诊断仍可用，但失去 `seen N×` 历史）：

```json
{
  "ledgerEnabled": false
}
```

Per-call overrides · 单次调用覆盖： `intervalSeconds`, `timeoutMinutes`, and `maxLines` can also be passed per tool call — see [[Tools Reference]]. · `intervalSeconds`、`timeoutMinutes`、`maxLines` 也可在单次工具调用时传入，见 [[Tools Reference]]。
