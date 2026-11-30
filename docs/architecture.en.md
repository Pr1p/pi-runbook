# Architecture

Language: [中文](architecture.md) | English

> Source anchor: verified against upstream `earendil-works/pi` commit [`8d91521bf`](https://github.com/earendil-works/pi/commit/8d91521bf51a18cb362bfc651ea483bcc92a6914) (2026-12-01, v1.7.0 era).

Pi is an npm workspaces monorepo with **12 packages under `packages/`** plus multi-surface apps under **`apps/`** (`p2`, `p3`, `p4`, and native macOS/Windows shells). The important architectural fact is not the package count, but that Pi now runs **two parallel runtime tracks** on top of one shared low-dependency foundation.

![Pi monorepo map](assets/pi-monorepo-map.png)

## Two runtime tracks on a shared foundation (Source fact)

```text
Shared leaves & foundation:
  pi-schema (0 ext) · pi-telemetry (0 ext) · pi-tui · pi-codemode · pi-mcp -> pi-ai

Track A — Interactive CLI stack (stable v1.7.0):
  pi-ai + pi-schema -> pi-agent-core (0 ext) -> pi-coding-agent (+ tui, codemode, mcp)
  pi-evals (private dev harness over pi-coding-agent + pi-ai)

Track B — Durable multi-process app stack (experimental):
  pi-schema + pi-telemetry -> chord (0 ext)
  chord + pi-ai + pi-codemode + pi-schema + pi-telemetry -> pi-durable
  chord + pi-durable -> pi-env (0 ext, remote Rust daemon over SSH)
  -> apps/p2, apps/p3, apps/p4
```

Key structural facts verified from `packages/*/package.json`:

- **Five internal-leaf packages**: `pi-schema`, `pi-telemetry`, `pi-tui`, `pi-codemode`, and `pi-mcp` have zero internal workspace dependencies (`pi-schema` and `pi-telemetry` also have zero external dependencies).
- **`pi-agent-core` stays minimal**: zero external dependencies, focused on the in-memory loop (`agent-loop.ts`, `agent.ts`, `proxy.ts`, `stream-fn.ts`). Durable execution moved out to `pi-durable`.
- **`pi-durable` does not depend on `pi-agent-core`**: it builds a commit-before-show task state machine directly over `pi-ai` and `chord` so conversations, tool calls, sleeps, signals, and subagents survive crashes and process evictions.
- **Former remote/storage packages were superseded**: `packages/protocol`, `packages/client`, `packages/server`, and `packages/session-backends/sqlite-node` (present at `b7bb00b`) were removed. Cross-process objects, contracts, links, and hot-reload plugins now live in `chord`; portable storage backends (Memory, IndexedDB, Node SQLite, Node JSONL, Cloudflare Durable Object SQLite) live in `pi-durable` and `chord/sqlite`.

## Negative boundaries: who stays unaware of what

| Package | Owns | Deliberately unaware of |
| --- | --- | --- |
| `pi-schema` | Zero-eval JSON Schema validation & builders | Network, models, runtime state |
| `pi-telemetry` | Vendor-neutral span/event/metric contracts | Specific exporters or agent loops |
| `pi-tui` | Layout, input, differential terminal rendering | LLMs, tools, filesystem, network |
| `pi-codemode` | QuickJS-WASM sandbox for tool-calling scripts | Whether injected tools are local, MCP, or remote |
| `pi-mcp` | Standalone MCP client (stdio + Streamable HTTP) | Agent loop or session storage |
| `pi-ai` | Multi-provider LLM streaming, catalog, auth | Agent loop or product policies |
| `pi-agent-core` | In-memory turns, tool protocol, steering/follow-up | Persistence, coding tools, IPC |
| `pi-coding-agent` | Coding tools, JSONL sessions, extensions, TUI/RPC/SDK | Multi-process object hosting |
| `chord` | Cross-process objects, contracts, transactional docs, live queries, hot-reload plugins | LLM prompts and agent turns |
| `pi-durable` | Atomic commit-before-show conversations, task graphs, sleeps, signals, subagents | UI chrome or SSH daemon mechanics |
| `pi-env` | Remote SSH Rust daemon deployment and `RemoteExecutionEnv` | Model inference and prompt semantics |

## Current interpretation

Keeping Track A (`pi-agent-core` + `pi-coding-agent`) separate from Track B (`chord` + `pi-durable` + `pi-env`) lets the CLI stay small and ship cleanly while the durable multi-process architecture iterates rapidly in `apps/p2`–`p4` — both sharing `pi-ai`, `pi-schema`, `pi-telemetry`, `pi-codemode`, and `pi-tui`.

## Continue reading

- [Visual architecture map](visual-map.md)
- [Agent Core](agent-core.en.md)
- [Chord object runtime](chord.md)
- [Pi Durable harness](durable.md)
- [Evals](evals.en.md)
- [Source and version index](source-index.en.md)
