# pi-runbook 源码依据与版本索引

语言：[English](source-index.en.md) | 中文

这份索引回答一个问题：每篇 runbook 主题应该回到 Pi 的哪些源码边界去核对？

## 参考版本

本轮文档维护采用**分层滚动锚点**：

- 仓库基线快照：[`b7bb00b`](https://github.com/earendil-works/pi/commit/b7bb00b936dbe21b8e160b3e89efdec361846699)（2026-08-20）——适用于尚未单独复审的细页。
- 最新复审锚点：[`8d91521bf`](https://github.com/earendil-works/pi/commit/8d91521bf51a18cb362bfc651ea483bcc92a6914)（2026-12-01，v1.7.0 周期）——架构总览、视觉地图、Chord、Pi Durable、行为评测以及被替代旧页的演进说明已对齐该提交，并在下表对应行标出。

上游 `main` 会继续变化，这里的 commit 是复查锚点，不是永久版本号。

文档中的判断分成两类：

- **源码事实**：可以从下表的源码入口直接核对。
- **当前理解**：基于这些事实形成的设计解释；如果上游发生结构变化，应重新验证。

源文件链接统一指向这个 commit。想看最新实现时，可以把链接里的 commit 替换成 `main`。

## 主题与源码入口

| Runbook 主题 | 首要源码入口 | 主要核对点 |
| --- | --- | --- |
| [架构视觉地图](visual-map.md)（`8d91521bf`） | [`packages/`](https://github.com/earendil-works/pi/tree/8d91521bf51a18cb362bfc651ea483bcc92a6914/packages)、[`apps/`](https://github.com/earendil-works/pi/tree/8d91521bf51a18cb362bfc651ea483bcc92a6914/apps) | 双运行时主线与六个外围边界 |
| [核心思想概览](pi-overview.md) | [`packages/agent/src/agent-loop.ts`](https://github.com/earendil-works/pi/blob/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/agent/src/agent-loop.ts)、[`packages/ai/src/types.ts`](https://github.com/earendil-works/pi/blob/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/ai/src/types.ts) | 四层职责和 Agent 事件流 |
| [架构总览](architecture.md)（`8d91521bf`） | [`package.json`](https://github.com/earendil-works/pi/blob/8d91521bf51a18cb362bfc651ea483bcc92a6914/package.json)、[`packages/`](https://github.com/earendil-works/pi/tree/8d91521bf51a18cb362bfc651ea483bcc92a6914/packages)、[`apps/`](https://github.com/earendil-works/pi/tree/8d91521bf51a18cb362bfc651ea483bcc92a6914/apps) | 12 个包、`apps/p2~p4`、双主线与精确依赖 DAG |
| [Chord 对象运行时](chord.md)（`8d91521bf`） | [`packages/chord/README.md`](https://github.com/earendil-works/pi/blob/8d91521bf51a18cb362bfc651ea483bcc92a6914/packages/chord/README.md)、[`docs/design.md`](https://github.com/earendil-works/pi/blob/8d91521bf51a18cb362bfc651ea483bcc92a6914/packages/chord/docs/design.md)、[`src/`](https://github.com/earendil-works/pi/tree/8d91521bf51a18cb362bfc651ea483bcc92a6914/packages/chord/src) | 跨进程对象、契约、文档事务、存储同步与插件热重载 |
| [Pi Durable](durable.md)（`8d91521bf`） | [`packages/durable/README.md`](https://github.com/earendil-works/pi/blob/8d91521bf51a18cb362bfc651ea483bcc92a6914/packages/durable/README.md)、[`docs/spec.md`](https://github.com/earendil-works/pi/blob/8d91521bf51a18cb362bfc651ea483bcc92a6914/packages/durable/docs/spec.md)、[`packages/env/README.md`](https://github.com/earendil-works/pi/blob/8d91521bf51a18cb362bfc651ea483bcc92a6914/packages/env/README.md) | 先落盘再展示、睡眠/信号、子 Agent、多存储后端与远端 SSH daemon |
| [Agent Core](agent-core.md) | [`agent-loop.ts`](https://github.com/earendil-works/pi/blob/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/agent/src/agent-loop.ts)、[`agent.ts`](https://github.com/earendil-works/pi/blob/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/agent/src/agent.ts)、[`types.ts`](https://github.com/earendil-works/pi/blob/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/agent/src/types.ts) | follow-up、tool call、事件和退出路径 |
| [AI Package](ai-package.md) | [`packages/ai/src/types.ts`](https://github.com/earendil-works/pi/blob/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/ai/src/types.ts)、[`models.ts`](https://github.com/earendil-works/pi/blob/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/ai/src/models.ts)、[`providers/`](https://github.com/earendil-works/pi/tree/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/ai/src/providers) | 统一协议、Provider 和 capability |
| [Coding Agent](coding-agent.md) | [`agent-session.ts`](https://github.com/earendil-works/pi/blob/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/coding-agent/src/core/agent-session.ts)、[`core/tools/`](https://github.com/earendil-works/pi/tree/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/coding-agent/src/core/tools)、[`core/extensions/`](https://github.com/earendil-works/pi/tree/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/coding-agent/src/core/extensions) | 编程场景产品层的组合方式 |
| [TUI Engine](tui-engine.md) | [`packages/tui/src/ui.ts`](https://github.com/earendil-works/pi/blob/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/tui/src/ui.ts)、[`terminal.ts`](https://github.com/earendil-works/pi/blob/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/tui/src/terminal.ts)、[`components/`](https://github.com/earendil-works/pi/tree/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/tui/src/components) | 组件、终端和差分渲染 |
| [扩展系统](extensions.md) | [`core/extensions/loader.ts`](https://github.com/earendil-works/pi/blob/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/coding-agent/src/core/extensions/loader.ts)、[`runner.ts`](https://github.com/earendil-works/pi/blob/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/coding-agent/src/core/extensions/runner.ts)、[`examples/extensions/`](https://github.com/earendil-works/pi/tree/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/coding-agent/examples/extensions) | loader、trust、runner 和扩展实例 |
| [工具执行与安全边界](tool-execution-safety.md) | [`core/tools/`](https://github.com/earendil-works/pi/tree/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/coding-agent/src/core/tools) | 工具定义、截断、队列和文件变更 |
| [Session / Storage](session-storage.md) | [`session-manager.ts`](https://github.com/earendil-works/pi/blob/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/coding-agent/src/core/session-manager.ts)、[`docs/session-format.md`](https://github.com/earendil-works/pi/blob/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/coding-agent/docs/session-format.md) | entry tree、branch 和 context projection |
| [SQLite Session Backend](session-backend.md)（历史参考） | 早期 [`packages/storage/sqlite-node`](https://github.com/earendil-works/pi/tree/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/session-backends/sqlite-node)（`8d91521bf` 已移除，见 [Pi Durable](durable.md)） | 存储模块化历史演进对照 |
| [Compaction](compaction.md) | [`core/compaction/`](https://github.com/earendil-works/pi/tree/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/coding-agent/src/core/compaction) | checkpoint、retained tail 和 branch summary |
| [Model Runtime / Auth](model-runtime-auth.md) | [`model-runtime.ts`](https://github.com/earendil-works/pi/blob/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/coding-agent/src/core/model-runtime.ts)、[`provider-composer.ts`](https://github.com/earendil-works/pi/blob/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/coding-agent/src/core/provider-composer.ts)、[`runtime-credentials.ts`](https://github.com/earendil-works/pi/blob/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/coding-agent/src/core/runtime-credentials.ts) | Provider、model catalog 和认证 |
| [RPC / SDK](rpc-sdk.md) | [`core/sdk.ts`](https://github.com/earendil-works/pi/blob/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/coding-agent/src/core/sdk.ts)、[`modes/rpc/`](https://github.com/earendil-works/pi/tree/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/coding-agent/src/modes/rpc) | 同进程 SDK 和 JSONL RPC |
| [进程间通信协议](protocol-transport.md)（通用原理 / 旧远程包已替代） | [`modes/rpc/`](https://github.com/earendil-works/pi/tree/8d91521bf51a18cb362bfc651ea483bcc92a6914/packages/coding-agent/src/modes/rpc)（旧 `protocol/client/server` 已由 [Chord](chord.md) 替代） | 本地 JSONL 与分帧二进制传输原理 |
| [Telemetry](telemetry.md) | [`core/telemetry.ts`](https://github.com/earendil-works/pi/blob/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/coding-agent/src/core/telemetry.ts)、[`docs/observability.md`](https://github.com/earendil-works/pi/blob/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/agent/docs/observability.md) | span contract 和 runtime 观测 |
| [行为评测](evals.md)（`8d91521bf`） | [`packages/evals/src/cli.ts`](https://github.com/earendil-works/pi/blob/8d91521bf51a18cb362bfc651ea483bcc92a6914/packages/evals/src/cli.ts)、[`harness.ts`](https://github.com/earendil-works/pi/blob/8d91521bf51a18cb362bfc651ea483bcc92a6914/packages/evals/src/harness.ts)、[`report.ts`](https://github.com/earendil-works/pi/blob/8d91521bf51a18cb362bfc651ea483bcc92a6914/packages/evals/src/report.ts)、[`documentation-audit.eval.ts`](https://github.com/earendil-works/pi/blob/8d91521bf51a18cb362bfc651ea483bcc92a6914/packages/evals/evals/documentation-audit.eval.ts) | 真实 AgentSession、Docker 隔离配对消融与文档源码审计 |
| [工程治理](engineering.md) | [`package.json`](https://github.com/earendil-works/pi/blob/b7bb00b936dbe21b8e160b3e89efdec361846699/package.json)、[`scripts/`](https://github.com/earendil-works/pi/tree/b7bb00b936dbe21b8e160b3e89efdec361846699/scripts)、[`CONTRIBUTING.md`](https://github.com/earendil-works/pi/blob/b7bb00b936dbe21b8e160b3e89efdec361846699/CONTRIBUTING.md) | 质量门、依赖、发布和供应链 |
| [贡献路线](contribution-playbook.md) | [`CONTRIBUTING.md`](https://github.com/earendil-works/pi/blob/b7bb00b936dbe21b8e160b3e89efdec361846699/CONTRIBUTING.md)、[`SECURITY.md`](https://github.com/earendil-works/pi/blob/b7bb00b936dbe21b8e160b3e89efdec361846699/SECURITY.md) | Issue、PR 和安全边界 |
| [双语文档策略](bilingual-docs.md) | [runbook 文档规范](../.agents/skills/pi-runbook-writer/SKILL.md) | 中文探索、英文发布和版本元数据 |

## 如何使用这份索引

先读主题页，遇到关键判断时回到对应源码入口；如果源码已经变化，先记录变化，再决定是更新正文、实验还是仅更新解释。不要把当前理解直接写成上游事实。
