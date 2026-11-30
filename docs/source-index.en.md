# pi-runbook source and version index

Language: [中文](source-index.md) | English

This page maps each runbook topic back to the Pi source boundaries that support it.

## Reference snapshot

This runbook tracks upstream `main` with **staged review anchors**:

- Repo-wide baseline: [`b7bb00b`](https://github.com/earendil-works/pi/commit/b7bb00b936dbe21b8e160b3e89efdec361846699) (2026-08-20) — applies to detailed pages not yet individually refreshed.
- Latest verified anchor: [`8d91521bf`](https://github.com/earendil-works/pi/commit/8d91521bf51a18cb362bfc651ea483bcc92a6914) (2026-12-01, v1.7.0 era) — applied to Architecture, Visual map, Chord, Pi Durable, Evals, and supersession notices on retired packages, marked per row below.

Upstream `main` continues to move, so these commits are review anchors rather than permanent version pins.

The notes distinguish between:

- **Source fact**: directly checkable through the source entry points below.
- **Current interpretation**: a design explanation built from those facts; it should be rechecked when the upstream structure changes.

The links below point to the reference commit. Replace the commit with `main` when you want the latest implementation.

## Topics and source entry points

| Runbook topic | Primary source entry points | What to check |
| --- | --- | --- |
| [Visual architecture map](visual-map.md) (`8d91521bf`) | [`packages/`](https://github.com/earendil-works/pi/tree/8d91521bf51a18cb362bfc651ea483bcc92a6914/packages), [`apps/`](https://github.com/earendil-works/pi/tree/8d91521bf51a18cb362bfc651ea483bcc92a6914/apps) | Two runtime tracks and six surrounding boundaries |
| [Core ideas](pi-overview.en.md) | [`agent-loop.ts`](https://github.com/earendil-works/pi/blob/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/agent/src/agent-loop.ts), [`ai/types.ts`](https://github.com/earendil-works/pi/blob/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/ai/src/types.ts) | Layer responsibilities and event flow |
| [Architecture](architecture.en.md) (`8d91521bf`) | [`package.json`](https://github.com/earendil-works/pi/blob/8d91521bf51a18cb362bfc651ea483bcc92a6914/package.json), [`packages/`](https://github.com/earendil-works/pi/tree/8d91521bf51a18cb362bfc651ea483bcc92a6914/packages), [`apps/`](https://github.com/earendil-works/pi/tree/8d91521bf51a18cb362bfc651ea483bcc92a6914/apps) | 12 packages, `apps/p2`–`p4`, two tracks, and dependency DAG |
| [Chord object runtime](chord.md) (`8d91521bf`) | [`chord/README.md`](https://github.com/earendil-works/pi/blob/8d91521bf51a18cb362bfc651ea483bcc92a6914/packages/chord/README.md), [`chord/docs/design.md`](https://github.com/earendil-works/pi/blob/8d91521bf51a18cb362bfc651ea483bcc92a6914/packages/chord/docs/design.md), [`chord/src/`](https://github.com/earendil-works/pi/tree/8d91521bf51a18cb362bfc651ea483bcc92a6914/packages/chord/src) | Cross-process objects, contracts, transactional docs, store/sync, hot reload |
| [Pi Durable](durable.md) (`8d91521bf`) | [`durable/README.md`](https://github.com/earendil-works/pi/blob/8d91521bf51a18cb362bfc651ea483bcc92a6914/packages/durable/README.md), [`durable/docs/spec.md`](https://github.com/earendil-works/pi/blob/8d91521bf51a18cb362bfc651ea483bcc92a6914/packages/durable/docs/spec.md), [`env/README.md`](https://github.com/earendil-works/pi/blob/8d91521bf51a18cb362bfc651ea483bcc92a6914/packages/env/README.md) | Commit-before-show harness, sleeps/signals, subagents, storage backends, remote SSH daemon |
| [Agent Core](agent-core.en.md) | [`agent-loop.ts`](https://github.com/earendil-works/pi/blob/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/agent/src/agent-loop.ts), [`agent.ts`](https://github.com/earendil-works/pi/blob/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/agent/src/agent.ts), [`types.ts`](https://github.com/earendil-works/pi/blob/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/agent/src/types.ts) | Follow-ups, tool calls, events, and exits |
| [AI Package](ai-package.md) | [`ai/types.ts`](https://github.com/earendil-works/pi/blob/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/ai/src/types.ts), [`models.ts`](https://github.com/earendil-works/pi/blob/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/ai/src/models.ts), [`providers/`](https://github.com/earendil-works/pi/tree/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/ai/src/providers) | The common protocol, providers, and capabilities |
| [Coding Agent](coding-agent.md) | [`agent-session.ts`](https://github.com/earendil-works/pi/blob/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/coding-agent/src/core/agent-session.ts), [`core/tools/`](https://github.com/earendil-works/pi/tree/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/coding-agent/src/core/tools), [`core/extensions/`](https://github.com/earendil-works/pi/tree/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/coding-agent/src/core/extensions) | Product-layer composition for coding |
| [Extension System](extensions.en.md) | [`extensions/loader.ts`](https://github.com/earendil-works/pi/blob/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/coding-agent/src/core/extensions/loader.ts), [`runner.ts`](https://github.com/earendil-works/pi/blob/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/coding-agent/src/core/extensions/runner.ts), [`examples/extensions/`](https://github.com/earendil-works/pi/tree/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/coding-agent/examples/extensions) | Loading, trust, running, and examples |
| [Tool Execution / Safety](tool-execution-safety.md) | [`core/tools/`](https://github.com/earendil-works/pi/tree/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/coding-agent/src/core/tools) | Tool definitions, truncation, queues, and mutations |
| [Session / Storage](session-storage.md) | [`session-manager.ts`](https://github.com/earendil-works/pi/blob/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/coding-agent/src/core/session-manager.ts), [`session-format.md`](https://github.com/earendil-works/pi/blob/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/coding-agent/docs/session-format.md) | Entry trees, branches, and context projection |
| [SQLite Session Backend](session-backend.md) (historical) | Former [`session-backends/sqlite-node`](https://github.com/earendil-works/pi/tree/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/session-backends/sqlite-node) (removed by `8d91521bf`; see [Pi Durable](durable.md)) | Historical storage modularization reference |
| [Compaction](compaction.md) | [`core/compaction/`](https://github.com/earendil-works/pi/tree/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/coding-agent/src/core/compaction) | Checkpoints, retained tails, and branch summaries |
| [Model Runtime / Auth](model-runtime-auth.md) | [`model-runtime.ts`](https://github.com/earendil-works/pi/blob/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/coding-agent/src/core/model-runtime.ts), [`provider-composer.ts`](https://github.com/earendil-works/pi/blob/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/coding-agent/src/core/provider-composer.ts), [`runtime-credentials.ts`](https://github.com/earendil-works/pi/blob/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/coding-agent/src/core/runtime-credentials.ts) | Providers, model catalogs, and credentials |
| [RPC / SDK](rpc-sdk.md) | [`core/sdk.ts`](https://github.com/earendil-works/pi/blob/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/coding-agent/src/core/sdk.ts), [`modes/rpc/`](https://github.com/earendil-works/pi/tree/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/coding-agent/src/modes/rpc) | In-process SDK and JSONL RPC |
| [Inter-process protocols](protocol-transport.md) (principles / remote superseded) | [`modes/rpc/`](https://github.com/earendil-works/pi/tree/8d91521bf51a18cb362bfc651ea483bcc92a6914/packages/coding-agent/src/modes/rpc) (former `protocol/client/server` superseded by [Chord](chord.md)) | JSONL and framed binary transport principles |
| [Telemetry](telemetry.md) | [`core/telemetry.ts`](https://github.com/earendil-works/pi/blob/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/coding-agent/src/core/telemetry.ts), [`agent/observability.md`](https://github.com/earendil-works/pi/blob/b7bb00b936dbe21b8e160b3e89efdec361846699/packages/agent/docs/observability.md) | Span contracts and runtime observation |
| [Evals](evals.en.md) (`8d91521bf`) | [`cli.ts`](https://github.com/earendil-works/pi/blob/8d91521bf51a18cb362bfc651ea483bcc92a6914/packages/evals/src/cli.ts), [`harness.ts`](https://github.com/earendil-works/pi/blob/8d91521bf51a18cb362bfc651ea483bcc92a6914/packages/evals/src/harness.ts), [`report.ts`](https://github.com/earendil-works/pi/blob/8d91521bf51a18cb362bfc651ea483bcc92a6914/packages/evals/src/report.ts), [`documentation-audit.eval.ts`](https://github.com/earendil-works/pi/blob/8d91521bf51a18cb362bfc651ea483bcc92a6914/packages/evals/evals/documentation-audit.eval.ts) | Real AgentSession runs, Docker paired ablation, and doc-source audit |
| [Engineering governance](engineering.md) | [`package.json`](https://github.com/earendil-works/pi/blob/b7bb00b936dbe21b8e160b3e89efdec361846699/package.json), [`scripts/`](https://github.com/earendil-works/pi/tree/b7bb00b936dbe21b8e160b3e89efdec361846699/scripts), [`CONTRIBUTING.md`](https://github.com/earendil-works/pi/blob/b7bb00b936dbe21b8e160b3e89efdec361846699/CONTRIBUTING.md) | Quality gates, dependencies, release, and supply chain |
| [Contribution playbook](contribution-playbook.en.md) | [`CONTRIBUTING.md`](https://github.com/earendil-works/pi/blob/b7bb00b936dbe21b8e160b3e89efdec361846699/CONTRIBUTING.md), [`SECURITY.md`](https://github.com/earendil-works/pi/blob/b7bb00b936dbe21b8e160b3e89efdec361846699/SECURITY.md) | Issues, PRs, and security boundaries |
| [Bilingual docs strategy](bilingual-docs.md) | [runbook writing policy](../.agents/skills/pi-runbook-writer/SKILL.md) | Chinese exploration, English publication, and metadata |

## How to use this index

Start with the topic page, then return to its source entry points when a claim matters. If upstream has moved, record the change first and decide whether the page, an experiment, or only the interpretation needs an update.
