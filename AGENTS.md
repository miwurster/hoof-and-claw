## Verification checks

A code change is done when `mise run gate` passes; after a push, when `gh run watch` ends green.

1. **While working**, the single check that covers what you just changed:
   - One crate's tests: `cargo nextest run -p <crate> --all-features`.
   - One SPA test: `pnpm --filter spa test <file>`.
   - One acceptance case: `pnpm --filter acceptance test --project api -g "<case title>"`, then again with `--project ui`.
   - Anything else: the part of the gate that covers it, `mise run gate:<part>`; `mise tasks` lists them.
2. **After changing a wire type** in `web` or `test-controls`: `mise run contract`, and commit what it regenerates in `contract/`.
3. **Before push**: `mise run gate`, the Green gate, which is all CI runs.
4. **After push**: `gh run watch`.

After cloning, and whenever `pnpm-lock.yaml` changes, run `pnpm install --frozen-lockfile`.

## Agent skills

### Issue tracker

GitHub issues in `miwurster/hoof-and-claw`, via `gh`.
To file, read, claim, label or close an issue, follow `docs/agents/issue-tracker.md`.

### Triage labels

The five default labels, each equal to its role name.
To apply or read one, follow `docs/agents/triage-labels.md`.

### Domain docs

Single-context: `GLOSSARY.md` and `docs/adr/` at the repo root.
Before naming a domain concept or changing what an ADR decides, follow `docs/agents/domain.md`.

### Running the app

To see a change work in the running game, or reproduce a bug as a Player hits it, follow `docs/agents/running-the-app.md`.
