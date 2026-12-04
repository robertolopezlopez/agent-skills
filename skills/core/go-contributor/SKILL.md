---
name: go-contributor
description: Implement, debug, validate, or summarize Go changes with repo-aware commands, narrow package tests, minimal diffs, failure grouping, injectable design, and no hidden globals.
---

# Go Contributor

## When to Use

Use this skill when the user wants:

- routine implementation in a Go repository
- debugging or stabilization work in a Go service or CLI
- targeted validation after code changes
- a pull request or merge request summary for Go work

## When Not to Use

Do not use this skill when:

- the task is mainly remote transport access such as Jira or GitLab fetch
- the task is investigation-first root-cause analysis better handled by `repository-technical-analysis`
- a repo-specific overlay already defines the required local workflow and this generic layer adds nothing

## First Read

- Read local contributor docs first: `AGENTS.md`, `README`, `CONTRIBUTING.md`, `Makefile`, `go.mod`.
- When a `go.work` file exists, resolve which module owns the code before running commands.
- When locating symbols, tests, imports or error strings, follow synced **`LITERAL-CODE-SEARCH.md`** (host CLI plus **`fast-grep.env`**; agent Grep tool as last resort).
- Prefer repo-native targets such as `make test` or documented scripts.
- If the user provides a workflow artifact such as `$ARTIFACTS/<meaningful_id>/task_<issue>.md`, read it first and reuse its repository, links, plan and open questions.
- Do not revert unrelated user changes in the worktree.

## Design Principles

Two objectives drive this skill (see **Contributor design principles** in repo `AGENTS.md`): a minimal diff and testability.

- **Minimize the diff.** Change only what the task needs. Extend existing code before adding a new helper, type or file. Workflow step 7 owns the final check.
- **Inject dependencies.** Pass clients, stores, clocks and config as constructor or function parameters. Define interfaces at the consumer, not next to the implementation.
- **Avoid globals.** No mutable package-level state and no I/O in `init()`. Build dependencies at `main` and pass them down.
- **Pass context.** Take `context.Context` as the first parameter and pass it along. Do not store it in a struct.
- **Wrap errors.** Add context with `%w` and let callers inspect with `errors.Is` or `errors.As`. Do not discard the cause.
- **Side effects at the edge.** Keep core logic pure where practical. Isolate HTTP, database, filesystem and time behind injectable collaborators.
- **Tests first-class.** Use table-driven tests with `t.Run` subtests and small fakes. Use `httptest` at HTTP edges instead of a whole stack.
- For new behavior or regressions, pair with **`tdd`**: red-green-refactor on public interfaces using injected fakes.

## Workflow

Use this loop for implementation, debugging or stabilization work:

1. Start from the task and any provided artifact. The First Read docs govern.
2. Prefer the narrowest test that exercises the changed area, for example `go test ./internal/foo/...`. Expand only when the failure surface is unclear.
3. Format and vet the touched packages with `gofmt -l` and `go vet` before wider checks.
4. When debugging broad failures, group them by root cause before changing code.
5. If the task is framed as investigation or change planning, propose the fix and ask for approval before editing.
6. Iterate until the change works, the failure set is down to a clear blocker, or the repo shows the next concrete step.
7. **Shrink the diff** after validation passes. Inspect `git diff` against the task scope and drop drive-by edits, debug logging, commented-out code and redundant comments. Prefer deletion or inlining, but keep required tests, error paths and user-visible behavior. Re-run validation if production code changed.

## Validation

- Run the touched area's lint, format and tests. Prefer maintained targets such as `make lint` or `make test`; use direct `go` commands for tighter control.
- Default checks: `go build ./...` and `go vet ./...`, then package tests. Use `go test -run TestName ./pkg` for one test.
- For dependency changes, use `go mod tidy` or the documented make target. Never hand-edit `go.sum`, and check the resulting `go.mod` pin.
- Do not treat a full-suite run as part of the default commit flow unless the task calls for it.
- Record the first command that gives useful failure signal, so a rerun starts there.
- Stop and ask when required auth, tokens or signing are missing.

## Pull Request Summaries

When asked to prepare a pull request or merge request description:

1. Diff committed changes against the inferred default branch (`main` or `master`).
2. Use the repo template or contribution guide when present and fill every section.
3. Explain what changed and why. Leave no placeholders.

## Outputs / Artifacts

This skill should usually produce:

1. implemented code changes or a clear blocker
2. targeted validation results with commands and exits
3. a concise summary of what changed and why
4. pull request or merge request text when requested

When an artifact is in use, extend it under `$ARTIFACTS/<meaningful_id>/` and refresh its conclusions against the current code.

## Companion Skills

Common pairings:

- repo-specific overlay skills for local commands, defaults and validation
- `repository-technical-analysis` when the task is investigation-heavy before implementation
- `diagnose` for one concrete failure
- transport policies such as **`JIRA-ACCESS.md`**, **`GITHUB-ACCESS.md`**, `gitlab` or `confluence` when the work starts from remote context

## Safety Notes

- Stop when authenticated `git` or another remote command fails. Do not continue with partial context.
- Never expose secrets. Redact tokens from logs and artifacts. Do not invent commands.
- Keep comments minimal and only explain non-obvious constraints or patterns.
