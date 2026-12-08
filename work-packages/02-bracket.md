# 02 Bracket and byes

Status: open

**Priority:** Must
**Prerequisite:** package 01
**Goal:** A list of participants becomes a randomly drawn bracket that runs round by round to a winner.

## Inputs

| Source | File | Section |
|---|---|---|
| Rules | `_reference/game-rules.md` | Tournament, Byes, Leaving |
| Architecture | `_reference/architecture.md` | Invariants 2, 3, 5 |
| Open questions | `_reference/open-questions.md` | Q5, Q6, Q7 |

## Scope

- `bracket.rs`: bracket from n participants, drawn with randomness passed in.
- Byes up to the next power of two.
- A round is finished when all duels are decided; then winners move up.
- Host removes a participant.
- `tournament.rs`: the single place where bracket and duels change.

**Not in this package:** web, database, live view.

## Specification

_Fill in during stage 1._

## Test cases

| Test | Expected |
|---|---|
| 16 participants | 4 rounds with 8, 4, 2, 1 duels |
| 13 participants | 3 byes in round 1, never bye against bye |
| 2 participants | One duel, which is the final |
| 1 participant | Start is rejected |
| Round with an open duel | Next round does not start |
| Last duel of the round decided | Winners appear in the next round |
| Participant removed during a running duel | Opponent wins immediately, flips are kept |
| Duel counted twice | Second count is an error, bracket unchanged |
| Full tournament with a fixed coin sequence | Exactly one winner |

## Notes

_Fill in during stage 2._

## Acceptance

- [ ] All test cases pass
- [ ] `cargo fmt --check` and `cargo clippy -- -D warnings` clean
- [ ] Touched invariants checked
- [ ] Pull request reviewed and merged
