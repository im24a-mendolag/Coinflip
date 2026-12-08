# 04 Persistence and rejoining

Status: open

**Priority:** Must
**Prerequisite:** package 03
**Goal:** Every flip is in SQLite, a server restart loses nothing, and whoever reloads is back in their place.

## Inputs

| Source | File | Section |
|---|---|---|
| Architecture | `_reference/architecture.md` | Tech stack, Runtime, Invariants 1, 2 |
| Open questions | `_reference/open-questions.md` | Q2 |

## Scope

- `backend/schema.sql`: tournaments, participants, duels, flips (with call, call source, result, timestamp).
- `db.rs`: write after every flip, load on start.
- Recognising participants per decision Q2.

**Not in this package:** analysis across tournaments (07).

## Specification

_Fill in during stage 1._

## Test cases

| Test | Expected |
|---|---|
| Store and load a flip | Same flip with call, source and result |
| Restart in the middle of a tournament | Bracket, duels and pending calls are back |
| Reload on the phone | Same participant, same place |
| Reload between call and flip | Call stays, no new call possible |
| Someone else's token | No access to another participant's place |

## Notes

_Fill in during stage 2._

## Acceptance

- [ ] All test cases pass
- [ ] `cargo fmt --check` and `cargo clippy -- -D warnings` clean
- [ ] Touched invariants checked
- [ ] Pull request reviewed and merged
