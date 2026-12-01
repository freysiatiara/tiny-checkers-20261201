# Tiny Checkers — 4 KB Checkers Engine

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![make.fun rank](https://make.fun/badge/tiny-checkers-01-run-20261201/freysiatiara/tiny-checkers-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![make.fun reward](https://make.fun/badge/tiny-checkers-01-run-20261201/freysiatiara/tiny-checkers-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

A checkers engine in a single 3,770-byte `main.py`, built for the
[make.fun Tiny Checkers bounty](https://make.fun/bounty/tiny-checkers-01-run-20261201)
(strongest engine in 4 KB of Python).

## Engine

Bitboard alpha-beta with PVS, LMR, a transposition table, killer + history
move ordering, capture quiescence and iterative deepening under a fixed
deterministic 10,000-node-per-move budget (replay-safe: no clock, no
unseeded randomness). The golfed source is stored as a zlib+base85 payload
inside `main.py` and unpacked at startup — comments, whitespace and long
names are the only things that were compressed away.

Local practice trial (kit `grade-local`, trial-0, 24 games vs the house
ladder): **Elo 1225 — 9 wins, 8 draws, 7 losses** (depth-6: 5W/3D/1L,
depth-8: 4W/5D/4L, nodes-32k: 0W/0D/2L), ~206 s of the 360 s trial clock,
max single move 0.7 s.

## Layout

- `main.py` — the whole engine (3,770 bytes)
- `LICENSE` — MIT

## Run

The engine talks to the make.fun environment at `MAKEFUN_ENV_URL`
(`POST /game`, `POST /move`). Python 3.13, standard library only.
