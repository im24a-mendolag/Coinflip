# Project proposal: Coin-Flip Tournament

> English translation of `project-proposal-original-de.pdf` (German original: "Projektantrag: Münzwurf-Turnier").
> Historical source, not kept up to date. Binding are `game-rules.md`, `architecture.md` and the scope in `../CONTEXT.md`.

A live tournament for the whole class, in a discipline where there is nothing to be good at.

## Team members

Giovanni and Ennio.

There are no fixed roles. Both work on every part, from the server to the interface. Decisions are made together, and tests belong to whichever part is currently being built.

## Background

Many people believe they have a feel for luck. Whoever guesses right three times talks about a streak. Whoever wins a tournament thinks they are good.

With a coin flip that is wrong. The chance is always 50 percent, no matter what happened before. Yet there is no simple tool that shows you this.

There is also a practical problem. A tournament with the whole class otherwise needs a bracket on the blackboard, someone to keep it updated, and a lot of time. For a discipline that needs no preparation and no equipment, it should take a few minutes.

## Proposed solution

A web application for a tournament with 16 participants, all playing at the same time on their phones. The bracket runs on the projector and fills in live.

Flow: one person starts the tournament and gets a join link. Everyone joins with their name, no password. Once everyone is in, the bracket is built and the order is drawn at random.

A duel goes over three flips. Whoever wins two flips first advances.

- Flip 1: player A calls heads or tails, player B gets the other side.
- Flip 2: player B calls, player A gets the other side.
- Flip 3: only needed at 1 to 1. Nobody calls; the sides are drawn at random.

That way nobody has the deciding call, and a draw is impossible. Every call has a deadline. Whoever says nothing gets a side drawn for them, so nobody can block the tournament.

With 16 participants there are four rounds: 8 duels, then 4, then 2, then the final. The first round runs fully in parallel, so all 16 play at once. A round is finished when all duels are played; then the winners move up.

At the end there is one winner, and then comes the actual point: the reality check works out that the winner won four duels in a row, that this was a 1 in 16 chance, and that this is exactly why someone always wins with 16 participants. Skill had nothing to do with it.

Every flip is stored. Across several tournaments this builds a history from which hit rates and call behaviour can be analysed.

## In scope

### Must

- Create a tournament and generate a join link
- Join with a name, no password and no account
- Build the bracket from the participants, order drawn at random
- Byes when the number of participants is not a power of two, for example with 13 people
- Duel over three flips, first to two wins. Calls alternate, third flip drawn.
- Deadline per call; when it expires, a side is drawn
- Winner advances, loser is out, the round advances once all duels are done
- Live bracket view that updates without reloading
- Rejoining after a reload or a bad connection without losing your place
- Every flip is stored
- Tests for tournament logic and edge cases such as bye, deadline expired, 2 to 0 without a third flip, participant leaves the tournament

### Should

- Projector view of the whole bracket, separate from the phone view
- Reality check at the end with a plain-language statement
- History across several tournaments with hit rate per person
- Call behaviour: how often someone calls heads instead of tails. The result is chance; the call is not.

### Could

- Coin-flip animation on the result
- Third-place match
- Charts, for example hit rate over time
- Simulation mode that plays many tournaments automatically
- Run the flip stream from the simulation mode through Kafka and read it from separate analyses. With 16 players Kafka has nothing to do; only the simulation produces enough data to make the experiment worthwhile.
- Coin with adjustable bias as a control, to show that the statistics do detect real bias

## Out of scope (Won't)

- Real money, betting and stakes
- User accounts with passwords and a permission system
- A native mobile app; the page runs in the browser
- Provably tamper-proof randomness
- Other games of chance such as dice, cards or roulette
- Chat, push notifications and email
- Several tournaments at once on the same server
- Running on a public server; the tournament runs on the school network

## Technical decisions

The backend is written in Rust. This is a deliberate choice: the project's content is clearly bounded, which makes it a good fit for learning the language.

- Rust with axum as the web framework
- askama for templates; pages are rendered on the server
- Server-Sent Events for the live view. Data only flows from the server to the browsers, so that is enough and no WebSockets are needed.
- SQLite via rusqlite for the history, schema as an SQL file
- rand for the coin, statrs for the distributions
- cargo test for tests, Git for version control
- The running tournament lives in memory and is written to the database after every flip. After a restart the state is back.
- All browsers hang off one shared channel. A result is computed once and sent to everyone.
- The flip only happens once the call is stored. No endpoint returns a result for which no call exists yet.
- The random number generator is passed in as a parameter. Tests use a fixed sequence instead of real randomness.

Still open: how the bracket is shown on a phone, and whether participants are recognised by a cookie or by a link with a code.

## Risks

| Risk | Impact | Mitigation |
|---|---|---|
| The duel logic has gaps. Three flips with alternating calls and deadlines produce more states than it first seems. | A duel is counted twice or gets stuck, in front of the whole class. | Tournament state is changed in one single place. Each transition is checked once and is final afterwards. These cases are tested specifically. |
| The tournament blocks because someone doesn't respond or closes the page. | Everyone else waits; the tournament is dead. | Deadline per call with automatic draw. The host can also remove a participant from the duel. |
| 16 devices at once on the school network, plus the live connection. | The view hangs or shows different things to different people. | The view is reloaded from server state, not assembled from individual messages. After a drop, the browser fetches the full state again. |
| The new language takes time away from the content. Shared state and async code are the hardest part of Rust. | The tournament doesn't get finished. | First get a single duel working without the live view, then the bracket, and only at the end live distribution. Must items come before any Could item. |
| The call could be made after the flip, for example by reloading the page. | The data isn't honest and the analysis is worthless. | The order call, then flip, is enforced on the server. |
| Scope creep towards a casino with dice, cards and animations. | The tournament stays half finished. | One discipline, a clear out-of-scope list, and the bracket is finished before any Could item. |
