# Contributing

Agent operating rules are in [AGENTS.md](AGENTS.md). This document owns the
build, test, and release workflow.

## Requirements

- Go 1.25 or newer.
- `git`, `just`, and a POSIX shell.
- Optional: a checkpoint-aware Cake binary for `just test-cake`. The default is
  the sibling build at `../cake/target/debug/cake`.
- macOS or Linux. The wrapper uses `flock` and `sh`.

## Setup

```sh
just hooks   # install the Conventional Commit commit-msg hook
```

`just hooks` points this clone at `.githooks`. Run it once per clone.

## Command catalog

`justfile` is the authority; run `just --list` for the current recipes.

```sh
just build          # bin/cake-compact
just install        # go install ./cmd/cake-compact
just test           # go test ./...
just test-race      # go test -race ./...
just test-cake      # real-binary tests; needs CAKE_BIN
just fmt            # gofmt -w .
just fmt-check      # fail if gofmt would change a file
just vet            # go vet ./...
just release-check  # goreleaser check and a snapshot build
just ci             # fmt-check, vet, test, build
```

`just test-cake` defaults `CAKE_BIN` to an absolute sibling path because Go
tests run in their package directory. Override it with any checkpoint-aware
Cake build:

```sh
CAKE_BIN=/path/to/cake just test-cake
```

Ordinary tests must not call a model, a provider, or the network. Use the fake
Cake helper. `test-cake` exercises the real checkpoint verb and replay, but does
not call a model.

## Verification

Run before calling a change complete:

```sh
just ci
```

`just ci` is `fmt-check`, `vet`, `test`, and `build`. For changes to locks,
subprocesses, cancellation, state, or concurrency, also run:

```sh
just test-race
```

For release changes, run:

```sh
just release-check
```

`release-check` runs `goreleaser check` and a clean snapshot build without
publishing. The release workflow also runs `just ci` before publishing.

Tests must be deterministic and offline. If a test needs a Cake binary, gate it
behind `CAKE_BIN` and skip with a clear message when it is absent.

## Code conventions

- Standard Go formatting; `just fmt-check` is part of `just ci`.
- Keep package boundaries: `cmd/cake-compact` is the CLI, `internal/compact`
  owns planning and compaction, `internal/cakecli` owns Cake subprocesses,
  `internal/session` owns the JSONL projection, `internal/state` owns the
  per-directory state file, and `internal/tree` owns the inspect renderer.
- Do not add a dependency for a small standard-library job.
- Preserve compatibility surfaces listed in [AGENTS.md](AGENTS.md). Update
  [docs/design.md](docs/design.md), [docs/output.md](docs/output.md), and the
  usage text in `cmd/cake-compact/main.go` when a flag, result field, or
  mechanism changes.
- Timings and diagnostics never include transcript text, file contents,
  prompts, or secrets.

## Commits and branches

- Create a branch from `master`; keep `master` clean and releasable.
- Use Conventional Commit subjects. The hook checks the subject; examples:
  `docs: move mechanism to docs/design.md`, `fix: keep the source byte-stable`.
- Keep commits focused. Run `just ci` before committing.
- Do not push, merge, delete a branch, or create a tag without explicit
  permission.

## Release

Releases are cut by pushing a `v*` tag. The `Release` workflow runs `just ci`,
then `goreleaser release --clean`, and publishes the archives plus
`checksums.txt`.

Before tagging:

1. Run `just ci` and `just release-check`.
2. Build locally with `just build`; `cake-compact version` shows the embedded
   revision and commit time. The release build injects the tag via ldflags;
   verify the tag on the published binary.
3. Confirm the formula in the separate
   [homebrew-tap](https://github.com/travisennis/homebrew-tap) will point at the
   new archives; bump it after the release, not in the same tag.

After tagging, verify the published assets, checksums, and one downloaded
binary's `cake-compact --version` output. A green workflow is not proof that
the release is usable.

## Documentation

- `README.md` is the user summary and first-run path.
- [docs/design.md](docs/design.md) owns mechanism, selection, and the
  in-place/fork split.
- [docs/output.md](docs/output.md) owns the JSON contract.
- [docs/evidence.md](docs/evidence.md) owns dated verification and probes.
- [docs/compatibility.md](docs/compatibility.md) owns Cake requirements.
- `TODO.md` is the phase plan and historical record; do not add a second
  backlog.
