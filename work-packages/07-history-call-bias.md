# 07 History and call behaviour

Status: open

**Priority:** Should
**Prerequisite:** package 04
**Goal:** Across several tournaments you can see hit rate and call behaviour per person.

## Inputs

| Source | File | Section |
|---|---|---|
| Rules | `_reference/game-rules.md` | Deadline (drawn calls don't count) |
| Architecture | `_reference/architecture.md` | Tech stack (statrs) |
| Terms | `_reference/glossary.md` | Hit rate, Call bias |

## Scope

- A page with hit rate per person across all tournaments.
- Call behaviour: share of heads among a person's own calls, excluding drawn calls.
- Context with statrs, for example whether a rate is still within what chance explains.

**Not in this package:** charts, simulation mode (Could).

## Specification

_Fill in during stage 1._

## Test cases

| Test | Expected |
|---|---|
| Person with 10 flips, 6 won | Hit rate 60 % |
| Drawn calls | Don't count towards call behaviour |
| Same name in two tournaments | Per a decision on whether it's the same person (new open question) |

## Notes

_Fill in during stage 2._

## Acceptance

- [ ] All test cases pass
- [ ] `cargo fmt --check` and `cargo clippy -- -D warnings` clean
- [ ] Touched invariants checked
- [ ] Pull request reviewed and merged
