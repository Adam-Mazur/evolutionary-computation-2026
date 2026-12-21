# Assignment 9: Hybrid evolutionary algorithm (HEA)

Team:

- Adam Mazur 160297
- Jakub Jęsiek 160312

## Problem description

We are given three columns of integers with a row for each node. The first two columns contain x and y coordinates of the node positions in a plane. The third column contains node costs. The goal is to select exactly 50% of the nodes (if the number of nodes is odd we round the number of nodes to be selected up) and form a Hamiltonian cycle (closed path) through this set of nodes such that the sum of the total length of the path plus the total cost of the selected nodes is minimized.

The distances between nodes are calculated as Euclidean distances rounded mathematically to integer values. The distance matrix is calculated just after reading an instance and then only the distance matrix (no node coordinates) is accessed by the optimization methods.

## Implemented algorithms

### Hybrid evolutionary algorithm

```
HEA(Recombine, use_ls, patience, time_limit):
    P := 20 local optima from random solutions, all with different objective values
    while running time < time_limit
        if P did not change in the last `patience` iterations        (only in the version with restarts)
            keep the best solution of P, replace the other 19 with new local optima from random solutions
        a, b := two different random solutions from P                (uniform probability)
        y := Recombine(a, b)
        if use_ls: y := LocalSearch(y)
        if no solution in P has the objective f(y) and f(y) < f(worst solution of P)
            replace the worst solution of P with y
    return the best solution of P
```

- The local search is the same as in MSLS, ILS and LNS: steepest local search with the list of improving moves (LM) from assignment 5, with node exchange and two-edges exchange. It is always used for the initial population.
- `time_limit` is the average running time of MSLS on the same instance.
- There are no copies in the population: two solutions with the same objective value are treated as the same solution.

### Operator 1: common parts + random

```
Recombine1(a, b):
    S := subpaths made of the common nodes and common edges of a and b      (some have only one node)
    add random other nodes to S as one-node subpaths, until S has 100 nodes in total
    connect the subpaths of S in a random order, each in a random direction, into a cycle
```

### Operator 2: common nodes + repair

```
Recombine2(a, b):
    y := a without the nodes that are not in b          (the order of the nodes does not change)
    cut the cycle y at a random edge
    add nodes with the weighted 2-regret heuristic until y has 100 nodes
    return y
```

The repair is the same as in LNS (weighted 2-regret on NN any position, equal weights). We test this operator with and without the local search after the recombination.

### Restarts

With operator 2 the basic algorithm converges too early: more than half of the new solutions are copies of solutions that are already in the population, and the best solution is found early in the run. So we added restarts of the population (see the pseudocode) and we test each version without and with them.

We chose `patience` in a small pilot: 10 runs for each instance, other random seeds than in the final experiment. "Average gap" is the difference to the best mean of the instance in %, averaged over both instances.

| Version | Patience | TSPA | TSPA restarts | TSPB | TSPB restarts | Average gap [%] |
|---|---|---|---|---|---|---|
| operator 1, with LS | 50 | 71583.70 (71535 – 71677) | 1.0 | 48640.10 (48308 – 48983) | 0.6 | 0.188 |
| operator 1, with LS | 100 | 71571.60 (71484 – 71703) | 0.6 | 48552.50 (48308 – 48802) | 0.1 | 0.089 |
| operator 1, with LS | 200 | 71565.00 (71484 – 71687) | 0.3 | 48534.20 (48308 – 48802) | 0.0 | 0.066 |
| operator 2, with LS | 50 | 72060.10 (71817 – 72235) | 8.5 | 48470.70 (48358 – 48676) | 7.2 | 0.346 |
| operator 2, with LS | 100 | 72120.90 (71935 – 72317) | 5.6 | 48503.80 (48206 – 49021) | 5.4 | 0.423 |
| operator 2, with LS | 200 | 72085.20 (71900 – 72397) | 3.7 | 48632.50 (48467 – 49119) | 3.1 | 0.530 |
| operator 2, without LS | 50 | 72254.50 (71996 – 72555) | 13.1 | 48664.30 (48278 – 49163) | 11.3 | 0.681 |
| operator 2, without LS | 100 | 72258.40 (72064 – 72515) | 9.6 | 48665.00 (48337 – 48917) | 8.9 | 0.685 |
| operator 2, without LS | 200 | 72284.80 (72008 – 72478) | 7.6 | 48699.00 (48291 – 49081) | 6.3 | 0.738 |

**Chosen: patience = 100** (the lowest average gap over the three versions: 0.399%, compared to 0.405% for 50 and 0.445% for 200). The differences are small, so this parameter is not very important.

### Methods from the previous assignments

- **MSLS** (assignment 6): the best of 400 runs of the local search from random solutions.
- **ILS** (assignment 6): the best version, segment replacement of size 4.
- **LNS** (assignment 7): the best destroy operator, 3-5 subpaths, with and without the local search.
- **Weighted 2-regret** (assignment 2) and **steepest local search** (assignments 3 and 5).

## Results

- MSLS, ILS, LNS and HEA: 20 runs for each instance. Other methods: 200 runs (as in the previous reports).
- The tables show `average (min – max)`.
- All methods were run again on one computer (AMD Ryzen 7 5700U), so the times are different than in the report of assignment 7.

### Objective function

| Method | TSPA | TSPB |
|---|---|---|
| Weighted 2-regret (NN any position) | 75549.36 (72419 – 78504) | 55698.94 (50485 – 61406) |
| Weighted 2-regret (greedy cycle) | 73349.74 (72011 – 75532) | 57766.23 (52906 – 63326) |
| Steepest LS, two-edges exchange, random start | 76199.78 (74209 – 79975) | 52570.36 (50165 – 56169) |
| Steepest LS, two-edges exchange, greedy start | 73000.46 (71955 – 74861) | 53091.99 (49346 – 60354) |
| Steepest LS with LM, two-edges exchange, random start | 76106.55 (73779 – 79847) | 52528.90 (50504 – 55624) |
| MSLS | 73604.65 (72949 – 74107) | 50231.95 (49835 – 50701) |
| ILS (segment replacement, size 4) | 71569.10 (71484 – 71753) | 48240.40 (48150 – 48629) |
| LNS, 3-5 subpaths, without LS | 71664.75 (71583 – 71848) | 48792.05 (48311 – 49837) |
| LNS, 3-5 subpaths, with LS | 71600.00 (71529 – 71704) | 48432.45 (48209 – 49111) |
| **HEA, operator 1, with LS** | 71562.10 (71484 – 71794) | 48598.20 (48350 – 49007) |
| **HEA, operator 1, with LS, restarts** | 71597.80 (71484 – 71838) | 48593.25 (48350 – 49101) |
| **HEA, operator 2, with LS** | 72377.35 (72074 – 72985) | 48824.30 (48276 – 49594) |
| **HEA, operator 2, with LS, restarts** | 72012.90 (71647 – 72217) | 48450.40 (48229 – 48935) |
| **HEA, operator 2, without LS** | 72681.75 (72152 – 73110) | 49082.10 (48480 – 49766) |
| **HEA, operator 2, without LS, restarts** | 72216.40 (71981 – 72564) | 48619.70 (48298 – 49000) |

### Running time (ms)

| Method | TSPA | TSPB |
|---|---|---|
| Weighted 2-regret (NN any position) | 2.506 (2.078 – 5.474) | 2.525 (2.077 – 6.062) |
| Weighted 2-regret (greedy cycle) | 2.273 (1.943 – 4.917) | 2.313 (1.944 – 5.585) |
| Steepest LS, two-edges exchange, random start | 8.640 (7.191 – 14.181) | 9.096 (7.228 – 15.409) |
| Steepest LS, two-edges exchange, greedy start | 2.886 (2.157 – 5.292) | 4.047 (2.524 – 17.295) |
| Steepest LS with LM, two-edges exchange, random start | 2.262 (1.553 – 4.174) | 2.308 (1.459 – 5.428) |
| MSLS | 906.830 (839.423 – 969.201) | 805.227 (769.517 – 858.917) |
| ILS (segment replacement, size 4) | 907.025 (906.855 – 907.352) | 805.435 (805.246 – 805.819) |
| LNS, 3-5 subpaths, without LS | 906.923 (906.832 – 907.057) | 805.328 (805.239 – 805.740) |
| LNS, 3-5 subpaths, with LS | 907.046 (906.839 – 908.233) | 805.488 (805.240 – 805.973) |
| **HEA, operator 1, with LS** | 907.073 (906.851 – 907.449) | 805.573 (805.240 – 806.256) |
| **HEA, operator 1, with LS, restarts** | 907.183 (906.892 – 907.453) | 805.517 (805.270 – 806.319) |
| **HEA, operator 2, with LS** | 907.015 (906.849 – 908.227) | 805.359 (805.244 – 805.615) |
| **HEA, operator 2, with LS, restarts** | 907.276 (906.854 – 909.004) | 805.672 (805.248 – 807.169) |
| **HEA, operator 2, without LS** | 907.101 (906.842 – 911.206) | 805.271 (805.238 – 805.299) |
| **HEA, operator 2, without LS, restarts** | 907.476 (906.845 – 909.816) | 805.858 (805.250 – 807.998) |

The time limit was 906.8 ms on TSPA and 805.2 ms on TSPB (the average time of MSLS). The speed of the computer was not perfectly stable: MSLS measured again after all experiments took 11% less time on TSPA and 1% less on TSPB.

### Number of iterations of the main loop

"Accepted" is the number of iterations in which the new solution was added to the population (HEA) or replaced the current solution (ILS, LNS). MSLS always makes 400 runs of the local search.

| Method | TSPA iterations | TSPB iterations | TSPA accepted | TSPB accepted |
|---|---|---|---|---|
| ILS (segment replacement, size 4) | 2584.4 (2478 – 2684) | 2377.1 (2276 – 2429) | 31.6 (20 – 56) | 32.7 (18 – 48) |
| LNS, 3-5 subpaths, without LS | 4439.8 (4231 – 4589) | 3822.2 (3570 – 4012) | 24.4 (16 – 41) | 22.5 (13 – 31) |
| LNS, 3-5 subpaths, with LS | 2926.1 (2687 – 3129) | 2300.5 (2167 – 2449) | 21.5 (12 – 37) | 20.0 (8 – 28) |
| HEA, operator 1, with LS | 1932.8 (1585 – 2452) | 1315.0 (752 – 1862) | 269.9 (236 – 298) | 212.4 (152 – 266) |
| HEA, operator 1, with LS, restarts | 1645.0 (1282 – 1920) | 1328.8 (1008 – 1697) | 328.6 (250 – 416) | 224.8 (153 – 298) |
| HEA, operator 2, with LS | 6439.7 (5521 – 7798) | 4929.2 (4091 – 6227) | 105.8 (86 – 156) | 107.4 (88 – 152) |
| HEA, operator 2, with LS, restarts | 4340.8 (3880 – 4919) | 3467.8 (2983 – 4099) | 482.8 (409 – 569) | 454.8 (314 – 496) |
| HEA, operator 2, without LS | 14440.1 (11237 – 15801) | 12692.1 (9389 – 14680) | 97.8 (79 – 115) | 114.2 (87 – 157) |
| HEA, operator 2, without LS, restarts | 6811.1 (6003 – 7858) | 6425.4 (5726 – 6899) | 772.5 (654 – 902) | 807.6 (693 – 893) |

### Convergence of HEA

- **copies**: new solutions with the same objective value as a solution in the population,
- **best found at**: when the best solution of the run was found, in % of the time limit,
- **LS moves / iteration**: the average number of moves of the local search after the recombination.

| Method | TSPA copies [%] | TSPA restarts | TSPA best found at [%] | TSPA LS moves / iteration | TSPB copies [%] | TSPB restarts | TSPB best found at [%] | TSPB LS moves / iteration |
|---|---|---|---|---|---|---|---|---|
| HEA, operator 1, with LS | 15.1 | 0.0 | 81.1 | 25.5 | 8.1 | 0.0 | 92.7 | 41.5 |
| HEA, operator 1, with LS, restarts | 10.6 | 0.7 | 71.4 | 32.0 | 7.5 | 0.2 | 89.2 | 41.9 |
| HEA, operator 2, with LS | 69.2 | 0.0 | 50.6 | 0.2 | 55.3 | 0.0 | 33.3 | 0.7 |
| HEA, operator 2, with LS, restarts | 77.3 | 5.7 | 71.7 | 0.3 | 63.4 | 5.0 | 58.3 | 0.9 |
| HEA, operator 2, without LS | 67.0 | 0.0 | 18.0 | 0.0 | 57.5 | 0.0 | 24.7 | 0.0 |
| HEA, operator 2, without LS, restarts | 75.1 | 9.8 | 69.1 | 0.0 | 63.6 | 9.4 | 66.4 | 0.0 |

## Visualization

Gray dots are nodes that were not selected. Selected nodes are colored by their cost, and bigger dots mean higher cost. Left column: without restarts, right column: with restarts.

![Best solutions, TSPA](solutions_TSPA.png)

![Best solutions, TSPB](solutions_TSPB.png)

## Best solutions

### HEA, operator 1, with LS

TSPA (71484):

47, 130, 159, 146, 170, 153, 193, 78, 88, 107, 64, 57, 182, 151, 42, 89, 113, 106, 150, 176, 72, 134, 84, 58, 158, 192, 181, 114, 135, 73, 45, 185, 102, 87, 141, 30, 187, 189, 2, 171, 104, 129, 69, 127, 97, 160, 83, 123, 100, 152, 108, 49, 168, 63, 149, 116, 60, 31, 48, 80, 91, 157, 71, 4, 76, 132, 180, 28, 156, 35, 51, 16, 67, 144, 140, 53, 179, 52, 177, 36, 131, 33, 9, 54, 8, 174, 85, 93, 50, 3, 169, 1, 164, 186, 136, 184, 178, 29, 101, 147

TSPB (48350):

17, 74, 20, 2, 14, 153, 80, 127, 129, 90, 10, 114, 196, 61, 105, 94, 81, 190, 70, 187, 54, 192, 162, 76, 185, 57, 89, 156, 48, 96, 198, 121, 42, 147, 116, 37, 146, 13, 149, 28, 145, 158, 177, 125, 170, 115, 6, 29, 132, 197, 36, 175, 134, 45, 157, 60, 40, 71, 155, 97, 154, 140, 47, 38, 21, 30, 183, 69, 160, 172, 136, 133, 8, 117, 120, 72, 46, 86, 184, 3, 151, 98, 27, 66, 67, 24, 34, 152, 181, 167, 73, 59, 85, 51, 179, 82, 87, 88, 99, 171

### HEA, operator 1, with LS, restarts

TSPA (71484):

45, 73, 135, 114, 181, 192, 158, 58, 84, 134, 72, 176, 150, 106, 113, 89, 42, 151, 182, 57, 64, 107, 88, 78, 193, 153, 170, 146, 159, 130, 47, 147, 101, 29, 178, 184, 136, 186, 164, 1, 169, 3, 50, 93, 85, 174, 8, 54, 9, 33, 131, 36, 177, 52, 179, 53, 140, 144, 67, 16, 51, 156, 35, 185, 102, 28, 180, 132, 76, 4, 71, 157, 91, 80, 48, 31, 60, 116, 149, 63, 168, 49, 108, 152, 100, 123, 83, 160, 97, 127, 69, 129, 104, 171, 2, 189, 187, 30, 141, 87

TSPB (48350):

17, 74, 20, 2, 14, 153, 80, 127, 129, 90, 10, 114, 196, 61, 105, 94, 81, 190, 70, 187, 54, 192, 162, 76, 185, 57, 89, 156, 48, 96, 198, 121, 42, 147, 116, 37, 146, 13, 149, 28, 145, 158, 177, 125, 170, 115, 6, 29, 132, 197, 36, 175, 134, 45, 157, 60, 40, 71, 155, 97, 154, 140, 47, 38, 21, 30, 183, 69, 160, 172, 136, 133, 8, 117, 120, 72, 46, 86, 184, 3, 151, 98, 27, 66, 67, 24, 34, 152, 181, 167, 73, 59, 85, 51, 179, 82, 87, 88, 99, 171

### HEA, operator 2, with LS

TSPA (72074):

104, 171, 2, 189, 141, 87, 45, 185, 67, 144, 53, 140, 73, 135, 114, 181, 192, 158, 58, 84, 134, 72, 176, 174, 150, 106, 113, 89, 42, 151, 182, 57, 64, 88, 78, 193, 153, 107, 170, 146, 159, 130, 47, 93, 50, 3, 169, 1, 101, 29, 178, 184, 136, 186, 164, 142, 8, 54, 9, 33, 131, 36, 177, 179, 52, 16, 51, 35, 156, 28, 180, 132, 76, 4, 71, 157, 91, 80, 48, 31, 60, 116, 149, 63, 168, 11, 49, 108, 152, 100, 123, 83, 160, 30, 187, 161, 97, 127, 69, 129

TSPB (48276):

30, 21, 38, 47, 140, 154, 97, 155, 71, 40, 60, 157, 45, 134, 175, 62, 36, 197, 132, 29, 6, 180, 115, 170, 177, 125, 26, 158, 145, 28, 149, 13, 146, 37, 116, 147, 42, 121, 198, 96, 48, 156, 89, 57, 185, 76, 162, 192, 54, 187, 70, 190, 81, 94, 105, 61, 196, 114, 10, 127, 80, 129, 90, 153, 14, 2, 20, 74, 17, 171, 99, 88, 179, 87, 82, 51, 85, 59, 73, 167, 181, 152, 67, 24, 34, 98, 151, 3, 184, 46, 72, 117, 8, 120, 133, 136, 172, 160, 69, 183

### HEA, operator 2, with LS, restarts

TSPA (71647):

171, 2, 189, 187, 30, 141, 87, 102, 185, 45, 73, 135, 114, 181, 58, 84, 134, 158, 192, 111, 182, 57, 64, 107, 88, 78, 193, 153, 170, 146, 159, 130, 47, 37, 147, 101, 29, 178, 184, 136, 186, 164, 1, 169, 3, 50, 93, 106, 89, 42, 151, 150, 176, 174, 8, 54, 9, 33, 131, 36, 177, 52, 179, 53, 140, 144, 67, 16, 51, 35, 156, 28, 180, 132, 76, 4, 71, 157, 91, 80, 48, 31, 60, 116, 149, 63, 168, 11, 49, 108, 152, 100, 123, 83, 160, 97, 127, 69, 129, 104

TSPB (48229):

116, 37, 146, 13, 149, 28, 145, 65, 178, 103, 132, 29, 6, 197, 36, 62, 175, 134, 45, 157, 60, 40, 71, 155, 115, 170, 177, 125, 26, 154, 140, 47, 38, 21, 30, 183, 189, 69, 160, 172, 136, 133, 120, 72, 46, 184, 3, 151, 27, 66, 67, 24, 34, 152, 181, 167, 73, 59, 85, 51, 82, 87, 179, 88, 99, 171, 17, 74, 20, 2, 14, 153, 90, 129, 80, 127, 10, 114, 196, 61, 105, 94, 81, 190, 70, 187, 54, 192, 162, 76, 185, 57, 89, 156, 48, 96, 198, 121, 42, 147

### HEA, operator 2, without LS

TSPA (72152):

104, 129, 69, 127, 97, 161, 187, 30, 160, 83, 123, 100, 152, 108, 49, 11, 168, 63, 149, 116, 60, 31, 48, 80, 91, 157, 71, 4, 76, 132, 180, 28, 156, 35, 51, 16, 52, 179, 177, 36, 131, 33, 9, 54, 8, 142, 164, 186, 136, 184, 178, 29, 101, 1, 169, 3, 50, 93, 47, 130, 159, 146, 170, 107, 153, 193, 78, 88, 64, 57, 182, 151, 42, 89, 106, 150, 174, 176, 72, 134, 84, 58, 158, 192, 181, 114, 135, 73, 140, 53, 144, 67, 185, 45, 87, 141, 189, 2, 171, 92

TSPB (48480):

81, 70, 190, 187, 54, 192, 162, 76, 185, 57, 89, 156, 48, 96, 198, 121, 50, 147, 116, 37, 146, 13, 149, 28, 145, 158, 177, 125, 170, 115, 180, 6, 132, 29, 197, 36, 62, 175, 134, 45, 157, 60, 40, 71, 155, 97, 154, 140, 47, 38, 21, 30, 183, 189, 69, 160, 172, 136, 133, 120, 8, 117, 72, 46, 184, 3, 151, 98, 34, 24, 67, 152, 181, 167, 73, 59, 85, 51, 82, 87, 179, 88, 99, 171, 17, 74, 20, 14, 2, 153, 90, 129, 80, 127, 10, 114, 196, 61, 105, 94

### HEA, operator 2, without LS, restarts

TSPA (71981):

149, 116, 168, 104, 129, 69, 127, 97, 161, 171, 2, 189, 187, 30, 141, 87, 98, 25, 114, 181, 192, 158, 111, 182, 57, 64, 107, 88, 78, 193, 153, 170, 146, 159, 130, 47, 147, 101, 29, 178, 184, 136, 186, 164, 1, 169, 3, 50, 93, 113, 89, 42, 151, 106, 150, 174, 176, 72, 134, 84, 58, 135, 73, 45, 140, 53, 179, 177, 36, 131, 54, 9, 33, 52, 144, 67, 16, 51, 35, 185, 102, 28, 180, 132, 76, 4, 71, 157, 91, 80, 48, 31, 60, 108, 152, 100, 123, 160, 49, 63

TSPB (48298):

192, 162, 76, 185, 57, 89, 156, 48, 96, 198, 121, 42, 147, 116, 37, 146, 13, 149, 28, 145, 65, 178, 103, 132, 29, 6, 197, 36, 62, 175, 134, 45, 157, 60, 40, 71, 155, 115, 170, 125, 26, 154, 140, 47, 38, 21, 30, 183, 168, 69, 160, 172, 136, 133, 120, 8, 117, 72, 46, 3, 184, 151, 98, 167, 73, 59, 85, 51, 82, 87, 179, 181, 152, 34, 24, 67, 99, 171, 17, 74, 20, 2, 14, 153, 182, 80, 127, 129, 90, 10, 114, 196, 61, 105, 94, 81, 190, 70, 187, 54

## Solution check

Checks in the notebook, all passed:

- each best solution has 100 different nodes, and its objective computed from scratch is equal to the reported one,
- the best solutions of the methods that end with the local search are local optima,
- recombination operators (1000 pairs of local optima for each instance): both keep all common nodes, operator 1 keeps all common edges, operator 2 keeps the order of the common nodes from the first parent,
- every run of ILS, LNS and HEA took at least the time limit and at most 10 ms more.

## Source code

https://github.com/Adam-Mazur/evolutionary-computation-2026 (this assignment: `a9/main.ipynb`). The instance files `TSPA.csv` and `TSPB.csv` (provided with the task, not in the repository) are read from the root of the repository or from `data/`.

## Conclusions

- All versions of HEA have a clearly better average than MSLS in the same time (1.3-2.8% better on TSPA, 2.3-3.5% on TSPB).
- **TSPA**: operator 1 is as good as ILS (71562 vs 71569, no significant difference) and slightly better than LNS (71600). It also found the best solution that we know, 71484. Operator 2 is worse than ILS and LNS here.
- **TSPB**: ILS is still the best (48240). The best HEA version is operator 2 with the local search and restarts (48450), about the same as LNS with the local search (48432).
- Overall ILS is still the best method: no version of HEA is significantly better than it on any instance.
- Operator 2 converges too early. Without restarts 55-69% of the new solutions are copies. The parents have most nodes in common, so only a few nodes are removed, and the greedy repair often gives a solution that is already in the population.
- Restarts help operator 2 a lot (the average is lower by 365-465 in all four cases, p < 0.001). They change almost nothing for operator 1, because it is random enough: only 8-15% of its solutions are copies, and it almost never needs a restart.
- The local search after operator 2 helps: with restarts the average is lower by about 200 on TSPA and 170 on TSPB, although there are fewer iterations.
- Operator 1 makes the fewest iterations of all HEA versions (1300-1900), because its random parts have to be fixed by the local search (26-42 moves in one iteration, less than 1 for operator 2). On TSPB it still finds better solutions close to the end of the run (at about 90% of the time), so it could probably use more time there.
