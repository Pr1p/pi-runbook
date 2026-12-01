# pi-runbook documentation index

Language: [中文](README.md) | English

![Pi Agent Harness visual map](assets/pi-visual-map.png)

This is the documentation map for `pi-runbook`. The repository README explains what this project is; this page explains how to read the notes.

> If you want to understand Pi systematically, which pages should you read first, and what question does each page answer?

Source anchors and version changes: [source and version index](source-index.en.md). Concept navigation: [glossary](glossary.en.md).

Most long-form notes remain Chinese-first. This index and the six `.en.md` topic pages give English readers a stable starting set while the remaining detailed pages evolve.

## Recommended reading paths

### 1. Build the system-level mental model

For a first pass through the project:

1. [Visual architecture map](visual-map.md)
2. [Core ideas](pi-overview.en.md)
3. [Architecture](architecture.en.md)

After this path, you should understand whether Pi is a product, a framework, or an agent harness, and where `pi-ai`, `pi-agent-core`, `pi-tui`, and `pi-coding-agent` fit.

### 2. Study the runtime boundaries

For understanding how the agent actually runs:

1. [Agent Core](agent-core.en.md)
2. [AI Package](ai-package.md)
3. [Coding Agent](coding-agent.md)
4. [Tool Execution / Safety](tool-execution-safety.md)
5. [Extension System](extensions.en.md)

After this path, you should understand how model output becomes tool execution, how results return to context, and where core runtime, product policy, and extensions are separated.

### 3. Study state, durable execution, and observability

For long-running tasks, branching, compaction, crash recovery, evals, and telemetry:

1. [Session / Storage](session-storage.md)
2. [Pi Durable](durable.md) (commit-before-show durable harness, sleeps/signals, subagents, storage backends)
3. [Compaction](compaction.md)
4. [Telemetry](telemetry.md)
5. [Evals](evals.en.md)
6. [SQLite Session Backend](session-backend.md) (historical note; superseded by `pi-durable`)

After this path, you should understand how Pi stores history, how it survives long contexts and process crashes, and how runtime behavior is observed and tested.

### 4. Embed Pi or build multi-surface apps

For IDEs, web UIs, hot-reloading multi-process apps, or custom products:

1. [RPC / SDK](rpc-sdk.md)
2. [Chord object runtime](chord.md) (cross-process objects, contracts, transactional docs, hot reload)
3. [Inter-process protocols](protocol-transport.md) (JSONL / framed transport principles; former CBOR packages superseded by Chord)
4. [TUI Engine](tui-engine.md)
5. [Model Runtime / Auth](model-runtime-auth.md)

After this path, you should understand how humans use Pi, how programs drive Pi, and when to choose SDK, local JSONL RPC, remote CBOR protocol, or the TUI layer.

### 5. Prepare for upstream participation

For issues, PRs, and maintenance norms:

1. [Engineering governance](engineering.md)
2. [Contribution playbook](contribution-playbook.en.md)
3. [Bilingual docs strategy](bilingual-docs.md)

After this path, you should understand why Pi uses `lgtmi` / `lgtm` gates, what makes an issue useful to maintainers, and how this runbook can become a public learning lab.

## Visual atlas

| Visual | Page | Question |
| --- | --- | --- |
| `pi-visual-map.png` | [Visual architecture map](visual-map.md) | What is the overall mental model of Pi? |
| `pi-core-architecture.png` | [Core ideas](pi-overview.en.md) | How do the four major layers fit together? |
| `pi-monorepo-map.png` | [Architecture](architecture.en.md) | How do the 12 packages and `apps/p2`–`p4` split across two tracks? |
| `chord-runtime-map.png` | [Chord object runtime](chord.md) | How do cross-process objects, contracts, stores, and hot-reload facets work? |
| `durable-harness-map.png` | [Pi Durable](durable.md) | How does a commit-before-show agent state machine recover and run subagents? |
| `agent-core-loop-map.png` | [Agent Core](agent-core.en.md) | How does the agent loop continue, stop, and emit events? |
| `ai-provider-layer-map.png` | [AI Package](ai-package.md) | How do many providers become one LLM interface? |
| `coding-agent-facade-map.png` | [Coding Agent](coding-agent.md) | How does the product layer assemble tools, sessions, TUI, and extensions? |
| `tui-engine-map.png` | [TUI Engine](tui-engine.md) | Why can the terminal UI engine stay independent of agents? |
| `extension-system-map.png` | [Extension System](extensions.en.md) | How do extensions attach commands, tools, hooks, and UI? |
| `tool-execution-boundary-map.png` | [Tool Execution / Safety](tool-execution-safety.md) | What sits between model tool calls and real-world execution? |
| `session-abstraction-map.png` | [Session / Storage](session-storage.md) | How does the session abstraction support replaceable backends? |
| `session-backend-map.png` | [SQLite Session Backend](session-backend.md) | How does the SQLite backend separate repository and search? |
| `compaction-checkpoints-map.png` | [Compaction](compaction.md) | Why is compaction a checkpoint rather than deletion? |
| `model-runtime-map.png` | [Model Runtime / Auth](model-runtime-auth.md) | How do provider catalogs, models, and credentials meet? |
| `sdk-rpc-surfaces-map.png` | [RPC / SDK](rpc-sdk.md) | How do in-process SDK, local JSONL RPC, and Chord/Durable multi-process hosts split responsibilities? |
| `protocol-transports-map.png` | [Inter-process protocols](protocol-transport.md) | What constraints are JSONL and CBOR each solving? |
| `telemetry-map.png` | [Telemetry](telemetry.md) | Why is observability a contract before it is an exporter? |
| `evals-map.png` | [Evals](evals.en.md) | How do evals protect real LLM behavior? |
| `engineering-governance-map.png` | [Engineering governance](engineering.md) | How do CI, release, supply-chain, and contribution gates protect maintainer attention? |
| `contribution-trust-path-map.png` | [Contribution playbook](contribution-playbook.en.md) | What kind of trust path do `lgtmi` and `lgtm` represent? |
| `bilingual-strategy-map.png` | [Bilingual docs strategy](bilingual-docs.md) | How do Chinese exploration and English publication share work? |

## Topic index

### Core architecture

- [Visual architecture map](visual-map.md)
- [Core ideas](pi-overview.en.md)
- [Architecture](architecture.en.md)
- [Agent Core](agent-core.en.md)
- [AI Package](ai-package.md)
- [Coding Agent](coding-agent.md)
- [TUI Engine](tui-engine.md)

### Runtime boundaries

- [Extension System](extensions.en.md)
- [Tool Execution / Safety](tool-execution-safety.md)
- [Session / Storage](session-storage.md)
- [Pi Durable](durable.md)
- [Chord object runtime](chord.md)
- [SQLite Session Backend](session-backend.md) (historical)
- [Compaction](compaction.md)
- [Model Runtime / Auth](model-runtime-auth.md)
- [Telemetry](telemetry.md)

### External interfaces

- [RPC / SDK](rpc-sdk.md)
- [Inter-process protocols](protocol-transport.md)

### Engineering and collaboration

- [Engineering governance](engineering.md)
- [Evals](evals.en.md)
- [Contribution playbook](contribution-playbook.en.md)
- [Bilingual docs strategy](bilingual-docs.md)

## Concept and evidence indexes

- [Glossary](glossary.en.md) — a quick entry point for Agent loop, Provider, Tool, Session, Compaction, and contribution terms.
- [Source and version index](source-index.en.md) — source anchors and the reference commit for each topic.

## Reading principles

- Look at the visual first, then read the prose.
- Understand boundaries before implementation details.
- Separate source observations from current interpretation.
- When a claim can be tested, turn it into a small experiment.
- Before sending anything upstream, compress it into a short, concrete, reproducible issue or PR description.
