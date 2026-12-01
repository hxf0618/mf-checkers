# mf-checkers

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

## Usage

The engine talks to the contest env at `MAKEFUN_ENV_URL`:

```
MAKEFUN_ENV_URL=http://127.0.0.1:8080 MAKEFUN_TRIAL_SEED=<seed> python3 main.py
```

It plays every game of the trial through `POST /game` and `POST /move`
until the env answers `{"status": "done"}`.

## License

MIT, see LICENSE.
