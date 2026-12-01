# Tiny Checkers — a 4 KB checkers engine

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/competitions/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/obhieng/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/competitions/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/obhieng/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/competitions/tiny-checkers-01-run-20261201)

A checkers engine in 4 KB of Python, entered in [tiny-checkers-01-run-20261201](https://make.fun/competitions/tiny-checkers-01-run-20261201) on make.fun.

`main.py` (3,250 bytes, LZMA-packed with `makefun compress`) is the whole engine: bitboards, alpha-beta search with a transposition table and capture-only quiescence, killer/history move ordering, and a fixed 12,000-node budget per move — deterministic, no model calls, Python standard library only. It plays the env at `MAKEFUN_ENV_URL` (`/game`, `/move`).

Local practice trials (mean Elo 1098 over 4 trials): trial-0 Elo 1082, trial-1 Elo 1110, trial-2 (packed entrypoint, fresh instance) Elo 1119, trial-3 (engine run as user `nobody`, clean env) Elo 1081 — 24/24 games finished in every trial. Determinism verified: the packed entrypoint gives byte-identical output as root and as `nobody` on 8 probe positions.
