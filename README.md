# 4 KiB English draughts engine

`main.py` is a standalone Python 3.13 engine (3,147 bytes). It connects to
`MAKEFUN_ENV_URL` with persistent HTTP, plays the supplied gauntlet, and exits
when the env reports completion. The packed payload uses only standard-library
modules.

## Search

- Iterative deepening negamax with alpha-beta, a transposition table keyed by
  the position and draw counters, killer and history ordering, and late-move
  reductions. A forcing capture sequence is searched past the nominal depth.
- Position scoring uses man and king values, centrality, back-rank defense,
  promotion proximity, and tapered bonuses for kings and for trading when ahead.
  Scores fade near the 40-ply no-capture draw.
- Each non-forced move gets 24,000 nodes before ply 75 and 10,000 afterward.
  A search that spends its budget keeps its last completed depth. Decisions
  use neither wall-clock measurements nor random numbers.

## Local results

See [TEST-REPORT.md](TEST-REPORT.md) for the seven practice trials, starter
comparison, clock measurements, and status of the baseline comparison.

The submission snapshot should contain only the four deliverables and any
contest-required claim file. The downloaded kit, local tooling, and logs
are workspace files. To inspect the packed engine without executing it,
decode the Base85 literal and decompress it with zlib.
