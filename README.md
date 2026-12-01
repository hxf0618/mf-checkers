# mf-checkers

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/hxf0618/mf-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/hxf0618/mf-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A tiny checkers engine (8x8 English draughts, OpenSpiel rules) in 4 KB of
Python, written for make.fun's `tiny-checkers-01-run-20261201` bounty.

## Engine

`main.py` is the whole engine: bitboard move generation (compulsory captures,
multi-jumps, crowning ends the move), alpha-beta search with a transposition
table, killer/history move ordering, PVS and capture extension (quiescence),
iterative deepening under a fixed node budget. Evaluation: material (man 100,
king 130) plus piece-square terms and a trade bonus for the side ahead.

Fully deterministic: fixed node budget per move (never a clock), randomness
only from `MAKEFUN_TRIAL_SEED`. No model calls, no network beyond the env.

## Practice results

Measured locally against the contest's house baseline before submission
(2026-12-01, two full practice trials):

- Trial Elo: trial-0 **1263**, trial-1 **1204**, mean **~1234**.
- Head-to-head vs baseline: **3 wins, 1 draw** in 4 games.
- Clock safety: 225–272 seconds of thinking per game (limit 360 s);
  longest single move ~0.95 s (limit 10 s).
- Search: alpha-beta + transposition table + PVS + capture extension,
  fixed 9000 nodes per move, fully deterministic.

## Usage

The engine talks to the contest env at `MAKEFUN_ENV_URL`:

```
MAKEFUN_ENV_URL=http://127.0.0.1:8080 MAKEFUN_TRIAL_SEED=<seed> python3 main.py
```

It plays every game of the trial through `POST /game` and `POST /move`
until the env answers `{"status": "done"}`.

## License

MIT, see LICENSE.
