# 4 KiB English draughts engine

`main.py` is a standalone Python 3.13 entrypoint of 3,287 bytes. It
uses the standard library and plays the trial through `MAKEFUN_ENV_URL`
over a persistent HTTP connection. It exits when the env reports completion.

## Engine

- The move generator enforces compulsory captures, complete jump chains,
  and the end of a move on promotion.
- Iterative-deepening negamax uses alpha-beta pruning, a transposition table,
  killer and history ordering, and late-move reductions. Search extends
  forced captures beyond the nominal depth.
- The evaluation starts at 100 for a man and 153 for a king. It rewards
  central squares, back-rank defense, promotion proximity, and king
  advantages as pieces come off. Scores taper near the 40-ply draw.
- Non-forced moves use a fixed budget of 24,000 nodes before ply 75 and
  10,000 nodes afterward. If the budget expires, the last completed depth
  supplies the move. The engine uses no wall clock or randomness.

## Verification

The v2 baseline of seven local practice trials finished 34/97/37 at a mean Elo of 1296.3.
The slowest move took 552 ms.

Trials 0 and 5 were rerun after repackaging. Both reproduced the v2
scores and every move using the same practice seeds. See
[TEST-REPORT.md](TEST-REPORT.md) for scores and timing.

The readable source is at `local/engine-v2.py`. The ASCII entrypoint
wraps the original LZMA payload in Base64. The kit, readable source,
and local logs stay outside the submission snapshot.
