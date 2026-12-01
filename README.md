# Tiny Checkers

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/madinzgod/tiny-checkers/rank.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/madinzgod/tiny-checkers/reward.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)

A checkers engine in at most 4,096 bytes of Python for
[tiny-checkers-01-run-20261201](https://make.fun/c/tiny-checkers-01-run-20261201):
bitboard move generation, alpha-beta search with a transposition table,
capture quiescence and a material + piece-square evaluation, all under a
fixed node budget per move (fully deterministic, no clock, no model calls).
