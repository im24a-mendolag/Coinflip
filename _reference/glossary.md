# Glossary: domain terms and their names in code

| Term | In code | Meaning |
|---|---|---|
| Coin | `Coin` | Yields a side on each flip. A fixed sequence in tests |
| Side | `Side` | Heads or tails |
| Heads | `Side::Heads` | German: Kopf |
| Tails | `Side::Tails` | German: Zahl |
| Call | `Call` | The side a player picks before the flip |
| Drawn | `CallSource::Drawn` | Side was drawn because the deadline passed, or on the third flip |
| Flip | `Flip` | One coin flip with call, result and winner |
| Duel | `Duel` | Up to three flips between two players |
| Player A / B | `Slot::A` / `Slot::B` | A is listed higher in the bracket and calls first |
| Deadline | `deadline` | Time allowed for a call |
| Participant | `Participant` | Someone who joined with a name |
| Host | `Host` | Whoever creates and starts the tournament |
| Bracket | `Bracket` | All rounds and duels |
| Round | `Round` | All duels at the same level of the bracket |
| Bye | `Bye` | A slot with no opponent; the player advances directly |
| Join link | `join_link` | URL for joining |
| Rejoin | `rejoin` | Getting back into the tournament after a reload or dropped connection |
| Reality check | `reality_check` | Closing text that puts the win down to chance |
| Hit rate | `hit_rate` | Share of flips won |
| Call bias | `call_bias` | How often someone calls heads instead of tails |
