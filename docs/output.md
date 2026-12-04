# Output and JSON

The JSON documents are the machine-readable surface. Existing fields keep
their names; new fields are optional. The mechanism is in
[design.md](design.md), and the test record is in [evidence.md](evidence.md).

## Compact JSON

`run`, `compact`, and `inspect` accept `-json`; `version` and `help` do not.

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

## Summary usage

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

## Stage timing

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
[`latency-deep-dive.md`](latency-deep-dive.md). In short: local work is 33–50
ms; the summary call is output-bound, so reasoning effort and summary length
dominate the wall time.

## Run JSON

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
[Cake compatibility](compatibility.md)), so there is no turn result to report.
