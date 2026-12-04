# Evidence

This is the dated verification record. Reproduce the offline checks with the
commands in [CONTRIBUTING.md](../CONTRIBUTING.md); `just test-cake` needs a
checkpoint-aware Cake binary. Offline tests do not call a model.

## Verification record

- `go test ./...`: session parsing/projection, checkpoint construction, bounded
  suffix selection (parallel calls, split calls, reasoning/call batches, and
  the single-request regression with a pinned request), dry-run, reduction
  guard, no-fit reasons, repeated compaction, fake-cake run orchestration,
  state updates, and the in-place contract: prior bytes preserved, stable
  session id, a second append selecting the newest checkpoint, rejected
  payloads and locked sessions leaving the file byte-stable, missing-verb
  detection with no fallback, the subprocess payload shape, summarizer
  cancellation, summarizer config isolation, and recognition of an append
  that completed before an interrupt.
- `cake-compact version` reads `runtime/debug.ReadBuildInfo` and prints the
  embedded `vcs.revision` and `vcs.time`, with `(modified)` for a dirty build;
  table tests cover present, modified, and absent metadata. No model call.
- Summary usage details are covered offline: nested provider
  `input_tokens_details.cached_tokens` and
  `output_tokens_details.reasoning_tokens` are flattened into `summary_usage`,
  flat documents read back, missing details count as zero, and
  `summary_visible_tokens` is clamped when reasoning exceeds output. The
  compact result JSON and the human summary line are both asserted. No model
  call.
- Summary usage persistence is covered offline: the checkpoint payload carries
  the fields when present, the in-place fake Cake append stores them in the
  compaction record, and the fork checkpoint builder writes them to its
  record. No model call.
- Summarizer runtime context is covered offline: a fake child proves the
  default invocation passes `--no-runtime-context`; a binary whose `--help`
  lacks the flag fails with the upgrade message before a second invocation and
  makes `run` fail before the turn; and the prompt no longer contains a
  runtime-boundary instruction. No model call is involved.
- `CAKE_BIN=/path/to/cake just test-cake`: the generated checkpoint is accepted
  by real Cake; replay shows the raw transcript plus exactly one checkpoint
  (two after a second append), the source session id is unchanged, a pinned
  request with a mid-exchange tail round-trips through the verb and projection,
  and real Cake rejects an invalid payload and a locked session without
  writing.
- Stage timing and total duration are covered by controlled-delay tests: a
  delayed summarizer and fake Cake subprocess prove the summary, preflight,
  commit, and fork verification fields, while no-op and failure paths do not
  invent stages. The reproducible local baseline is
  [`compaction-stage-baseline.md`](compaction-stage-baseline.md).
- Offline structural checks are not live quality evidence. The synthetic
  single-request live probe ran on 2026-10-27 and returned **PARTIAL**: the
  exact request and all constraints survived, but the summary carried the
  summarizer's own temporary working directory/environment and the probe
  repeated it. A containment fix removed the leak from the prompt; the source
  fix passes `--no-runtime-context`; no live re-probe was run. The
  real-regression full critical-fact probe was not run. Procedure and result:
  [`single-request-recall-probe.md`](single-request-recall-probe.md).
- Manual end-to-end check against a local mock provider: three `run` turns, a
  compaction after the second, and a third provider request containing the
  historical summary and the recent exchange but not the retired first prompt.
