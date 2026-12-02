# makefun-tiny-checkers-01-run-20261201

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/AdriDob/makefun-tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/AdriDob/makefun-tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers (English draughts) engine for the tiny-checkers-01-run-20261201
make.fun competition, written in Python.

`main.py` is the whole engine: a self-contained script that takes no
arguments. It reads `MAKEFUN_ENV_URL` (the contest env's base URL) from the
environment, then plays one move per `/move` answer until the trial reports
`done`. It plays negamax PVS search with a transposition table, iterative
deepening and a fixed per-move node budget (never a wall clock, so trials replay
identically). It is at most 4,096 bytes as committed; the readable source
it was packed from is `engine.py`, kept in sync with `makefun compress`
after every edit.

## Usage

```sh
MAKEFUN_ENV_URL=<env url> python3 main.py
```

The env drives the game: the script posts to `/game` for the next position
and `/move` for each answer, and exits when the trial is over.

## Layout

- `main.py` — the entrypoint the env runs (`python3 -P -s /bot/main.py`)
- `LICENSE` — MIT
- `.makefun/owner.json` — wallet claim file
