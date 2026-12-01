# 架构总览

语言：[English](architecture.en.md) | 中文

> 源码锚点：已对齐上游 `earendil-works/pi` 的 [`8d91521bf`](https://github.com/earendil-works/pi/commit/8d91521bf51a18cb362bfc651ea483bcc92a6914)（2026-12-01，v1.7.0 周期）。
> 本文回答：Pi 这个 monorepo 现在有哪些包和 `apps/`、谁依赖谁、两条运行时主线如何分工，以及为什么旧的 `protocol/client/server/session-backends` 被新栈替代。

Pi 是一个 npm workspaces monorepo，当前包含 **12 个 `packages/` 包 + `apps/` 多端应用目录（`p2` / `p3` / `p4` 及 macOS/Windows 壳）**。如果你还没有建立整体画面，可以先看 [架构视觉地图](visual-map.md)；至于“为什么要分层隔离变化频率”，见 [核心思想概览](pi-overview.md)。

![Pi Monorepo Map](assets/pi-monorepo-map.png)

上图按双运行时主线与共享底层概括当前 12 个包和 `apps/p2~p4` 的分组；精确依赖方向见下表与 Mermaid DAG。

## 十二个包（源码事实）

下表直接统计自各包 `package.json`（“外部依赖数”仅计 `dependencies` 中的直接外部依赖，不含内部 `@earendil-works/*` 与 `devDependencies`）：

| 目录 | npm 包 | 定位 | 内部依赖 | 外部依赖数 |
| --- | --- | --- | --- | ---: |
| `packages/schema` | `@earendil-works/pi-schema` | 无 `eval` JSON Schema 校验器（draft 2020-12 / 7，编译为闭包） | 无 | 0 |
| `packages/telemetry` | `@earendil-works/pi-telemetry` | 厂商中立遥测契约与 typed schema 工具 | 无 | 0 |
| `packages/tui` | `@earendil-works/pi-tui` | 终端差分渲染 UI 库 | 无 | 3 |
| `packages/codemode` | `@earendil-works/pi-codemode` | QuickJS-WASM 沙箱 JS 执行（唯一能力是调用注入工具） | 无 | 1 |
| `packages/mcp` | `@earendil-works/pi-mcp` | 独立 MCP 客户端（stdio + Streamable HTTP，兼容无状态 `2026-07-28` 协议） | 无 | 1 |
| `packages/ai` | `@earendil-works/pi-ai` | 统一多 Provider LLM API 与模型目录 | `pi-schema`, `pi-telemetry` | 9 |
| `packages/agent` | `@earendil-works/pi-agent-core` | 通用内存 Agent Loop、状态管理与传输抽象 | `pi-ai`, `pi-schema` | 0 |
| `packages/coding-agent` | `@earendil-works/pi-coding-agent` | 交互式编程 Agent CLI / SDK / JSONL RPC 产品层 | `pi-agent-core`, `pi-ai`, `pi-codemode`, `pi-mcp`, `pi-tui` | 17 |
| `packages/evals` | `@earendil-works/pi-evals`（private） | 行为回归、Docker 隔离配对消融与文档源码审计 | 无（dev: `pi-ai`, `pi-coding-agent`） | 0 |
| `packages/chord` | `@earendil-works/chord` | 跨进程对象运行时（契约、文档、存储、热重载插件、HTTP/Worker/Web/TUI） | `pi-schema`, `pi-telemetry` | 0 |
| `packages/durable` | `@earendil-works/pi-durable` | 持久化可崩溃恢复的 Agent Harness（先落盘再展示、任务状态机、信号、子 Agent） | `chord`, `pi-ai`, `pi-codemode`, `pi-schema`, `pi-telemetry` | 2 |
| `packages/env` | `@earendil-works/pi-env` | 面向 `pi-durable` 的远程执行环境（SSH 部署 Rust daemon + `RemoteExecutionEnv`） | `chord`, `pi-durable` | 0 |

顶层 `apps/` 则承载基于新栈构建的多端“一人一 Pi”应用（均为 private workspace）：

- `apps/p2` / `apps/p2-mac`：早期基于 Chord + Durable 的多端应用（含 `plugins/subagents`）。
- `apps/p3` / `apps/p3-mac` / `apps/p3-windows`：Chord v2 上的继任者（服务端 + 每会话 worker + 原生 macOS/Windows 壳 + `plugins/harness`）。
- `apps/p4`：在 `p3` 旁按目标 API 从零重建的干净底座（同为 server + per-session worker + 插件热更新）。

## 两条运行时主线与精确依赖图（源码事实）

新版仓库最关键的结构特征，是在**同一套零/低依赖基础层**之上分出**两条清晰的运行时主线**：

```mermaid
flowchart TD
    subgraph Apps["多端应用层 (apps/)"]
        P234["apps/p2 · p3 · p4"]
    end

    subgraph Track2["主线 B：持久化多进程应用栈 (Experimental)"]
        ENV["pi-env"]
        DURABLE["pi-durable"]
        CHORD["chord"]
    end

    subgraph Track1["主线 A：交互式 CLI 产品栈 (Stable v1.7.0)"]
        CODING["pi-coding-agent"]
        CORE["pi-agent-core"]
        EVALS["pi-evals (private)"]
    end

    subgraph Base["共享能力与零依赖叶子"]
        AI["pi-ai"]
        TUI["pi-tui"]
        CODE["pi-codemode"]
        MCP["pi-mcp"]
        SCHEMA["pi-schema"]
        TELE["pi-telemetry"]
    end

    CODING --> CORE
    CODING --> AI
    CODING --> TUI
    CODING --> CODE
    CODING --> MCP
    CORE --> AI
    CORE --> SCHEMA
    EVALS -.->|dev| CODING
    EVALS -.->|dev| AI

    P234 --> ENV
    P234 --> DURABLE
    P234 --> CHORD
    P234 --> AI
    ENV --> DURABLE
    ENV --> CHORD
    DURABLE --> CHORD
    DURABLE --> AI
    DURABLE --> CODE
    DURABLE --> SCHEMA
    DURABLE --> TELE
    CHORD --> SCHEMA
    CHORD --> TELE

    AI --> SCHEMA
    AI --> TELE
```

几个值得注意的源码事实：

1. **五个绝对叶子包**：`pi-schema`、`pi-telemetry`、`pi-tui`、`pi-codemode`、`pi-mcp` 彼此零内部依赖；其中 `pi-schema` 和 `pi-telemetry` 外部依赖也是 `0`，成为整仓最底层的公共语言。
2. **`pi-agent-core` 彻底瘦身**：外部依赖降为 `0`，只留 `agent-loop.ts`、`agent.ts`、`proxy.ts`、`stream-fn.ts`、`types.ts`；早期尝试放进去的 `harness/` 和 `search/` 已移出，持久化与可恢复执行全部收口到 `pi-durable`。
3. **`pi-coding-agent` 不再依赖远程会话包**：早期依赖的 `pi-client` / `pi-protocol` 已经移除；现在它直接组合 `pi-agent-core` + `pi-ai` + `pi-tui` + `pi-codemode` + `pi-mcp`，专注做好本地 CLI / SDK / JSONL RPC。
4. **`pi-durable` 不依赖 `pi-agent-core`**：它直接站在 `pi-ai` + `chord` 之上，用“原子提交 + 状态机任务（`pi.generation` / `pi.tool`）”重写了 Agent 执行循环，而不是在内存循环外包一层壳。
5. **依赖仍然严格单向无环**：根 `package.json` 的 `build` 顺序（`telemetry -> schema -> chord -> tui -> codemode -> mcp -> ai -> durable -> env -> agent -> coding-agent`）直接反映了这条 DAG。

## 模块边界：谁刻意不知道什么

| 包 / 分层 | 知道什么 | 刻意不知道什么 |
| --- | --- | --- |
| `pi-schema` | JSON Schema 校验与类型构造器 | 任何网络、运行时、模型或业务实体 |
| `pi-telemetry` | 厂商中立的 span / event / metric 契约 | 具体 exporter、provider、agent loop |
| `pi-tui` | 字符布局、键盘/鼠标输入、差分渲染 | LLM、agent、文件系统、网络 |
| `pi-codemode` | QuickJS-WASM 沙箱与注入工具桥接 | 具体是文件工具、MCP 还是业务 API |
| `pi-mcp` | MCP 协议帧、stdio/HTTP 传输、版本协商 | Agent loop、会话存储 |
| `pi-ai` | Provider 协议、模型目录、流式输出、认证 | Agent loop、会话树、工具策略 |
| `pi-agent-core` | 内存消息循环、tool call 协议、steering/follow-up | 持久化存储、文件/bash 语义、多进程通信 |
| `pi-coding-agent` | 本地文件/bash 工具、JSONL 会话、扩展、TUI/RPC/SDK | 跨进程对象托管、服务端多会话编排 |
| `chord` | 跨进程对象、契约、文档事务、存储/同步、插件热重载 | LLM、提示词、Agent 生成循环 |
| `pi-durable` | 先落盘再展示的会话/任务状态机、睡眠、信号、压缩、子 Agent | 具体 UI 表面、远端机器 SSH 细节 |
| `pi-env` | 远端 Rust daemon 协议、SSH 部署与主机密钥信任 | 模型调用与对话语义 |

## 相比 `b7bb00b`（2026-08）的结构跃迁

这批重构把早期实验性的“远程协议 + 独立 SQLite session backend”整体升级成了更通用的应用与持久化底座：

| `b7bb00b` 旧结构 | `8d91521bf` 新结构 | 演进原因（当前理解） |
| --- | --- | --- |
| `packages/protocol` + `client` + `server` | 移除；由 [`packages/chord`](chord.md) 承接跨进程通信与对象生命周期 | 仅做远程 CBOR session 代理不够支撑热重载插件、多端订阅和状态同步；Chord 把“跨进程对象 + 契约 + 文档 + 插件热更新”抽象成统一运行时 |
| `packages/session-backends/sqlite-node` | 移除；存储后端收敛进 [`packages/durable`](durable.md)（Memory / IndexedDB / Node SQLite / Node JSONL / Cloudflare DO SQLite）与 `chord/sqlite` | 持久化不能只存聊天记录，必须与任务 checkpoint、睡眠定时、外部信号、文档状态在同一原子事务里提交 |
| `packages/agent/src/harness/` | 移出 `pi-agent-core`；演化为独立包 [`packages/durable`](durable.md) | 保持 `pi-agent-core` 轻量内存循环（0 外部依赖），把崩溃恢复与状态机复杂性隔离到 `pi-durable` |
| 内置仅基础工具 | 新增独立零耦合包 `pi-codemode` 与 `pi-mcp`，同时服务 `coding-agent` 和 `durable` | 让沙箱脚本编排与 MCP 接入成为可复用的积木，不与某个产品绑定 |
| 仅有 `packages/` | 新增 `apps/p2` / `p3` / `p4`（含 macOS/Windows 壳） | 用真实多端应用验证 Chord + Durable + Env 栈，同时保持 `pi-coding-agent` CLI 主线稳定发版（v1.7.0） |
| 3 文件 `packages/evals` | 重写为 `vitest-evals` + Docker 隔离配对消融 + 文档审计（见 [evals.md](evals.md)） | 把文档/提示词收益变成可量化、防作弊的受控实验 |

## 当前理解：为什么保持“双主线”

从源码依赖可以看出，Pi 没有强行把稳定的 CLI（`pi-coding-agent`）立刻重写到仍在快速演进的 `chord` + `durable` 上，而是让两条主线共享 `pi-ai`、`pi-schema`、`pi-telemetry`、`pi-codemode`、`pi-tui`：

- **需要立刻可用的轻量终端 CLI / SDK / JSONL RPC** → 看主线 A（`pi-agent-core` + `pi-coding-agent`）。
- **需要崩溃恢复、后台长任务、人工审批暂停（Signals）、热重载插件、多端/云端（含 Cloudflare Durable Objects）部署** → 看主线 B（`chord` + `pi-durable` + `pi-env`）。

这种“稳定主线继续交付 + 实验底座独立生长并共享底层能力”的拆法，避免了大重构拖死 CLI 发版，也让每个基础包保持极小的依赖面。

## 阅读地图

- 先看一张图建立边界心智模型 → [visual-map.md](visual-map.md)
- 理解主线 A（CLI / 内存运行时）→ [agent-core.md](agent-core.md)、[coding-agent.md](coding-agent.md)、[extensions.md](extensions.md)、[rpc-sdk.md](rpc-sdk.md)
- 理解主线 B（对象运行时与持久化 Harness）→ [chord.md](chord.md)、[durable.md](durable.md)
- 理解评测与工程门禁 → [evals.md](evals.md)、[engineering.md](engineering.md)
- 查阅各主题源码锚点 → [source-index.md](source-index.md)
