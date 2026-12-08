# checkers-nnue

A 4 KB checkers engine (English draughts, OpenSpiel dialect) for the
make.fun `tiny-checkers-01-run-20261201` bounty. Single file `main.py`
(4,088 bytes): a kit-compressed (`makefun compress`) payload holding a bitboard alpha-beta
search with transposition table, history heuristic and PVS/LMR-style
pruning, plus an NNUE evaluation (student network, 12 hidden units),
under a deterministic fixed node budget per move — no clock, no
randomness, no model calls. Move generation verified 0 errors on
2,769 referee positions.

## Verified numbers (grade-local, --driver process)

- Trial-0 (pre-edit binary, 4,080 bytes): **Elo 1570**, 4W/18D/2L,
  live 264.9 s (clock 360 s), replay matched byte for byte.
- Instances 3 (final binary, 4,088 bytes): **mean Elo 1486.7**
  (90% interval 1446–1527; trials 1469 / 1477 / 1514),
  3/3 trials finished, 0 nondeterministic, all replays matched.
- Local checks: movegen 0 errors on 2,769 oracle positions,
  NNUE eval RMSE 30.31 cp, packed-vs-readable 0/25 move diffs.

## Run

The entry is `main.py` alone; it speaks the harness HTTP protocol
(`/game`, `/move`, `/resign`) on stdlib only (Python 3.13).
