# Architecture: tech stack, layout and invariants

## Tech stack (from the proposal, decided)

| Part | Choice | Purpose |
|---|---|---|
| Language | Rust | Backend. Chosen on purpose to learn the language |
| Web framework | axum | HTTP routes |
| Templates | askama | Pages are rendered on the server |
| Live updates | Server-Sent Events | Data only flows from server to browser, so no WebSockets |
| Database | SQLite via rusqlite | Flips and history. Schema as `schema.sql` |
| Randomness | rand | The coin |
| Statistics | statrs | Distributions for the reality check and analysis |
| Tests | cargo test | Logic and edge cases |

Versions are pinned when `Cargo.toml` is created, not here.

## Planned layout

Suggestion, made concrete in packages 01 and 02:

```
src/
  main.rs          Start the server, wire up routes
  coin.rs          Side (heads/tails) and the coin as swappable randomness
  duel.rs          Duel as a state machine, no web, no database
  bracket.rs       Bracket, byes, rounds, no web, no database
  tournament.rs    The single place where tournament state changes
  web/             axum handlers, askama templates, SSE
  db.rs            Reading and writing SQLite
templates/         askama templates
schema.sql         Database schema
tests/             Integration tests
```

The logic (`coin`, `duel`, `bracket`) knows nothing about axum or SQLite, so it can be tested
with `cargo test` without a server.

## Runtime

- The running tournament lives in memory behind shared state (for example `Arc<Mutex<..>>`).
- After every flip, state is written to the database. After a restart it is restored from there.
- All browsers hang off one shared channel (for example `tokio::sync::broadcast`). A result is computed once and sent to everyone.
- Deadlines run on the server, not in the browser.

## Invariants

These hold in every package. The review stage checks them one by one.

1. **Call before flip.** The flip happens only after the call is stored. No endpoint returns a result for which no call exists yet. Reloading never changes a call.
2. **One place for state changes.** Tournament state is changed only in `tournament.rs`. Each transition is checked once and is final afterwards. A duel can never be counted twice.
3. **Randomness as a parameter.** The coin is passed into the logic. Tests use a fixed sequence, never real randomness.
4. **View from the full state.** The browser builds its view from the complete server state, not from individual messages. After a dropped connection it fetches the full state again.
5. **Nobody blocks.** Every state that waits on a person has a deadline or can be resolved by the host.
6. **One tournament per server.** Several simultaneous tournaments are Won't.
