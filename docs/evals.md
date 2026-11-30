# Pi 行为评测

语言：[English](evals.en.md) | 中文

> 源码锚点：本页已对照上游 `earendil-works/pi` 的 [`8d91521bf`](https://github.com/earendil-works/pi/commit/8d91521bf51a18cb362bfc651ea483bcc92a6914)（2026-12-01）重写。相较仓库整体快照 `b7bb00b`，`packages/evals` 已经从早期 3 文件原型演进为完整的 `vitest-evals` + Docker 隔离配对评测框架。

## 一句话结论

Pi 的 `packages/evals` 不是模型排行榜，而是用真实 `AgentSession` 把三类工程问题变成可复现实验：

1. **最小生命体征回归（`eval:host`）**：真实 provider/model + `AgentSession` 是否还能跑通。
2. **文档增益配对消融（`eval:docs`）**：把同一套任务放进 `without_docs` 与 `with_docs` 两个隔离 Docker 镜像里配对执行，实测 Pi 自带文档与文档路由提示词到底带来正增益、零增益还是负增益。
3. **文档与源码一致性审计（`eval:audit`）**：让 Agent 逐页核对 `packages/coding-agent/docs/` 与 `src/` 的运行时行为矛盾。

![Pi Evals](assets/evals-map.png)

上图作为底层概念仍成立：evals 站在 unit/integration tests 之上，基于真实 `AgentSession` 和显式 `PI_PROVIDER` / `PI_MODEL` 做行为观测。新版 `packages/evals` 在这层 harness 之上进一步把**容器反作弊沙箱、双变体配对编排、缺失门控与审计用例**收口成了外层 runner。

## 测试分层

```mermaid
flowchart TD
    A["Unit Tests"] --> B["Integration Tests"]
    B --> C["Host Evals (smoke / audit)"]
    C --> D["Paired Docker Evals (without_docs vs with_docs)"]

    A --> A1["确定性函数：parser、schema、转换器"]
    B --> B1["模块组合：session、tool、provider、TUI"]
    C --> C1["真实模型链路联通与文档-源码一致性核查"]
    D --> D1["容器隔离下的成对对照实验与成本/增益量化"]
```

| 层级 | 核心问题 | 成本与定位 |
| --- | --- | --- |
| Unit / Integration tests | 确定性代码和模块接线对不对？ | 快、稳定，覆盖面主力 |
| `eval:host` | 真实模型 + 真实 `AgentSession` 还能连通吗？ | 轻量单次冒烟，守最小链路 |
| `eval:audit` | 官方文档声明与当前 `src/` 运行时行为有无明显冲突？ | 按需扫描全量文档页 |
| `eval:docs` | 附带文档与路由提示词后，Agent 真实配置/扩展能力的通过率与开销如何变化？ | Docker 隔离配对消融，成本最高但结论最硬 |

## 目录结构与运行入口（源码事实）

最新实现位于 `packages/evals`：

```text
packages/evals/
  README.md
  package.json
  vitest.evals.config.ts        # 划分 docs / host / audit 三个 Vitest project
  vitest.test.config.ts         # runner 自身的确定性单测（plan / report / harness / comparison）
  docker/
    Dockerfile                  # 多阶段构建 without_docs 与 with_docs 镜像
    entrypoint.ts               # 容器内目录白名单、权限探针、执行 Vitest 与产物归属
    install-runtime.mjs         # 将当前 workspace 包打包安装为消费态运行时
  src/
    cli.ts                      # eval:docs 主编排器（建镜像 -> 发现用例 -> 排计划 -> 跑容器 -> 出报告）
    docker.ts                   # 构建镜像、发现用例、单臂容器执行与 auth 挂载
    plan.ts                     # 展开 (case, variant, model, runNumber) 并交替变体顺序
    report.ts                   # 解析 Vitest JSON、严格配对门控、计算 lift/delta/flags、落盘 session
    harness.ts                  # vitest-evals 适配器：隔离目录、凭据隔离、降权沙箱与指标采集
  evals/
    smoke.eval.ts               # host：基础问答连通与 usage 校验
    documentation-audit.eval.ts # audit：全量 docs/**/*.md 与 src/ 运行时核对
    extensions.docs.eval.ts     # docs：创建工具扩展 -> reload -> 调用并校验结果
    models.docs.eval.ts         # docs：向已有 provider 新增模型且不覆盖原有模型
    openai-provider.docs.eval.ts# docs：配置 OpenAI 兼容 provider 并打通本地 fixture 服务
    custom-provider.docs.eval.ts# docs：按规范实现自定义流式 provider 扩展
    prompt-templates.docs.eval.ts# docs：创建 project / user 级 prompt template 并验证展开
    tui.docs.eval.ts            # docs：借助 RecordingTerminal 验证 TUI 扩展渲染行为
```

`packages/evals/package.json` 暴露四条脚本：

| 命令 | 底层动作 | 说明 |
| --- | --- | --- |
| `npm run eval -w packages/evals` | `eval:host && eval:docs --` | 先跑冒烟，再跑文档配对实验；`--` 后参数只传给 `eval:docs` |
| `npm run eval:host -w packages/evals` | `vitest run --project host` | 只跑 `smoke.eval.ts` |
| `npm run eval:audit -w packages/evals` | `vitest run --project audit` | 按需跑 `documentation-audit.eval.ts` |
| `npm run eval:docs -w packages/evals -- ...` | `node --experimental-strip-types src/cli.ts` | 跑容器隔离配对比较，支持 `--provider`、`--model`、`--runs-per-variant`、`-t` 与指定 `.docs.eval.ts` 文件 |

**显式模型约束**：`cli.ts` 与 `harness.ts` 都要求同时提供 `PI_PROVIDER` 与 `PI_MODEL`（或 CLI 成对传入 `--provider` 与 `--model`），不允许静默 fallback。更进一步，`report.ts` 解析观测结果时会核对实际返回 `usage.provider/usage.model` 是否等于计划中的 `task.model`，不一致直接判 `errored`。

## Harness 与反作弊沙箱（源码事实）

`src/harness.ts` 暴露两个入口：`createPiCodingAgentHarness`（通用真实 `AgentSession` 封装）和 `createPiDocumentationEvalHarness`（强制要求运行在容器沙箱内，固定默认工具集与变体检查）。

### 单次运行的标准生命周期

1. **目录与环境隔离**：为每次运行创建独立临时根目录（`workspace`、`home`、`agentDir`、`sessions`），并重写 `HOME` / `USERPROFILE` / `PI_CODING_AGENT_DIR`，同时清理宿主机遗留的 `PI_EVAL_*` 环境变量。
2. **凭据加载与抹除**：从宿主机 `auth.json` 读取目标 provider 凭据注入 `InMemoryCredentialStore`；若处于容器沙箱模式，在模型启动前**删除容器内拷贝的 `auth.json` 并从 `process.env` 删掉对应 API Key 环境变量**，避免模型通过工具或生成代码窃取凭据。
3. **真实会话组装**：调用 `createAgentSessionServices` 与 `createAgentSessionFromServices`，固定 `thinkingLevel: "off"`，校验 `extensionRunner.getExtensionPaths()` 除了显式注入的隐藏内联扩展外没有加载任何意外扩展。
4. **多步执行与诊断采集**：输入可以是单条字符串，也可以是 `prompt` / `reload` 序列（用于测“写完扩展或配置 → `reload` → 生效调用”的闭环）。运行结束收集 transcript events、`systemPromptSha256`、token/cache/toolCalls/cost，并在 `finally` 阶段将真实 `session.jsonl` 写入 artifact，随后销毁会话并清理临时目录。

### 容器内的双阶段权限隔离

`Dockerfile`、`docker/entrypoint.ts` 与 `harness.ts` 中的 `enterToolSandbox` 共同构成了防作弊边界：

| 风险点 | Pi 的源码级防线 |
| --- | --- |
| 模型读取评测用例、Judge 或 fixture | `Dockerfile` 将 `evals/`、`src/`、`docker/`、`vitest*.ts` 设为 `go-rwx`（仅 root 可读）；Vitest 以 `root` 启动加载代码，在发 prompt 前 `enterToolSandbox` 通过 `setgroups([])` / `setgid` / `setuid` 永久降权到非特权 UID（`65532`）。 |
| 模型读取 Vitest 转译缓存泄题 | 降权前 `protectTransformedModules()` 扫描 `/tmp/*/ssr/*` 全部 `chmod 0o600`；降权后主动 `readFile` 自检，确认必返回 `EACCES`。 |
| 容器镜像混入源码或其他包文档造成“偷看” | `entrypoint.ts` 启动即校验 `/repo` 目录白名单、确认 `@earendil-works/pi-coding-agent` 必须从 `dist/index.js` 解析，并检查所有其他 `@earendil-works/*` 内部依赖包中不存在 `docs/`、`examples/`、`src/`、`test/`、`README*`、`CHANGELOG*`。 |
| 模型调用 shell 或联网工具绕过实验边界 | `DOCUMENTATION_EVAL_TOOLS` 仅开放 `["read", "write", "edit", "grep", "find", "ls"]`，默认不提供 shell 与 web-search 工具（注：容器仍需访问模型 Provider API，因此 README 明确指出 Docker 本身无法证明模型生成的任意代码完全不碰网络）。 |

## 文档增益配对实验：`without_docs` vs `with_docs`（源码事实）

这是新版 `packages/evals` 最核心的设计。它验证一个具体工程假设：**Pi 自带的文档和系统提示里的文档路由，是否真的提升了 Agent 自配置/自扩展能力？**

```mermaid
flowchart TD
    A["src/cli.ts"] --> B["buildImages(): 构建 without_docs & with_docs 镜像"]
    B --> C["两镜像各自 discoverCases()"]
    C --> D["compareDiscovery(): 要求两变体用例集合完全一致"]
    D --> E["createTaskPlan(): 展开 (case, variant, model, runNumber)"]
    E --> F["奇偶轮次交替 variant 顺序"]
    F --> G["逐任务启动全新 Docker 容器运行单臂"]
    G --> H["readTaskObservation(): 读 Vitest JSON + 落盘 session.jsonl"]
    H --> I["summarizeEvalObservations(): 严格配对 + blocked-pair 门控"]
    I --> J["输出 protocol.json / observations.jsonl / report.{json,txt}"]
```

### 1. 对照组与实验组的精确差异

两套镜像安装的是**同一批打包后的当前 workspace tarball**，唯一受控变量是文档：

- **`without_docs`（对照组）**：
  - 在 `Dockerfile` 中删除 `pi-coding-agent` 包内的 `README.md`、`CHANGELOG.md`、`docs/`、`examples/`；
  - `createPiDocumentationEvalHarness` 注册一个隐藏内联扩展，在 `before_agent_start` 中调用 `excludePiDocumentation()`，精确剥离默认 system prompt 里的 `<docs>...</docs>` 段落；
  - `verifySystemPrompt()` 运行后校验 `<rules>` 仍在且 `<docs>` 确实消失。
- **`with_docs`（实验组）**：
  - 保留上述文档文件与未修改的默认 system prompt；
  - `verifySystemPrompt()` 校验 `<docs>\nPi documentation (read only` 确实存在。

### 2. 计划编排与防偏差

- `plan.ts` 要求所有用例命名遵循 `<eval set> > <case>` 且全集去重。
- 预先生成完整队列 `expected-runs.json`，并对完整实验协议做 SHA-256 得到 `protocolDigest` 写入 `protocol.json`。
- `createTaskPlan()` 在奇数轮跑 `without_docs -> with_docs`，偶数轮跑 `with_docs -> without_docs`，降低缓存/限流/时间漂移带来的顺序偏差。
- 单臂失败不会中断整批队列，而是记录 `errored` 后继续跑完计划队列，把可诊断数据留全。

### 3. 评分语义与 Blocked-Pair 门控

`packages/evals` 对“评分”与“故障”做了清晰切分：

- **比较型用例设 `judgeThreshold: null`**：模型没做对导致低分是实验数据，不是 runner 崩溃；Vitest `expect` 断言只留给坏掉的套件不变量。
- **以确定性投影 + 结构化 Judge 为主**：例如 `extensions.docs.eval.ts` 用 `StructuredOutputJudge`（`strict`、`allowExtras: false`）检查 `response`、`extensionErrors`、`toolResult`，叠加 `ToolCallJudge` 检查真实调用参数；`models` / `openai-provider` / `custom-provider` 在 `output` 钩子里直接检查 `session.modelRuntime` 或本地 fixture HTTP server 是否收到合法请求；`tui.docs.eval.ts` 用 `RecordingTerminal` 校验终端输出。
- **严格配对门控（`report.ts`）**：
  - 只有同一 `(evalSet, caseId, model, runNumber)` 下的 `without_docs` 与 `with_docs` 都恰好产出 1 条 `outcome === "scored"` 记录时，该 pair 才算 `eligible`。
  - 任何缺失、重复、`skipped`、`pending`、`unscored`、`errored` 都会把该对标为 `blocked`。
  - **只要某个 evalSet 存在任意 1 个 blocked pair，就扣留该组的 headline `controlPassRate` / `treatmentPassRate` / `lift`（置为 `null`），且 CLI 以退出码 `1` 结束**。
  - 缺失的 token / latency / cost 遥测保持 `unavailable`，绝不强转为 `0`。
- **内置诊断标志（`comparisonFlags`）**：自动标出 `no-lift`（无提升）、`negative-delta`（加文档反而掉分）、`control-saturated`（无文档已 100% 通过）、`treatment-saturated`（有文档 100% 通过）、`flaky`（同一用例同变体跨轮次结果不一致）。

每次运行会在 `.eval/<timestamp>_<uuid>/` 落盘完整审计包：

```text
.eval/<timestamp>_<uuid>/
  protocol.json                         # 模型、镜像 ID、用例、计划任务与 protocolDigest
  expected-runs.json                    # 预规划的全量任务清单
  observations.jsonl                    # 逐条追加的标准化观测与指标
  tasks/*/vitest.json                   # 每个单臂容器的原生 Vitest JSON 报告
  without_docs/sessions/<hash>/session.jsonl
  with_docs/sessions/<hash>/session.jsonl
  report.json / report.txt              # 配对增益、资源 delta、诊断标志与 blocked 列表
```

## 文档-源码审计评测：`documentation-audit.eval.ts`（源码事实）

`eval:audit` 展示了另一种值得借鉴的 eval 用法——**把 Agent 本身当成文档漂移审查器，并用工具调用轨迹给审查结论加硬门槛**：

1. 扫描 `packages/coding-agent/docs/**/*.md`，通过 `it.for(pages)` 为每页生成一个评测项。
2. 工具集收窄到只读工具 `["read", "grep", "find", "ls"]` + 自定义收尾工具 `submit_documentation_audit`（使用 `constrainedSampling: { type: "json_schema", strict: "prefer" }` 约束输出 `verdict: "match" | "mismatch" | "inconclusive"` 与 `explanation`，执行后 `terminate: true`）。
3. **证据门控（关键设计）**：用例不仅断言最终 `verdict === "match"`，还直接检查 `toolCalls(result)` 中：
   - 必须实际 `read` 过当前被审计的文档路径；
   - 必须至少 `read` 过一个位于 `packages/coding-agent/src/` 下的源码文件；
   - `submit_documentation_audit` 必须恰好成功调用一次。

这样就堵死了模型不读源码、仅靠先验印象直接回 `match` 的偷懒路径。

## 当前理解与工程边界（当前理解）

### 1. 为什么这套设计比“堆用例 + LLM 打分”更可靠

- **外层管纪律，用例只管场景**：用例文件里看不到容器、重复次数、变体切换和汇总逻辑，只剩 fixture、prompt 序列和确定性输出投影；实验可信度由 `cli.ts` / `docker.ts` / `plan.ts` / `report.ts` 统一兜底，并有自己的确定性单测（`packages/evals/test/*.test.ts`）守护。
- **不混用“能力低分”和“系统故障”**：用 `judgeThreshold: null` + `blockedPairs` 把“模型不会做”与“容器崩了/配额挂了/模型跑错”彻底分开，避免把基础设施抖动算成模型退化，也不允许残缺样本混进 headline 数字。
- **依然坚持少而硬**：只挑能代表 Pi 核心承诺的少数能力（连通、自建扩展、配置模型/Provider、Prompt 模板、TUI 扩展、文档一致性），把大量确定性逻辑继续留在普通 Vitest 单元测试里。

### 2. 用它识别“文档与脚手架特性债”

`report.ts` 里的 `control-saturated`、`no-lift`、`negative-delta` 不只是展示标签，也是很实用的删减信号：当底层模型升级后，拿同一套 `eval:docs` 换新 `PI_MODEL` 重跑——如果对照组（`without_docs`）已经饱和通过，或加了文档反而不升反降、徒增 token 与延迟，就说明对应的提示词路由或文档脚手架已经失去边际价值，可以精简或重构。

### 3. 当前实现仍留白的两个边界

1. **聚合增益 vs 单题净回退**：`report.ts` 已按 `(evalSet, caseId, model, runNumber)` 做严格配对和资源均值差计算，但在通过率上目前只汇总组级 `treatmentPassRate - controlPassRate` 和 `flaky` 标志，尚未单独列出单题粒度的回退明细（对照组通过、实验组反而失败的 discordant pairs）。当同一 evalSet 内包含多个 case 时，总通过率持平可能掩盖“修好 A、弄坏 B”。
2. **全容器 E2E vs 轨迹前缀轻量回归**：当前 `packages/evals` 全部是端到端真跑（且 `eval:docs` 每臂起新容器），适合发版前或改文档/提示词后按需执行，不适合高频挂进每次 PR CI。尽管 `report.ts` 已经完整落盘每轮 `session.jsonl`，目前尚未派生出“冻结真实失败轨迹的前缀上下文、只回归下一步工具决策”的低成本单步回归层。

## 复用清单

如果你在自己的 Agent 项目里搭 eval，可以直接照搬 Pi 这套最值钱的几条约束：

- **显式模型 + 回写校验**：绝不静默 fallback，报告层复核实际执行模型与计划模型一致。
- **先把用例写成确定性投影**：能检查真实运行时状态、本地 fixture server 或工具调用参数的，不用主观自然语言打分。
- **隔离 + 反作弊验证**：只要是测能力或消融，把评测代码与凭据从模型可读视图里拿走，并在启动时用探针验证真的读不到。
- **比较实验强制配对门控**：先写 `expected-runs`，轮次交替防顺序偏差，任何坏臂直接扣留总分而非悄悄跳过。
- **审计类任务加证据断言**：让模型给结论前，先在 transcript 里验证它确实读了必读证据。

## 继续阅读

- [Agent Core](agent-core.md)
- [扩展系统](extensions.md)
- [工程治理](engineering.md)
- [源码依据与版本索引](source-index.md)
