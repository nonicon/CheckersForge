# CheckersForge

[![Tiny Checkers](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![Rank](https://make.fun/badge/tiny-checkers-01-run-20261201/nonicon/CheckersForge/rank.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![Reward](https://make.fun/badge/tiny-checkers-01-run-20261201/nonicon/CheckersForge/reward.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)

The strongest checkers engine in 4 KB of Python: a bitboard negamax
search with alpha-beta pruning, iterative deepening under a fixed node
budget, a transposition table, killer moves, a history heuristic, and
quiescence search through forced captures.

## How it plays

`main.py` is the whole engine (3,227 bytes, Python 3.13 standard library
only). It talks to the contest env over HTTP (`POST /game`, `POST /move`)
and plays up to 24 games against the house ladder. The search is fully
deterministic: a fixed node budget per move, no clock, no randomness, so
a replayed trial plays the same moves.

## Engine

- Bitboard move generation: forced captures with multi-jumps, crowning
  ends the move, exactly the OpenSpiel dialect in the rules.
- Evaluation: material (man 100, king 175), piece-square tables for men
  and kings, and a trade term that rewards the side ahead as pieces
  come off the board.
- Search: negamax with alpha-beta, iterative deepening, transposition
  table (checked before move generation), killer moves, history ordering,
  and capture quiescence, so a leaf is never a position with a capture
  to make.
- Node budget: 16,000 nodes a move early in a game, stepping down to
  10,000 then 5,000 as the game's cumulative node count passes
  550,000 / 900,000. The budget counts nodes only, never the wall
  clock, so a replayed trial plays the same moves; the tiers keep a
  24-game trial inside its 360-second clock with margin on one CPU.

## Layout

- `main.py` — the engine (a compressed payload plus its unpacker).
- `LICENSE` — MIT.
- `.makefun/owner.json` — the claim file naming the entrant's wallet.

## License

MIT. See `LICENSE`.
