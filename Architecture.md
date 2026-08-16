# Architecture · 架构

## Design rules · 设计原则

1. **Documented seams only · 只走文档化接缝** — the plugin speaks to the host only through documented Cordis services and imports no `@deepseek-ai/*` package. · 插件只通过文档化的 Cordis 服务与宿主交互，不 import 任何 `@deepseek-ai/*` 包。
2. **Read-only by contract · 只读契约** — both tools only ever read GitHub state via `gh api`. Every result carries `repositoryWrites: false`, and an optional invariant companion fails loudly if the marker is ever lost. · 两个工具只通过 `gh api` 读取 GitHub 状态；每个结果携带 `repositoryWrites: false`，可选 invariant 伴随插件在标记丢失时立即报错。
3. **Never invent content · 绝不编造内容** — log excerpts are real trimmed log lines with honest `… (skipped N lines) …` markers. · 日志摘录是真实裁剪的日志行，带诚实的跳行标记。

## Host seams · 宿主接缝

| Cordis service | Used for · 用途 |
| --- | --- |
| `tools` | Registers `ci_watch` / `ci_diagnose` on the real tool runtime · 在真实工具运行时上注册两个工具 |
| `jobs` | `ci_watch` runs as a first-class streaming background job owned by the calling agent · 监视作为一等流式后台作业运行 |
| `shell` | Every `gh` call goes through the host's guarded, sandboxed execution pipeline · 所有 `gh` 调用走宿主受防护的沙箱执行管线 |
| `storageDomain` | The signature ledger persists as the `ci_doctor` storage unit · 签名账本持久化为 `ci_doctor` 存储单元 |

All service captures are **lazy** (resolved at call time, not at mount time), so plugin mount order never matters.
所有服务捕获都是**惰性**的（调用时解析，而非挂载时），因此插件挂载顺序无关紧要。

## Module map · 模块一览

```
src/
├── index.ts       entry: config resolution + plugin export · 入口：配置解析 + 插件导出
├── runtime.ts     tool definitions, rendering, Cordis wiring · 工具定义、渲染、Cordis 装配
├── watcher.ts     poll loop: baseline, backoff, deadline, cancel · 轮询循环：基线、退避、截止、取消
├── gh.ts          gh CLI client + host-shell runner · gh CLI 客户端 + 宿主 shell 执行器
├── signatures.ts  log line → normalized signature · 日志行 → 归一化签名
├── logs.ts        excerpt trimming with skipped-line markers · 带跳行标记的摘录裁剪
├── ledger.ts      signature history (domain or memory) · 签名历史（domain 或内存）
├── events.ts      typed event helpers · 类型化事件辅助
├── config.ts      defensive config resolution · 防御式配置解析
└── invariant.ts   repositoryWrites:false watchdog · 只读标记看门狗
```

## Watcher state machine · 监视器状态机

```
start ──► baseline poll ──► sleep(interval × backoff, ≤ remaining lifetime) ──► poll
              │                                                            │
              │                                    new failure ───────────►┤ settle: completed
              │                                    5 consecutive errors ──►┤ settle: failed
              ▼                                                            │
     baseline = max(failed run ids)                    cancel / deadline ─►┘ settle: killed / expired
     (historical runs suppressed · 压制历史运行)
```

Key invariants · 关键不变量：

- Detection stays **suppressed** until a baseline is actually established — a transient first-poll failure never turns pre-existing red runs into false alarms. · 基线真正建立前检测保持**压制** —— 首次轮询的瞬时失败不会把历史红色运行变成误报。
- Sleeps are capped at the remaining lifetime and interrupted by cancel. · 睡眠按剩余寿命截断，且可被取消打断。
- A cancel landing mid-poll wins over the in-flight detection. · 轮询进行中到来的取消优先于进行中的检测结果。

## Signatures · 签名

1. Strip ANSI, unwrap `##[error]` markers, drop noise lines (group/notice markers, stack frames, npm warnings). · 去 ANSI、解包 `##[error]` 标记、丢弃噪声行（分组/通知标记、堆栈帧、npm 警告）。
2. Normalize: mask timestamps, hex ids (7+ chars, covers sha256), and standalone numbers. · 归一化：掩码时间戳、十六进制 id（7 位以上，覆盖 sha256）、独立数字。
3. Hash → stable 12-hex-char id. The same failure gets the same id across runs. · 哈希 → 稳定的 12 位十六进制 id，同一失败跨运行同 id。
4. Classify: `test` / `build` / `lint` / `typecheck` / `dependency` / `network` / `permission` / `timeout` / `infra` / `unknown`. · 分类。
5. Mine suspect files, dropping vendor/absolute toolchain paths. · 挖掘嫌疑文件，剔除 vendor 与工具链绝对路径。

## The ledger · 账本

Every diagnosed signature is recorded: count, first/last sighting, last repo and run URL.
每个诊断过的签名都会记录：出现次数、首次/最近目击、最近仓库与运行链接。

- With a storage domain: durable `ci_doctor` unit in the DSH storage directory. · 有 storage domain 时：持久化为 DSH 存储目录下的 `ci_doctor` 单元。
- Without one: in-memory, and the card says so. · 没有时：内存账本，诊断卡会注明。
- Concurrent upserts are **serialized** so no observation is lost in the read-modify-write window. · 并发写入被**串行化**，读-改-写窗口内不会丢观测。

## Security notes · 安全说明

- **Shell injection · 命令注入** — `gh` commands are built with strict shell-quoting; repo names are validated, ids are numbers, and even `ghBin` paths with spaces stay one shell word. · `gh` 命令经严格 shell 引用构造；仓库名有校验，id 为数字，带空格的二进制路径也保持单一 shell 词。
- **Prompt injection · 提示注入** — CI logs are attacker-controlled. Excerpts are wrapped in four-backtick fences and 4+ backtick runs inside the log are collapsed, so a crafted log cannot break out and inject instructions into the agent. · CI 日志是不可信内容：摘录用四反引号围栏包裹、日志内 4+ 连续反引号被折叠，伪造日志无法逃出围栏向 agent 注入指令。
- **Capture budget · 捕获预算** — log fetches request a 4 MB stdout budget (host default is 64 KiB), keeping multi-megabyte CI logs intact. · 日志拉取申请 4 MB stdout 预算（宿主默认 64 KiB），保证数 MB 的 CI 日志完整。
