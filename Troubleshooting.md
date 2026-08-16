# Troubleshooting · 排查

## "gh auth login required" / authentication errors · 认证错误

The plugin reuses your `gh` CLI session. Check it:
插件复用你的 `gh` CLI 会话，请检查：

```bash
gh auth status
gh auth login   # if not authenticated · 未登录则执行
```

If `gh` lives at a custom path, set `ghBin` in the [[Configuration]].
如果 `gh` 在自定义路径，请在 [[Configuration]] 中设置 `ghBin`。

A watch fails **immediately** on auth errors (no retries) — fix the login and start a new watch.
监视遇到认证错误会**立即失败**（不重试）—— 修好登录后重新起监视。

## Rate limiting · 速率限制

GitHub API rate limits surface as transient errors: the watcher backs off exponentially and retries. Only **5 consecutive** failures settle the job as failed.
GitHub API 限流表现为瞬时错误：监视器指数退避重试，只有**连续 5 次**失败才让作业失败。

If you hit limits often, raise `pollIntervalSeconds` (see [[Configuration]]).
如果经常触发限流，调大 `pollIntervalSeconds`（见 [[Configuration]]）。

## "ci_watch requires the host jobs service" · 宿主无 jobs 服务

`ci_watch` needs the host's background-job service (`ctx.jobs`). Profiles without it simply don't offer the watch tool — use `ci_diagnose` for one-shot checks; it has no jobs dependency.
`ci_watch` 依赖宿主的后台作业服务（`ctx.jobs`）。没有该服务的 profile 不提供监视工具 —— 请用 `ci_diagnose` 做一次性检查，它不依赖 jobs。

## The watch never fires for a failure I can see on GitHub · 监视没报 GitHub 上看得见的失败

Most likely it's a **historical** failure: the first poll baselines all currently-failed runs and only runs **newer than the baseline** fire. Push a new commit (or re-run the workflow) and the watch will catch it.
大概率是**历史**失败：首次轮询会把当前所有失败运行记为基线，只有**比基线更新**的运行才会报警。推一个新提交（或重跑工作流）即可被捕获。

Also check `branch` / `workflow` filters — a mismatched filter silently hides runs.
再检查 `branch` / `workflow` 过滤条件 —— 不匹配的过滤会静默隐藏运行。

## "could not resolve" the repository · 无法解析仓库

When `repo` is omitted, the plugin runs `gh repo view` in the current workdir. That fails outside a GitHub checkout — pass `repo: "owner/name"` explicitly.
省略 `repo` 时，插件会在当前工作目录执行 `gh repo view`。不在 GitHub 检出目录中会失败 —— 请显式传入 `repo: "owner/name"`。

## Log excerpt says "Log unavailable" · 日志摘录显示不可用

One job's log fetch failed (deleted logs, permissions, transient API error). The diagnosis **continues with the other jobs** — the card marks only the affected job. Re-run `ci_diagnose`; if it persists, open the run on GitHub to check the job's logs manually.
某个作业的日志拉取失败（日志被删、权限、瞬时 API 错误）。诊断会**继续处理其余作业**，只标记受影响的那个。重跑 `ci_diagnose`；若持续失败，在 GitHub 上手动查看该作业日志。

## Large logs look truncated · 大日志看起来被截断

Excerpts are trimmed to `maxLines` per job (default 200, max 2000) with `… (skipped N lines) …` markers. Raise `maxLines` per call or `maxLogLines` in [[Configuration]]. Fetches use a 4 MB capture budget — logs beyond that are tail-retained by the host shell.
摘录按每作业 `maxLines` 裁剪（默认 200，上限 2000），带跳行标记。可在调用时传 `maxLines` 或在 [[Configuration]] 调大 `maxLogLines`。拉取预算为 4 MB，超出部分由宿主 shell 保留尾部。

## Signatures always show "first time seen" · 签名总显示首次出现

The ledger is in-memory on profiles without a storage domain, so history resets on restart. On profiles with a storage domain, check that `ledgerEnabled` is not `false`.
没有 storage domain 的 profile 使用内存账本，重启即清空。有 storage domain 的 profile 请检查 `ledgerEnabled` 是否为 `false`。

## Still stuck? · 还没解决？

Open an issue with the tool output and your profile name:
带上工具输出和 profile 名称提 issue：
<https://github.com/jkrandom-sudo/dsh-ci-doctor/issues>
