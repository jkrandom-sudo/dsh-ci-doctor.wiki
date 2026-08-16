# Tools Reference · 工具参考

The plugin registers two agent tools. Agents normally call them on your behalf — this page is the exact contract.
插件注册两个 agent 工具。通常由 agent 代为调用 —— 本页是精确契约。

## `ci_watch`

Starts a background job that polls GitHub Actions for **new** failed runs and settles when one lands (or when it expires / is cancelled).
启动一个后台作业，轮询 GitHub Actions 的**新增**失败运行，发现后收尾（或到期 / 被取消）。

### Parameters · 参数

| Parameter | Type | Default | Meaning |
| --- | --- | --- | --- |
| `repo` | string | current workdir's repo · 当前目录所在仓库 | `owner/name` repository |
| `workflow` | string | — | Workflow name or filename filter · 按工作流名或文件名过滤 |
| `branch` | string | — | Branch filter · 按分支过滤 |
| `intervalSeconds` | number | `pollIntervalSeconds` config (30) | Poll interval, min 5 · 轮询间隔秒数，最小 5 |
| `timeoutMinutes` | number | `watchTimeoutMinutes` config (60) | Give up after this many minutes · 多少分钟后放弃 |
| `once` | boolean | `true` | Stop at the first detected failure · 发现第一个失败即停 |

### Behavior · 行为

- **Baseline · 基线** — the first successful poll records the current failed runs as history and never reports them. Only runs newer than the baseline fire the alarm. · 首次成功轮询把当前失败记录为历史，只报告比基线更新的运行。
- **Backoff · 退避** — transient errors (rate limit, network) back off exponentially (1×→2×→4×→…, capped); 5 consecutive failures settle the job as failed. Auth errors fail immediately. · 瞬时错误指数退避（封顶），连续 5 次失败作业失败；认证错误立即失败。
- **Deadline · 截止** — sleeps are capped at the remaining lifetime, so a watch never overshoots its `timeoutMinutes`. · 睡眠时长按剩余寿命截断，不会超时 overshoot。
- **Requires the jobs service · 依赖 jobs 服务** — on hosts without `ctx.jobs` the tool is unavailable; use `ci_diagnose` for a one-shot check. · 宿主无 `ctx.jobs` 时该工具不可用，请用 `ci_diagnose` 做一次性检查。

### Output · 输出

Settles with the detected run id and a ready-made next step:
收尾时给出检测到的 run id 和现成的下一步：

```
NEW CI FAILURE on owner/name: run #12345 (CI) https://github.com/owner/name/actions/runs/12345
Next: call ci_diagnose with repo="owner/name" runId=12345
```

Every result carries `repositoryWrites: false`. · 每个结果都携带 `repositoryWrites: false`。

## `ci_diagnose`

One-shot diagnosis of a workflow run: jobs, failed steps, error signatures, suspect files, trimmed log excerpts, rendered as a markdown card (or raw JSON).
对一次工作流运行做一次性诊断：作业、失败步骤、错误签名、嫌疑文件、裁剪日志摘录，渲染为 markdown 卡（或原始 JSON）。

### Parameters · 参数

| Parameter | Type | Default | Meaning |
| --- | --- | --- | --- |
| `repo` | string | current workdir's repo · 当前目录所在仓库 | `owner/name` repository |
| `runId` | number | latest failed run · 最近一次失败运行 | Workflow run id |
| `jobFilter` | string | — | Only diagnose failed jobs whose name contains this substring · 只诊断名字含此子串的失败作业 |
| `maxLines` | number | `maxLogLines` config (200) | Log lines kept per job, max 2000 · 每个作业保留的日志行数，上限 2000 |
| `format` | string | `markdown` | `markdown` card or `json` · markdown 卡或 JSON |

### Output value · 输出值

```jsonc
{
  "repo": "owner/name",
  "runId": 12345,
  "conclusion": "failure",
  "runUrl": "https://github.com/owner/name/actions/runs/12345",
  "jobs": [
    {
      "name": "test",
      "failedSteps": [{ "name": "pnpm test", "conclusion": "failure" }],
      "signatures": [
        { "id": "81a0edf32878", "category": "timeout", "text": "…", "seenCount": 3 }
      ],
      "suspectFiles": ["src/app.ts"],
      "logExcerpt": "…"
    }
  ],
  "repositoryWrites": false
}
```

### Notes · 说明

- **Signature categories · 签名分类** — `test` / `build` / `lint` / `typecheck` / `dependency` / `network` / `permission` / `timeout` / `infra` / `unknown`.
- **Log fetch · 日志获取** — job logs are fetched through the host shell with a 4 MB capture budget (the host default of 64 KiB is far too small for CI logs). · 作业日志通过宿主 shell 获取，捕获上限提升到 4 MB（宿主默认 64 KiB 对 CI 日志远远不够）。
- **Per-job containment · 单作业容错** — if one job's log cannot be fetched, the card marks that job `Log unavailable` and continues with the rest. · 某个作业日志拉取失败时，该作业标记为 `Log unavailable`，其余作业照常。
- **Injection guard · 注入防护** — log content is attacker-controlled, so excerpts are wrapped in four-backtick fences and any 4+ backtick run inside the log is collapsed — a crafted log cannot break out of the fence and inject instructions. · 日志属于不可信内容：摘录用四反引号围栏包裹，日志内 4 个以上连续反引号会被折叠，伪造日志无法逃出围栏注入指令。
