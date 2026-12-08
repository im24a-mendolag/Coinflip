# 01 Duel logic

Status: open

**Priority:** Must
**Prerequisite:** none
**Goal:** A single duel can be played through and tested in Rust, without a server or database.

## Inputs

| Source | File | Section |
|---|---|---|
| Rules | `_reference/game-rules.md` | Coin, Duel, Deadline |
| Architecture | `_reference/architecture.md` | Invariants 1, 3, 5 |
| Terms | `_reference/glossary.md` | Coin through Deadline |

## Scope

- Add the dependencies this package needs to `backend/Cargo.toml` (the crate and `.gitignore` exist since LU01.A02).
- `coin.rs`: `Side`, the coin as a trait or parameter, a real coin using `rand`, a fixed sequence for tests.
- `duel.rs`: the duel as a state machine. Make a call, deadline expired, third flip, winner.
- Invalid transitions (wrong player calls, call after the duel ended, second call) return an error.

**Not in this package:** measuring deadline time (comes in 03; here "deadline expired" is just an event), web, database.

## Specification

_Fill in during stage 1._

## Test cases

| Test | Expected |
|---|---|
| A wins flips 1 and 2 | A wins 2:0, no third flip |
| 1:1 after two flips | Third flip with no call, sides drawn, winner decided |
| A calls flip 1, B calls flip 2 | Call order correct, opponent gets the other side each time |
| B calls on flip 1 | Error, state unchanged |
| Deadline expires on flip 1 | Side drawn for A, flip marked as "drawn" |
| Call after the duel ended | Error |
| No result without a call | There is no way to read a flip result before the call is stored |
| Fixed coin sequence | Same sequence always gives the same duel |

## Notes

_Fill in during stage 2._

## Acceptance

- [ ] All test cases pass
- [ ] `cargo fmt --check` and `cargo clippy -- -D warnings` clean
- [ ] Touched invariants checked
- [ ] Pull request reviewed and merged
