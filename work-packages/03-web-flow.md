# 03 Create, join and play a tournament

Status: open

**Priority:** Must
**Prerequisite:** package 02
**Goal:** A tournament can be created in the browser, joined by name and played on phones. Pages still update by reloading.

## Inputs

| Source | File | Section |
|---|---|---|
| Rules | `_reference/game-rules.md` | Tournament, Deadline |
| Architecture | `_reference/architecture.md` | Planned layout, Runtime, Invariants 1, 2, 5, 6 |
| Open questions | `_reference/open-questions.md` | Q1, Q3, Q4, Q5, Q8 |

## Scope

- axum server with shared state, askama templates.
- Host creates a tournament and sees the join link.
- Join with a name, waiting room, host starts.
- Phone view: your own duel, make your call, see the result.
- Deadlines run on the server and trigger the draw.
- Host can remove a participant.

**Not in this package:** persistence (04), live updates without reload (05), projector view (06).

## Specification

_Fill in during stage 1._

## Test cases

| Test | Expected |
|---|---|
| Join after start | Rejected |
| Duplicate name | Per decision Q4 |
| Call sent twice (double click, reload) | Only the first counts |
| Result endpoint before the call | Returns no result |
| Deadline expires, nobody calls | Side drawn, duel continues |
| Two browsers play a duel through | Both see the same state after reloading |

## Notes

_Fill in during stage 2._

## Acceptance

- [ ] All test cases pass
- [ ] `cargo fmt --check` and `cargo clippy -- -D warnings` clean
- [ ] Touched invariants checked
- [ ] Pull request reviewed and merged
