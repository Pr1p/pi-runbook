# Coding Agent

> 源码锚点：已对齐 [`8d91521bf`](https://github.com/earendil-works/pi/commit/8d91521bf51a18cb362bfc651ea483bcc92a6914)（2026-12-01，v1.7.0 周期）。

`pi-coding-agent` 把 `pi-agent-core`、`pi-ai`、`pi-tui`、`pi-codemode` 与 `pi-mcp` 组装成一个可直接使用的 coding agent CLI / SDK 产品层。它不是脚手架，而是编程场景的完整产品实现。

![Pi Coding Agent Facade](assets/coding-agent-facade-map.png)

上图先把 `pi-coding-agent` 理解成产品层 facade：它把 coding tools、session lifecycle、model runtime、TUI/RPC/print/json 模式、extensions、MCP、codemode 和底层 operations 组合成一个可直接使用的 `AgentSession`。

## 三大职责

### 1. 定义 coding 场景的 tool 与外围能力

把编程领域知识编码成 agent 能调用的 tool 集合。`agent-core` 不知道“文件”是什么，是 `pi-coding-agent` 通过 tool 告诉 agent“你可以读文件，参数是路径”。

内置文件与命令工具（`core/tools/` 目录）：

| Tool | 做什么 | 关键参数 |
| --- | --- | --- |
| `read` | 读文件（文本+图片），自动截断 | `path`, `offset`, `limit` |
| `write` | 写文件（覆盖），走 `file-mutation-queue.ts` | `path`, `content` |
| `edit` | 基于文本匹配的局部编辑与 diff | `path`, `edits[{oldText, newText}]` |
| `bash` / `powershell` | 执行 POSIX shell 或 Windows PowerShell 命令 | `command`, `timeout` |
| `grep` | 搜索文件内容 | `pattern`, `path` |
| `find` | 按名称找文件 | `pattern`, `path` |
| `ls` | 列目录 | `path` |

此外，`pi-coding-agent` 在产品层还直接集成了两块独立零耦合能力包：

- **Code Mode（`@earendil-works/pi-codemode`）**：让模型在 QuickJS-WASM 沙箱里写脚本编排多次工具调用，中间工具结果不直接撑爆 LLM 上下文。
- **MCP（`@earendil-works/pi-mcp` + `core/mcp-servers.ts`）**：独立 MCP 客户端，支持 stdio 与 Streamable HTTP（含无状态 `2026-07-28` 协议）。

每个 tool 还有 `promptSnippet` 和 `promptGuidelines` 字段，拼进 system prompt 告诉 LLM 怎么用。

### 2. 管理 session 与服务生命周期

`AgentSession`（`agent-session.ts`）与拆出的 `agent-session-services.ts` / `agent-session-runtime.ts` 共同构成中枢，管理的不只是 agent loop，还有：

- Context compaction：对话太长时自动压缩旧消息成摘要，有手动和自动两种模式；
- 错误自动重试与输出防护（`output-guard.ts`）；
- Session 持久化（`session-manager.ts`，JSONL 树，可恢复）；
- 模型切换、虚拟模型（`virtual-models.ts`）、thinking level 与 `ModelRuntime`；
- 项目信任与扩展安全边界（`trust-manager.ts`、`project-trust.ts`、`core/extensions/`）。

### 3. 提供运行模式

同一个 `AgentSession` 支持四种 CLI/程序化模式（`modes/` 目录）：

- `interactive/`：TUI 交互模式（终端直接使用）；
- `rpc/`（以及独立入口 `rpc-entry.ts`）：长期子进程 JSONL 编程控制接口；
- `print-mode.ts`：一次性输出模式，跑完即退出；
- `json-event.ts`：单次运行的结构化 JSONL 事件流输出。

> 说明：早期 `b7bb00b` 中 `coding-agent/src/client` 与 `server/` 承载的远程 CBOR 能力已移除，跨进程多端服务现由 [`chord`](chord.md) + [`pi-durable`](durable.md) 主线承载。

## Operations 接口：tool 的可插拔底层

每个 tool 内部不直接调文件系统，而是调 `this.operations.xxx`。这是依赖注入，不是插件系统。

```typescript
// read tool 的 Operations 接口
interface ReadOperations {
  readFile: (path: string) => Promise<Buffer>;
  access: (path: string) => Promise<void>;
  detectImageMimeType?: (path: string) => Promise<string | null>;
}

// 默认实现：本地文件系统
const defaultReadOperations = { ... };

// 可替换为：SSH 远程操作
const sshReadOperations = {
  readFile: (path) => sshRead(path),
  access: (path) => sshCheck(path),
  ...
};
```

agent 和 tool 的业务逻辑都不用改，只是底层"读写文件"被替换了。Gondolin 容器化方案就是这个原理——把 operations 换成走 micro-VM。

## 两个层面的可扩展性

不要混淆：

- Operations 接口 = 依赖注入（换底层实现，tool 本身不变）—— 类似 Spring 换 DataSource
- Extension 系统 = 插件生态（运行时加新 tool、command、provider、hook）—— 类似 VSCode 插件

## System Prompt 构建

buildSystemPrompt（system-prompt.ts）负责拼装 system prompt：

- 基础 prompt（包含工具说明、使用指南）
- 项目上下文文件（如 AGENTS.md）
- 技能（skills）
- 当前工作目录
- 自定义追加内容
