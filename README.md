# makefun-tiny-checkers-01-run-20261201

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/AdriDob/makefun-tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/AdriDob/makefun-tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers (English draughts) engine for the tiny-checkers-01-run-20261201
make.fun competition, written in Python.

`main.py` is the whole engine: it talks to the contest env over HTTP and
plays alpha-beta search with a transposition table, iterative deepening and
a fixed per-move node budget (never a clock, so trials replay identically).
It is at most 4,096 bytes as committed; the readable source it was packed
from is developed alongside and compressed with `makefun compress`.

## Layout

- `main.py` — the entrypoint the env runs (`python3 -P -s /bot/main.py`)
- `LICENSE` — MIT
- `.makefun/owner.json` — wallet claim file
