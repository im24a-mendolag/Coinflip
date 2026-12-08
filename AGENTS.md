# AGENTS.md: entry point for agents working on the Coin-Flip Tournament

This repo is the school project **Coin-Flip Tournament** (Münzwurf-Turnier) by Giovanni and Ennio:
a web app where 16 people play a knockout tournament of coin flips on their phones while the
bracket fills in live on the projector. At the end, a reality check shows the win was pure chance.
Backend in Rust (axum, askama, SSE, SQLite). Everything in this repo is written in English.

The layout follows ICM (Interpretable Context Methodology): folders are the structure, every
file has one job, and you read only what the current step needs.

## Where things live

| Location | Contents |
|---|---|
| `CONTEXT.md` | How work moves through the project, build order, scope |
| `_reference/` | Stable rules: game rules, architecture, conventions, glossary, open questions, proposal |
| `work-packages/` | One package per file, each with a status line. This is what to do next |
| `_templates/` | Templates. A new work package is a copy of `_templates/work-package.md` |
| `backend/` | Rust crate: `src/`, `tests/`, `schema.sql`, clippy and rustfmt config |
| `frontend/` | askama templates, CSS and JS, Prettier and ESLint config |

## Where to go for each task

| Task | Read first |
|---|---|
| Implement a work package | `work-packages/CONTEXT.md`, then the package file |
| Create a new work package | `work-packages/CONTEXT.md`, section "New package" |
| Look up a game rule | `_reference/game-rules.md` |
| Make or check a technical decision | `_reference/architecture.md`, `_reference/open-questions.md` |
| Write code, tests or commits | `_reference/conventions.md` |
| Name things in code | `_reference/glossary.md` |
| Scope questions (Must, Should, Could, Won't) | `CONTEXT.md`, section "Scope" |

## Hard rules

1. Must before Should before Could. No Could item while a Must package is open.
2. Build nothing from "Won't" (see `CONTEXT.md`).
3. The invariants in `_reference/architecture.md` always hold, above all: call before flip, state changes in one place only, randomness passed in as a parameter.
4. Every fact has exactly one home. Link instead of copying.
5. Decisions that change the proposal are made by Giovanni and Ennio, not by the agent. Open points go to `_reference/open-questions.md`.
