# cake-compact

An external, between-turn context-compaction wrapper for
[cake](https://github.com/travisennis/cake). Each `run` is one ordinary Cake
turn; after it, the wrapper summarizes older context when the session crosses a
threshold and appends one checkpoint through
`cake sessions checkpoint <uuid> --json`. The session id stays stable, raw
history remains on disk, and deleting the wrapper leaves Cake unchanged.

> **Status:** Proof of concept. This is an external mod, not a proposed core
> feature. It needs a checkpoint-aware Cake; see
> [compatibility](docs/compatibility.md).

```sh
brew install travisennis/tap/cake-compact
cake-compact run "read the retry code and explain the policy"
```

- Runs one normal Cake turn, then compacts without changing the session id.
- `inspect` shows the measurement and planned boundary; `-dry-run` makes no
  model call and writes nothing.
- `-fork` is the explicit escape hatch: a new minimal session, source untouched.
- No in-turn compaction: one long tool loop can still fill the window.
- An unsupported Cake is refused before a turn or summary call is spent.

## Install

Homebrew is the normal path:

```sh
brew install travisennis/tap/cake-compact
```

Direct install, latest release, checksum-verified:

```sh
curl -fsSL https://raw.githubusercontent.com/travisennis/homebrew-tap/master/install.sh |
  sh -s -- cake-compact
```

From source with Go 1.25 or newer:

```sh
go install github.com/travisennis/cake-compact/cmd/cake-compact@latest
```

For a pinned release or the manual download/checksum/extract procedure, see the
[shared verification guide](https://github.com/travisennis/homebrew-tap/blob/master/docs/verify.md).
A released binary's `cake-compact version` prints the release tag plus the
embedded revision and commit time.

## Limitations

What this prototype does not do:

- **No in-turn compaction.** A long tool loop that fills the window in one Cake
  process cannot be compacted; the wrapper runs only between invocations.
- **Pins cover the owning request only.** Observed skill reads and unconsumed
  images are not detected or pinned, and a synthetic historical summary is
  never pinned.
- **Token counts are estimates.** The planner uses 4 characters per token, a
  25% safety margin, and 1,000 tokens per image. `-keep-tokens` is a target,
  not a cap; Cake enforces only that the append reduces the estimate.
- **One summary call, no qualification corpus.** There is no batching or full
  real-model quality gate. The transcript is capped at 800,000 characters; the
  wrapper refuses rather than truncates. The live check covered three sessions,
  not the qualification corpus.
- **Content-only reasoning is dropped.** Only reasoning with a provider
  `summary` array renders; `reasoning_text`-only records contribute zero
  reasoning characters. See
  [docs/latency-deep-dive.md](docs/latency-deep-dive.md#content-shaped-reasoning-is-currently-dropped).
- **The summarizer is an LLM reading untrusted text.** Prompt injection,
  factual fidelity, and summary quality are not fully evaluated.
- **Summarizer accounting and isolation are limited.** Cake's task accounting
  does not include the summary call; `summary_usage` reports it separately. The
  child gets a temporary cwd, data root, and config root containing only
  `settings.toml`, so hooks, MCP servers, skills, and toolbox tools do not load;
  the legacy `~/.cake/AGENTS.md` is still read.
- **`-fork` writes a new session.** It contains only metadata and one
  checkpoint; the source remains the raw audit record. Use it for export or
  handoff, not as the normal path.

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

# Escape hatch: write a new minimal session instead of appending in place.
cake-compact compact -fork -summary-file notes.txt <session-uuid>
```

The session argument is a UUID resolved under the Cake sessions directory or a
path to a `.jsonl` file. In-place compaction requires the file to be the one
Cake resolves for that UUID; a copy elsewhere fails with a message that names
`-fork`.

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

## Cancellation

`compact` and the post-turn compaction in `run` trap `SIGINT`/`SIGTERM` and
cancel the summarizer and the checkpoint subprocess. Temp files are removed.
A checkpoint that Cake fully appended before an interrupt is a valid record and
is reported as success; otherwise the source file is left byte-stable.

## Inspect

`inspect` is read-only and makes no model call. `-tree` adds the raw records
and the effective-context split; this excerpt shows the boundary:

```text
EFFECTIVE CONTEXT (what the next model call sees)
  no checkpoint; raw conversation only

  --- RETIRED PREFIX (becomes the summary transcript) ---
   0  USER       first request      4 tok  retire
   1  reasoning  think about it     4 tok  retire
   2  ASSISTANT  first answer       3 tok  retire

  --- RETAINED TAIL (copied into the checkpoint) ---
   3  USER       second request     4 tok  PIN user_input
   4  ASSISTANT  second answer      4 tok  keep
  would compact: yes
```

The `#` column is the item's index in the projected context. `retire` items
become the summary transcript; `keep` items are copied into the checkpoint;
`PIN user_input` marks the owning request that stays verbatim. Token counts are
the planner's estimates, not provider measurements.

Offline tests, the real-Cake round trip, and the dated probes are recorded in
[docs/evidence.md](docs/evidence.md).

## Docs

| Need | Authority |
| --- | --- |
| Install and verify a release | [shared verification guide](https://github.com/travisennis/homebrew-tap/blob/master/docs/verify.md) |
| Cake compatibility and failure behavior | [docs/compatibility.md](docs/compatibility.md) |
| Planning, selection, summarizer, in-place vs fork | [docs/design.md](docs/design.md) |
| JSON fields, examples, stage timings | [docs/output.md](docs/output.md) |
| Test and probe evidence | [docs/evidence.md](docs/evidence.md) |
| Build, test, and release workflow | [CONTRIBUTING.md](CONTRIBUTING.md) |
| Phase plan and known gaps | [TODO.md](TODO.md) |

## License

MIT. See [LICENSE](LICENSE).
