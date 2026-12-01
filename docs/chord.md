# Chord 对象运行时

> 源码锚点：对齐上游 `earendil-works/pi` 的 [`8d91521bf`](https://github.com/earendil-works/pi/commit/8d91521bf51a18cb362bfc651ea483bcc92a6914)（2026-12-01）。
> 首要源码入口：`packages/chord/README.md`、`packages/chord/docs/design.md`、`packages/chord/src/`。

## 一句话结论

`@earendil-works/chord` 是 Pi 用来取代早期 `pi-protocol` / `pi-client` / `pi-server` 的**跨进程对象与插件热重载运行时**（零外部依赖，仅依赖内部 `pi-schema` 与 `pi-telemetry`）。

它不关心 LLM 或提示词，只解决一件事：**让分布在浏览器、终端、服务端、Worker 进程里的对象通过统一契约交互，并在运行期间热重载插件而不重启整个应用。**

![Chord Object Runtime](assets/chord-runtime-map.png)

## 为什么会出现 Chord（与旧远程栈的分水岭）

早期（`b7bb00b`）的 `pi-protocol` + `pi-client` + `pi-server` 只解决“客户端通过 CBOR 连远程 session”。但当 Pi 开始做“一人一 Pi”的多端常驻应用（`apps/p2` / `p3` / `p4`：一个 server + 每会话独立 worker + Web/TUI/原生壳 + 可修改自扩展的插件）时，出现了单靠 RPC 协议扛不住的需求：

- 插件代码改完要**在线热更新**（`p3 apply` / `p4 apply`），已有连接、存储和正在跑的任务不能全丢；
- 同一份对象状态既要能本地调用，又要能跨进程/跨 WebSocket/跨 IPC 被订阅、保持实时同步；
- 每个调用必须带**身份（`principal`）与准入控制（`admission`）**，并且能同时跑在 Node 与 Cloudflare Durable Objects 上。

Chord 就是为这组需求抽象出的独立运行时。

## 核心拓扑：Client / Server / Worker 三种 Host（源码事实）

```mermaid
flowchart TD
    C1["Client (Browser / TUI)<br/>不可寻址 · 只服务 local 类型"] --- S["Server Host (唯一)<br/>可寻址 · 认证链接 · 路由与中继"]
    C2["Client (Native Shell)<br/>不可寻址"] --- S
    S --- W1["Worker Host (如 Session({ id: S1 }))<br/>按需启动 · 可寻址"]
    S --- W2["Worker Host (如 Session({ id: S2 }))<br/>按需启动 · 可寻址"]
```

| 角色 | 是否可寻址 | Principal 来源 | 生命周期 |
| --- | --- | --- | --- |
| `client` | 否（只可提供 `local` 对象） | 由所连链路认证后盖章 | 自行连接 server |
| `server` | 是（全局唯一） | 自身声明 | 常驻运行，负责中继 |
| `worker` | 是（按 `hostKind` + `params` 寻址） | 由父进程（server）盖章 | 按需拉起 |

规则边界（见 `packages/chord/docs/design.md` §3）：

- Client 只能通过 Server 到达 Worker；Worker 之间也通过 Server 中继。
- 并非所有子进程/沙箱都是 Host：QuickJS codemode 沙箱（worker 内线程）、`pi-env` 远端执行 daemon（自带协议、由某个对象持有）、TUI launcher 都不算 Chord Host。

## 核心原语（源码事实）

| 概念 | 源码定位与职责 |
| --- | --- |
| **Contract（对象契约）** | 运行时值，通过 `local(name, ...)` 或 `remote(name, ...)` 声明：`version`、`params`（标量实例键）、`members`（state/methods/events/queries/ordered）、以及 `remote` 必需的 `hostAddress` 函数。参数与字段用 `@earendil-works/pi-schema` 描述。 |
| **HostKind / HostAddress** | `hostKind("session", { id: str() })` 声明一类可寻址 Host；`Session({ id: "S1" })` 生成带确定键（`session|S1`）的地址。调用方先算地址发出 `hold`，中继方按地址路由无需解包 params，提供方收到后再重算地址防止版本漂移错路由。 |
| **Object & Reference** | `remote` 对象按 `(type, params, principal key)` 实例化，`local` 按 `(type, params)`。任何调用方拿到的永远是 **Reference** 而非对象本体；Reference 负责保活对象、跨链路共享同一份 wire hold、并在 `await` 时保持实时水合。 |
| **Facet & Registry** | Facet（`defineFacet`）是插件针对某一 Host 的纯声明：提供哪些对象类型、向哪些 `Registry` 贡献扩展项。核心铁律：**工厂函数同步执行、只做声明，激活统一由 Chord 完成**。 |
| **Document & Store** | 对象拥有的具名 JSON 值（`defineState`），在事务中修改并持久化到 Chord Store（`openStore` / `defineTable`）。支持 `derive`、`named query`、`live query`（提交驱动增量更新）、`probe` 与带游标的 `list`。 |
| **Native / Routine / Job** | OS 级原生资源（文件句柄、子进程、socket）只能由拥有它的对象通过 `self.open` 打开并关闭；`Routine`（`self.on` / `self.onLive`）承载常驻响应；`Job`（`defineJob`）承载生命周期长于单次调用的所属任务。 |
| **`ctx`（上下文）** | 每次调用必传（遵循 **Context last** 规则：必填参数 → `ctx` → 可选参数），携带取消信号、当前 `principal`、调用期引用与 `TelemetrySpan`。 |
| **Reload（热重载）** | 显式触发而非监听保存。以 `(server incarnation, sequence)` 作为 revision，逐 Host 滚动替换插件代码，尽量保留运行中的数据、连接与任务；底座代码变更才需要重启 Host。 |

## 子路径模块化边界（源码事实）

`packages/chord` 本身零外部运行时依赖（`esbuild`、`ws`、`react` 均为可选 peerDependency，只在对应子路径导入），按运行环境拆分入口：

| 子路径 | 职责 | 可运行环境 |
| --- | --- | --- |
| `@earendil-works/chord` | Contracts、Hosts/Facets、Documents、Derives、Jobs、Links（`memoryLinkPair` / `ipcLink` / `webSocketLink`）、Registries、Store | Node & 浏览器 |
| `@earendil-works/chord/http` | Web 标准 `fetch` 处理器，聚合插件向 `Http` registry 贡献的路由、中间件、Socket 与认证器 | Node / Edge |
| `@earendil-works/chord/sqlite` + `/node` + `/cloudflare` | 可移植 `SqliteDatabase` 抽象、原子迁移（`applySqliteMigrations`）、表前缀校验、`NodeSqliteDatabase` 与 `DurableObjectSqliteDatabase` | Node / Cloudflare DO |
| `@earendil-works/chord/sync` | 实验性 outbox 同步：将 store 提交上传到远端槽位（`uploadSession`）、拉取应用（`pullSession`）、折叠快照（`foldSession`） | Node & 浏览器 |
| `@earendil-works/chord/telemetry-sqlite` | 基于任意 SQLite 适配器的缓冲遥测存储与查询 | 任意 SQLite |
| `@earendil-works/chord/output` | 有界输出缓冲（`OutputBuffer`、`boundOutput`）与自适应节流进度提交（`Progress`） | Node & 浏览器 |

## 依赖模型与错误哲学（源码事实）

`packages/chord/docs/design.md` 里最独特的设计之一是**把“失败”和“断连/未就绪”做成一等状态机**，而不是靠调用方手写重试：

- **错误像断连一样处理**：没有繁杂的 request-id 补偿框架；链接断开或发布中（`unpublished` / 链路恢复中）的请求表现为 `loading`，等提供方 `load` 或 `reload` 发布目标契约后由内核按名称索引精准唤醒，不做盲目轮询或退避。
- **区分可等待失败与硬损坏**：
  - `not_served` / `version`（版本或指纹不匹配）/ `compose` 失败 → `failed { waiting }`（挂在索引上，等新插件发布时自动重检；超过 5 秒未绑定通过 `onError` 上报 `unbound_long`，避免静默死等）。
  - `authorize` 拒绝、非法参数、循环依赖 → `failed { broken }`，立即失败不进等待索引。
- **早报低级错误**：Host 在调用 `host.load(...)` 之前发出自身请求会立即抛 `not_ready`，而不是无限等一个没人启动的发布门。

## 当前理解

1. **为什么 Chord 与 `pi-durable` 对齐却不合并**：Chord 管“多进程对象、权限、热重载、存储容器和 UI 投射”，`pi-durable` 管“模型对话、工具执行、压缩、任务状态机”。`packages/durable/test/examples/35-durable-on-the-store.ts` 展示了两者真正的接法——`Harness` 直接跑在 Chord Host 的 `StoreStorage` 上，与应用对象表共享同一个提交队列、ID 分配器和导出边界。
2. **给自建 Agent 平台的启发**：一旦产品从“单机 CLI”走向“常驻后台 + 多端并发视图 + 动态扩展”，单纯把 `AgentEvent` 塞进 WebSocket 很快会撞墙（重连丢状态、插件改动断会话、多端写冲突）。Chord 的解法是先承认这是个**带权限边界和事务文档的分布式对象问题**，把 Agent 当成挂在对象运行时里的一个状态机，而不是把通信协议硬塞进 Agent loop。

## 继续阅读

- [Pi Durable 持久化运行时](durable.md)
- [架构总览](architecture.md)
- [进程间通信协议（历史与通用原理）](protocol-transport.md)
- [源码依据与版本索引](source-index.md)
