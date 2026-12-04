# How cake-compact works

This document is the mechanism behind the user-facing summary in
[README.md](../README.md). It covers the between-turn loop, tail selection,
the summarizer boundary, the inspect tree, and the in-place/fork split.
Cake compatibility lives in [compatibility.md](compatibility.md); the JSON
contract lives in [output.md](output.md).

## Between-turn flow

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

## Removing it

Delete this directory. The wrapper is external, so Cake's checkpoint support
stays in place; raw history remains, and `-fork` outputs are ordinary files.
