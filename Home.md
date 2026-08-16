# dsh-ci-doctor Wiki

**CI failure, diagnosed before you even open the logs.**
**CI 失败了？诊断结果在你打开日志之前就已经就绪。**

`dsh-ci-doctor` is a [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) plugin that watches GitHub Actions for new failures and turns raw job logs into structured diagnosis cards — normalized error signatures, failure categories, suspect files, trimmed log excerpts — and remembers every signature it has ever seen, so repeat failures are called out on sight.

`dsh-ci-doctor` 是一个 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 插件：监视 GitHub Actions 的新失败，把原始作业日志变成结构化诊断卡 —— 归一化错误签名、失败分类、嫌疑文件、裁剪后的日志摘录 —— 并记住见过的每一个签名，老问题复发时一眼认出。

## Contents · 目录

| Page | 内容 |
| --- | --- |
| [[Installation]] | 安装与前置要求 |
| [[Usage]] | 自然语言用法与典型工作流 |
| [[Tools Reference]] | `ci_watch` / `ci_diagnose` 参数与输出 |
| [[Configuration]] | 配置项详解 |
| [[Architecture]] | 工作原理：Cordis 接缝、签名、账本、只读契约 |
| [[Troubleshooting]] | 常见问题与排查 |

## At a glance · 一览

- **Two agent tools · 两个 agent 工具** — `ci_watch` (background watcher · 后台监视) and `ci_diagnose` (one-shot diagnosis · 一次性诊断)
- **Read-only · 只读** — only ever calls `gh api` to read; never pushes, merges, cancels, or reruns · 只通过 `gh api` 读取，绝不 push / 合并 / 取消 / 重跑
- **Zero config · 零配置** — reuses your authenticated `gh` CLI session · 直接复用本机已登录的 `gh` 会话
- **npm** — [`dsh-ci-doctor`](https://www.npmjs.com/package/dsh-ci-doctor) · **License** — MIT

## Quick start · 快速开始

```bash
dsh plugin --profile web add dsh-ci-doctor
```

Then just ask your agent · 然后直接对 agent 说：

> _"Watch CI on this repo and tell me when something fails"_
> _「帮我盯着这个仓库的 CI，挂了告诉我」_
