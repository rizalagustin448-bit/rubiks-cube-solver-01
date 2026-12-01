# Rubik's Cube Solver

A Kociemba two-phase solver for the make.fun `rubiks-cube-solver-01` bounty
(`main.ts`, Node 22, no dependencies).

How it beats the house baseline (two-phase 1.0.0, first solution only, ~565k on
the practice set):

1. **All 24 orientations.** The two-phase subgroup depends on which axis is
   U/D, so the cube is solved in every spatial orientation and the shortest
   first solution is kept (practice: 615k from this step alone).
2. **Budgeted deepening.** The best orientation is searched further under a
   fixed 8,000,000-node budget for shorter solutions, and the original
   orientation gets another 4,000,000 nodes when the cube is still longer
   than 17 moves.
3. **Deterministic budgets.** Every budget is counted in search nodes, never
   in wall-clock time, so repeated executions produce byte-identical output.

Practice-set result (kit scorer, verified locally): **673,365**, 10/10 cubes
solved — lengths 16, 19, 21, 20, 17, 20, 21, 19, 20, 21. Runtime ~16 s of CPU
for the whole set, inside the 60 s wall budget.

The cubie model and two-phase tables are Kociemba's algorithm as cubejs
1.3.2 implements it (MIT; see NOTICE), the same public code the kit's house
baseline derives from.
