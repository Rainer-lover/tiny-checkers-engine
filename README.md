# tiny-checkers-engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Rainer-lover/tiny-checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Rainer-lover/tiny-checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in 4 KB of Python: negamax alpha-beta search with a transposition table, PVS and killer moves, capture-only quiescence, and a piece-square + mobility evaluation. It plays the kit's dialect — men move and jump forward only, captures are compulsory and a jump sequence must be played out in full, crowning ends a jump — on a fixed node budget, so every move is a deterministic function of the position. The readable source is packed with lzma + base85 to fit the size limit.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8791 python3 main.py
```

`MAKEFUN_ENV_URL` points at a running make.fun checkers environment (for example the competition kit's practice env); the engine polls it and plays full trials over HTTP.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>

## Design notes

- Search: iterative-deepening negamax with alpha-beta pruning, a transposition table keyed on the position and the no-capture ply count, principal-variation search, killer moves, and capture-only quiescence.
- Evaluation: a man is worth 100 and a king 290, with piece-square terms rewarding advancement and central squares, plus a small bonus for mobility.
- Determinism: the transposition table and the killer lists are cleared before every move, and the node budget depends only on how many pieces remain, never on the clock.
- Practice form: Elo between roughly 1,030 and 1,120 across the kit's practice trials, and move generation matched the environment's legal moves on about 9,000 positions with no disagreements.
