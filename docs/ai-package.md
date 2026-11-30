# AI 包

> 源码锚点：已对齐 [`8d91521bf`](https://github.com/earendil-works/pi/commit/8d91521bf51a18cb362bfc651ea483bcc92a6914)（2026-12-01）。

`@earendil-works/pi-ai` 是多厂商 LLM 统一抽象层（内部依赖 `pi-schema`、`pi-telemetry`，直接外部依赖 9 个），同时服务主线 A（`pi-agent-core` / `pi-coding-agent`）与主线 B（`pi-durable` / `apps/p2~p4`）。

![Pi AI Provider Layer](assets/ai-provider-layer-map.png)

上图先把 `pi-ai` 理解成 provider adapter 层：model metadata、auth、provider factory、底层 API adapter、telemetry 与 streaming normalize 都收敛成上层可稳定调用的一套接口。

## 解决什么问题

各家厂商的协议格式差异极大：

| 维度 | OpenAI | Anthropic | Google |
| --- | --- | --- | --- |
| SDK | `openai` | `@anthropic-ai/sdk` | `@google/genai` |
| API 形态 | Responses / Completions | Messages API | Generative AI / Vertex |
| tool calling | function calling | tool use | function declaration |
| 认证 | Bearer / Codex OAuth | `x-api-key` / OAuth | API key / ADC / OAuth |
| streaming 与 thinking | 各自格式 | 各自格式 | 各自格式 |

`pi-ai` 把协议差异、消息转换（`transform-messages.ts`）、prompt cache 控制（`openai-prompt-cache.ts`）与受限采样（`constrained-sampling.ts`）全部封装在包内。

## 核心抽象（源码事实）

### Model

一个 `Model` 对象描述调用某个模型所需的全部静态元数据（`id`、`name`、`api`、`provider`、`baseUrl`、`reasoning`、`input`、`cost`、`contextWindow`、`maxTokens` 等）。

### Provider

每个内置 provider 在 `packages/ai/src/providers/` 中实现统一工厂结构（`id`、`auth`、`models`、`api`）。目前仓库内置 **43 个 provider 模型定义文件（`*.models.ts`）**，覆盖 Anthropic、OpenAI、OpenAI Codex、Azure、Google、Google Vertex、Amazon Bedrock、Mistral、DeepSeek、Groq、xAI、Moonshot/Kimi、Qwen、MiniMax、Zai、Xiaomi、Nvidia、Fireworks、Together、Cerebras、Baseten、HuggingFace、OpenRouter、GitHub Copilot、Cloudflare AI Gateway / Workers AI、Vercel AI Gateway、OpenCode、Radius、Typesafe、Faux 等。

### Models 管理类

```typescript
const models = createModels();
models.setProvider(anthropicProvider());
models.setProvider(openaiProvider());

const model = models.getModel("anthropic", "claude-sonnet-4-6");
models.streamSimple(model, context, options);
```

## 底层 API 适配器与 Lazy 加载（源码事实）

`packages/ai/src/api/` 做了两件很关键的工程收敛：

1. **按需 Lazy 加载（`*.lazy.ts`）**：每种协议适配器都配对一份 `.lazy.ts` 入口，只有真正调用到某家 API 时才加载对应重型 SDK（如 `@aws-sdk/client-bedrock-runtime`、`@google/genai`），降低 CLI 冷启动开销。
2. **协议族从纯对话扩展到多模态与结构化决策**：
   - **对话 / 推理流式协议**：`openai-completions`、`openai-responses`、`azure-openai-responses`、`openai-codex-responses`、`anthropic-messages`、`bedrock-converse-stream`、`google-generative-ai`、`google-vertex`、`mistral-conversations`、`pi-messages`。
   - **图像生成协议**：`pi-image`、`openrouter-images`。
   - **结构化决策 / 分类协议**：`pi-decision`、`openai-decisions`、`llama-cpp-classify`、`cloudflare-workers-ai-system-one`、`typesafe-system-one`。

此外，`packages/ai/src/telemetry.ts` 直接定义并导出 `AI_TELEMETRY_SCHEMA`（`pi.ai.request` span 与指标），通过请求参数 `options.telemetry` 接入上层 `TelemetrySpan`（见 [Telemetry](telemetry.md)）。
