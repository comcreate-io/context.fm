# context.fm — agent guide

Use `README.md` and `docs/PLAN.md` for product intent. The Go scaffold exists, but the sign-off checklist in `docs/BUILD_PLAN.md` section 9 is still open. Keep changes documentation-only until it passes.

## Stack (locked)

- Go 1.25. SQLite via pure-Go driver, single file `~/.local/share/context.fm/state.db`. Tokens in OS keyring, `0600` file fallback. TUI is Bubble Tea, setup + status only.
- Dev shell is Nix: flake `go` template + `.envrc` (`use flake`) + `direnv allow`. Never `nix-env`, global `pip`, or `npm -g`. System changes belong in `~/dotfiles/`, not here.

## Commands

- CI runs `go build ./...`, `go vet ./...` and `go test ./...` in Go 1.25.
- `go run ./cmd/worker --help` lists flags. Use `--once` for queue counts or `--explain` for ranking reasons. Both read the local queue. Set `CONTEXTFM_DATA_DIR` to an isolated fixture directory for tests.
- Review every implementation PR with `ocr review --from main --to <branch> --format json --output /tmp/opencode/ocr-<branch>.json`. See section 7 of `docs/BUILD_PLAN.md`. The CI review job is nonblocking and cannot establish that a review ran.

## Hard rules

- Hook fast path: `cmd/hook/` parses stdin, appends bounded event, exits 0. No network, no LLM, no blocking. p99 <200ms.
- Playback requires the tested controller, `CONTEXTFM_ENABLE_PLAYBACK=1`, a selected device and the explicit pilot toggle. Preserve playback on error or uncertainty. Yield immediately to manual pauses, selections and device changes.
- Secrets never in repo: no tokens, no listening history, no real transcripts, no PII fixtures. Synthetic `fixtures/` only. SQLite/config are `0600` and untracked.
- Memory stores derived context + track outcomes only. Raw prompts live in a short-TTL local spool, never in long-term tables.
- Don’t assume Spotify audio-features/analysis/recommendations. Verify live and record limits.

## Conventions

- Small PRs, descriptive branches: `feat/prompt-capture`, `fix/…`, `chore/…`, `docs/…`. Never `codex/`, `claude/`, `ai/`, `bot/` prefixes.
- Commits authored by repo `user.name`/`user.email`. No `Co-Authored-By`, no `Generated with…`, no assistant names in commits, branches, or PR titles/bodies.
- Each PR body: what was observed, what remains assumed, failure modes tested, `ocr` result.
- Go: handle every error, bound every queue/table/buffer, timeout every external call, dedup by event ID, single playback owner.

## Layout

`cmd/hook/ cmd/worker/ cmd/tui/ internal/context/ internal/spotify/ internal/policy/ internal/memory/ internal/observe/ internal/queue/ fixtures/ .codex/hooks.json`
