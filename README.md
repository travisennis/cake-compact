# cake-compact

An external context-compaction wrapper for [cake](https://github.com/travisennis/cake).
This is a proof of concept, not a proposed core feature: it exercises the idea
that compaction can live outside Cake, as a mod that can be deleted without
touching the agent loop.

It compacts **between invocations**. Each `cake-compact run` is one ordinary
Cake turn; after the turn, the wrapper reads the context measurement Cake
already writes, summarizes the older part of the conversation, and appends one
`compaction` checkpoint to the existing session through
`cake sessions checkpoint <UUID> --json`. The session id does not change, raw
history stays in the file, and the next turn resumes the same session.

`-fork` keeps the older behavior as an explicit escape hatch: write a new
session file containing only `session_meta` and one checkpoint. It is never
used implicitly.

## Requirements

- A Cake build with the checkpoint record, the append verb, the optional
  `summary_usage`/`summary_time_ms` checkpoint fields, and the root
  `--no-runtime-context` flag. That means the M1 `compaction` record (Cake
  commit `2d9e4c0`, PR #747), `cake sessions checkpoint` (task 127),
  `--no-runtime-context` (Cake commit `0dc7c17`, PR #761), and the measurement
  fields added in Cake `a16fbde` (PR #762). `cake --version` reports `0.1.0`
  for all of them, so the wrapper probes the verb and its help text itself.
- Go 1.25 or newer to build.
- macOS or Linux. The wrapper takes a shared `flock` on the source session to
  read it and uses `sh` for `-summarizer-command`.

If the binary cannot answer `cake sessions checkpoint --help`, or its help
does not advertise `summary_usage` and `summary_time_ms`, compaction fails with
`cake sessions checkpoint is unavailable; upgrade cake`. `run` checks this
before starting the turn for both in-place and fork commits, so an unsupported
binary cannot spend a model call on a turn whose compaction must then fail;
pass `-no-compact` (turn only) or `-dry-run` to use an older build. In-place
mode never falls back to writing session JSONL. `-fork` writes the same
measurement fields, so it also needs the newer Cake reader.

If `cake --help` does not list `--no-runtime-context`, the default summarizer
fails with `cake --no-runtime-context is unavailable; upgrade cake`. `run`
performs the same check before starting the turn when it will use the default
summarizer, so an unsupported binary cannot spend a model call on a turn whose
summary must then fail. A fixed `-summary-file` or `-summarizer-command` does
not need the flag.

A Cake build without checkpoint support cannot read a session that has received
one. The raw records are unchanged, but the checkpoint record is unknown to it;
keep a checkpoint-aware binary for compacted sessions.

## How it works

1. `run` resumes the session saved for the current directory, or starts one,
   and executes one Cake turn with `--output-format json`.
2. It reads the newest complete main-agent `turn_usage` record from the
   session. `context_window` comes from the model config (or `-window`), and
   `-threshold-percent` (default 80) turns it into a trigger.
   `-threshold-tokens` overrides the percentage.
3. It builds the **effective conversation**: the raw conversation, or the
   latest checkpoint's summary plus retained tail plus later records when one
   exists.
4. It selects a suffix of at least `-keep-tokens` (default 20,000 or a quarter
   of the window), then moves its start back to a complete provider boundary: a
   suffix that would split a call/output pair, or begin inside a
   reasoning/call batch, moves back until the batch is whole. The real user
   message that owns the tail (the nearest one at or before the boundary) is
   copied into the retained tail with a `user_input` pin, so the request stays
   exact while older work in the same request is summarized. The synthetic
   historical summary is never treated as an anchor. If the rendered prefix
   transcript would exceed the 800,000-character cap, the keep target is raised
   to the smallest larger value whose prefix fits and the tail is re-selected at
   a complete boundary before any model call.
5. It estimates the retired and retained sizes. `before_tokens` anchors on the
   newest complete `turn_usage.input_tokens` when that measurement is newer than
   the latest checkpoint (`basis: measured_usage`); when a checkpoint is newer,
   it uses the checkpoint's persisted `after_tokens` plus the records added
   since. With neither, it falls back to a content estimate
   (`basis: content_class`). `after_tokens` is the retained-tail estimate plus
   the summary estimate. Nothing is appended when `after_tokens >=
   before_tokens`, and a 0/0 estimate is never sent.
6. It summarizes the retired prefix. The default summarizer is a Cake
   invocation with `--no-session --no-tools --no-skills --no-runtime-context`,
   run in a temporary directory with a temporary data root and a temporary
   Cake config root containing only a copy of the global `settings.toml`; its
   provider usage and wall time are reported in the result document for cost
   measurement. `--no-runtime-context` omits the process-environment Developer
   message, so the summary cannot present the summarizer's own cwd, date, or
   host as session content. `-summary-file` and `-summarizer-command` replace
   the model call and report no usage.
7. **In place (default):** it pipes one JSON payload to
   `cake sessions checkpoint <UUID> --json` on stdin. Cake owns the envelope,
   checkpoint id, session id, timestamp, boundary, exclusive append lock,
   validation, append, and sync. Prior bytes are never rewritten; a rejected
   payload leaves the file byte-stable. The wrapper parses the returned
   diagnostic document for `session_id`, `checkpoint_id`, `boundary`,
   `before_tokens`, `after_tokens`, `retained_count`, `session_file`, and
   `basis`. The payload also carries the summarizer's `summary_usage` and
   `summary_time_ms` when available, so Cake persists them in the checkpoint
   record.
8. **Fork (`-fork`):** it writes a new session file containing `session_meta`
   and exactly one `compaction` record, then runs
   `cake --output-format stream-json replay <new>` to validate it. A failed
   validation removes the new file. The state file moves to the new id.

The in-place path never writes session JSONL itself; it relies on Cake's
checkpoint verb. The fork path writes a new minimal session file and is reached
only through `-fork`.

### Selection and budget

Selection works on the effective conversation, so a session that already has a
checkpoint starts from its summary plus retained tail rather than the raw
prefix it replaced.

- Walk backward from the newest item until the estimate reaches
  `-keep-tokens`. That is the initial budget boundary.
- Render the retired prefix. If it exceeds the 800,000-character cap, raise the
  target to the smallest larger value whose prefix fits, then re-select at a
  complete boundary. This happens before the summary call and never truncates
  transcript content.
- Move the boundary back until the suffix is a complete provider history: no
  call without its output, no output without its call, and a message or
  reasoning item may not interrupt an open call. If the boundary lands on a
  call or inside a reasoning run, include the rest of that batch.
- Find the nearest real user message at or before the boundary. It is copied
  into the retained tail verbatim with `pin.kind = user_input`; everything
  between that request and the tail is summarized. One-request sessions can
  therefore retire most of a long completed invocation without losing the
  instruction that started it.
- A synthetic historical summary is not a user message and never becomes an
  anchor or a pin. If no real request remains at or before the boundary, the
  tail starts at the first complete batch and the old summary is folded into
  the new one.
- The retained tail is estimated, then the summary is added. A plan is refused
  when no complete boundary exists, nothing precedes the tail, the retained
  tail alone does not reduce the context, the summary does not reduce it, or no
  nonempty summary transcript fits the character cap even after raising the
  keep target. The result document names the reason and the source session is
  left unchanged.

`-keep-tokens` is the starting target, not a cap. A single indivisible tool
result or the pinned request can push the retained estimate above it, and the
wrapper raises the target when the rendered prefix would exceed the transcript
cap. `keep_target` reports the effective target. `after_tokens` is also an
estimate (4 characters per token, a 25% safety margin, and 1,000 tokens per
inline image), and the 80k quality target used in qualification is a policy
choice, not the model window maximum. Do not treat either number as a
provider-measured bound.

### Summarizer runtime context

Cake appends a separate Developer message containing the child process's
working directory, date, platform, architecture, shell, and terminal. That
happens in `build_initial_prompt_messages_with_enabled_tools` in Cake's
`src/prompts/mod.rs`; `--system-prompt` replaces only the system message, so
the default invocation would otherwise see its own runtime as session content.

The default summarizer passes `--no-runtime-context`, which omits that Developer
message at the source. It probes `cake --help` for the flag and fails with
`cake --no-runtime-context is unavailable; upgrade cake` when the binary lacks
it. The prompt no longer asks the model to ignore a runtime message, and no
post-summary scrub is needed. `summary_instruction_version` is 3. The check uses
no model call and does not change the default model or profile.

`inspect -json` reports `anchor_item` and `pinned_request`, so the request that
would be preserved (or the absence of one) is visible before a compaction.

### Inspect tree

`inspect -tree` is a read-only view of the same plan, with no model call. It
prints every raw record first, then the effective provider context split into
the retirement boundary:

```text
RAW FILE
  8 records: 5 conversation, 3 metadata, 0 checkpoints
  line  1  session_meta         session aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa
  line  2  task_start           task bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb
  line  3  message              USER first request
  line  4  reasoning            think about it
  line  5  message              ASSISTANT first answer
  line  6  message              USER second request
  line  7  message              ASSISTANT second answer
  line  8  turn_usage           input 90000 tokens, window 100000

EFFECTIVE CONTEXT (what the next model call sees)
  no checkpoint; raw conversation only

  --- RETIRED PREFIX (becomes the summary transcript) ---
   0  USER               first request                                                   4 tok  retire
   1  reasoning          think about it                                                  4 tok  retire
   2  ASSISTANT          first answer                                                    3 tok  retire
      3 items, 12 estimated tokens

  --- RETAINED TAIL (copied into the checkpoint) ---
   3  USER               second request                                                  4 tok  PIN user_input
   4  ASSISTANT          second answer                                                   4 tok  keep
      2 items, 8 estimated tokens

  3 retired + 1 summary -> new prefix
  2 retained records stay in the checkpoint

  estimated input: 90000 tokens (measured_usage)
  window: 100000 tokens; threshold: 80000 tokens; keep target: 1 token
  would compact: yes
```

The first table shows the raw file, including metadata records that are not
provider-visible. `line` is the record's 1-based line number. The second table
shows the projected context: without a checkpoint, the raw conversation; with
one, the synthetic historical summary, the checkpoint's retained tail, and any
records appended after it. The `#` column is the item's index in that projected
list, so the pinned request keeps the index it had before the split.

`retire` items become the summary transcript. `keep` items are copied into the
checkpoint. `PIN user_input` marks a retained record that carries a
`user_input` pin: the owning request copied from before the boundary, or a pin
preserved from an earlier checkpoint. That request stays exact even when the
older work inside it is summarized. Token counts use the planner's
content-class estimate (4 characters per token, 25% safety margin, 1,000 tokens
per image); they are the same numbers `inspect` reports, not provider
measurements. Reasoning counts both provider fields, `summary` and `content`,
plus any encrypted payload.

`-tree` and `-json` are mutually exclusive. The raw listing can be long on a
real session; pipe it to `less` when you only need the effective-context half.

### In place vs fork

| | In place (default) | `-fork` |
| --- | --- | --- |
| Session id | unchanged | new |
| Source file | one record appended | untouched |
| Raw history on disk | preserved in the same file | only in the source file |
| `cake replay` | raw transcript plus checkpoint(s) | metadata plus one checkpoint |
| Resume | same session id | new session id |
| State file | unchanged | moves to the new id |
| Validation | Cake's append validation | wrapper runs `cake replay` |

Raw history is preserved on disk but is not sent to the provider: resume and
fork project the newest checkpoint as the historical summary plus retained
tail, exactly as Cake's projector does. `cake replay` still shows the raw
transcript because it re-emits stored records verbatim.

## Install

Prebuilt binaries are published on the
[releases page](https://github.com/travisennis/cake-compact/releases). Each
`v*` release ships macOS and Linux archives for `amd64` and `arm64`, plus
`checksums.txt`.

```bash
version=v0.1.0
os=$(uname -s | tr '[:upper:]' '[:lower:]')
arch=$(uname -m)
[ "$arch" = x86_64 ] && arch=amd64
[ "$arch" = aarch64 ] && arch=arm64
base="https://github.com/travisennis/cake-compact/releases/download/$version"
archive="cake-compact_${version#v}_${os}_${arch}.tar.gz"
curl -fsSLO "$base/$archive"
curl -fsSLO "$base/checksums.txt"
grep -F "  $archive" checksums.txt | shasum -a 256 -c -   # macOS
# Linux: grep -F "  $archive" checksums.txt | sha256sum -c -
mkdir -p "$HOME/.local/bin"
tar -xzf "$archive"
install -m 755 cake-compact "$HOME/.local/bin/cake-compact"
```

With Go:

```bash
go install github.com/travisennis/cake-compact/cmd/cake-compact@v0.1.0
```

`cake-compact` still needs a Cake build with the checkpoint verb and
`--no-runtime-context`; the version flag reports the release tag and the
embedded revision.

## Build

```sh
just hooks          # install the commit-msg hook (Conventional Commits)
just build          # bin/cake-compact
just install        # go install ./cmd/cake-compact
just test
just test-race
just test-cake      # real-binary tests; needs CAKE_BIN
```

After installing, `cake-compact version` prints the version line plus the
embedded `vcs.revision` and `vcs.time` from the Git checkout. Compare the
revision with `git rev-parse HEAD` to confirm the active binary; a build with
local modifications is marked `(modified)`.

`test-cake` defaults `CAKE_BIN` to `../cake/target/debug/cake`. Point it at any
Cake build with the checkpoint verb:

```sh
CAKE_BIN=/path/to/cake just test-cake
```

## Use

```sh
# Confirm the installed build revision and commit time.
cake-compact version

# First turn in this directory.
cake-compact run "read the retry code and explain the policy"

# Later turns resume the saved session automatically and compact in place.
cake-compact run "now change the timeout to 60 seconds"

# See the measurement and the planned retirement boundary.
cake-compact inspect <session-uuid>

# See every raw record and the projected prefix/retained split.
cake-compact inspect -tree <session-uuid>

# Compact now, without running a turn.
cake-compact compact <session-uuid>

# Show what a compaction would do without calling a model or writing.
cake-compact compact -dry-run <session-uuid>

# Use a fixed summary, or a custom summarizer command.
cake-compact compact -summary-file notes.txt <session-uuid>
cake-compact compact -summarizer-command './summarize.sh' <session-uuid>

# Try a different model, profile, or reasoning effort for the summary.
cake-compact compact -summarizer-model deepseek-flash-max -summarizer-reasoning-effort low <session-uuid>

# Escape hatch: write a new minimal session instead of appending in place.
cake-compact compact -fork -summary-file notes.txt <session-uuid>
```

The session argument is a UUID resolved under the Cake sessions directory or a
path to a `.jsonl` file. In-place compaction requires the file to be the one
Cake resolves for that UUID; a copy elsewhere fails with a message that names
`-fork`.

## Output JSON

Every command accepts `-json`.

`compact -json` prints the compaction document directly. On success it is:

```json
{
  "compacted": true,
  "reason": "forced",
  "source_session_id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
  "session_id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
  "session_file": "/Users/me/.local/share/cake/sessions/aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa.jsonl",
  "in_place": true,
  "checkpoint_id": "892d5ccb-2b82-4579-b4a9-598059125935",
  "boundary": 7,
  "trigger": "manual",
  "basis": "measured_usage",
  "before_tokens": 90000,
  "after_tokens": 42,
  "window": 100000,
  "keep_target": 10,
  "prefix_items": 5,
  "retained_items": 2,
  "retained_count": 2,
  "summary_chars": 77,
  "summary_usage": {
    "input_tokens": 1200,
    "cached_tokens": 900,
    "output_tokens": 300,
    "reasoning_tokens": 180,
    "summary_visible_tokens": 120,
    "total_tokens": 1500
  },
  "summary_time_ms": 8420,
  "timings": {
    "total_ms": 8560,
    "load_ms": 12,
    "plan_ms": 1,
    "preflight_ms": 5,
    "summary_ms": 8420,
    "commit_ms": 122
  }
}
```

| Field | Meaning |
| --- | --- |
| `compacted` | Whether a checkpoint was committed. |
| `reason` | Why it compacted or why it did not. |
| `source_session_id` | The session that was read. Always present. |
| `session_id` | The session to resume. In place this equals the source id. Absent when nothing was committed. |
| `session_file` | Absolute path of the session file. Absent when nothing was committed. |
| `in_place` | `true` for an append, `false` for `-fork`. |
| `checkpoint_id` | Cake's id for the appended checkpoint (or the fork's record). |
| `boundary` | Provider-visible conversation-item count at the append position. |
| `trigger` | `manual`, `threshold`, or `overflow`. |
| `basis` | `measured_usage` or `content_class`, as reported by Cake. |
| `before_tokens` / `after_tokens` | The estimates Cake persisted. |
| `window` | The context window used for the threshold, when known. |
| `keep_target` | The retained-tail token target. |
| `prefix_items` / `retained_items` | Planned item counts on each side of the boundary. |
| `retained_count` | Retained records Cake persisted (same as `retained_items` on success). |
| `summary_chars` / `transcript_chars` | Sizes used for the summary call. |
| `summary_usage` | The summarizer's provider-reported tokens, including cached input, hidden reasoning, and visible output. Also persisted in the checkpoint record. Absent when the summarizer is a file or command, or the provider reported none. |
| `summary_time_ms` | Wall time of the summary stage, including a summary-file read or command/model call. Also persisted in the checkpoint record. Present when nonzero; kept for compatibility. |
| `timings` | Stage wall times in whole milliseconds. See [Stage timing](#stage-timing). |

On a non-compaction result, `compacted` is `false` and `reason` says why;
`session_id`, `session_file`, `checkpoint_id`, and `boundary` are absent. Use
`source_session_id` as the session to resume.

### Summary usage

When the default Cake summarizer reports usage, `summary_usage` flattens the
provider's detail objects:

- `cached_tokens` is the portion of `input_tokens` served from the provider
  cache. It is a subset of the input, not an additional charge.
- `reasoning_tokens` is the portion of `output_tokens` spent on hidden
  reasoning. It is a subset of the output, not a separate response.
- `summary_visible_tokens` is `output_tokens - reasoning_tokens`, clamped to
  zero. This is the token budget left for the summary text.

Missing detail fields count as zero. The whole `summary_usage` object is absent
when a file or command summarizer produced the summary, or when the provider
reported no usage. When present, the same object and `summary_time_ms` are
copied into the `compaction` checkpoint record, so the measurement persists
without saving the `-json` result.

### Stage timing

`compact -json` and `inspect -json` include a `timings` object. It carries only
durations; it never includes transcript text, file contents, prompts, or
secrets. `-verbose` prints the same numbers to stderr as a diagnostic.

| Field | Stage |
| --- | --- |
| `total_ms` | Wall time from after mode/config validation through result assembly. Always present. Excludes process startup, flag parsing, and the `run` Cake turn; includes gaps not assigned to a stage. |
| `load_ms` | Open, shared-lock, and parse the session file. |
| `plan_ms` | Project the effective conversation, read the measurement, apply the threshold, select the tail, and build the pinned request. |
| `preflight_ms` | In-place only: probe `cake sessions checkpoint --help` before spending a summary call. The `run` turn's earlier preflight is outside this measurement. |
| `summary_ms` | Build the transcript and run the summary stage: fixed file, command, or Cake model call. Equals `summary_time_ms` when both are present. |
| `commit_ms` | In place: build the payload and run `cake sessions checkpoint` (Cake's validation, lock, append, and sync). Fork: build and write the new session file. |
| `verify_ms` | Fork only: `cake replay` validation. |

A stage that did not run is omitted; a stage that ran can be `0` on a fast
machine. `total_ms` can exceed the sum of the stages because of unmeasured gaps
such as result assembly. `inspect` reports only `total_ms`, `load_ms`, and
`plan_ms`. A failure returns an error instead of a result document, so failed
attempts have no timing object.

The measured latency budget, the hidden-reasoning share, and the improvement
options are analyzed in
[`docs/latency-deep-dive.md`](docs/latency-deep-dive.md). In short: local work
is 33–50 ms; the summary call is output-bound, so reasoning effort and summary
length dominate the wall time.

`run -json` prints:

```json
{
  "session_id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
  "next_session_id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
  "result": "the model's final answer",
  "compaction": { "...": "the document above" },
  "compaction_error": "only present when compaction failed"
}
```

In place, `next_session_id` is the same id as `session_id`, so a consumer that
keeps `--resume` unchanged can keep using `session_id` and ignore
`next_session_id` entirely. With `-fork`, `next_session_id` is the new session
and must be used for the following turn. `compaction` is absent when the turn
was below threshold or compaction was skipped. A summary or append failure
after the turn still reports the turn result, sets `compaction_error`, and
exits `1`. A missing verb is caught before the turn instead (see
[Requirements](#requirements)), so there is no turn result to report.

## State and paths

- Cake data root: `-data-dir`, then `CAKE_DATA_DIR`, then
  `~/.local/share/cake`. Sessions live in `<data-root>/sessions`.
- Wrapper state: `~/.local/state/cake-compact/<hash-of-cwd>.json`, using
  `XDG_STATE_HOME` when set. `-state` overrides it; `-no-state` disables it.
- `run` passes `CAKE_DATA_DIR` to the Cake child, so the wrapper and Cake agree
  on the session directory.
- The state file remembers one session per working directory. It is updated
  only when the session id changes, so an in-place compaction leaves it alone.
  A missing session starts a new one with a warning.

## Flags

Run `cake-compact help` for the full list. The important ones:

| Flag | Meaning |
| --- | --- |
| `-fork` | Write a new minimal session instead of appending in place. |
| `-threshold-percent` | Trigger at this percent of the context window (default 80). |
| `-threshold-tokens` | Explicit trigger instead of a percentage. |
| `-window` | Override the window read from the session. |
| `-keep-tokens` | Starting retained-tail target (default 20,000 or window/4). It is raised automatically when the summary transcript would exceed 800,000 characters. |
| `-min-reduction-percent` | Minimum estimated reduction (default 10). |
| `-force` | Ignore the trigger and minimum reduction. |
| `-summary-file` | Use a fixed summary. |
| `-summarizer-command` | Shell command: transcript on stdin, summary on stdout. |
| `-summarizer-model` / `-summarizer-profile` | Model/profile for the default Cake summarizer. |
| `-summarizer-reasoning-effort` | Reasoning effort for the default Cake summarizer (for example `low` or `none`). |
| `-instructions` | Extra focus for the summary prompt. |
| `-dry-run` | Plan without a model call or write. Never calls the verb. |
| `-no-verify` | Skip the final `cake replay` validation (fork only). |
| `-cwd` | Directory for the Cake turn (`run`). |
| `-resume` | Resume a specific session instead of the state file (`run`). |
| `-no-compact` | Run the turn without considering compaction (`run`). |
| `-force-compact` | Compact after the turn regardless of the trigger (`run`). |

## Cancellation

`compact` and the post-turn compaction in `run` trap `SIGINT`/`SIGTERM` and
cancel the summarizer and the checkpoint subprocess. Temp files are removed.
A checkpoint that Cake fully appended before an interrupt is a valid record and
is reported as success; otherwise the source file is left byte-stable.

## What this prototype does not do

- No compaction inside a single invocation. A long tool loop that fills the
  window in one `cake` process cannot be compacted by an external wrapper,
  because Cake holds the session lock and only restores/projects at invocation
  start. That is what core M3/M4 would add.
- Exact pins are limited to the owning user request: it is retained verbatim
  with `pin.kind = user_input`. Observed skill instruction reads and unconsumed
  images are not detected or pinned, and a synthetic historical summary is
  never pinned. The verb preserves pin and provenance metadata when the caller
  supplies it; this caller supplies only the request pin.
- Token counts are estimates: 4 characters per token, plus a 25% safety margin,
  plus 1,000 tokens per inline image. `before_tokens` anchors on the
  provider's last reported input when that measurement is newer than the latest
  checkpoint; otherwise it is derived from the checkpoint or a content
  estimate. `after_tokens` is an estimate. `-keep-tokens` is a target: the
  pinned request and any indivisible item stay whole, so the retained estimate
  can exceed it. Cake enforces only that the append reduces the estimate.
- The summary is one model call over the retired prefix. There is no batching,
  no bounded multi-request summarization, and no full real-model quality
  qualification. A1 is a three-session latency/fidelity check, not the
  qualification gate. The wrapper raises `-keep-tokens` to fit the
  800,000-character transcript cap; if even retaining the whole session leaves
  no nonempty prefix, it refuses compaction before the model call rather than
  truncating content.
- The transcript includes reasoning only when the provider supplied a `summary`
  array. Content-only reasoning records (`reasoning_text` without a summary)
  render zero reasoning characters; summary-backed records render their
  summary. No test pins that choice. See
  [docs/latency-deep-dive.md](docs/latency-deep-dive.md#content-shaped-reasoning-is-currently-dropped).
- The summarizer is an LLM reading untrusted transcript content. Prompt
  injection, factual fidelity, and summary quality are not fully evaluated;
  A1 covered three Phase 5 sessions and the synthetic injection fixture, not
  the full qualification corpus. This is exactly the gap Cake's separate
  qualification milestone exists to close.
- Cake's task accounting does not include the summarizer's usage;
  `summary_usage` reports it separately. A1 showed that
  `-summarizer-reasoning-effort low` cuts hidden reasoning but not visible
  summary length; use it while experimenting, but do not treat it as a latency
  fix.
- The default summarizer uses a temporary Cake config root containing only a
  copy of the global `settings.toml`, and runs in a temporary project
  directory. Project and global hooks, MCP servers, skills, and toolbox tools
  do not load. The legacy `~/.cake/AGENTS.md` is outside the XDG root and is
  still read if present. Pass `-summarizer-model`, `-summarizer-profile`, or
  `-summarizer-reasoning-effort` to choose the model and reasoning settings.
- The fork escape hatch writes a new session containing only metadata and the
  checkpoint; the source remains the raw audit record. It is mainly useful for
  exporting or handing off a compacted view.

## Verified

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
  [`docs/compaction-stage-baseline.md`](docs/compaction-stage-baseline.md).
- Offline structural checks are not live quality evidence. The synthetic
  single-request live probe ran on 2026-10-27 as task 003 and returned
  **PARTIAL**: the exact request and all constraints survived, but the summary
  carried the summarizer's own temporary working directory/environment and the
  probe repeated it. Task 004 contained that leak; task 005 removes the
  containment by passing `--no-runtime-context`; no live re-probe was run. The
  real-regression full critical-fact probe was not run. Procedure and result:
  [`docs/single-request-recall-probe.md`](docs/single-request-recall-probe.md).
- Manual end-to-end check against a local mock provider: three `run` turns, a
  compaction after the second, and a third provider request containing the
  historical summary and the recent exchange but not the retired first prompt.

## Removing it

Delete this directory. The wrapper is external, so removing it leaves Cake's
checkpoint support in place. Sessions that received a checkpoint keep their raw
history and the appended record; checkpoints with measurement fields need a
Cake binary that knows them to resume. Sessions compacted with `-fork` can be
deleted as ordinary session files, and the source sessions remain untouched.

## License

MIT. See [LICENSE](LICENSE).
