# checkers-nnue

A 4 KB checkers engine (English draughts, OpenSpiel dialect) for the
make.fun `tiny-checkers-01-run-20261201` bounty. Single file `main.py`
(4,095 bytes): an LZMA-packed payload holding a bitboard alpha-beta
search with transposition table, history heuristic and PVS/LMR-style
pruning, plus an NNUE evaluation (student network, 12 hidden units),
under a deterministic fixed node budget per move — no clock, no
randomness, no model calls. Move generation verified 0 errors on
2,769 referee positions.

## Verified numbers (grade-local, --driver process)

- Trial-0: **Elo 1522**, 2W/17D/5L, live 270.8 s (clock 360 s),
  replay matched byte for byte.
- Instances 7: **mean Elo 1508.3** (90% interval 1492–1524),
  7/7 trials finished, 0 nondeterministic, all replays matched.
- Local match vs house `nodes-125k` (1385): 7W/16D/1L, ~1489 BayesElo,
  233.8–237.0 s / 24 games, max move 449 ms.

## Run

The entry is `main.py` alone; it speaks the harness HTTP protocol
(`/game`, `/move`, `/resign`) on stdlib only (Python 3.13).
