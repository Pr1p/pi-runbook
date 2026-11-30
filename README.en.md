# pi-runbook

Language: [中文](README.md) | English

A source-reading field guide for [Pi Agent Harness](https://github.com/earendil-works/pi): notes, design breakdowns, and experiments aligned with upstream [`8d91521bf`](https://github.com/earendil-works/pi/commit/8d91521bf51a18cb362bfc651ea483bcc92a6914) (v1.7.0 era).

Pi is a small, composable coding agent harness that also shares its core foundation with a newer durable multi-process app stack (`chord` + `pi-durable` + `pi-env`). This repo asks:

> If you want to understand, extend, fork, or eventually contribute to a modern agent harness, which boundaries should you study first?

This is not official documentation, and it is not a complete tutorial. It is a field guide: a set of source-grounded notes that turn design choices in the codebase into readable references and runnable experiments.

## How to read

Full documentation map: [docs/README.en.md](docs/README.en.md).

Source anchors and version notes: [source index](docs/source-index.en.md). Recurring concepts: [glossary](docs/glossary.en.md).

Start with the whole system, then move into boundaries:

1. [Core ideas](docs/pi-overview.en.md)
2. [Visual architecture map](docs/visual-map.md)
3. [Architecture](docs/architecture.en.md)
4. [Agent Core](docs/agent-core.en.md)
5. [Coding Agent](docs/coding-agent.md)
6. [Extension System](docs/extensions.en.md)
7. [Tool Execution / Safety](docs/tool-execution-safety.md)
8. [Session / Storage](docs/session-storage.md)
9. [Pi Durable](docs/durable.md)
10. [Chord object runtime](docs/chord.md)
11. [Compaction](docs/compaction.md)
12. [Model Runtime / Auth](docs/model-runtime-auth.md)
13. [RPC / SDK](docs/rpc-sdk.md)
14. [Telemetry](docs/telemetry.md)

If you want a visual-first path, start with the [visual architecture map](docs/visual-map.md) and the [visual atlas](docs/README.en.md#visual-atlas).

If you are interested in upstream participation, start here:

- [Contribution playbook](docs/contribution-playbook.en.md)
- [Engineering governance](docs/engineering.md)
- [Evals](docs/evals.en.md)

Most long-form notes remain Chinese-first, with English versions available for the highest-value architecture and contribution topics.

## Reference

### Architecture

- [Core ideas](docs/pi-overview.en.md) — Pi's layering, core abstractions, and design direction.
- [Visual architecture map](docs/visual-map.md) — a quick mental model of Pi's two runtime tracks and six surrounding boundaries.
- [Architecture](docs/architecture.en.md) — the 12 `packages/`, `apps/p2`–`p4`, two-track dependency graph, and negative boundaries.
- [Agent Core](docs/agent-core.en.md) — zero-external-dep in-memory agent loop, events, and tool-call execution.
- [AI Package](docs/ai-package.md) — providers, models, streaming, lazy API adapters, and multi-provider abstraction.
- [Coding Agent](docs/coding-agent.md) — the CLI/SDK product layer combining `agent-core`, `pi-codemode`, `pi-mcp`, and `pi-tui`.
- [TUI Engine](docs/tui-engine.md) — terminal UI (main/alt-screen renderers, layout, components, and differential rendering).

### Runtime Boundaries

- [Extension System](docs/extensions.en.md) — extension loading, project trust boundaries, events, commands, tools, MCP/provider registration, and UI hooks.
- [Tool Execution / Safety](docs/tool-execution-safety.md) — `read` / `bash` / `powershell` / `edit` / `write`, nested tool calls (`codemode`), hooks, truncation, mutation queues, and safety boundaries.
- [Session / Storage](docs/session-storage.md) — JSONL sessions, entry trees, branches, context projection, and CLI vs Durable persistence.
- [Pi Durable](docs/durable.md) — commit-before-show durable agent harness (crash recovery, sleeps, signals, approval gates, subagents, 5 storage backends, and `pi-env` SSH daemon).
- [Chord object runtime](docs/chord.md) — cross-process client/server/worker objects, contracts, transactional docs, sync, and hot-reload plugins.
- [Compaction](docs/compaction.md) — context compaction, split turns, branch summaries, and checkpoint thinking.
- [Model Runtime / Auth](docs/model-runtime-auth.md) — `models.json`, `auth.json`, OAuth, virtual models, remote catalog overlays, and provider composition.
- [RPC / SDK](docs/rpc-sdk.md) — in-process SDK, local JSONL RPC, and the multi-process evolution to Chord + Durable.
- [Telemetry](docs/telemetry.md) — vendor-neutral `TelemetryContext` / propagation / metrics contracts, `AI_TELEMETRY_SCHEMA` / `DURABLE_TELEMETRY_SCHEMA`, and SQLite telemetry store.
- [SQLite Session Backend](docs/session-backend.md) (historical) — former standalone SQLite backend design (now superseded by `pi-durable`).
- [Inter-process protocols](docs/protocol-transport.md) (principles) — JSONL vs framed binary trade-offs (former CBOR packages superseded by `chord`).

### Engineering

- [Engineering governance](docs/engineering.md) — CI/CD, dependency pinning & `install-lock`, offline Nix builds, supply-chain safety, and maintenance style.
- [Evals](docs/evals.en.md) — `vitest-evals` host smoke, Docker anti-cheat paired ablation (`without_docs` vs `with_docs`), and evidence-gated doc audits.
- [Contribution playbook](docs/contribution-playbook.en.md) — issues, PRs, `lgtmi` / `lgtm` gates, and entry points for new contributors.
- [Bilingual docs strategy](docs/bilingual-docs.md) — Chinese-first notes, progressive English versions, and a future docs-site shape.

## Repo layout

- `docs/` — stable topic notes and references.
- `journal/` — learning traces, temporary judgments, and retrospectives.
- `experiments/` — small experiments that validate source-level understanding.
- `drafts/` — ideas that are not yet ready for the reference docs.
- `.agents/skills/` — repo-local agent skills for writing and maintenance conventions.

## Writing principles

- Keep notes source-grounded.
- Prefer diagrams and small examples over long narration.
- Separate “what the code does” from “my current interpretation”.
- Turn fuzzy understanding into experiments.
- Remove machine-local details before publishing.
