# Installation · 安装

## Prerequisites · 前置要求

1. A [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) profile (e.g. `web`).
   一个 DeepSeek Harness profile（例如 `web`）。
2. The [GitHub CLI](https://cli.github.com/) installed and authenticated:
   已安装并登录 [GitHub CLI](https://cli.github.com/)：

   ```bash
   gh auth login
   gh auth status   # verify · 验证
   ```

   The plugin reuses this session — there is no token or key to configure separately.
   插件直接复用该会话 —— 无需单独配置任何 token 或密钥。

## Install · 安装

```bash
dsh plugin --profile web add dsh-ci-doctor
```

Replace `web` with your profile name if you use a different one.
如果你使用其他 profile，把 `web` 换成对应名称。

## Verify · 验证

Ask your agent in the running profile · 在运行中的 profile 里问 agent：

> _"Diagnose the latest failed CI run on owner/repo"_
> _「诊断一下 owner/repo 最近一次失败的 CI 运行」_

If the tools registered correctly you get a markdown diagnosis card. If `ci_watch` reports that the jobs service is unavailable, your host profile does not expose background jobs — `ci_diagnose` still works; see [[Troubleshooting]].
如果工具注册成功，你会得到一张 markdown 诊断卡。如果 `ci_watch` 提示 jobs 服务不可用，说明宿主 profile 未提供后台作业服务 —— `ci_diagnose` 仍可用，参见 [[Troubleshooting]]。

## Optional: the invariant companion · 可选：invariant 伴随插件

The package ships an optional invariant (`dsh-ci-doctor/invariant`) that fails loudly if a tool result ever loses its `repositoryWrites: false` marker on hosts with an `invariants` service. Enable it if your profile supports invariants and you want a hard guarantee of the read-only contract.
包内附带一个可选 invariant（`dsh-ci-doctor/invariant`）：在带 `invariants` 服务的宿主上，一旦工具结果丢失 `repositoryWrites: false` 标记就立即报错。若你的 profile 支持 invariants 且希望强制保证只读契约，可启用它。

## Upgrade · 升级

```bash
dsh plugin --profile web add dsh-ci-doctor@latest
```

## Uninstall · 卸载

```bash
dsh plugin --profile web remove dsh-ci-doctor
```
