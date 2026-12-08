# Game rules: binding rules for duels and the tournament

Derived from the project proposal. Points the proposal leaves open are marked **(open)** and
listed in `open-questions.md`. Until decided, the suggestion given here applies.

## Coin

- A coin has two sides: heads and tails. Every flip is fair, 50/50, independent of earlier flips.
- Randomness is passed into the logic from outside (see invariant 3 in `architecture.md`).

## Duel

Two players, A and B. A is the player listed higher in the bracket.

| Flip | Who calls | Sides |
|---|---|---|
| 1 | A calls heads or tails | B gets the other side |
| 2 | B calls heads or tails | A gets the other side |
| 3 | nobody | only at 1:1. Sides are drawn at random |

- First to win two flips wins the duel. At 2:0 after two flips, flip 3 is skipped.
- A draw is impossible.
- A flip is won by whoever holds the side that lands face up.
- **Call before flip:** the coin is only flipped once the call is stored. A stored call cannot be changed.

## Deadline

- Every call has a deadline. Suggestion: 15 seconds **(open)**.
- When the deadline passes, the caller gets a side drawn at random. The flip is marked as "drawn", so call-behaviour statistics leave it out.
- The deadline starts as soon as a call is possible, i.e. when the duel starts or the previous flip is settled.

## Tournament

- One person (the host) creates the tournament and gets a join link.
- Participants join with a name. Names must be unique within a tournament **(open: what happens on a duplicate name)**.
- At least 2 participants, designed for 16. Suggestion: at most 16 **(open)**.
- The host starts the tournament. After that, nobody can join.
- On start, the order is drawn at random and the bracket is built.
- A round is finished when all its duels are decided. Only then do the winners move to the next round. All duels of a round run at the same time.
- With 16 participants: 4 rounds with 8, 4, 2 and 1 duels.

## Byes

- If the number of participants is not a power of two, the bracket is filled up to the next power of two. The empty slots are byes.
- Example, 13 participants: bracket for 16, so 3 byes. 3 players reach round 2 without a duel.
- A bye never meets a bye. Byes exist only in round 1.
- Who gets a bye is part of the draw **(open: random placement or spread evenly across the bracket)**.

## Leaving

- The host can remove a participant from the tournament.
- If that participant's duel is still running, the opponent wins it immediately. Flips already played stay stored.
- If the participant is already eliminated, the bracket does not change.
- If a participant is removed before their next opponent is known, that opponent gets a bye in the next round **(open)**.

## Reality check (Should)

- With 16 participants the winner won 4 duels in a row. The chance of that is (1/2)^4 = 1/16.
- With n participants exactly one always wins. The closing text says so plainly: someone had to win, and skill had nothing to do with it.
