# 05 Live view with SSE

Status: open

**Priority:** Must
**Prerequisite:** package 04
**Goal:** Bracket and duels update in every browser without reloading, even with 16 devices on the school network.

## Inputs

| Source | File | Section |
|---|---|---|
| Architecture | `_reference/architecture.md` | Runtime, Invariant 4 |
| Open questions | `_reference/open-questions.md` | Q1 |

## Scope

- Shared channel on the server, SSE endpoint.
- Every message triggers a reload of the full state, never assembly from individual messages.
- After a drop, the browser reconnects and fetches the full state.

**Not in this package:** separate projector view (06).

## Specification

_Fill in during stage 1._

## Test cases

| Test | Expected |
|---|---|
| A flip in one duel | All connected browsers show it without reloading |
| Connection drops and comes back | Browser shows the current state |
| 16 simultaneous connections | All receive every change (load test by hand or script) |

## Notes

_Fill in during stage 2._

## Acceptance

- [ ] All test cases pass
- [ ] `cargo fmt --check` and `cargo clippy -- -D warnings` clean
- [ ] Touched invariants checked
- [ ] Pull request reviewed and merged
