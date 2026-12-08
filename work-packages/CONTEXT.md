# work-packages/CONTEXT.md: contract for every work package

Layer 2 of the ICM structure. Every file in this folder is one work package. The first line under
the title is the status line: `Status: open | planned | in progress | done`.
Read the project's state by reading those lines:

```
grep -H '^Status:' work-packages/*.md
```

## Inputs

| Source | File | Section | Why |
|---|---|---|---|
| Work (this package) | `work-packages/NN-*.md` | whole file | What to do |
| Reference | `_reference/game-rules.md` | only the sections the package lists under "Inputs" | Rules |
| Reference | `_reference/architecture.md` | "Invariants", plus what the package lists | Boundaries |
| Reference | `_reference/conventions.md` | whole file | Style, tests, Git |
| Reference | `_reference/glossary.md` | as needed | Names in code |
| Code | `backend/src/`, `backend/tests/`, `frontend/` | only the modules the package touches | Current state |

Don't read other packages unless this package lists one as a prerequisite.

## Process

### Stage 1: Plan

1. Fill in "Specification": types, states, transitions, error cases.
2. Complete "Test cases". Every edge case from the listed game rules gets a row.
3. New open points go to `_reference/open-questions.md`. Don't decide them yourself.
4. Set the status to `planned`.

**Check:** Giovanni and Ennio read the specification and test cases and approve them. No code without approval.

### Stage 2: Build

1. Branch `package-NN-short-name` off `main`.
2. Tests from "Test cases" first, then the code, until `cargo test` passes (run cargo in `backend/`).
3. `cargo fmt` and `cargo clippy` with no warnings. If `frontend/` changed: `npm run format` and `npm run lint` there.
4. Under "Notes", record what turned out differently from the plan and why.
5. Set the status to `in progress` while the branch is open.

**Check:** `cargo test`, `cargo fmt --check` and `cargo clippy -- -D warnings` run without errors.

### Stage 3: Review

1. Tick off the "Acceptance" checklist in the package.
2. Check every invariant from `_reference/architecture.md` that the package touches.
3. Open a pull request. The other person reviews and merges it.
4. Set the status to `done`.

**Check:** a person has reviewed and merged the pull request.

## Outputs

| Artifact | Location |
|---|---|
| Completed package with status | `work-packages/NN-*.md` |
| Code and tests | `backend/src/`, `backend/tests/`, `backend/schema.sql`, `frontend/` |
| New open questions | `_reference/open-questions.md` |

## New package

1. Copy `_templates/work-package.md` to `work-packages/NN-short-name.md` with the next free number.
2. Fill in goal, priority and inputs, status `open`.
3. Add a row to the "Build order" table in `../CONTEXT.md`.
