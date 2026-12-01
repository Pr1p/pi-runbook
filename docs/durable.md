# Pi Durable：先落盘再展示的 Agent Harness

> 源码锚点：对齐上游 `earendil-works/pi` 的 [`8d91521bf`](https://github.com/earendil-works/pi/commit/8d91521bf51a18cb362bfc651ea483bcc92a6914)（2026-12-01）。
> 首要源码入口：`packages/durable/README.md`、`packages/durable/docs/spec.md`、`packages/durable/src/`、`packages/env/README.md`。

## 一句话结论

`@earendil-works/pi-durable` 是一个**不依赖 `pi-agent-core`、直接建在 `pi-ai` + `chord` 之上的持久化 Agent Harness**（Experimental）。

它的核心铁律只有一句：**Commit before show（先原子落盘，再对外部可见）**——对话记录、模型轮次、工具调用、睡眠定时、外部信号、自定义状态全部走同一条原子提交线；进程半路崩溃或被云平台驱逐（如 Cloudflare Durable Object）后，重新打开存储即可从最后一个 checkpoint 无缝续跑。

![Pi Durable Harness](assets/durable-harness-map.png)

## 核心对象模型（源码事实）

```mermaid
flowchart LR
    H["Harness (Session)"] --> C["Conversation (root / child / fork)"]
    H --> S["Storage (Memory / IndexedDB / SQLite / JSONL / CF DO)"]
    C --> E["Entries (immutable append-only)<br/>pi.user · pi.assistant · pi.tool-result · pi.system · pi.reset · pi.compaction"]
    C --> D["Documents (typed JSON)<br/>pi.agent · pi.provider · pi.live · pi.inbox · pi.usage · custom docs"]
    C --> T["Tasks (durable state machines)<br/>pi.generation -> pi.tool × n · compaction · custom tasks"]
    U["Submission (requestId 幂等)"] --> C
```

一次用户输入在 `pi-durable` 里不是内存函数调用，而是一串可持久化的原子提交与任务转移：

```text
submit(input, requestId) -> 原子提交 pi.user + 入队
  pi.generation -> pi.system (仅在 prompt 或工具变化时写入), pi.assistant (tool calls)
    pi.tool × n -> pi.tool-result × n   (归属 generation，generation 进入 waiting 等待它们)
  pi.generation -> pi.assistant (最终回答) -> submission 结算为 done
```

关键原语与规则：

| 原语 | 源码事实 |
| --- | --- |
| **Commit（原子提交）** | `conversation.commit((tx) => ...)` 可在同一次事务里追加 Entry、修改 Document、创建 Task、甚至通过 `admit(tx, draft)` 准入输入；要么全落盘，要么全回滚。支持 `{ persistence: { kind: "deferred", withinMs } }` 延迟刷盘流式进度（仅限 `history: "latest"` 且 `fork: "initial"` 的纯文档变更）。 |
| **幂等提交（`requestId`）** | 携带相同 `requestId` 重试 `submit()` 会返回已有 `Submission`（`again.id === submission.id`），崩溃重启后不重复执行。 |
| **Provider 会话亲和（`pi.provider`）** | 每个 Conversation 持久化自己的 UUIDv7 作为 `sessionId` 透传给 `pi-ai` 以利用 Provider prompt cache；重启、重试、reset、compaction、切模型都保留原 ID，fork 与 child 会拿到新 ID。 |
| **运行失败与 `continue`** | 异常结束会把原因记录在 `docs["pi.live"].runFailure`（`model_error`、`no_model`、`aborted`、`reset`、`interrupted`、`faulted`、`orphaned`、`restart_limit`、`turn_limit`、`nothing_to_answer`）。之后可提交 `{ type: "continue" }` 沿现有上下文继续跑，无需重新发用户消息。 |
| **Reset 与工具 Handoff** | `reset()` 写入 `pi.reset` 开启新上下文（旧记录保留在存储中）；工具也可返回 `control: { handoff: "..." }` 在同一次 run 内无缝切新上下文继续推进。 |

## 持久化睡眠、外部信号与无常驻进程运行（源码事实）

`pi-durable` 把“等待时间”和“等待外部事件（人工审批 / Webhook）”全部做进了任务状态机，**等待期间不占用内存协程，也不需要进程常驻**：

### 1. Sleeping & `onWake`（兼容 Cloudflare Durable Objects）

- 任务通过 `runtime.sleepUntil(at, nextCheckpoint, context)` 或在 `runtime.commit()` 返回 `{ status: "sleeping", until, checkpoint }` 结束当前 phase（phase 内不能中途 sleep，因为崩溃后 phase 从头重跑）。
- 本地 Node 默认用 `setTimer` 驱动唤醒；在会被随时驱逐的宿主（如 Cloudflare Durable Objects）上，传入 `onWake` 回调后 Harness 不再自建定时器，而是把 `{ active, at }` 交给宿主去设置 `ctx.storage.setAlarm(at)`，闹钟触发时调 `harness.resume()` 续跑。

### 2. Signals（类型化外部信号）

- 用 `defineSignal({ name, version, schema })` 定义带 `pi-schema` 校验的信号。
- 任务提交 `{ status: "sleeping", signals: [Answer.key("answer")], until, checkpoint }` 进入零常驻等待；外部通过 `harness.signal(taskId, Answer, "answer", payload, context)` 投递结果，返回确定状态：`delivered` / `duplicate` / `invalid` / `closed` / `not_found`。
- **早到信号自动缓存**：信号在任务进入 sleep 前到达会被留存，任务一 sleep 立即唤醒；每个 key 只能消费一次。

### 3. Hooks 与工具审批门（Approval Gate）

`GenerationTask` 与 `ToolTask` 暴露细粒度生命周期 hook，全部按 Conversation 选择的 Extension 生效：

| 挂载点 | Hook | 典型能力 |
| --- | --- | --- |
| `ToolTask` | `beforeTool` / `afterTool` | 拦截、改写参数，或返回 `{ sleep: { signals?, until? } }` 把危险工具调用挂起等人工审批（唤醒时从头重跑全部 `beforeTool` 校验，`api.memo` 固定截止时间）。 |
| `GenerationTask` | `beforeRequest` / `beforeProviderRequest` / `afterResponse` | 改写请求消息或 Provider 请求体。 |
| `GenerationTask` | `onYield` | 回答落盘但先不结算 `Submission.wait()`，派审查子任务决定放行还是 `{ continue }` 打回重做。 |
| `GenerationTask` | `afterTools` / `afterRun` | 工具轮后决定是否 `{ terminate: true }`；或回答完成后自动拉起持久化子任务（如改完代码自动跑测试，失败再投递 follow-up）。 |

## Forks、Subagents 与 Task Graph（源码事实）

与 `pi-coding-agent` CLI（刻意不内置 subagents）不同，`pi-durable` 在底座层原生提供了**所有权清晰的多会话与子任务树**：

- **Fork**：`root.fork(entryId, ...)` 共享父会话到 `entryId` 为止的历史，独立演化并分配新的 provider `sessionId`。
- **所有权驱动的 Subagent**：
  - **前台子 Agent**（`ownership: { kind: "task", taskId: api.taskId }` + `replay: "safe"`）：子会话归属于当前工具调用任务；父会话 `abort()` 或工具失败会自动级联中止子会话；父会话直到子会话空闲才算空闲；通过 `scanConversations({ ownerTaskId })` 和固定 `requestId` 实现崩溃后幂等重连同一个子会话。
  - **后台常驻子 Agent**（`{ background: true }`）：以独立后台 anchor task 持有子会话，隔离父会话的 Esc 中止和空闲等待；消息回复通过后台 reporter task 以 follow-up 投回父会话（`apps/p2/plugins/subagents` 和 `apps/p3/plugins/harness/subagents.ts` 正是这套模式的生产落地，且在工具层通过 `scope: "main"` 禁止子 Agent 递归创建子 Agent）。
- **Child Tasks 与等待策略**：父任务可创建多个子任务并提交 `{ status: "waiting", on, policy }`，支持三种汇聚策略：`allSettled`（全部结束）、`failFast`（首个失败立刻中止其余子任务）、`any`（任一结束即唤醒）。中止严格**自底向上**执行——先中止所有子工作，再运行自身 `abort` handler。
- **Task Graph 可观测**：`harness.watchTaskGraph(context)` 实时订阅整个 Session 的活任务树（`pending` / `running` / `waiting` / `sleeping` / `completing` 及所有权边）。

## 存储后端矩阵与错误隔离（源码事实）

`packages/durable` 吸纳并取代了旧版 `packages/session-backends/sqlite-node`，提供 5 种官方后端及一套共享一致性测试套件（`registerStorageConformance`）：

| 后端 | 导入路径 | 特点与约束 |
| --- | --- | --- |
| Memory | `@earendil-works/pi-durable` (`MemoryStorage`) | 纯内存，用于测试或临时会话 |
| IndexedDB | `@earendil-works/pi-durable/storage/indexeddb` | 浏览器端持久化；需用 Web Lock 保证单写者 |
| Node SQLite | `@earendil-works/pi-durable/storage/sqlite/node` | 单文件 WAL（`synchronous = NORMAL`），支持 `{ prefix }` 共享库命名空间 |
| Node JSONL | `@earendil-works/pi-durable/storage/jsonl/node` | 追加文件目录；支持 `{ fsync: true }` 与查看者 `{ readOnly: true }`（全历史常驻内存，长任务推荐 SQLite） |
| Cloudflare DO SQLite | `@earendil-works/pi-durable/storage/sqlite/cloudflare` | 跑在 Durable Object SQLite 事务之上，同存储实例自动共享操作队列 |

**三条错误隔离铁律**（见 `packages/durable/README.md` §Errors）：

1. **存储写错直接终止 Harness**：任何 `commit()` 或 `mintId()` 失败都会让后续调用与等待以 `SessionFailed` 拒绝并关闭 Harness，宿主监听 `harness.closed` 重新打开即可按原子状态恢复。
2. **非法读只失败当次调用**：坏游标、未知会话等读错误抛出 `StorageRequestError`，不影响 Harness 存活。
3. **业务代码只炸自身单元**：task phase 抛错只 fault 该 task，tool 抛错转 error result，hook 抛错上报并跳过（`beforeTool` 抛错按阻断处理），commit 回调抛错回滚当次事务。

## 配套远端执行环境：`@earendil-works/pi-env`（源码事实）

当 `pi-durable` Worker、存储和模型凭据留在本地（或控制面），而工具需要在另一台机器（如 GPU 宿主机或远程开发机）执行时，`packages/env` 提供远端执行边界：

- `daemon/` 是一个小型 Rust 程序（按目标平台预编在 `bin/`），通过 stdin/stdout 帧协议执行文件操作、受限目录列举（`listFiles`）、交互式伪终端（`openTerminal`）以及标准管道子进程（`openProcess`，可用于远端 MCP server）。
- `connectSsh` / `sshConnection` 在严格 `BatchMode` + 应用独立 `known_hosts` 别名下通过 SSH 检测远端平台、按 SHA-256 校验并按需部署 daemon，再包装成符合 Durable 接口的 `RemoteExecutionEnv`。模型凭据与会话数据库始终不离开本地控制面。

## 当前理解

1. **为什么重写一条不依赖 `pi-agent-core` 的执行引擎**：内存 while 循环在面对“进程崩了、工具等人工点同意、子 Agent 跑了 10 分钟、Cloudflare Worker 要休眠”时，打补丁的成本高于把每次模型调用与工具调用改造成**状态机 + 原子提交**。`pi-durable` 把 Durable Execution（类似 Temporal / Restate 的思想）按 Agent 的真实原语（Entry / Doc / Task / Signal / Compaction）极简重构了一遍。
2. **多 Agent 治理不在 prompt，而在所有权图**：在 `pi-durable` 里，子 Agent 失控、孤儿进程、重复发消息、中止不干净这些问题不是靠写长篇系统提示约束，而是靠**所有权树（task owns conversation）+ 幂等 `requestId` + 自底向上级联中止 + `replay: "safe"` + `watchTaskGraph`** 在运行时层面封死。

## 继续阅读

- [Chord 对象运行时](chord.md)
- [架构总览](architecture.md)
- [SQLite Session Backend（历史演进对照）](session-backend.md)
- [源码依据与版本索引](source-index.md)
