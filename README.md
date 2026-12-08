# Coin-Flip Tournament

A live knockout tournament for the whole class, in a discipline where there is nothing to be good at.

Up to 16 people join on their phones with just a name. Each duel is best of three coin flips with
alternating calls. The bracket fills in live on the projector, and at the end a reality check
shows that the winner's run of four straight wins was a 1-in-16 chance that someone was always
going to hit. Every flip is stored, so hit rates and calling habits can be analysed over time.

School project by Giovanni and Ennio. Backend in Rust with axum, askama, Server-Sent Events and SQLite.

## Status

Planning. No code yet. The next step is [work package 01: duel logic](work-packages/01-duel-logic.md).

## How this repo is organised

The repo uses ICM ([Interpretable Context Methodology](https://github.com/RinDig/Interpretable-Context-Methodology)):
the folder structure tells both people and AI agents where everything lives and what to read for each task.

| Path | What it is |
|---|---|
| [`AGENTS.md`](AGENTS.md) | Entry point: what the project is and where to go for each task (`CLAUDE.md` points here) |
| [`CONTEXT.md`](CONTEXT.md) | Build order and the binding scope (Must, Should, Could, Won't) |
| [`_reference/`](_reference/CONTEXT.md) | Stable rules: game rules, architecture and invariants, conventions, glossary, open questions, the proposal |
| [`work-packages/`](work-packages/CONTEXT.md) | One file per piece of work, each with a status line, spec, test cases and acceptance checklist |
| [`_templates/`](_templates/work-package.md) | Template for new work packages |

To see where the project stands:

```
grep -H '^Status:' work-packages/*.md
```

## Decisions still needed

See [`_reference/open-questions.md`](_reference/open-questions.md). The two the proposal leaves open are
how the bracket looks on a phone, and whether participants are recognised by cookie or by a link with a code.
