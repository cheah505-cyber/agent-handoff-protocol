# Changelog

## Unreleased

- `GIT_STATE` no longer fails on a shallow clone. In a depth-1 checkout (GitHub Actions' default) the boundary commit has no parent, so `git log -- HANDOFF.md` returns HEAD whatever the path, and the commit-day check compared the wrong commit: a docs-only push failed CI on 2026-11-29 while the same tree passed locally. The gate now detects the shallow marker and reports WARN ("commit-date check skipped") instead of a verdict it cannot reach, and the workflow pins `fetch-depth: 0` so CI keeps the strict check. New negative fixture reproduces the failure. 28 tests.

## v0.1.1 — 2026-11-26

Published to npm as **`agent-handoff-cli`** — the unscoped name `agent-handoff-protocol` belongs to a different project.
- `GIT_STATE`'s deferred commit-day message now names a stale stamp: while `HANDOFF.md` is uncommitted, a `updated_at` older than today is reported as the mismatch the next commit will produce. Gate statuses are unchanged — a dirty tree is still legal outside `PAUSED`/`COMPLETE`. The pause contract now says commit, re-run `ahp check` on the clean tree, then push, because the commit day can only be compared after the commit. 27 tests.
- `SECRETS` now scans `docs/**/*.md` (case-insensitive, dotfiles included) as well as the core files and `memory/`, so documents under `docs/` are inside the backstop. `publish/` and `tasks/` are **not** scanned (see `docs/limits.md` §1). New negative tests: a token under `docs/`, in a dotfile, in an uppercase `.MD`, and a modern `sk-` key; plus a guard for `docs` being a regular file. `SPEC.md`, `docs/limits.md`, and both READMEs updated. 27 tests.

## v0.1.0 — 2026-11-25

- Initial AHP lite implementation.
- 12 read-only gates: `CORE_FILES`, `HANDOFF_SCHEMA`, `HANDOFF_TIME`, `LEASE`, `VERIFY_COMMAND`, `HANDOFF_BODY`, `HANDOFF_FRESH`, `INDEX_MAP`, `PROJECT_SYNC`, `MEMORY_LINKS`, `SECRETS`, `GIT_STATE`.
- CLI: `init`, `check`, `resume`, `sync`, `test`.
- Derived `PROJECT.md` status block via `ahp sync`.
- Templates for a new project.
- 22 positive/negative tests with temp project and temp git isolation.
- Docs: design, limits, security, production lessons, case studies, open-source report.
