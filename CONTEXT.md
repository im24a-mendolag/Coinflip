# CONTEXT.md: how work moves through the project

Layer 1 of the ICM structure. This file says in which order things get built and what is in scope.
The state of each package is the status line in its own file, not here.

## Way of working

The repeating unit of work is a **work package**: a clearly bounded piece of the app, with tests.
Every package goes through the same three stages, described in `work-packages/CONTEXT.md`:

1. **Plan**: write the specification and test cases into the package. Giovanni and Ennio review.
2. **Build**: write tests and code until `cargo test` passes.
3. **Review**: tick off the invariants and test cases, set the status to `done`.

Why packages are files and not numbered stage folders: a stage's output here is code in `backend/src/`,
not text handed to the next stage. So the stages are sections in each package file, and the
process is written down once in `work-packages/CONTEXT.md`.

## Build order (from the "new language" risk in the proposal)

First a single duel without the live view, then the bracket, and only at the end live updates.

| No. | Package | Priority |
|---|---|---|
| 01 | [Duel logic](work-packages/01-duel-logic.md) | Must |
| 02 | [Bracket and byes](work-packages/02-bracket.md) | Must |
| 03 | [Create, join and play a tournament](work-packages/03-web-flow.md) | Must |
| 04 | [Persistence and rejoining](work-packages/04-persistence-rejoin.md) | Must |
| 05 | [Live view with SSE](work-packages/05-live-view.md) | Must |
| 06 | [Projector view and reality check](work-packages/06-projector-reality-check.md) | Should |
| 07 | [History and call behaviour](work-packages/07-history-call-bias.md) | Should |

Could items only get a package once 01 to 05 are done.

## Scope

Source: `_reference/project-proposal.md`. This list is the binding short form.

**Must**
- Create a tournament and generate a join link (03)
- Join with a name, no password, no account (03)
- Build the bracket from the participants, order drawn at random (02)
- Byes when the number of participants is not a power of two (02)
- Duel over three flips, first to two wins, calls alternate, third flip drawn (01)
- Deadline per call, after which a side is drawn (01, timing in 03)
- Winner advances, round advances once all its duels are done (02)
- Live bracket view that updates without reloading (05)
- Rejoin after reload or a bad connection without losing your place (04)
- Every flip is stored (04)
- Tests for tournament logic and edge cases: bye, deadline expired, 2:0 without a third flip, participant leaves (in every package)

**Should**
- Projector view separate from the phone view (06)
- Reality check at the end in plain language (06)
- History across tournaments with hit rate per person (07)
- Call behaviour: how often someone calls heads instead of tails (07)

**Could**
- Coin-flip animation, third-place match, charts, simulation mode,
  flip stream from the simulation through Kafka, coin with adjustable bias

**Won't**
- Real money, betting, stakes
- User accounts with passwords and permissions
- Native mobile app
- Provably tamper-proof randomness
- Other games of chance (dice, cards, roulette)
- Chat, push notifications, email
- Several tournaments at once on the same server
- Running on a public server (it runs on the school network)
