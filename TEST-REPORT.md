# Local practice results

Final engine: 3,147 bytes, SHA-256 `c4422546639022fdf06ba5fbebb47d6445c635b6363cc58c237ea8f07825f320`.
CPython 3.13.18 and Node 24.22.3 on Windows. Official env and scorer,
process mode, no Docker. Concurrent trials, with a later rerun of trial 1
after the first launch recorded zero env calls. The engine was unchanged.

| Trial | Engine W/D/L | Elo | Slowest move (ms) | Move time sum (s) | Starter W/D/L | Starter Elo |
|---|---:|---:|---:|---:|---:|---:|
| 0 | 2/19/3 | 1262 | 499 | 305.050 | 0/1/3 | 0 |
| 1 | 3/17/4 | 1283 | 499 | 297.011 | 1/0/4 | 191 |
| 2 | 1/19/4 | 1271 | 503 | 293.216 | 1/1/3 | 143 |
| 3 | 4/17/3 | 1379 | 499 | 295.692 | 0/0/4 | 0 |
| 4 | 3/18/3 | 1246 | 495 | 283.897 | 1/0/4 | 194 |
| 5 | 3/16/5 | 1272 | 497 | 300.895 | 0/1/3 | 0 |
| 6 | 3/18/3 | 1293 | 525 | 287.172 | 0/1/4 | 256 |

Engine total **19/124/25**, mean Elo **1286.6**.
Starter mean Elo **112.0**. The starter stopped early
in each trial under the official futility rule. Both sets use the
same practice instances, with separate random house styles as designed.

The official env's `think_ms` measures from serving a position to
receiving the move. Across 9,743 move requests the maximum was
**525 ms**. The largest per-trial sum was **305.050 s**.
End reasons: no_capture 124, no_moves 44.

## House ladder

| Level | W/D/L |
|---|---:|
| depth-8 | 8/18/1 |
| nodes-32k | 9/81/14 |
| nodes-125k | 2/24/9 |
| nodes-32k+1 | 0/1/1 |

## Verification and limits

- Legal move sets and resulting positions matched the official referee on
  12,000 generated positions. The packed engine made the same 96 sampled
  move choices across processes with different hash and trial seeds.
- The scorer accepted every reported trial. Official scored replay, contest
  CPU timing, and the checkers-lite reward gate remain unverified. The kit
  has the ladder and starter but lacks the submitted checkers-lite baseline.
- Local rerun: from the workspace, run
  `python local/run.py main.py new-run 0 1 2 3 4 5 6` with Python 3.13.
  `local/` contains the extracted source and test tools for workspace use.
