# Local practice results

The current entry is **3,287 bytes** (pure ASCII), within the 4,096-byte limit.
SHA-256 is `6ccc09359150a6575c439b83d78e034bb6cfb30b0c4d9e5d3916d3a0a01f305e`.
The Base64 wrapper preserves the compressed payload and the decompressed Python
source byte for byte. The wrapper and engine use only the Python 3.13 standard library.

## v3 repackaging verification

Official env and scorer on Windows, CPython 3.13.18, Node 24.22.3. Both trials reproduced the full game state; transcripts matched byte for byte; all env calls returned HTTP 200.

| Trial | W/D/L (v2 and v3) | Elo (v2 and v3) | v3 slowest move (ms) | v3 move time sum (s) | Matching plies (both sides) |
|---|---:|---:|---:|---:|---:|
| 0 | 7/10/7 | 1298 | 536 | 285.086 | 2,805 |
| 5 | 2/19/3 | 1322 | 555 | 287.906 | 2,706 |

## v2 baseline

The v2 entry was **2,536 bytes**.
SHA-256 was `2c00de909fd71ffbbd14d3a263524eafe2d5011a502bac98a21767c21b7dc7c2`.
Seven practice instances ran concurrently in process mode with the same
Python and Node versions.

| Trial | W/D/L | Elo | Slowest move (ms) | Move time sum (s) |
|---|---:|---:|---:|---:|
| 0 | 7/10/7 | 1298 | 505 | 288.899 |
| 1 | 4/14/6 | 1287 | 487 | 282.618 |
| 2 | 7/12/5 | 1297 | 489 | 289.181 |
| 3 | 6/13/5 | 1254 | 515 | 286.025 |
| 4 | 4/13/7 | 1347 | 492 | 295.054 |
| 5 | 2/19/3 | 1322 | 552 | 287.971 |
| 6 | 4/16/4 | 1269 | 526 | 284.479 |

The engine finished 168 games with **34/97/37** and a mean Elo of
**1296.3**, a change of **+9.7** from the previous 1286.6.
Practice generates fresh house variations, so the two runs are not a
controlled strength comparison.

The env measured **552 ms** for the slowest of 9,507 move
requests. The largest sum of move times in a trial was **295.054 s**
against a 360 s budget. All env calls returned HTTP 200. All games ended
under the board rules. End reasons were no_capture (97), no_moves (71).

The packed entry matched the readable source byte for byte after decompression.
Legal moves and resulting positions matched the official referee on 12,000
generated positions; two processes with different hash/trial seeds chose the
same moves on 96 sampled positions.

The platform's scored replay, CPU timing, transcript gate, and baseline
comparison remain unverified.
