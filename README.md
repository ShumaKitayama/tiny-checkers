# tiny-checkers

A deterministic 8x8 English draughts engine in <= 4 KB of pure Python for the [make.fun 4 KB Checkers bounty](https://make.fun/bounty/tiny-checkers-01-run-20261201).

[![Bounty](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![Rank](https://make.fun/badge/tiny-checkers-01-run-20261201/ShumaKitayama/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![Reward](https://make.fun/badge/tiny-checkers-01-run-20261201/ShumaKitayama/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

Run: `MAKEFUN_ENV_URL=http://... python3 main.py`

Bitboard alpha-beta search with a transposition table keyed by the no-capture count, killer/history ordering, and late-move reductions that exempt quiet killers. Fixed node budgets keep every move a pure function of the position.
