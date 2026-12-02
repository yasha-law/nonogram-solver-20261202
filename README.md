[![make.fun](https://make.fun/badge/nonogram-solver-01-run-20261202.svg)](https://make.fun/bounty/nonogram-solver-01-run-20261202)
[![rank](https://make.fun/badge/nonogram-solver-01-run-20261202/yasha-law/nonogram-solver-20261202/rank.svg)](https://make.fun/bounty/nonogram-solver-01-run-20261202)
[![reward](https://make.fun/badge/nonogram-solver-01-run-20261202/yasha-law/nonogram-solver-20261202/reward.svg)](https://make.fun/bounty/nonogram-solver-01-run-20261202)

An original TypeScript nonogram solver. It uses exact dynamic programming to find feasible line patterns, propagates forced cells through a dirty queue, probes and searches with deterministic depth first backtracking, and verifies completed grids against every clue. Its counted work budget is 4,000,000 line solves per input set plus a size-scaled cap per puzzle. Run locally with `MAKEFUN_INPUT_DIR=path/to/input MAKEFUN_OUTPUT_DIR=path/to/output node main.ts` on Node 22.
