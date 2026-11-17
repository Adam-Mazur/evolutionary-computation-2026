# Assignment 7: Large neighborhood search (LNS)

Team:

- Adam Mazur 160297
- Jakub Jęsiek 160312

## Problem description

We are given three columns of integers with a row for each node. The first two columns contain x and y coordinates of the node positions in a plane. The third column contains node costs. The goal is to select exactly 50% of the nodes (if the number of nodes is odd we round the number of nodes to be selected up) and form a Hamiltonian cycle (closed path) through this set of nodes such that the sum of the total length of the path plus the total cost of the selected nodes is minimized.

The distances between nodes are calculated as Euclidean distances rounded mathematically to integer values. The distance matrix is calculated just after reading an instance and then only the distance matrix (no node coordinates) is accessed by the optimization methods.

## Implemented algorithms

### Local search

MSLS, ILS and LNS use the same local search: steepest local search with the list of improving moves (LM), alternative version, from assignment 5. It was the fastest version and it gives the same quality as the basic steepest local search.

- Neighborhood: inter-route node exchange and intra-route two-edges exchange.
- A solution is kept as two arrays: `sol` (the cycle) and `unsel` (the nodes that are not selected).

### Large neighborhood search (LNS)

```
LNS(Destroy, use_ls, time_limit):
    x := random solution
    x := LocalSearch(x)
    while running time < time_limit
        y := Destroy(x)                     (a cycle with 70 nodes)
        y := Repair(y)                      (a cycle with 100 nodes)
        if use_ls: y := LocalSearch(y)
        if f(y) < f(x): x := y
    return x
```

- 6 versions: 3 destroy operators, each with (`use_ls = true`) and without the local search after the repair.
- The local search is always applied to the starting solution, also in the versions without the local search.
- `time_limit` is the average running time of MSLS on the same instance.
- The time is checked before each iteration, so the last iteration is always finished.
- Only better solutions are accepted, so `x` is always the best solution found so far.

### Destroy operators

Each operator removes 30 of the 100 nodes of the cycle (30%). It only chooses positions in the cycle (positions are taken modulo 100); it does not look at the distances or the costs.

**1. Random nodes**

```
DestroyRandomNodes(x):
    P := 30 different random positions
    return RemovePositions(x, P)
```

**2. One subpath**

```
DestroyOneSubpath(x):
    s := random position
    return RemovePositions(x, {s, s+1, ..., s+29})
```

**3. 3-5 subpaths**

```
DestroySubpaths(x):
    k := random number from {3, 4, 5}                 (number of subpaths)
    (l_1, ..., l_k) := RandomSplit(30, k)             (lengths of the subpaths)
    (g_1, ..., g_k) := RandomSplit(70, k)             (numbers of kept nodes after each subpath)
    i := random position
    P := {}
    for t = 1..k
        add the positions i, i+1, ..., i + l_t - 1 to P
        i := i + l_t + g_t
    return RemovePositions(x, P)

RandomSplit(total, k):                                (k positive integers with the sum total)
    choose k - 1 different random numbers from 1..total-1 and sort them: c_1 < ... < c_(k-1)
    return (c_1, c_2 - c_1, ..., c_(k-1) - c_(k-2), total - c_(k-1))
```

The lengths `l_t` sum to 30 and the gaps `g_t` sum to 70, so the loop goes around the cycle exactly once. Every gap has at least one node, so the subpaths never touch and there are always exactly `k` of them.

**Removing the nodes** (common for the three operators):

```
RemovePositions(x, P):
    y := the nodes of x at the positions that are not in P, in the same order
    return y
```

The two neighbours of each removed subpath become neighbours, so `y` is again a closed cycle, with 70 nodes.

With random nodes some of the 30 positions are next to each other, so on average there are about 21 separate holes, most of them with one node. With 3-5 subpaths one subpath has 6-10 nodes on average.

### Repair operator

The repair operator is the greedy weighted 2-regret heuristic from assignment 2 with equal weights (`w_regret = w_greedy = 1`), started from the destroyed solution instead of one node. It adds 30 nodes. It can add any of the 130 nodes that are not in the destroyed cycle: the 30 removed ones and the 100 that were not selected. So the repair can change both the set of the selected nodes and their order.

We use the NN any position version (the choice is explained in the next section). The heuristic works on a path, so the cycle is first cut at a random place (the cut edge is removed):

```
Repair(y):                                            (y - a cycle with 70 nodes)
    cut y at a random edge                            (y is now a path p_1, ..., p_70)
    while y has fewer than 100 nodes                  (y = p_1, ..., p_m)
        for each node j that is not in y
            for each position of j in the path:
                before p_1:                         delta = d(j, p_1) + cost(j)
                after p_m:                          delta = d(p_m, j) + cost(j)
                between a = p_i and b = p_(i+1):    delta = d(a, j) + d(j, b) - d(a, b) + cost(j)
            best(j) := the lowest delta, second(j) := the second lowest delta
            score(j) := (second(j) - best(j)) - best(j)
        j* := the node with the highest score (ties: lower best(j), then lower index)
        put j* at its best position
    connect p_100 with p_1                            (y is a cycle with 100 nodes)
```

The greedy cycle version (used only in the comparison below) is the same without the cut: the positions are all edges of the cycle, also the edge `(p_m, p_1)`.

**Implementation.** The repair uses a faster version of the code from assignment 2: the best and the second best position of every node are saved, and after each insertion only the two new positions are evaluated (all positions only for the nodes whose saved position was used). It gives exactly the same solutions as the code from assignment 2 (checked in the notebook) and it is 3-4 times faster (measured for the greedy cycle version: one repair takes 0.10-0.14 ms instead of 0.43-0.48 ms).

### Choice of the repair heuristic

The task says to use the best greedy heuristic from the previous assignments. In our case it is not clear which one it is: the two best constructions are both the weighted 2-regret heuristic, and each of them is the best on one instance. The greedy cycle version is better on TSPA (mean 73350 vs 75549) and the NN any position version on TSPB (55699 vs 57766), see the table of the objective function. Also, a construction starts from one node and the repair starts from 70 nodes of a good solution, so the better construction does not have to be the better repair.

So we compared both heuristics directly as repair operators (pilot): all 6 versions of LNS, 10 runs for each instance, the same time limit as in the final experiment and other random seeds. Both heuristics use the same code, so the time of one repair is almost the same (the numbers of iterations differ by at most 5.3%). Mean objective:

| Destroy | LS | TSPA: greedy cycle | TSPA: NN any position | TSPB: greedy cycle | TSPB: NN any position |
|---|---|---|---|---|---|
| random nodes | no | 72209.20 | 72142.10 | 49263.80 | 49276.40 |
| random nodes | yes | 72024.40 | 71730.20 | 49062.70 | 48961.30 |
| one subpath | no | 72245.70 | 71957.60 | 49713.00 | 49347.60 |
| one subpath | yes | 72080.30 | 71646.70 | 49624.10 | 48369.50 |
| 3-5 subpaths | no | 71805.70 | 71704.60 | 48841.00 | 48573.10 |
| 3-5 subpaths | yes | 71722.00 | 71602.10 | 48744.50 | 48434.20 |

- NN any position has the better mean in 11 of 12 cases. The only exception is random nodes without LS on TSPB, where the difference is 13 (0.03%). In 7 of the 12 cases the difference is significant (Mann-Whitney U test, p < 0.05), always in favour of NN any position.
- This is the opposite of what we expected. The greedy cycle looked like the natural choice, because the destroyed solution is already a cycle and nothing has to be cut.
- The reason: the greedy cycle repair is deterministic and very often it just puts the removed nodes back. With the greedy cycle 5-48% of the iterations (depending on the version and the instance) ended with the same objective value as the current solution, with NN any position only 2-18%, less in all 12 cases. LNS accepts only better solutions, so such iterations are lost.
- With NN any position the place of the cut is random, so the repair is randomized too: the cut edge is removed, and a node put at the end of the path is evaluated with one edge only, so new nodes are added there more easily.
- The cost of the cut is that the edge that closes the cycle at the end is not seen by the heuristic. This is partly fixed by the local search: the advantage of NN any position is larger in the versions with LS.

**Chosen: weighted 2-regret on NN any position, with the cycle cut at a random edge.** This is the variant that the task describes for heuristics based on the nearest neighbor ("the destroy operator should break the cycle at a random or heuristically chosen place"). The weights are the same as in assignment 2 and were not tuned again.

### Methods from the previous assignments

- **MSLS** (assignment 6): 400 runs of the local search, each from a new random solution, the best local optimum is returned.
- **ILS** (assignment 6): the best version, with the segment replacement perturbation of size 4 (4 consecutive nodes of the cycle are replaced with 4 random not selected nodes).
- **Weighted 2-regret** on NN any position and on the greedy cycle (assignment 2), **steepest local search** with two-edges exchange from random and greedy starting solutions (assignment 3) and with LM (assignment 5).

## Results

- MSLS, ILS and LNS: 20 runs for each instance. Other methods: 200 runs (as in the previous reports).
- Run number `r` of ILS and of every LNS version starts from the same random solution.
- The tables show `average (min – max)`.
- Times were measured on an Intel Core i5-13450HX (one performance core). This is the computer from assignment 5, not the one from assignment 6 (AMD Ryzen 7 5700U, where MSLS took 1051 ms and 1068 ms). So MSLS and ILS were run again here, and all methods in the tables were measured on the same computer. The objective values of MSLS and of the older methods are exactly the same as in the previous reports. ILS makes more iterations here than in the report of assignment 6 (about 2440-2560 instead of 1400-1480), so its results are a little better.

### Objective function

| Method | TSPA | TSPB |
|---|---|---|
| Weighted 2-regret (NN any position) | 75549.36 (72419 – 78504) | 55698.94 (50485 – 61406) |
| Weighted 2-regret (greedy cycle) | 73349.74 (72011 – 75532) | 57766.23 (52906 – 63326) |
| Steepest LS, two-edges exchange, random start | 76199.78 (74209 – 79975) | 52570.36 (50165 – 56169) |
| Steepest LS, two-edges exchange, greedy start | 73000.46 (71955 – 74861) | 53091.99 (49346 – 60354) |
| Steepest LS with LM, two-edges exchange, random start | 76106.55 (73779 – 79847) | 52528.90 (50504 – 55624) |
| MSLS | 73604.65 (72949 – 74107) | 50231.95 (49835 – 50701) |
| ILS (segment replacement, size 4) | 71569.45 (71484 – 71753) | 48233.50 (48150 – 48609) |
| **LNS, random nodes, without LS** | 72150.45 (71582 – 73127) | 49115.10 (48295 – 49930) |
| **LNS, random nodes, with LS** | 72003.95 (71582 – 72588) | 48793.10 (48194 – 49490) |
| **LNS, one subpath, without LS** | 71951.70 (71657 – 72700) | 49316.35 (48717 – 50052) |
| **LNS, one subpath, with LS** | 71698.45 (71583 – 72152) | 48482.05 (48277 – 48929) |
| **LNS, 3-5 subpaths, without LS** | 71665.20 (71583 – 71848) | 48790.05 (48311 – 49837) |
| **LNS, 3-5 subpaths, with LS** | 71605.25 (71529 – 71704) | 48428.15 (48206 – 49111) |

In every LNS version at least 18 of 20 runs are better than the best MSLS run. ILS has a better mean than every LNS version on both instances (Mann-Whitney U test: p < 0.001, only for 3-5 subpaths with LS on TSPA p = 0.027).

### Running time (ms)

| Method | TSPA | TSPB |
|---|---|---|
| Weighted 2-regret (NN any position) | 1.089 (1.042 – 1.675) | 1.089 (1.049 – 1.855) |
| Weighted 2-regret (greedy cycle) | 1.011 (0.981 – 1.488) | 1.080 (0.985 – 1.866) |
| Steepest LS, two-edges exchange, random start | 4.828 (4.009 – 6.282) | 4.735 (4.120 – 5.965) |
| Steepest LS, two-edges exchange, greedy start | 1.213 (1.076 – 1.673) | 1.671 (1.247 – 2.744) |
| Steepest LS with LM, two-edges exchange, random start | 1.256 (1.065 – 1.523) | 1.230 (1.044 – 1.502) |
| MSLS | 504.461 (500.289 – 509.939) | 499.044 (493.214 – 510.219) |
| ILS (segment replacement, size 4) | 504.578 (504.497 – 504.793) | 499.146 (499.057 – 499.260) |
| **LNS, random nodes, without LS** | 504.508 (504.464 – 504.562) | 499.097 (499.045 – 499.191) |
| **LNS, random nodes, with LS** | 504.551 (504.464 – 504.654) | 499.128 (499.054 – 499.241) |
| **LNS, one subpath, without LS** | 504.541 (504.468 – 504.617) | 499.091 (499.045 – 499.155) |
| **LNS, one subpath, with LS** | 504.558 (504.463 – 504.688) | 499.165 (499.061 – 499.425) |
| **LNS, 3-5 subpaths, without LS** | 504.510 (504.462 – 504.561) | 499.110 (499.047 – 499.177) |
| **LNS, 3-5 subpaths, with LS** | 504.553 (504.466 – 504.723) | 499.122 (499.058 – 499.216) |

The time limit of ILS and LNS was 504.461 ms on TSPA and 499.044 ms on TSPB (the average time of MSLS). They end after the iteration that was running when the limit passed, so they are at most 0.4 ms longer.

### Number of iterations of the main loop

"Accepted" is the number of iterations in which the new solution was better and replaced the current one.

| Method | TSPA iterations | TSPB iterations | TSPA accepted | TSPB accepted |
|---|---|---|---|---|
| ILS (segment replacement, size 4) | 2437.3 (2010 – 2598) | 2558.2 (2526 – 2596) | 31.6 (20 – 56) | 33.0 (18 – 49) |
| LNS, random nodes, without LS | 5105.3 (4866 – 5200) | 5035.2 (4839 – 5140) | 25.3 (10 – 36) | 20.1 (15 – 26) |
| LNS, random nodes, with LS | 3326.8 (2899 – 3543) | 3022.4 (2639 – 3285) | 22.4 (10 – 33) | 18.6 (8 – 28) |
| LNS, one subpath, without LS | 3673.1 (3618 – 3734) | 3639.1 (3492 – 3734) | 17.9 (9 – 30) | 15.1 (8 – 20) |
| LNS, one subpath, with LS | 2387.6 (1678 – 2564) | 2184.2 (2101 – 2256) | 15.2 (9 – 23) | 17.2 (5 – 29) |
| LNS, 3-5 subpaths, without LS | 4025.1 (3334 – 4150) | 4107.6 (4033 – 4183) | 24.3 (16 – 41) | 22.6 (13 – 31) |
| LNS, 3-5 subpaths, with LS | 2720.7 (2029 – 2916) | 2507.1 (2367 – 2635) | 21.4 (12 – 37) | 20.2 (8 – 29) |

MSLS always makes 400 runs of the local search.

## Visualization

Gray dots are nodes that were not selected. Selected nodes are colored by their cost, and bigger dots mean higher cost. Left column: without the local search, right column: with the local search.

![Best solutions, TSPA](solutions_TSPA.png)

![Best solutions, TSPB](solutions_TSPB.png)

## Best solutions

### LNS, random nodes, without LS

TSPA (71582):

104, 129, 69, 127, 97, 168, 116, 149, 63, 11, 49, 160, 83, 123, 100, 152, 108, 60, 31, 48, 80, 91, 157, 71, 4, 76, 132, 180, 28, 102, 185, 35, 51, 16, 67, 144, 140, 53, 179, 52, 177, 36, 131, 33, 9, 54, 8, 142, 164, 186, 136, 184, 178, 29, 101, 1, 169, 3, 50, 93, 47, 130, 159, 146, 170, 153, 193, 78, 88, 107, 64, 57, 182, 138, 151, 42, 89, 113, 106, 150, 174, 176, 72, 134, 84, 58, 158, 192, 181, 114, 135, 73, 45, 87, 141, 30, 187, 189, 2, 171

TSPB (48295):

30, 21, 38, 47, 140, 154, 97, 155, 71, 40, 60, 157, 45, 134, 175, 62, 36, 197, 132, 29, 6, 180, 115, 170, 125, 177, 158, 145, 28, 149, 13, 146, 37, 116, 147, 42, 121, 198, 96, 48, 156, 89, 57, 185, 76, 162, 192, 54, 187, 70, 190, 81, 94, 105, 61, 196, 114, 10, 127, 80, 129, 90, 153, 14, 2, 20, 74, 17, 171, 99, 67, 24, 34, 152, 181, 179, 87, 82, 51, 85, 59, 73, 167, 98, 151, 122, 3, 184, 46, 72, 117, 8, 120, 133, 136, 172, 160, 69, 189, 183

### LNS, random nodes, with LS

TSPA (71582):

2, 189, 187, 30, 141, 87, 45, 73, 135, 114, 181, 192, 158, 58, 84, 134, 72, 176, 174, 150, 106, 113, 89, 42, 151, 138, 182, 57, 64, 107, 88, 78, 193, 153, 170, 146, 159, 130, 47, 93, 50, 3, 169, 1, 101, 29, 178, 184, 136, 186, 164, 142, 8, 54, 9, 33, 131, 36, 177, 52, 179, 53, 140, 144, 67, 16, 51, 35, 185, 102, 28, 180, 132, 76, 4, 71, 157, 91, 80, 48, 31, 60, 108, 152, 100, 123, 83, 160, 49, 11, 63, 149, 116, 168, 97, 127, 69, 129, 104, 171

TSPB (48194):

96, 198, 121, 42, 147, 116, 37, 146, 13, 149, 28, 145, 158, 177, 125, 170, 115, 180, 6, 29, 132, 197, 36, 62, 175, 134, 45, 157, 60, 40, 71, 155, 97, 154, 140, 47, 38, 21, 30, 183, 189, 69, 160, 172, 136, 133, 120, 8, 117, 72, 46, 184, 3, 151, 98, 167, 73, 59, 85, 51, 82, 87, 179, 181, 152, 34, 24, 67, 99, 171, 17, 74, 20, 2, 14, 153, 90, 129, 127, 80, 192, 162, 54, 78, 10, 114, 196, 61, 105, 94, 81, 187, 70, 190, 104, 76, 185, 57, 89, 48

### LNS, one subpath, without LS

TSPA (71657):

192, 181, 114, 135, 73, 45, 185, 102, 87, 141, 30, 187, 189, 2, 171, 92, 104, 129, 69, 127, 97, 160, 83, 123, 100, 152, 108, 49, 11, 168, 63, 149, 116, 60, 31, 48, 80, 91, 157, 71, 4, 76, 132, 180, 28, 156, 35, 51, 16, 67, 144, 140, 53, 179, 52, 177, 36, 131, 33, 9, 54, 8, 142, 164, 186, 136, 163, 29, 178, 1, 169, 3, 50, 93, 47, 130, 159, 146, 170, 153, 193, 78, 88, 107, 64, 57, 182, 151, 42, 89, 113, 106, 150, 174, 176, 72, 134, 84, 58, 158

TSPB (48717):

51, 179, 82, 87, 88, 99, 171, 17, 74, 20, 2, 14, 153, 90, 129, 127, 80, 192, 162, 54, 78, 10, 114, 196, 187, 70, 190, 194, 104, 76, 185, 57, 89, 156, 48, 96, 198, 121, 50, 147, 116, 37, 146, 13, 149, 28, 145, 158, 177, 125, 170, 115, 180, 6, 29, 132, 197, 36, 62, 175, 134, 45, 157, 60, 40, 71, 155, 97, 154, 140, 47, 38, 21, 30, 183, 168, 69, 160, 172, 136, 133, 120, 8, 117, 72, 46, 184, 3, 151, 27, 66, 67, 24, 34, 152, 181, 167, 73, 59, 85

### LNS, one subpath, with LS

TSPA (71583):

104, 129, 69, 127, 97, 160, 83, 123, 100, 152, 108, 49, 11, 168, 63, 149, 116, 60, 31, 48, 80, 91, 157, 71, 4, 76, 132, 180, 28, 102, 185, 35, 51, 16, 67, 144, 140, 53, 179, 52, 177, 36, 131, 33, 9, 54, 8, 142, 164, 186, 136, 184, 178, 29, 101, 1, 169, 3, 50, 93, 47, 130, 159, 146, 170, 153, 193, 78, 88, 107, 64, 57, 182, 138, 151, 42, 89, 113, 106, 150, 174, 176, 72, 134, 84, 58, 158, 192, 181, 114, 135, 73, 45, 87, 141, 30, 187, 189, 2, 171

TSPB (48277):

198, 96, 48, 156, 89, 57, 185, 76, 162, 192, 54, 187, 70, 190, 81, 94, 105, 61, 196, 114, 10, 127, 80, 129, 90, 153, 74, 20, 14, 2, 17, 171, 99, 88, 179, 87, 82, 51, 85, 59, 73, 167, 181, 152, 34, 24, 67, 151, 3, 184, 46, 72, 117, 8, 120, 133, 136, 172, 160, 69, 189, 183, 30, 21, 38, 47, 140, 154, 26, 125, 177, 170, 115, 155, 71, 40, 60, 157, 45, 134, 175, 62, 36, 197, 6, 29, 132, 103, 178, 65, 145, 28, 149, 13, 146, 37, 116, 147, 42, 121

### LNS, 3-5 subpaths, without LS

TSPA (71583):

104, 129, 69, 127, 97, 160, 83, 123, 100, 152, 108, 49, 11, 168, 63, 149, 116, 60, 31, 48, 80, 91, 157, 71, 4, 76, 132, 180, 28, 102, 185, 35, 51, 16, 67, 144, 140, 53, 179, 52, 177, 36, 131, 33, 9, 54, 8, 142, 164, 186, 136, 184, 178, 29, 101, 1, 169, 3, 50, 93, 47, 130, 159, 146, 170, 153, 193, 78, 88, 107, 64, 57, 182, 138, 151, 42, 89, 113, 106, 150, 174, 176, 72, 134, 84, 58, 158, 192, 181, 114, 135, 73, 45, 87, 141, 30, 187, 189, 2, 171

TSPB (48311):

66, 67, 24, 34, 152, 181, 167, 73, 59, 85, 51, 82, 87, 179, 88, 99, 171, 17, 74, 20, 2, 14, 153, 90, 129, 127, 80, 192, 162, 54, 78, 10, 114, 196, 61, 105, 94, 81, 70, 190, 104, 76, 185, 57, 89, 156, 48, 96, 198, 121, 42, 147, 116, 37, 146, 13, 149, 28, 145, 65, 178, 103, 132, 29, 6, 197, 36, 62, 175, 134, 45, 157, 60, 40, 71, 155, 115, 170, 125, 26, 154, 140, 47, 38, 21, 30, 183, 168, 69, 160, 172, 136, 133, 120, 72, 46, 184, 3, 151, 27

### LNS, 3-5 subpaths, with LS

TSPA (71529):

171, 2, 189, 187, 30, 141, 87, 45, 73, 135, 114, 181, 192, 158, 58, 84, 134, 72, 176, 174, 150, 106, 113, 89, 42, 151, 182, 57, 64, 107, 88, 78, 193, 153, 170, 146, 159, 130, 93, 50, 3, 169, 1, 47, 147, 101, 29, 178, 184, 136, 186, 164, 142, 8, 54, 9, 33, 131, 36, 177, 52, 179, 53, 140, 144, 67, 16, 51, 35, 185, 102, 28, 180, 132, 76, 4, 71, 157, 91, 80, 48, 31, 60, 116, 149, 63, 168, 11, 49, 108, 152, 100, 123, 83, 160, 97, 127, 69, 129, 104

TSPB (48206):

196, 114, 10, 90, 129, 127, 80, 182, 153, 14, 2, 20, 74, 17, 171, 99, 67, 24, 34, 152, 181, 179, 87, 82, 51, 85, 59, 73, 167, 98, 151, 3, 184, 46, 72, 117, 8, 120, 133, 136, 172, 160, 69, 183, 30, 21, 38, 47, 140, 154, 26, 125, 177, 170, 115, 155, 71, 40, 60, 157, 45, 134, 175, 62, 36, 197, 6, 29, 132, 103, 178, 65, 145, 28, 149, 13, 146, 37, 116, 147, 42, 121, 198, 96, 48, 156, 89, 57, 185, 76, 162, 192, 54, 187, 70, 190, 81, 94, 105, 61

## Solution checker

All 12 best solutions of LNS (6 versions, 2 instances) were checked with the provided solution checker (Solution checker.xlsx): each solution was put into the sheet of its instance, the sheet was recalculated, and in all 12 cases the objective value of the checker is equal to ours.

Additional checks in the notebook, all passed:

- each best solution of every method has 100 different nodes from 0..199, and its objective computed from scratch with plain loops is equal to the reported one,
- the best solutions of the local search methods, MSLS, ILS and the LNS versions with LS are local optima (every neighbor was built and evaluated from scratch). The best solutions of the LNS versions without LS do not have to be local optima; they are in 4 of 6 cases (not for one subpath and 3-5 subpaths on TSPB),
- every run of ILS and LNS took at least the time limit and at most 5 ms more,
- destroy operators (10000 random calls of each): always exactly 30 removed positions, in 1 subpath (one subpath) or in 3, 4 or 5 subpaths (3-5 subpaths),
- repair: the result has 100 different nodes, the 70 kept nodes are in the same cyclic order as before, and the fast version gives the same solution as the code from assignment 2.

## Source code

https://github.com/Adam-Mazur/evolutionary-computation-2026 (this assignment: `a7/main.ipynb`). The instance files `TSPA.csv` and `TSPB.csv` (provided with the task, not in the repository) are read from the root of the repository or from `data/`.

## Conclusions

- All 6 versions of LNS are clearly better than MSLS in the same time: 71605-72150 vs 73605 on TSPA (2.0-2.7% better) and 48428-49316 vs 50232 on TSPB (1.8-3.6% better).
- ILS is still the best method. No version of LNS has a better mean on any instance. The best one, 3-5 subpaths with LS, is very close on TSPA: 71605 vs 71569 (0.05% worse). On TSPB it is 0.4% worse (48428 vs 48234). Its best solutions (71529 and 48206) are also a little worse than the best solutions of ILS (71484 and 48150).
- 3-5 subpaths is the best destroy operator in all four comparisons (with and without LS, both instances). Our explanation:
    - Random nodes makes many small holes, mostly with one node. Both neighbours of every hole stay, so the repair mostly exchanges single nodes and hardly changes the shape of the route. It has the most iterations and, with LS, the worst results on both instances.
    - One subpath rebuilds a whole part of the route, but only in one place, and 30 consecutive nodes have to be built by the greedy heuristic. The result is rarely better than the part that was removed: this operator has the fewest accepted solutions (15-18 in one run vs 19-25 for the other two) and the fewest iterations.
    - 3-5 subpaths is in between: the holes (6-10 nodes on average) are large enough to change the route, and they are in several places at once.
- The local search after the repair helps in all 6 cases: the mean is lower by 60-253 on TSPA and by 322-834 on TSPB (Mann-Whitney U test: significant in 5 of 6 cases, not for random nodes on TSPA, p = 0.27). This is true although the versions with LS make 32-40% fewer iterations. The gain is largest for one subpath, where the largest part of the solution is built by the greedy heuristic.
- The local search after the repair has little to do, because the repaired solution is already close to a local optimum: it makes only 0.7-4.0 moves in one iteration (about 150 from a random solution in assignment 5).
- The number of iterations is not what decides. LNS without LS makes 3640-5110 iterations in the time in which ILS makes 2440-2560, and it is worse. Random nodes without LS makes the most iterations (about 5100) and is one of the two worst versions. ILS has more accepted solutions in one run (32-33 vs 15-25): its perturbation changes only 4 nodes, so the new local optimum is close to the current one, while LNS replaces 30 nodes and most of the repaired solutions are worse than the current one. A smaller part of removed nodes could work better, but we tested only 30%.
- The repair operator has to be chosen for the repair, not from the results of the constructions. NN any position with a random cut was better than the greedy cycle as the repair in 11 of 12 cases, also on TSPA, where it is the worse construction. The repair should not be deterministic: with the greedy cycle up to 48% of the iterations returned the solution that was just destroyed.
