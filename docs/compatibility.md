# Cake compatibility

`cake-compact` is an external wrapper; it does not ship a Cake build. It needs
a Cake binary that provides all of:

- the `compaction` session record and the projection that reads it;
- `cake sessions checkpoint <uuid> --json`, including the optional
  `summary_usage` and `summary_time_ms` fields;
- the root `--no-runtime-context` flag.

Do not infer support from `cake --version`. A build can report the same version
and still lack one of these surfaces, so the wrapper probes the checkpoint verb
and its help text, and probes `cake --help` for `--no-runtime-context`.

## Missing support

If the checkpoint verb is unavailable, `run` and `compact` fail with
`cake sessions checkpoint is unavailable; upgrade cake`. `run` checks before
starting the turn when compaction could commit, so an unsupported binary cannot
spend a model call on a turn whose checkpoint must then fail. Pass `-no-compact`
to run only the turn, or `-dry-run` to plan without writing.

The default summarizer checks `--no-runtime-context` and fails with
`cake --no-runtime-context is unavailable; upgrade cake` when the flag is
missing. `run` performs the same check before the turn when it will use the
default summarizer. A fixed `-summary-file` or `-summarizer-command` does not
need the flag.

In-place compaction never falls back to writing session JSONL. The fork path
also writes the measurement fields, so it needs the same newer reader.

## Older Cake and checkpoints

A Cake build without checkpoint support cannot read a session that has received
one. The raw records are unchanged, but the checkpoint record is unknown to it.
Keep a checkpoint-aware binary for compacted sessions.

## Build and host

Go 1.25 or newer builds the wrapper. It runs on macOS or Linux. It takes a
shared `flock` on the source session to read it, and `-summarizer-command` uses
`sh`.

See [design.md](design.md) for the between-turn flow and
[output.md](output.md) for the result contract.
