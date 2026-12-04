# Agent Instructions

## Project

`cake-compact` is an external, between-turn context-compaction wrapper for
[`cake`](https://github.com/travisennis/cake), written in Go. Each `run` is one
ordinary Cake turn; after the turn the wrapper reads Cake's context measurement,
summarizes the retired prefix when the session crosses a threshold, and appends
one `compaction` checkpoint through `cake sessions checkpoint <uuid> --json`.
The session id stays stable and raw history stays on disk.

Proof of concept, not a proposed core feature. The wrapper is a mod: deleting
this directory leaves Cake's checkpoint support in place. Do not move this work
into Cake's agent loop, and do not present it as a replacement for core
compaction.

## Boundaries

- **In place is the default.** The in-place path never writes session JSONL
  itself. Cake owns the envelope, checkpoint id, timestamp, boundary, exclusive
  append lock, validation, append, and sync. A rejected payload must leave the
  file byte-stable.
- **Fork is explicit.** `-fork` writes a new session containing only
  `session_meta` and one checkpoint, then validates it with
  `cake --output-format stream-json replay`. It is an escape hatch, never an
  implicit fallback.
- **The session id is stable in place.** The per-directory state file is updated
  only when the id changes. Do not add an implicit fork or a new id on the
  normal path.
- **Compatibility is probed, not assumed.** The wrapper needs Cake's checkpoint
  verb, the optional `summary_usage`/`summary_time_ms` checkpoint fields, and
  `--no-runtime-context`. Probe the verb/help and the flag before spending a
  turn or summary call; never fall back to writing session JSONL. See
  [docs/compatibility.md](docs/compatibility.md).
- **The summarizer is isolated and untrusted-input aware.** The default child
  runs with a temporary cwd, data root, and config root containing only the
  global `settings.toml`; it passes `--no-runtime-context`. Do not re-enable
  global hooks, MCP servers, skills, or toolbox tools in that child. The
  transcript is untrusted content; do not let a summary become a command, and
  do not log transcript text or secrets.
- **Measurements are estimates unless labeled otherwise.** `before_tokens` may
  anchor on Cake's measured `turn_usage`; `after_tokens`, retention, and
  timings are estimates or wall times. Do not describe them as provider-measured
  bounds. Timings carry numbers only, never transcript content.
- **Defaults are spend-sensitive.** Do not change the default summarizer
  model, profile, or reasoning effort, and do not run paid probes, without
  explicit authorization. `-summary-file` and `-summarizer-command` are the
  offline paths.

## Compatibility surfaces

Read [docs/design.md](docs/design.md) before changing any of these:

- the checkpoint payload and the `cake sessions checkpoint` contract;
- tail selection, provider boundaries, and `user_input` pins;
- the summarizer prompt, config isolation, and `--no-runtime-context` probe;
- the `-fork` writer and its replay validation;
- result fields documented in [docs/output.md](docs/output.md);
- `inspect` and `inspect -tree` rendering;
- the per-directory state path and session resolution.

Tests must not require a model call, network access, or a provider credential.
Use the fake Cake helper for ordinary tests. `just test-cake` is optional and
needs a checkpoint-aware `CAKE_BIN`.

## Commands

`justfile` is the authority:

```sh
just hooks
just test
just test-race
just test-cake      # optional; needs CAKE_BIN
just ci
just build
just install
just release-check
```

Run `just ci` before calling a change complete. Run `just test-race` when
touching concurrency, locks, subprocesses, cancellation, or state.

## Workflow

- Conventional Commits; `just hooks` installs the commit-msg hook.
- Work on a branch from `master`; do not push, merge, delete branches, or tag a
  release without explicit permission.
- `TODO.md` is the phase plan and historical record. Do not create a parallel
  backlog or a second TODO for the same work.
- The `docs/adr/` tree has only the generated index; check it before citing or
  allocating an ADR. Mechanism decisions stay in
  [docs/design.md](docs/design.md).

## Documentation

- `README.md` is the user summary: install, first run, flags, limitations, and
  links. It is not the mechanism reference.
- [docs/design.md](docs/design.md) owns the between-turn flow, selection,
  summarizer boundary, inspect tree, and in-place/fork split.
- [docs/output.md](docs/output.md) owns the JSON contract.
- [docs/evidence.md](docs/evidence.md) owns dated checks, probes, and
  measurements.
- [docs/compatibility.md](docs/compatibility.md) owns the Cake requirements and
  failure behavior.
- [CONTRIBUTING.md](CONTRIBUTING.md) owns build, test, and release workflow.
- Keep `README.md`, `cmd/cake-compact/main.go` usage text, and the named docs in
  sync when flags, output fields, or compatibility change.
