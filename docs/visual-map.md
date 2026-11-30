# Pi Visual Map：一张图看懂运行时边界

> 源码锚点：已对齐上游 `earendil-works/pi` 的 [`8d91521bf`](https://github.com/earendil-works/pi/commit/8d91521bf51a18cb362bfc651ea483bcc92a6914)（2026-12-01）。
> 本文回答：如果只用一张图理解 Pi，它的中心运行时是什么、周围有哪些能力边界，以及经典 CLI 主线与新一代 Durable/Chord 应用栈如何分工。

这页是视觉入口，不替代 [架构总览](architecture.md)。如果说 `architecture.md` 是 12 个包的源码依赖地图，这页负责先把心智模型搭起来。

![Pi Agent Harness visual map](assets/pi-visual-map.png)

上图是“中心运行时 + 外围六边界”的概念入口；下面的 Mermaid 版本已按 `8d91521bf` 更新，反映双运行时主线和新增能力包。

## 中心图：两条运行时主线与六个外围边界

Pi 不再只是单一的终端 agent CLI，而是围绕**同一套底层能力**展开的两条运行时主线：

- **交互式 CLI 主线（稳定）**：`pi-agent-core` + `pi-coding-agent`（`AgentSession`），适合本地终端、同进程 SDK 与 JSONL RPC。
- **持久化应用主线（实验）**：`pi-durable` + `chord` + `pi-env`（`Harness`），先落盘再展示，支持崩溃恢复、定时睡眠、外部信号、子 Agent、热重载插件和多端应用（`apps/p2` / `p3` / `p4`）。

```mermaid
flowchart LR
    CENTER["Pi 运行时核心<br/>主线 A：AgentSession (pi-agent-core / coding-agent)<br/>主线 B：Durable Harness (pi-durable / chord)"]

    M["1 Model Runtime<br/>pi-ai / providers / auth<br/>统一模型目录、流式输出、usage、cost"]
    A["2 Execution Loop & Tasks<br/>pi-agent-core / pi-durable<br/>turn、steering、checkpoint、sleep、signals、subagents"]
    S["3 State & Storage<br/>JSONL Session / pi-durable Storage / chord Store<br/>entry tree、typed docs、SQLite / IndexedDB / CF DO"]
    T["4 Tool & Sandbox Pipeline<br/>coding-agent tools · pi-codemode · pi-mcp · pi-env<br/>文件/bash、QuickJS 沙箱、MCP 客户端、SSH 远端执行"]
    E["5 Extension & Hot Reload<br/>coding-agent extensions · chord facets/registries<br/>工具、hooks、审批门、运行期热重载"]
    H["6 Host & Surface Projection<br/>pi-tui · CLI/SDK/JSONL RPC · chord hosts (p2/p3/p4)<br/>终端、Web、原生桌面壳与多进程对象"]

    O["Cross-cutting<br/>pi-schema · pi-telemetry · pi-evals<br/>零 eval 校验、遥测契约、Docker 隔离配对评测"]

    M --- CENTER
    A --- CENTER
    S --- CENTER
    CENTER --- T
    CENTER --- E
    CENTER --- H
    CENTER -.-> O

    classDef center fill:#fff7df,stroke:#d69e2e,stroke-width:2px,color:#1f2937;
    classDef box fill:#eef6ff,stroke:#60a5fa,color:#111827;
    classDef cross fill:#f5f3ff,stroke:#8b5cf6,color:#111827;
    class CENTER center;
    class M,A,S,T,E,H box;
    class O cross;
```

读这张图时抓三句话：

1. **中心是运行时，不是 UI。** 终端 TUI、JSONL RPC、Web 页面、macOS/Windows 原生壳都是运行时之外的投射表面。
2. **每个边界都可以独立替换。** 模型、工具沙箱（`pi-codemode`）、MCP（`pi-mcp`）、远端执行（`pi-env`）、存储后端（SQLite / JSONL / IndexedDB / Durable Objects）全部按边界拆包。
3. **`schema / telemetry / evals` 是横切护栏。** 分别守住数据结构契约、运行时观测契约和真实 LLM 行为回归。

## 六个边界与横切层对照

| 编号 | 边界 | 主要源码包（`8d91521bf`） | 解决的问题 | 相关文档 |
| ---: | --- | --- | --- | --- |
| 1 | Model Runtime | `pi-ai` | 统一 provider、model catalog、streaming、auth、usage/cost | [AI Package](ai-package.md)、[Model Runtime / Auth](model-runtime-auth.md) |
| 2 | Execution Loop & Tasks | `pi-agent-core`、`pi-durable` | 内存 loop/steering；以及先落盘再展示的 durable task、睡眠、信号与子 Agent | [Agent Core](agent-core.md)、[Pi Durable](durable.md) |
| 3 | State & Storage | `coding-agent` session、`pi-durable/storage`、`chord/store` | 追加日志会话树、压缩 checkpoint、typed JSON 文档与多介质持久化 | [Session / Storage](session-storage.md)、[Compaction](compaction.md)、[Pi Durable](durable.md) |
| 4 | Tool & Sandbox Pipeline | `coding-agent/core/tools`、`pi-codemode`、`pi-mcp`、`pi-env` | 本地工具安全边界、QuickJS-WASM 脚本工具编排、MCP 接入、SSH 远端 daemon | [工具执行与安全边界](tool-execution-safety.md)、[Pi Durable](durable.md) |
| 5 | Extension & Hot Reload | `coding-agent/core/extensions`、`chord` facets & registries | 扩展注册、hooks、审批门、不重启热重载插件 | [扩展系统](extensions.md)、[Chord](chord.md) |
| 6 | Host & Surface Projection | `pi-tui`、`coding-agent/modes`、`chord`、`apps/p2~p4` | TUI、SDK、JSONL RPC，以及跨进程 client/server/worker 对象应用 | [TUI Engine](tui-engine.md)、[RPC / SDK](rpc-sdk.md)、[Chord](chord.md) |
| — | Cross-cutting | `pi-schema`、`pi-telemetry`、`pi-evals` | 零 `eval` schema 校验、遥测契约、Docker 隔离配对消融与文档审计 | [Telemetry](telemetry.md)、[行为评测](evals.md) |

## 数据流对照：CLI 内存主线 vs Durable 落盘主线

```mermaid
sequenceDiagram
    participant U as User / Host Surface
    participant R as Runtime (AgentSession / Durable Harness)
    participant DB as Storage (JSONL / SQLite / DO)
    participant M as pi-ai Provider
    participant T as Tools / Codemode / MCP / pi-env

    U->>R: submit prompt / command
    alt 主线 B (pi-durable)：先提交后可见
        R->>DB: atomic commit (entry + doc + pi.generation task)
        DB-->>R: durability receipt
    end
    R->>M: stream request
    M-->>R: assistant deltas / tool calls
    R->>T: execute tool calls (local / WASM / MCP / SSH)
    T-->>R: tool results
    R->>DB: persist entry / checkpoint / usage
    R-->>U: event stream / live view update
```

几条不变的底层原则：

- **模型不是中心**：模型只是一次流式调用；状态、工具、重试、压缩、暂停/唤醒都归运行时管。
- **会话不是普通数组**：而是 append-only 记录（配 reset / compaction checkpoint 投影出模型上下文）。
- **主线 B 更进一步把“持久化提交”放到展示之前**：任何视图只能看到已落盘提交的状态，崩溃或进程驱逐后按 checkpoint 续跑。

## 什么时候看哪篇文档

| 你现在困惑的是 | 先看 |
| --- | --- |
| “12 个包各自做什么、谁依赖谁？” | [架构总览](architecture.md) |
| “CLI 里的内存 agent loop 怎么运转？” | [Agent Core](agent-core.md)、[Coding Agent](coding-agent.md) |
| “Pi 怎么做到不重启热重载、跨进程共享对象？” | [Chord 对象运行时](chord.md) |
| “崩溃恢复、人工审批暂停、后台子 Agent 怎么做成状态机？” | [Pi Durable](durable.md) |
| “怎么用受控实验验证提示词和文档到底有没有用？” | [行为评测](evals.md) |
| “旧版 `protocol/client/server` 和 `session-backends` 去哪了？” | [SQLite Session Backend](session-backend.md)、[进程间通信协议](protocol-transport.md) |
