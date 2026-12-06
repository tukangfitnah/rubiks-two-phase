[![make.fun · rubiks-cube-solver-01-run-20261206](https://make.fun/badge/rubiks-cube-solver-01-run-20261206.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/tukangfitnah/rubiks-two-phase/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/tukangfitnah/rubiks-two-phase/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)

# Rubik's Cube Solver

An original implementation of Herbert Kociemba's two-phase algorithm,
written from scratch for the make.fun bounty "Build the best Rubik's Cube
solver, 6 December 2026". It solves each scrambled 3×3×3 cube in as few
half-turn moves as it can find within a fixed node budget.

## How it works

- **Moves from geometry.** The 18 face turns are derived from 3D geometry,
  not copied from any table: each facelet is placed in space from the cube
  net, each turn is a −90° rotation about the face's outward axis, and the
  cubie move tables are read off the resulting facelet permutation.
- **Two-phase search.** Phase 1 (iterative deepening, node-count budgeted)
  brings the cube into the subgroup G1 = ⟨U, D, R2, F2, L2, B2⟩, guided by
  the (flip, slice) and (twist, slice) pruning tables. Phase 2 finishes
  inside G1, guided by the (URtoDF, slice2, parity) and (URFtoDLF, slice2,
  parity) pruning tables.
- **Six orientations.** Each cube is solved from six whole-cube orientations
  (three axes × forward/inverted), and the shortest solution wins. This is
  the single biggest quality gain over a single-orientation search.
- **Deterministic.** Every search is cut off by node count, never by the
  clock, so two runs write byte-identical outputs. The program never reads
  the wall clock, the network, or anything outside `/input`, `/output`,
  and `/tmp`.

## Budget

Each cube gets 12,000,000 search nodes (2,000,000 per orientation), which
takes about 7 seconds for a 10-cube set on this machine — well inside the
60-second wall. If, against all odds, no orientation finds a solution
within its budget, the identity orientation is retried with escalating
budgets (16M, then 64M nodes) so no cube is ever left unanswered.

## Results (practice set)

| | this solver | house baseline two-phase 1.0.0 |
|---|---|---|
| score | 700,906 | 585,405 |
| average solution length | 19.1 moves | ~20.7 moves |
| runtime (10 cubes) | ~7 s | ~2 s |

## Usage

```sh
node main.ts
```

Reads `/input/<id>/cube.txt` for each instance and writes
`/output/<id>/solution.txt`. For local runs, `MAKEFUN_INPUT_DIR` and
`MAKEFUN_OUTPUT_DIR` override the directories, and `RUBIKS_NODE_BUDGET`
overrides the per-cube node budget. Plain JavaScript in a `.ts` file
(erasable syntax only); no dependencies, Node 22.

## License

MIT — see `LICENSE`.
