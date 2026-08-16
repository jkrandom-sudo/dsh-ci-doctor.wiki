# Usage · 使用方法

You never call the tools directly — ask your agent in plain language and it picks the right one.
你不需要直接调用工具 —— 用自然语言告诉 agent，它会自动选对工具。

## Typical prompts · 典型说法

| You say · 你说 | The agent does · agent 执行 |
| --- | --- |
| _"Watch CI on this repo and tell me when something fails"_ · 「帮我盯着这个仓库的 CI，挂了告诉我」 | Starts a `ci_watch` background job · 启动 `ci_watch` 后台监视 |
| _"Why did the nightly build fail?"_ · 「nightly 构建为什么挂了？」 | Runs `ci_diagnose` on the latest failed run · 诊断最近一次失败运行 |
| _"Diagnose run 31782742089 on cli/cli"_ · 「诊断 cli/cli 的 31782742089 这次运行」 | Targeted `ci_diagnose` of one run · 定向诊断指定运行 |
| _"Keep an eye on the release branch for the next hour"_ · 「接下来一小时盯一下 release 分支」 | `ci_watch` with `branch` + `timeoutMinutes` · 带分支与时长的监视 |

## The watch → diagnose loop · 监视 → 诊断闭环

1. **Watch · 监视** — `ci_watch` polls for _new_ failed runs. The first poll only sets a baseline, so historical red runs never fire the alarm. · 首次轮询只建立基线，历史红色运行不会误报。
2. **Notify · 通知** — when a new failure lands, the job settles and tells you the run id, with a ready-made next step. · 发现新失败时作业收尾，给出 run id 和现成的下一步。
3. **Diagnose · 诊断** — the agent calls `ci_diagnose` with that run id and hands you the card. · agent 用该 run id 调用 `ci_diagnose`，给出诊断卡。
4. **Fix & re-watch · 修复并重新监视** — after pushing a fix, start a fresh watch to confirm green. · 推送修复后再起一个监视确认转绿。

## The diagnosis card · 诊断卡

```markdown
## CI diagnosis: cli/cli run #31782742089

**Conclusion:** failure · [run](https://github.com/cli/cli/actions/runs/31782742089)

### Job: Issue Triage (skills-driven)

**Failed steps:** triage
**Signatures:**

- `81a0edf32878` (timeout, first time seen) — server:http_server Session timeout configured…
  **Suspect files:** `script/triage.ts`

<details><summary>Log excerpt</summary>
…
</details>
```

- Each signature id is stable: the _same_ failure gets the _same_ id across runs (timestamps, hex ids, and numbers are masked). · 签名 id 稳定：同一个失败在不同运行中得到同一个 id（时间戳、十六进制 id、数字会被掩码）。
- `first time seen` vs `seen 3×` comes from the signature ledger — repeat failures are called out instead of pretending to be new. · `first time seen` 还是 `seen 3×` 来自签名账本 —— 复发问题会被直接标出。
- Log excerpts are trimmed to a budget with honest `… (skipped N lines) …` markers — content is never invented. · 日志摘录按预算裁剪并插入诚实的跳行标记 —— 绝不编造内容。

## Reading and cancelling a watch · 查看与取消监视

A watch is a first-class background job owned by the calling agent: its status lines can be read at any time, and it can be cancelled at any time (e.g. _"stop watching"_ · 「别盯了」). Watches also expire on their own after `timeoutMinutes`.
监视是归属调用方 agent 的一等后台作业：状态行随时可读，随时可取消（比如说「别盯了」）。到达 `timeoutMinutes` 后也会自行过期。
