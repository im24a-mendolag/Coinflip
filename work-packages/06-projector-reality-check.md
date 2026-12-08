# 06 Projector view and reality check

Status: open

**Priority:** Should
**Prerequisite:** package 05
**Goal:** The full bracket runs large on the projector, and at the end the reality check explains why the win was chance.

## Inputs

| Source | File | Section |
|---|---|---|
| Rules | `_reference/game-rules.md` | Reality check |
| Open questions | `_reference/open-questions.md` | Q1 |

## Scope

- A separate page for the projector with the full bracket, live.
- Reality-check text at the end, with numbers from the actual tournament (winner's number of duels, the chance).

## Specification

_Fill in during stage 1._

## Test cases

| Test | Expected |
|---|---|
| 16 participants, winner decided | Text says 4 duels and 1 in 16 |
| 13 participants, winner had a bye | Text counts only duels actually played |

## Notes

_Fill in during stage 2._

## Acceptance

- [ ] All test cases pass
- [ ] `cargo fmt --check` and `cargo clippy -- -D warnings` clean
- [ ] Touched invariants checked
- [ ] Pull request reviewed and merged
