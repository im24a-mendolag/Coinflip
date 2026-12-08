# Conventions: language, code, tests and Git

## Language

- Everything is in English: documentation, code, identifiers, comments, commit messages and log messages.
- UI text (labels, copy, error messages shown to players) is not decided yet, see Q8 in `open-questions.md`.

## Rust

- `cargo fmt` before every commit. `cargo clippy` with no warnings.
- States as `enum`s, transitions as methods returning a `Result`. An invalid transition is an error, not a panic.
- No `unwrap()` outside tests and `main`.
- Prefer simple code both of you understand over clever code. The project is also about learning Rust.

## Tests

- Tests belong to the part being built. A package is only done when its test cases pass.
- Logic tests live in the same file as `#[cfg(test)] mod tests`. Tests spanning several modules go in `tests/`.
- Randomness comes from a fixed sequence (for example `FixedCoin::new([Heads, Tails, ...])`).
- Every edge case from `game-rules.md` has its own test with a descriptive name, for example `two_zero_needs_no_third_flip`.

## Git

- `main` always builds and runs. Work happens on branches, one per work package, for example `package-01-duel-logic`.
- Merging happens through a pull request that the other person looks at.
- Commit messages are short and in the imperative, for example "Duel: draw sides for third flip".
