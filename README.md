# pi-runbook

语言：中文 | [English](README.en.md)

一份关于 [Pi Agent Harness](https://github.com/earendil-works/pi) 的源码阅读笔记、设计拆解和实验手册（当前已对齐上游 [`8d91521bf`](https://github.com/earendil-works/pi/commit/8d91521bf51a18cb362bfc651ea483bcc92a6914)，v1.7.0 周期）。

Pi 是一个小而可组合的 coding agent harness，并在同一套基础层上衍生出持久化多进程应用栈（`chord` + `pi-durable` + `pi-env`）。这个仓库试图回答一个问题：

> 如果要理解、扩展、二开，甚至参与维护一个现代 agent harness，应该从哪些边界看起？

这不是官方文档，也不是完整教程。它更像一份 field guide：把源码里的设计选择拆出来，整理成可阅读、可回看、可实验的文本。

## 怎么读

完整文档地图见：[docs/README.md](docs/README.md)。

源码依据和版本锚点见：[源码索引](docs/source-index.md)；常见概念见：[概念索引](docs/glossary.md)。

先读整体，再读边界：

1. [核心思想概览](docs/pi-overview.md)
2. [架构视觉地图](docs/visual-map.md)
3. [架构总览](docs/architecture.md)
4. [Agent Core](docs/agent-core.md)
5. [Coding Agent](docs/coding-agent.md)
6. [扩展系统](docs/extensions.md)
7. [工具执行与安全边界](docs/tool-execution-safety.md)
8. [Session / Storage](docs/session-storage.md)
9. [Pi Durable](docs/durable.md)
10. [Chord 对象运行时](docs/chord.md)
11. [Compaction](docs/compaction.md)
12. [Model Runtime / Auth](docs/model-runtime-auth.md)
13. [RPC / SDK](docs/rpc-sdk.md)
14. [Telemetry](docs/telemetry.md)

如果你想先用图建立印象，可以从 [架构视觉地图](docs/visual-map.md) 和 [文档视觉地图目录](docs/README.md#视觉地图目录) 开始。

如果你关心参与上游，可以直接看：

- [贡献路线](docs/contribution-playbook.md)
- [工程治理](docs/engineering.md)
- [行为评测](docs/evals.md)

## Reference

### Architecture

- [核心思想概览](docs/pi-overview.md) — Pi 的层级关系、核心抽象和设计取向。
- [架构视觉地图](docs/visual-map.md) — 用两条运行时主线、六个边界和对照表快速建立整体心智模型。
- [架构总览](docs/architecture.md) — 12 个 `packages/` 包、`apps/p2~p4`、双主线依赖图和模块边界。
- [Agent Core](docs/agent-core.md) — 零外部依赖的内存 agent loop、事件流和 tool call 执行模型。
- [AI Package](docs/ai-package.md) — provider、model、streaming、lazy API 适配与多模型抽象。
- [Coding Agent](docs/coding-agent.md) — 把 `agent-core`、`pi-codemode`、`pi-mcp`、`pi-tui` 组合成编程产品的 CLI/SDK 层。
- [TUI Engine](docs/tui-engine.md) — 终端 UI（主屏/备用屏双渲染器、布局、组件与差分渲染）。

### Runtime Boundaries

- [扩展系统](docs/extensions.md) — extension loader、项目信任边界、事件、commands、tools、MCP/provider 注册和 UI hook。
- [工具执行与安全边界](docs/tool-execution-safety.md) — `read` / `bash` / `powershell` / `edit` / `write`、嵌套工具调用（`codemode`）、hooks、truncation、mutation queue 和安全边界。
- [Session / Storage](docs/session-storage.md) — JSONL session、entry tree、branch、context projection 与双主线持久化差异。
- [Pi Durable](docs/durable.md) — 先落盘再展示的持久化 Agent Harness（崩溃恢复、定时睡眠、Signals、审批门、子 Agent、5 种存储后端与 `pi-env` SSH daemon）。
- [Chord 对象运行时](docs/chord.md) — 跨进程 client/server/worker 对象、契约、事务文档、存储同步与不重启热重载插件。
- [Compaction](docs/compaction.md) — context compaction、split turn、branch summary 和 checkpoint 思路。
- [Model Runtime / Auth](docs/model-runtime-auth.md) — `models.json`、`auth.json`、OAuth、虚拟模型、远端目录覆盖与 provider 组合。
- [RPC / SDK](docs/rpc-sdk.md) — 同进程 SDK、本地 JSONL RPC，以及跨进程宿主向 Chord + Durable 的演进。
- [Telemetry](docs/telemetry.md) — vendor-neutral `TelemetryContext` / propagation / metrics 契约、`AI_TELEMETRY_SCHEMA` / `DURABLE_TELEMETRY_SCHEMA` 与 SQLite 后端。
- [SQLite Session Backend](docs/session-backend.md)（历史参考）— 早期独立 SQLite session backend 的拆分逻辑（现已收口进 `pi-durable`）。
- [进程间通信协议](docs/protocol-transport.md)（通用原理）— JSONL 与二进制分帧的工程取舍（旧 CBOR 三包已由 `chord` 替代）。

### Engineering

- [工程治理](docs/engineering.md) — CI/CD、依赖锁与 `install-lock`、Nix 离线构建、供应链安全和维护风格。
- [行为评测](docs/evals.md) — 基于 `vitest-evals` 的 host smoke、Docker 反作弊沙箱配对消融（`without_docs` vs `with_docs`）与文档源码审计。
- [贡献路线](docs/contribution-playbook.md) — issue、PR、`lgtmi` / `lgtm` 准入机制、以及适合新参与者的切入方式。
- [双语文档策略](docs/bilingual-docs.md) — 中文优先、英文逐步稳定、未来 docs site 的结构设想。

## Repo layout

- `docs/` — 稳定的主题笔记和参考文档。
- `journal/` — 学习过程、临时判断和阶段性复盘。
- `experiments/` — 用小实验验证对源码设计的理解。
- `drafts/` — 还没整理成文档的想法。
- `.agents/skills/` — 仓库自带的 agent 写作/维护规范。

## Writing principles

- Keep notes source-grounded.
- Prefer diagrams and small examples over long narration.
- Separate “what the code does” from “my current interpretation”.
- Turn fuzzy understanding into experiments.
- Remove machine-local details before publishing.
