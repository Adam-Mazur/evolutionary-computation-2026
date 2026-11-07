# Assignment 5: The use of move evaluations (deltas) from previous iterations in local search

Team:

- Adam Mazur 160297
- Jakub Jęsiek 160312

## Problem description

We are given three columns of integers with a row for each node. The first two columns contain x and y coordinates of the node positions in a plane. The third column contains node costs. The goal is to select exactly 50% of the nodes (if the number of nodes is odd we round the number of nodes to be selected up) and form a Hamiltonian cycle (closed path) through this set of nodes such that the sum of the total length of the path plus the total cost of the selected nodes is minimized.

The distances between nodes are calculated as Euclidean distances rounded mathematically to integer values. The distance matrix is calculated just after reading an instance and then only the distance matrix (no node coordinates) is accessed by the optimization methods.

## Implemented algorithms

### Solution representation, moves and deltas

We use the neighborhood that was the best in assignment 3: inter-route moves and two-edges exchange. In assignment 3, from random starting solutions two-edges exchange was clearly better than two-nodes exchange (TSPA: about 76.2k vs 88-90k, TSPB: about 52.6-53.0k vs 64-66k), see the tables below.

A solution is kept as two arrays: `sol` - the selected nodes in the order of the cycle, and `unsel` - the nodes that are not selected. The neighborhood is made of two kinds of moves:

- Inter-route move - exchange of a selected node `u = sol[i]` with a not selected node `v = unsel[k]`. `v` takes the place of `u` in the cycle. There are 100 * 100 = 10000 such moves.
- Intra-route move - two-edges exchange - edges `(sol[i], sol[i+1])` and `(sol[j], sol[j+1])` are replaced with `(sol[i], sol[j])` and `(sol[i+1], sol[j+1])`, which means reversing `sol[i+1..j]` (100 * 97 / 2 = 4850 moves, pairs of edges with a common node are skipped because they do not change the solution).

The local search uses only the deltas of the objective function. The neighbor solution is never built:

```
inter (u -> v), p and n are the neighbours of u:
    delta = d(p, v) + d(v, n) - d(p, u) - d(u, n) + cost(v) - cost(u)

two-edges exchange, removed (a1, a2), (b1, b2), added (a1, b1), (a2, b2):
    delta = d(a1, b1) + d(a2, b2) - d(a1, a2) - d(b1, b2)
```

### Steepest local search (baseline)

The same as in assignments 3 and 4. In each iteration all 14850 moves of both kinds are evaluated and the best one is performed.

```
SteepestLS(sol, unsel):
    repeat
        best_delta = 0, best_move = none
        for each inter-route move m:
            if delta(m) < best_delta: best_delta, best_move = delta(m), m
        for each two-edges exchange m:
            if delta(m) < best_delta: best_delta, best_move = delta(m), m
        if best_move is none:
            return sol
        apply best_move to sol, unsel
```

### Moves saved in the list of improving moves (LM)

A move saved in LM cannot be described by positions in `sol`, because positions change after every performed move (e.g. a two-edges exchange reverses a part of `sol`). So a saved move is described by nodes - by the edges that it removes:

- Inter-route move `(n1, n2, n3, n4)`: `n1 - n2 - n3` are consecutive nodes of the cycle, `n2` is replaced with the not selected node `n4`. Removed edges `(n1, n2)` and `(n2, n3)`, added edges `(n1, n4)` and `(n4, n3)`.
- Two-edges exchange `(n1, n2, n3, n4)`: removed edges `n1 -> n2` and `n3 -> n4` (with the saved direction), added edges `(n1, n3)` and `(n2, n4)`.

The delta of such a move depends only on its four nodes, so it is the same in every solution in which the move can be applied. It is calculated once, when the move is evaluated, and saved in LM together with the move.

In the current solution we keep `pos[x]` - the position of the node `x` in `sol` (or in `unsel`) and `selected[x]`, so the direction of an edge is checked in O(1):

```
EdgeDir(x, y):
    if x or y is not selected: return 0
    if next(x) == y: return +1     # edge x -> y in the current direction
    if prev(x) == y: return -1     # edge y -> x
    return 0                       # there is no edge (x, y)
```

When we browse moves from LM, there are 3 situations (as in the lecture):

```
Check(m):
    inter-route move (n1, n2, n3, n4):
        if n4 is selected or EdgeDir(n1, n2) == 0 or EdgeDir(n2, n3) == 0:
            return REMOVE
        return APPLY
    two-edges exchange (n1, n2, n3, n4):
        e1 = EdgeDir(n1, n2), e2 = EdgeDir(n3, n4)
        # a removed edge no longer exists -> remove the move from LM
        if e1 == 0 or e2 == 0: return REMOVE
        # same relative direction (n1 -> n2 and n3 -> n4, or both reversed)
        # -> apply the move and remove it from LM
        if e1 == e2: return APPLY
        # different relative direction -> not applicable now,
        # leave the move in LM and browse LM further
        return KEEP
```

In a different relative direction (e.g. `n1 -> n2` and `n4 -> n3`) the move would split the cycle into two cycles, so it cannot be applied now, but it can be applied after another move reverses the part of the cycle between the two edges. For an inter-route move the direction does not matter - both removed edges have the common node `n2`, so they always have the same relative direction. If the node `n4` was added to the cycle, the move is removed (it is evaluated again later: in the alternative version by the next `EvaluateAll`, in the version with new moves when `n4` leaves the cycle). An applicable move is performed like this (`pos` and `selected` are updated as well):

```
Apply(m):
    inter-route move (n1, n2, n3, n4):
        i := pos[n2], k := pos[n4]
        sol[i] := n4, unsel[k] := n2
    two-edges exchange (n1, n2, n3, n4):
        # first nodes of the two removed edges in the current direction
        if EdgeDir(n1, n2) == +1: x, y := pos[n1], pos[n3]
        else:                     x, y := pos[n2], pos[n4]
        reverse sol[min(x, y) + 1 .. max(x, y)]
```

In both cases of the two-edges exchange this removes the two edges and adds `(n1, n3)` and `(n2, n4)`.

**Moves with relatively inverted edges.** When moves are evaluated, for every pair of edges `a1 -> a2`, `b1 -> b2` without a common node both ways of reconnecting them are evaluated:

- `(a1, a2, b1, b2)` - adds `(a1, b1)`, `(a2, b2)`, applicable now,
- `(a1, a2, b2, b1)` - the second edge relatively inverted, adds `(a1, b2)`, `(a2, b1)`, not applicable now (KEEP), but it can become applicable later.

Both are added to LM if they are improving. This is done also for the initial solution - all applicable moves and all moves with relatively inverted edges are evaluated:

```
EvaluateAll(sol):                                 # returns the improving moves
    for each position i, u := sol[i], p := prev(u), n := next(u):
        for each not selected node v:
            add (p, u, n, v) if d(p, v) + d(v, n) - d(p, u) - d(u, n) + cost(v) - cost(u) < 0
    for each pair of edges a1 -> a2, b1 -> b2 without a common node:
        removed := d(a1, a2) + d(b1, b2)
        add (a1, a2, b1, b2) if d(a1, b1) + d(a2, b2) - removed < 0       # applicable
        add (a1, a2, b2, b1) if d(a1, b2) + d(a2, b1) - removed < 0       # inverted
```

`EvaluateAll` evaluates 10000 inter-route moves and 2 * 4850 two-edges exchanges, i.e. 19700 moves.

**LM data structure.** LM is a binary heap (min-heap) of int64 keys `delta * 2^32 + id`, where `id` is the index of the move in the table of saved moves. So LM is browsed from the best move to the worst one, ties are broken by the order of evaluation. Browsing pops moves from the heap: REMOVE moves are dropped, KEEP moves are put aside and pushed back after the browsing, the first APPLY move is performed.

### Steepest local search with LM - alternative version (advised in the task)

This is the alternative algorithm from the task description:

```
SteepestLS_LM_Alternative(sol, unsel):
    LM := improving moves of EvaluateAll(sol)    # applicable + relatively inverted
    performed := 0                                # moves since the last EvaluateAll
    repeat
        for moves m from LM starting from the best until an applicable move is found:
            if Check(m) == REMOVE: remove m from LM
            (if Check(m) == KEEP: leave m in LM)
        if an applicable move m has been found:
            sol := m(sol), remove m from LM, performed := performed + 1
        else if performed == 0:
            return sol                            # local optimum
        else:
            LM := improving moves of EvaluateAll(sol), performed := 0
```

Before evaluating all moves again we clear LM. At this moment LM contains only KEEP moves (all others were removed or performed), and they are added again by `EvaluateAll`, because it also evaluates the moves with relatively inverted edges - so nothing is lost and LM does not contain the same move twice. The stopping condition "until LM is empty" from the task cannot be used directly: in a local optimum LM still contains improving moves with relatively inverted edges (which are not applicable), so it never becomes empty. So we stop when the evaluation of all moves gave no applicable improving move - then the solution is a local optimum of the whole neighborhood.

This version does not work exactly like the standard steepest local search: after a move is performed, the moves that became possible because of the new edges are not in LM until the next `EvaluateAll`, so it performs the best of the remaining old moves, which is not always the best move of the neighborhood.

### Steepest local search with LM - new moves evaluated after each move

The second version is the first algorithm from the lecture ("evaluate all new moves and add improving moves to LM"). All moves are evaluated only once, for the starting solution. After each performed move only the new moves are evaluated:

```
SteepestLS_LM_New(sol, unsel):
    LM := improving moves of EvaluateAll(sol)
    repeat
        for moves m from LM starting from the best until an applicable move is found:
            if Check(m) == REMOVE: remove m from LM
        if no applicable move has been found:
            return sol                            # local optimum
        sol := m(sol), remove m from LM
        add improving moves of EvaluateNew(m, sol) to LM

EvaluateNew(m, sol):                              # sol is the solution after m
    if m is a two-edges exchange that reversed sol[i+1..j]:
        new edges: (sol[i], sol[i+1]) and (sol[j], sol[j+1])
        two-edges exchanges of each new edge with every other edge without a common node
            (both reconnections, the pair of the two new edges only once)
        inter-route moves replacing each of sol[i], sol[i+1], sol[j], sol[j+1]
            (nodes with new neighbours) with every not selected node
    if m is an inter-route move that replaced u with v at position i:
        new edges: (sol[i-1], v) and (v, sol[i+1])
        two-edges exchanges of each new edge with every other edge without a common node
            (both reconnections)
        inter-route moves replacing each of sol[i-1], v, sol[i+1] with every not selected
            node (u included)
        inter-route moves putting u in place of every other selected node
```

`EvaluateNew` evaluates 2 * 2 * 97 + 3 * 100 + 97 = 785 moves after an inter-route move and 2 * 97 + 2 * 96 + 4 * 100 = 786 moves after a two-edges exchange, compared to 14850 moves in one iteration of the baseline.

This is enough: the delta of a saved move depends only on its nodes. A two-edges exchange whose both removed edges existed before `m` was evaluated earlier in both relative directions, so if it is improving it is already in LM (moves are removed from LM only when one of their edges disappears - if the edge appears again later, it is a new edge and the move is evaluated again). An inter-route move whose removed edges existed before `m` and whose node `n4` was not selected is also already in LM. All other moves remove a new edge, replace a node with new neighbours, or insert the node `u` removed by `m`, and these are evaluated by `EvaluateNew`. So LM always contains all improving moves of the current solution, and the best applicable move in LM is the best move of the whole neighborhood. Moves are removed from LM lazily (when they are checked), so a move can be in LM twice (e.g. its edge disappeared and appeared again) - this does not change the result, after one copy is performed the other one is removed when it is checked. This version therefore performs exactly the same moves as the baseline steepest local search (up to ties between moves with equal deltas), which we checked in the experiment (see "Check of LM against the full neighborhood").

### Implementation details

All methods are implemented with numba. Small helper functions that do not allocate memory (deltas, `EdgeDir`, `Check`, heap operations, ...) are compiled with the numba option `_nrt=False` (no reference counting). Without it numba adds atomic increments and decrements of the reference counters of all array arguments to every call of a helper function with branches, which made one check of a move from LM about 13 times slower (115 ns instead of 9 ns, measured in the notebook). In the steepest local search the kind of intra-route moves is now checked outside the loop over moves (in assignment 3 it was checked for each move). These changes are used for all methods (also the ones from the previous assignments), they do not change the results, only the running times.

The optional combination of LM with candidate moves was not implemented - LM is used separately from candidate moves, as required.

### Starting solutions

- Random - the same 200 random solutions as in the "Random" row of the tables (the same as in assignments 3 and 4). The baseline and both LM versions start from the same solutions.

### Methods from the previous assignments

The tables also include all methods from the previous assignments (their pseudocode is in the previous reports):

- Random solution, nearest neighbor (end only, any position), greedy cycle (assignment 1).
- Greedy 2-regret and weighted 2-regret (2-regret + best change, equal weights), based on NN (any position) and on greedy cycle (assignment 2).
- Steepest and greedy local search with two-nodes or two-edges exchange (plus inter-route moves), from random or greedy starting solutions (assignment 3). Greedy start: the best construction heuristic for the instance (weighted 2-regret based on greedy cycle for TSPA, weighted 2-regret based on NN any position for TSPB) started from each of the 200 nodes. Greedy LS browses all moves in a uniformly random order (lazy Fisher-Yates shuffle).
- Steepest local search with candidate moves (10 nearest nodes by `d(a, b) + cost(b)`), random start (assignment 4).

## Results

Each method was run 200 times on each instance. Greedy construction heuristics and local search with greedy starting solutions were started once from every node. The tables show `average (min – max)`.

All methods were implemented with numba, compiled before the measurements and timed in the same way, so the running times can be compared. The running time of the local search includes building the starting solution. Determining the nearest nodes for candidate moves takes about 1.2 ms (once for each instance) and it is not included. Times were measured on an Intel Core i5-13450HX. All methods were run again for this report. The objective values of all previous methods are exactly the same as in the previous reports (same starting solutions, same random seeds). The running times are different: assignment 4 was measured on a different computer, and the steepest local search from assignment 3 is much faster because of the implementation details described above (e.g. with two-edges exchange from random start: 16.3 ms in assignment 3, 4.9 ms now). The other methods have similar times as in assignment 3 (the construction heuristics and greedy local search are even about 5-50% slower now, which shows how much the times depend on the current state of the computer). The running times vary between executions of the notebook (we executed it several times, the mean times of the same method differed by up to about 20%), so small differences of the times should not be interpreted.

### Objective function

| Method | TSPA | TSPB |
|---|---|---|
| Random | 262874.39 (238989 – 290456) | 206009.68 (185119 – 225987) |
| NN (end only) | 87476.63 (84362 – 90075) | 59397.34 (56007 – 63166) |
| NN (any position) | 74346.96 (72328 – 77022) | 59475.50 (52915 – 66164) |
| Greedy cycle | 73792.87 (72590 – 75345) | 59777.50 (55655 – 63736) |
| 2-regret (NN any position) | 121360.29 (110950 – 135771) | 73649.84 (68761 – 79756) |
| 2-regret (greedy cycle) | 120378.76 (112806 – 128089) | 72484.84 (68150 – 77274) |
| Weighted 2-regret (NN any position) | 75549.36 (72419 – 78504) | 55698.94 (50485 – 61406) |
| Weighted 2-regret (greedy cycle) | 73349.74 (72011 – 75532) | 57766.23 (52906 – 63326) |
| Steepest LS, two-nodes exchange, random start | 90055.08 (82625 – 101632) | 65763.93 (58035 – 72736) |
| Steepest LS, two-nodes exchange, greedy start | 73018.38 (71955 – 74861) | 54292.94 (49978 – 61265) |
| **Steepest LS, two-edges exchange, random start (baseline)** | 76199.78 (74209 – 79975) | 52570.36 (50165 – 56169) |
| Steepest LS, two-edges exchange, greedy start | 73000.46 (71955 – 74861) | 53091.99 (49346 – 60354) |
| Greedy LS, two-nodes exchange, random start | 87822.45 (81875 – 96510) | 63957.56 (57907 – 70477) |
| Greedy LS, two-nodes exchange, greedy start | 73020.53 (71955 – 74861) | 54280.90 (49913 – 61265) |
| Greedy LS, two-edges exchange, random start | 76232.96 (73847 – 79046) | 52991.80 (50522 – 55816) |
| Greedy LS, two-edges exchange, greedy start | 72979.98 (71955 – 74861) | 53151.48 (49595 – 60357) |
| Steepest LS, candidate moves, random start | 80148.18 (76513 – 85021) | 52669.16 (50378 – 55491) |
| **Steepest LS, LM, alternative version, random start** | 76106.55 (73779 – 79847) | 52528.90 (50504 – 55624) |
| **Steepest LS, LM, new moves after each move, random start** | 76199.62 (74209 – 79975) | 52584.74 (50165 – 55711) |

### Running time (ms)

| Method | TSPA | TSPB |
|---|---|---|
| Random | 0.012 (0.007 – 0.090) | 0.008 (0.007 – 0.051) |
| NN (end only) | 0.020 (0.015 – 0.057) | 0.019 (0.015 – 0.058) |
| NN (any position) | 1.268 (1.180 – 1.891) | 1.232 (1.179 – 2.181) |
| Greedy cycle | 1.093 (1.037 – 1.790) | 1.121 (1.042 – 1.909) |
| 2-regret (NN any position) | 1.256 (1.182 – 2.403) | 1.260 (1.184 – 2.656) |
| 2-regret (greedy cycle) | 1.063 (1.036 – 1.302) | 1.135 (1.036 – 1.809) |
| Weighted 2-regret (NN any position) | 1.232 (1.178 – 2.127) | 1.454 (1.187 – 3.117) |
| Weighted 2-regret (greedy cycle) | 1.090 (1.036 – 2.629) | 1.108 (1.042 – 1.793) |
| Steepest LS, two-nodes exchange, random start | 8.302 (6.871 – 11.172) | 8.341 (6.466 – 17.595) |
| Steepest LS, two-nodes exchange, greedy start | 1.390 (1.155 – 2.602) | 2.164 (1.442 – 4.824) |
| **Steepest LS, two-edges exchange, random start (baseline)** | 4.859 (3.994 – 7.422) | 5.297 (4.599 – 6.721) |
| Steepest LS, two-edges exchange, greedy start | 1.310 (1.137 – 2.274) | 2.011 (1.548 – 2.623) |
| Greedy LS, two-nodes exchange, random start | 4.021 (2.321 – 7.718) | 4.102 (2.359 – 8.339) |
| Greedy LS, two-nodes exchange, greedy start | 2.121 (1.558 – 3.627) | 3.091 (1.932 – 5.293) |
| Greedy LS, two-edges exchange, random start | 2.578 (1.604 – 4.463) | 2.770 (1.742 – 5.276) |
| Greedy LS, two-edges exchange, greedy start | 2.050 (1.503 – 3.225) | 2.905 (1.877 – 5.433) |
| Steepest LS, candidate moves, random start | 1.699 (1.499 – 2.121) | 1.703 (1.509 – 2.325) |
| **Steepest LS, LM, alternative version, random start** | 1.285 (1.067 – 1.886) | 1.267 (1.056 – 1.937) |
| **Steepest LS, LM, new moves after each move, random start** | 1.612 (1.366 – 2.147) | 1.564 (1.323 – 2.061) |

Average speed-up relative to the baseline: LM alternative version 3.78 (TSPA) and 4.18 (TSPB), LM with new moves 3.01 and 3.39, candidate moves 2.86 and 3.11.

Cost of the basic operations (measured in the notebook on TSPA): one check of a move from LM 8.8 ns (115.3 ns if compiled with reference counting), `EvaluateAll` of a random solution (19700 moves) 0.110 ms, one delta evaluation in the baseline 2.4 ns (running time divided by the number of evaluated moves).

### Number of moves

Average number of performed moves and of evaluated moves (deltas calculated) in one run of the local search:

| Method | TSPA moves | TSPA evaluated | TSPB moves | TSPB evaluated |
|---|---|---|---|---|
| Steepest LS, two-nodes exchange, random start | 154.8 | 2328762 | 150.8 | 2269784 |
| Steepest LS, two-nodes exchange, greedy start | 3.3 | 64659 | 10.5 | 171327 |
| **Steepest LS, two-edges exchange, random start (baseline)** | 133.0 | 1990568 | 132.8 | 1987450 |
| Steepest LS, two-edges exchange, greedy start | 3.3 | 63706 | 14.3 | 227205 |
| Greedy LS, two-nodes exchange, random start | 418.2 | 143928 | 415.9 | 134677 |
| Greedy LS, two-nodes exchange, greedy start | 4.3 | 33088 | 15.4 | 53172 |
| Greedy LS, two-edges exchange, random start | 417.9 | 96980 | 418.1 | 96878 |
| Greedy LS, two-edges exchange, greedy start | 4.5 | 33244 | 26.3 | 63418 |
| Steepest LS, candidate moves, random start | 124.9 | 226703 | 131.3 | 233449 |
| **Steepest LS, LM, alternative version, random start** | 153.7 | 173754 | 151.5 | 180058 |
| **Steepest LS, LM, new moves after each move, random start** | 133.1 | 124255 | 132.7 | 123944 |

LM in more detail - average number of moves checked in LM (`Check` calls), of evaluations of all moves (`EvaluateAll`) and of performed moves that were saved with relatively inverted edges (not applicable when they were evaluated) in one run:

| Method | TSPA checked in LM | TSPA evaluations of all moves | TSPA performed inverted | TSPB checked in LM | TSPB evaluations of all moves | TSPB performed inverted |
|---|---|---|---|---|---|---|
| Steepest LS, LM, alternative version, random start | 12246 | 8.8 | 32.7 | 11964 | 9.1 | 29.0 |
| Steepest LS, LM, new moves after each move, random start | 15140 | 1.0 | 25.2 | 14520 | 1.0 | 23.9 |

After `EvaluateAll` of a random starting solution LM contains on average 9922 improving moves on TSPA (5051 inter-route, about 2400 applicable two-edges exchanges and about 2400 two-edges exchanges with relatively inverted edges) and 9789 on TSPB (4971 inter-route, about 2400 + 2400 two-edges exchanges).

### Check of LM against the full neighborhood

Both LM versions were run again (not timed) on the same 200 starting solutions, saving every performed move. Then the moves were performed again from the starting solution, and before each of them the best delta of the whole neighborhood (all 14850 moves, as in one iteration of the baseline) was computed. For every move we checked that it is applicable, that its saved delta is equal to the change of the objective computed from scratch, and that it is not better than the best delta. At the end the solution must be a local optimum of the whole neighborhood (all checks passed). The table shows how many performed moves had the best delta of the whole neighborhood, and in how many runs the final solution is the same as the one of the baseline started from the same solution (the same set of edges):

| Method | TSPA performed moves | TSPA best in neighborhood | TSPA same result as baseline | TSPB performed moves | TSPB best in neighborhood | TSPB same result as baseline |
|---|---|---|---|---|---|---|
| Steepest LS, LM, alternative version, random start | 30739 | 10707 (34.8%) | 0 / 200 | 30292 | 11351 (37.5%) | 0 / 200 |
| Steepest LS, LM, new moves after each move, random start | 26618 | 26618 (100.0%) | 173 / 200 | 26539 | 26539 (100.0%) | 171 / 200 |

Comparison with the baseline run by run (the same starting solution): number of runs in which the method gives a better / equal / worse objective than the baseline, the mean difference of the objective (method - baseline) and the p-value of the Wilcoxon signed-rank test of the paired results (runs with equal results are left out):

| Method | TSPA better / equal / worse | TSPA mean difference | TSPA Wilcoxon p-value | TSPB better / equal / worse | TSPB mean difference | TSPB Wilcoxon p-value |
|---|---|---|---|---|---|---|
| Steepest LS, candidate moves, random start | 3 / 0 / 197 | 3948.4 | 1.77e-34 | 92 / 0 / 108 | 98.8 | 0.169 |
| Steepest LS, LM, alternative version, random start | 104 / 0 / 96 | -93.23 | 0.297 | 99 / 0 / 101 | -41.47 | 0.573 |
| Steepest LS, LM, new moves after each move, random start | 11 / 176 / 13 | -0.16 | 0.764 | 8 / 176 / 16 | 14.37 | 0.0487 |

## Visualization

The plots show the best solution of the baseline and of both LM versions for each instance. Gray dots are nodes that were not picked. Picked nodes are colored by their cost (one color scale for all plots of an instance), and bigger dots mean higher cost. The best solutions of the baseline and of LM with new moves are the same solutions (both methods found them from the same starting solution, performing the same moves), so the first and the third row are identical. The plots and the best solutions of the methods from the previous assignments are in the previous reports (their best solutions did not change).

![Best solutions](solutions.png)

## Best solutions

The best solutions of the baseline and of LM with new moves are identical (see above).

### Steepest LS, two-edges exchange, random start (baseline)

TSPA (74209):

187, 30, 141, 87, 98, 114, 181, 135, 73, 45, 67, 144, 53, 140, 84, 131, 36, 177, 179, 52, 143, 33, 9, 54, 194, 8, 174, 176, 72, 134, 58, 192, 158, 138, 182, 57, 151, 150, 106, 42, 89, 107, 88, 78, 193, 153, 170, 159, 130, 93, 47, 147, 101, 29, 178, 184, 59, 1, 169, 50, 3, 85, 142, 164, 186, 136, 39, 115, 112, 139, 51, 16, 35, 156, 185, 102, 28, 180, 132, 76, 71, 157, 91, 80, 48, 31, 108, 152, 100, 123, 49, 60, 116, 149, 63, 168, 97, 127, 171, 2

TSPB (50165):

184, 3, 46, 72, 117, 8, 120, 133, 136, 172, 160, 69, 21, 183, 30, 130, 38, 47, 140, 154, 97, 155, 71, 141, 40, 60, 157, 45, 134, 175, 174, 1, 132, 29, 6, 115, 170, 125, 177, 158, 145, 28, 149, 116, 147, 42, 121, 198, 96, 48, 156, 89, 57, 190, 70, 81, 94, 105, 187, 18, 196, 114, 148, 10, 90, 129, 127, 80, 182, 153, 110, 2, 14, 20, 74, 171, 99, 192, 54, 162, 104, 185, 76, 27, 66, 67, 24, 34, 152, 181, 179, 87, 82, 51, 85, 59, 73, 167, 151, 122

### Steepest LS, LM, alternative version, random start

TSPA (73779):

97, 127, 69, 129, 104, 171, 2, 189, 187, 141, 87, 98, 114, 135, 73, 45, 140, 53, 58, 192, 158, 182, 57, 107, 88, 78, 193, 153, 170, 146, 159, 130, 47, 147, 50, 3, 169, 1, 101, 29, 178, 184, 136, 164, 85, 93, 113, 89, 42, 151, 106, 150, 174, 176, 72, 134, 84, 131, 54, 9, 33, 36, 177, 179, 52, 144, 67, 16, 51, 156, 35, 185, 28, 180, 132, 76, 71, 157, 91, 38, 80, 48, 31, 60, 116, 149, 63, 168, 11, 49, 108, 152, 100, 123, 160, 83, 90, 162, 30, 161

TSPB (50504):

179, 87, 82, 51, 167, 73, 59, 85, 40, 60, 157, 45, 134, 175, 71, 155, 197, 132, 29, 6, 180, 115, 170, 125, 177, 65, 145, 28, 149, 158, 154, 140, 47, 38, 21, 30, 130, 121, 198, 58, 96, 48, 156, 89, 72, 46, 117, 120, 133, 136, 172, 160, 69, 151, 184, 3, 27, 135, 76, 185, 79, 57, 104, 194, 190, 70, 81, 94, 105, 61, 196, 114, 148, 10, 78, 54, 162, 192, 127, 80, 52, 129, 90, 153, 20, 14, 118, 110, 93, 2, 74, 17, 171, 99, 31, 67, 24, 34, 152, 181

### Steepest LS, LM, new moves after each move, random start

TSPA (74209):

187, 30, 141, 87, 98, 114, 181, 135, 73, 45, 67, 144, 53, 140, 84, 131, 36, 177, 179, 52, 143, 33, 9, 54, 194, 8, 174, 176, 72, 134, 58, 192, 158, 138, 182, 57, 151, 150, 106, 42, 89, 107, 88, 78, 193, 153, 170, 159, 130, 93, 47, 147, 101, 29, 178, 184, 59, 1, 169, 50, 3, 85, 142, 164, 186, 136, 39, 115, 112, 139, 51, 16, 35, 156, 185, 102, 28, 180, 132, 76, 71, 157, 91, 80, 48, 31, 108, 152, 100, 123, 49, 60, 116, 149, 63, 168, 97, 127, 171, 2

TSPB (50165):

184, 3, 46, 72, 117, 8, 120, 133, 136, 172, 160, 69, 21, 183, 30, 130, 38, 47, 140, 154, 97, 155, 71, 141, 40, 60, 157, 45, 134, 175, 174, 1, 132, 29, 6, 115, 170, 125, 177, 158, 145, 28, 149, 116, 147, 42, 121, 198, 96, 48, 156, 89, 57, 190, 70, 81, 94, 105, 187, 18, 196, 114, 148, 10, 90, 129, 127, 80, 182, 153, 110, 2, 14, 20, 74, 171, 99, 192, 54, 162, 104, 185, 76, 27, 66, 67, 24, 34, 152, 181, 179, 87, 82, 51, 85, 59, 73, 167, 151, 122

## Solution checker

All best solutions were checked with the provided solution checker (Solution checker.xlsx): the best solutions of all 19 methods on both instances (38 solutions, also the ones of the methods from the previous assignments) were put into the sheet of the instance, the sheet was recalculated, and in all 38 cases the objective value of the checker is equal to ours.

Additional checks in the notebook (cells "Solution check" and "Check of LM against the full neighborhood"):

- each best solution has 100 distinct nodes from 0..199 and its objective recomputed from scratch with plain loops is equal to the reported one,
- for every run of every local search the starting objective plus the sum of the deltas of the performed moves is equal to the final objective computed from scratch,
- the best solutions of all local search methods are local optima: every neighbor solution was built explicitly and its objective computed from scratch, without the delta functions and the move lists of the local search (for candidate moves only the neighbors that add a candidate edge),
- for both LM versions every performed move in all 200 runs on both instances was replayed and compared with the whole neighborhood (see above).

## Source code

https://github.com/Adam-Mazur/evolutionary-computation-2026 (this assignment: `a5/main.ipynb`). The instance files `TSPA.csv` and `TSPB.csv` (provided with the task, not in the repository) are read from the root of the repository or from `data/`.

## Conclusions

- Both versions of LM give the same quality as the baseline steepest local search and are 3-4 times faster. The alternative version: 1.29 ms vs 4.86 ms on TSPA and 1.27 ms vs 5.30 ms on TSPB (3.8-4.2 times faster). The version with new moves: 1.61 ms and 1.56 ms (3.0-3.4 times faster). The alternative version is also faster than candidate moves from assignment 4 (1.70 ms on both instances), the version with new moves is about as fast as candidate moves (5-8% faster, which is within the variation of the times between executions). Both are faster than greedy local search (greedy LS, two-edges exchange, random start: 2.58 and 2.77 ms).
- The version with new moves evaluated after each move is exactly the steepest local search: in all 26618 (TSPA) and 26539 (TSPB) performed moves the move had the best delta of the whole neighborhood. In 173 and 171 of 200 runs it ends in the same solution as the baseline. In the other runs at some iteration there were two or more best moves with the same delta (the distances are integers) and LM chose a different one than the baseline (the baseline takes the first one in its loop order, LM the one evaluated first). After that the runs continue differently, and the results differ in 24 runs on each instance (mean 76199.62 vs 76199.78 on TSPA, 52584.74 vs 52570.36 on TSPB). On TSPA the Wilcoxon test gives p = 0.76. On TSPB p = 0.049 (8 runs better, 16 worse), but this comes only from the choice between moves with equal deltas, which is arbitrary in both methods, and with 6 tests in the table it is not significant after the Bonferroni correction (0.05 / 6 = 0.008).
- The alternative version performs the best move of the whole neighborhood only in about 35-38% of the iterations, because the moves that use the new edges are not in LM until the next evaluation of all moves. So, like greedy local search, it makes smaller steps and more moves (152-154 vs 133), but the final quality is the same as the baseline: it is better in 104 and 99 of 200 runs, the mean difference is -93 and -41 (about -0.1%) and the Wilcoxon test does not show a difference (p = 0.30 and 0.57). It never ends in the same solution as the baseline.
- The number of evaluated moves drops much more than the time: the version with new moves evaluates 16 times fewer moves (124k vs 1.99M), the alternative version 11 times fewer (174k vs 1.99M), but the time drops only 3-4 times. The rest of the time is spent on managing LM: after `EvaluateAll` of a random solution LM has about 9800-9900 improving moves, most of them stop being applicable after a few moves, but each of them has to be popped from the heap and checked once. There are 12-15k checks in one run, about 80-115 for each performed move. One check costs about 9 ns (plus the heap pop), while one delta evaluation in the simple loops of the baseline costs only 2.4 ns. This is why the alternative version is faster although it evaluates more moves: it evaluates all moves only about 9 times per run in simple loops (`EvaluateAll` of a random solution takes 0.11 ms, later fewer moves are improving and saved), builds the heap at once in linear time, and checks fewer moves in LM (12k vs 15k). With 100 selected nodes evaluating all moves is cheap; for larger instances we expect a bigger gain of LM, because the version with new moves evaluates O(n) moves per iteration instead of O(n^2).
- The moves with relatively inverted edges are important: about 24-33 of the 133-154 moves performed in one run (about 18-21%) were saved in LM when they were not applicable (relatively inverted edges) and were applied later, after another move reversed a part of the cycle. Without saving them, the version with new moves would miss these moves (they are not new moves when they become applicable), so it would not be equivalent to the steepest local search, and the alternative version would find them only at the next evaluation of all moves.
- Compared to candidate moves (assignment 4), LM does not change the quality: candidate moves were worse than the baseline in 197 of 200 runs on TSPA (mean +3948, Wilcoxon p < 0.001), because some improving moves are never evaluated, while LM keeps all improving moves (or, in the alternative version, finds them at the next evaluation of all moves). The speed-up of both mechanisms is similar on these instances (2.9-4.2 times).
