# Evals

Language: [中文](evals.md) | English

> Source anchor: verified against upstream `earendil-works/pi` commit [`8d91521bf`](https://github.com/earendil-works/pi/commit/8d91521bf51a18cb362bfc651ea483bcc92a6914) (2026-12-01). Since the repo-wide `b7bb00b` snapshot, `packages/evals` has been rewritten from a 3-file prototype into a `vitest-evals` suite with Docker-isolated paired ablation and documentation auditing.

## Summary

Pi's `packages/evals` is not a model leaderboard. It uses real `AgentSession` runs to turn three engineering questions into repeatable checks:

1. **Host smoke (`eval:host`)**: does a real provider/model + `AgentSession` still complete a minimal turn?
2. **Paired documentation lift (`eval:docs`)**: when the same tasks run in isolated `without_docs` and `with_docs` Docker images, do Pi's bundled docs and prompt-routing instructions actually improve pass rate or cost?
3. **Documentation audit (`eval:audit`)**: do explicit claims in `packages/coding-agent/docs/` contradict the actual runtime implementation under `src/`?

![Pi evals](assets/evals-map.png)

The conceptual diagram still holds at the harness layer: evals sit above unit and integration tests and run real `AgentSession` instances with explicit `PI_PROVIDER` / `PI_MODEL`. On top of that harness, the current `packages/evals` adds container sandboxing, paired A/B orchestration, blocked-pair gating, and evidence-checked audits.

## Test layers

| Layer | Core question | Role |
| --- | --- | --- |
| Unit / Integration tests | Are deterministic logic and module wiring intact? | Fast, cheap, primary coverage |
| `eval:host` | Does a real model + `AgentSession` still connect? | Minimal end-to-end smoke check |
| `eval:audit` | Do docs contradict runtime behavior in `src/`? | On-demand full-docs verification |
| `eval:docs` | Do bundled docs lift real self-configuration/extension tasks? | Docker-isolated paired A/B ablation |

## Layout and entry points (Source fact)

Under `packages/evals`:

- `vitest.evals.config.ts` splits evals into three Vitest projects: `host`, `audit`, and `docs`.
- `src/cli.ts`, `src/docker.ts`, `src/plan.ts`, `src/report.ts`, and `src/harness.ts` own container orchestration, task planning, paired reporting, and the `vitest-evals` adapter.
- `docker/Dockerfile`, `docker/entrypoint.ts`, and `docker/install-runtime.mjs` pack current workspace packages into consumer-installed `without_docs` and `with_docs` images.
- `evals/` holds `smoke.eval.ts`, `documentation-audit.eval.ts`, and six paired `*.docs.eval.ts` suites (`extensions`, `models`, `openai-provider`, `custom-provider`, `prompt-templates`, `tui`).
- `test/` holds deterministic unit tests for `plan`, `report`, `harness`, and `comparison` itself.

Both `PI_PROVIDER` and `PI_MODEL` (or `--provider` + `--model`) are mandatory with no silent fallback. `src/report.ts` also verifies that the actual executed `usage.provider/usage.model` matches the planned `task.model`, marking any mismatch as `errored`.

## Harness and anti-cheat sandbox (Source fact)

`src/harness.ts` wraps a real `AgentSession` (`createPiCodingAgentHarness` and `createPiDocumentationEvalHarness`):

- Creates isolated temp `workspace`, `home`, `agentDir`, and `sessions` directories per run, strips ambient `PI_EVAL_*` variables, fixes `thinkingLevel: "off"`, and rejects unexpected loaded extensions.
- Supports both single prompts and multi-step `prompt` / `reload` sequences, recording transcript events, `systemPromptSha256`, token/tool/cost stats, and a full `session.jsonl` snapshot.
- Enforces two-stage isolation in Docker runs (`Dockerfile` + `docker/entrypoint.ts` + `enterToolSandbox`):
  - Evaluator sources (`src/`, `evals/`, `docker/`, `vitest*.ts`) are `go-rwx` (root-only). Vitest starts as `root` to load them, then `harness.ts` loads credentials into `InMemoryCredentialStore`, deletes copied `auth.json` and credential env vars, locks Vitest's transformed `/tmp/*/ssr/*` cache (`0o600`), and permanently drops privileges via `setgroups([])` / `setgid` / `setuid` to an unprivileged UID (`65532`) before prompting.
  - Both `entrypoint.ts` and `harness.ts` actively probe that the unprivileged user gets `EACCES` on evaluator files and transformed modules.
  - `entrypoint.ts` checks the `/repo` directory allowlist, verifies `@earendil-works/pi-coding-agent` resolves from `dist/index.js`, and asserts that all other `@earendil-works/*` internal packages contain no `docs/`, `examples/`, `src/`, `test/`, `README*`, or `CHANGELOG*`.
  - Documentation evals default to `DOCUMENTATION_EVAL_TOOLS = ["read", "write", "edit", "grep", "find", "ls"]`, excluding shell and web-search tools.

## Paired documentation lift: `without_docs` vs `with_docs` (Source fact)

1. **Controlled difference**: both images install the same local workspace tarballs. `without_docs` removes `pi-coding-agent`'s `README.md`, `CHANGELOG.md`, `docs/`, and `examples/` and uses a hidden inline `before_agent_start` extension (`excludePiDocumentation`) to strip the `<docs>...</docs>` section from the default system prompt. `verifySystemPrompt` enforces `<rules>` presence and exact `<docs>` presence per variant.
2. **Cohort and order control**: `cli.ts` discovers cases in both images and requires identical cohorts (`compareDiscovery`). `plan.ts` expands `(case, variant, model, runNumber)` upfront and alternates variant order on odd/even runs to reduce order bias.
3. **Comparative scoring vs infrastructure failure**: `*.docs.eval.ts` suites set `judgeThreshold: null` so a low score is recorded as data rather than a crash, pairing deterministic `output` projections with `StructuredOutputJudge`, `ToolCallJudge`, or custom judges (e.g. `RecordingTerminal` in `tui.docs.eval.ts`).
4. **Blocked-pair gating (`report.ts`)**: a pair is eligible only when both arms produce exactly one `scored` observation. Any missing, duplicate, `skipped`, `pending`, `unscored`, or `errored` arm blocks the pair; **if any pair in an eval set is blocked, headline pass rates and lift are withheld (`null`) and the CLI exits nonzero**. Missing telemetry stays `unavailable` rather than zero.
5. **Built-in diagnostic flags**: `comparisonFlags` automatically tags `no-lift`, `negative-delta`, `control-saturated`, `treatment-saturated`, and `flaky` across repetitions. All runs persist `protocol.json` (with `protocolDigest`), `expected-runs.json`, `observations.jsonl`, per-task `vitest.json`, `session.jsonl`, and `report.{json,txt}` under `.eval/<timestamp>_<id>/`.

## Documentation audit eval (Source fact)

`evals/documentation-audit.eval.ts` iterates over `packages/coding-agent/docs/**/*.md` with read-only tools plus a constrained-sampling `submit_documentation_audit` tool (`verdict: "match" | "mismatch" | "inconclusive"`). Crucially, it adds an **evidence gate**: assertions verify from `toolCalls(result)` that the agent actually `read` the target documentation page and at least one file under `packages/coding-agent/src/` before submitting a verdict.

## Current interpretation and boundaries

- **Keep experimental rigor in the outer runner**: eval files stay minimal (fixture, steps, deterministic projection), while isolation, pairing, persistence, and gating live in unit-tested runner modules (`src/` + `test/`).
- **Detecting documentation/scaffold debt across model upgrades**: `control-saturated`, `no-lift`, and `negative-delta` act directly as pruning signals. Re-running the same `eval:docs` cohort with a newer `PI_MODEL` shows when bundled docs or prompt routing stop adding value (or hurt latency/tokens).
- **Two remaining gaps**:
  1. **Aggregate lift vs per-case regressions**: `report.ts` enforces exact `(evalSet, caseId, model, runNumber)` pairing for eligibility and resource deltas, but headline pass rate is still an eval-set aggregate (`treatmentPassRate - controlPassRate`) without breaking out discordant per-case regressions (control passed, treatment failed).
  2. **Container E2E vs prefix-frozen step regression**: current suites run full E2E sessions (and fresh containers for `eval:docs`), making them suited for on-demand verification rather than high-frequency PR CI. Even though `report.ts` already archives native `session.jsonl` snapshots, there is not yet a cheaper regression layer that freezes a failed trajectory prefix to test only the next tool decision.

## Continue reading

- [Agent Core](agent-core.en.md)
- [Extension System](extensions.en.md)
- [Engineering governance](engineering.md)
- [Source and version index](source-index.en.md)
