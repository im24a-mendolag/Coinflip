# Architecture: tech stack, layout and invariants

## Tech stack (from the proposal, decided)

| Part | Choice | Purpose |
|---|---|---|
| Language | Rust | Backend. Chosen on purpose to learn the language |
| Web framework | axum | HTTP routes |
| Templates | askama | Pages are rendered on the server |
| Live updates | Server-Sent Events | Data only flows from server to browser, so no WebSockets |
| Database | SQLite via rusqlite | Flips and history. Schema as `backend/schema.sql` |
| Randomness | rand | The coin |
| Statistics | statrs | Distributions for the reality check and analysis |
| Tests | cargo test | Logic and edge cases |

Versions are pinned in `backend/Cargo.toml` when a package adds the dependency, not here.

## Layout

The repo has two parts, each with its own `.gitignore` and its own linter and formatter config.
The folders exist since LU01.A02; the files inside `src/` are a suggestion, made concrete in packages 01 and 02.

```
backend/             Rust crate `coinflip` (run cargo here)
  Cargo.toml         Dependencies and clippy/rust lint levels
  clippy.toml        clippy settings (unwrap etc. allowed in tests)
  rustfmt.toml       rustfmt settings
  askama.toml        Points askama at ../frontend/templates
  schema.sql         Database schema
  src/
    main.rs          Start the server, wire up routes
    coin.rs          Side (heads/tails) and the coin as swappable randomness
    duel.rs          Duel as a state machine, no web, no database
    bracket.rs       Bracket, byes, rounds, no web, no database
    tournament.rs    The single place where tournament state changes
    web/             axum handlers and SSE
    db.rs            Reading and writing SQLite
  tests/             Integration tests
frontend/            Everything the browser sees. Node is only used for Prettier and ESLint
  templates/         askama templates (rendered by the backend)
  static/css/        Stylesheets
  static/js/         Small scripts, for example the SSE client
```

Root files: `.editorconfig` (indentation, LF line endings), `.gitattributes` (stores text as LF),
`.gitignore` (editor and OS files only).

### Linting and formatting

| Part | Formatter | Linter | Check |
|---|---|---|---|
| `backend/` | rustfmt (`rustfmt.toml`) | clippy, lint levels in `Cargo.toml` `[lints]`, settings in `clippy.toml` | `cargo fmt --check` and `cargo clippy --all-targets -- -D warnings` |
| `frontend/` | Prettier (`prettier.config.js`) | ESLint (`eslint.config.js`) | `npm run format:check` and `npm run lint` |

Prettier skips `templates/` because it would break askama's `{% %}` tags.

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
