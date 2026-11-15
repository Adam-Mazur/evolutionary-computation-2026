# Assignment 6: Multiple start local search (MSLS) and iterated local search (ILS)

Team:

- Adam Mazur 160297
- Jakub Jęsiek 160312

## Problem description

We are given three columns of integers with a row for each node. The first two columns contain x and y coordinates of the node positions in a plane. The third column contains node costs. The goal is to select exactly 50% of the nodes (if the number of nodes is odd we round the number of nodes to be selected up) and form a Hamiltonian cycle (closed path) through this set of nodes such that the sum of the total length of the path plus the total cost of the selected nodes is minimized.

The distances between nodes are calculated as Euclidean distances rounded mathematically to integer values. The distance matrix is calculated just after reading an instance and then only the distance matrix (no node coordinates) is accessed by the optimization methods.

## Implemented algorithms

### Local search

Both methods use the same local search: steepest local search with the list of improving moves (LM), alternative version, from assignment 5. It was the fastest version and it gives the same quality as the basic steepest local search.

- Neighborhood: inter-route node exchange and intra-route two-edges exchange.
- A solution is kept as two arrays: `sol` (the cycle) and `unsel` (the nodes that are not selected).

### Multiple start local search (MSLS)

```
MSLS():
    best := none
    repeat 400 times
        x := random solution
        x := LocalSearch(x)
        if best is none or f(x) < f(best): best := x
    return best
```

### Iterated local search (ILS)

```
ILS(time_limit):
    x := random solution
    x := LocalSearch(x)
    while running time < time_limit
        y := Perturb(x)
        y := LocalSearch(y)
        if f(y) < f(x): x := y
    return x
```

- `time_limit` is the average running time of MSLS on the same instance.
- The time is checked before each perturbation, so the last local search is always finished.
- Only better solutions are accepted, so `x` is always the best solution found so far.

### Perturbations

We compared three perturbations. Each has one parameter, `size`.

**1. Random moves** - several random moves of the local search:

```
PerturbMoves(sol, unsel, size):
    repeat size times
        with probability 1/2:
            exchange a random node of sol with a random node of unsel
        otherwise:
            choose two random edges of the cycle without a common node
            exchange them (reverse the part of the cycle between them)
```

**2. Segment shuffle** - changes only the order of the nodes:

```
PerturbShuffle(sol, size):
    s := random position in sol
    put the nodes sol[s], sol[s+1], ..., sol[s+size-1] in a random order   (positions modulo 100)
```

**3. Segment replacement** - changes the set of the selected nodes in one place of the cycle:

```
PerturbReplace(sol, unsel, size):
    s := random position in sol
    V := size different random nodes of unsel
    for t = 0 .. size-1
        exchange sol[s+t] with V[t]                                        (positions modulo 100)
```

All three go beyond the neighborhood of the local search (they cannot be made with one move).

### Choosing the perturbation (pilot)

- Each perturbation with 4 sizes, 10 runs of ILS for each instance, the same time limit as in the final experiment, other random seeds than in the final experiment.
- "Average gap" is the difference between the mean objective and the best mean objective of the instance, in %, averaged over both instances. The variant with the lowest gap is used in the final experiment.
- In the first try the sizes were 2-16 for random moves and 4-32 for segment shuffle. The best results were at the largest sizes, so we moved these sizes up to see where the results get worse.

| Perturbation | Size | TSPA | TSPA LS runs | TSPB | TSPB LS runs | Average gap [%] |
|---|---|---|---|---|---|---|
| Random moves | 4 | 71956.90 (71676 – 72435) | 2719 | 48407.30 (48150 – 48544) | 2991 | 0.364 |
| Random moves | 8 | 71710.00 (71484 – 72116) | 1709 | 48254.70 (48150 – 48442) | 1834 | 0.033 |
| Random moves | 16 | 71685.40 (71509 – 71835) | 813 | 48270.70 (48166 – 48428) | 1160 | 0.033 |
| Random moves | 32 | 72316.50 (72007 – 72618) | 777 | 48929.50 (48708 – 49194) | 842 | 1.156 |
| Segment shuffle | 8 | 72272.60 (71714 – 72759) | 2376 | 48885.90 (48288 – 49480) | 2382 | 1.080 |
| Segment shuffle | 16 | 71891.80 (71616 – 72341) | 1743 | 48657.00 (48206 – 49162) | 1795 | 0.577 |
| Segment shuffle | 32 | 71727.50 (71606 – 71844) | 1320 | 48562.50 (48204 – 49240) | 1290 | 0.364 |
| Segment shuffle | 64 | 72148.70 (71861 – 73053) | 822 | 48732.20 (48368 – 49333) | 790 | 0.834 |
| Segment replacement | 2 | 71693.20 (71534 – 72108) | 1713 | 48308.90 (48164 – 48942) | 1858 | 0.078 |
| **Segment replacement** | **4** | 71696.20 (71513 – 72129) | 1393 | 48239.30 (48150 – 48446) | 1458 | **0.008** |
| Segment replacement | 6 | 71748.90 (71545 – 72190) | 1250 | 48334.40 (48180 – 48592) | 1312 | 0.143 |
| Segment replacement | 8 | 71766.20 (71602 – 71967) | 1111 | 48511.20 (48284 – 48743) | 1196 | 0.338 |

**Chosen: segment replacement, size 4.** Random moves with size 8 or 16 are almost as good (the difference is smaller than the differences between runs). Segment shuffle is the worst of the three.

## Results

- MSLS and ILS: 20 runs for each instance. Other methods: 200 runs (as in the previous reports).
- The tables show `average (min – max)`.
- Times were measured on an AMD Ryzen 7 5700U. This is a different computer than in assignment 5, so the times of the old methods are about 2 times longer than in that report. Their objective values are exactly the same.

### Objective function

| Method | TSPA | TSPB |
|---|---|---|
| Weighted 2-regret (NN any position) | 75549.36 (72419 – 78504) | 55698.94 (50485 – 61406) |
| Weighted 2-regret (greedy cycle) | 73349.74 (72011 – 75532) | 57766.23 (52906 – 63326) |
| Steepest LS, two-edges exchange, random start | 76199.78 (74209 – 79975) | 52570.36 (50165 – 56169) |
| Steepest LS, two-edges exchange, greedy start | 73000.46 (71955 – 74861) | 53091.99 (49346 – 60354) |
| Steepest LS with LM, two-edges exchange, random start | 76106.55 (73779 – 79847) | 52528.90 (50504 – 55624) |
| **MSLS** | 73604.65 (72949 – 74107) | 50231.95 (49835 – 50701) |
| **ILS (segment replacement, size 4)** | 71659.00 (71484 – 72076) | 48276.25 (48165 – 48667) |

On both instances all 20 ILS runs are better than the best MSLS run (Mann-Whitney U test: p < 0.001).

### Running time (ms)

| Method | TSPA | TSPB |
|---|---|---|
| Weighted 2-regret (NN any position) | 2.579 (2.248 – 4.701) | 2.487 (2.234 – 4.394) |
| Weighted 2-regret (greedy cycle) | 2.654 (2.320 – 6.687) | 2.596 (2.310 – 6.247) |
| Steepest LS, two-edges exchange, random start | 8.352 (6.719 – 12.103) | 8.239 (6.716 – 13.777) |
| Steepest LS, two-edges exchange, greedy start | 3.239 (2.485 – 7.178) | 3.702 (2.584 – 7.460) |
| Steepest LS with LM, two-edges exchange, random start | 2.445 (1.854 – 5.073) | 2.463 (1.947 – 5.143) |
| **MSLS** | 1051.285 (1010.152 – 1145.799) | 1067.970 (969.407 – 1184.952) |
| **ILS (segment replacement, size 4)** | 1051.772 (1051.300 – 1052.504) | 1068.486 (1068.015 – 1069.875) |

The time limit of ILS was 1051.285 ms on TSPA and 1067.970 ms on TSPB (the average time of MSLS). ILS ends after the local search that was running when the limit passed, so it is at most 2 ms longer.

### ILS - number of runs of the local search

| | TSPA | TSPB |
|---|---|---|
| Runs of the local search | 1397.0 (1352 – 1462) | 1481.8 (1411 – 1535) |
| Accepted (better) solutions | 29.6 (20 – 49) | 31.1 (18 – 47) |

MSLS always makes 400 runs of the local search.

## Visualization

Gray dots are nodes that were not selected. Selected nodes are colored by their cost, and bigger dots mean higher cost.

![Best solutions](solutions.png)

## Best solutions

### MSLS

TSPA (72949):

28, 156, 35, 185, 102, 87, 45, 73, 135, 181, 192, 158, 58, 84, 134, 72, 176, 174, 150, 106, 89, 42, 151, 57, 64, 107, 88, 78, 193, 153, 75, 170, 146, 159, 130, 47, 147, 93, 50, 3, 1, 178, 101, 55, 29, 136, 186, 164, 8, 54, 9, 33, 131, 36, 177, 52, 179, 53, 140, 144, 67, 16, 51, 139, 112, 157, 71, 4, 76, 132, 90, 83, 160, 123, 100, 152, 108, 38, 91, 80, 48, 31, 60, 49, 11, 63, 149, 116, 168, 95, 97, 127, 69, 171, 2, 189, 187, 30, 141, 180

TSPB (49835):

20, 14, 110, 2, 74, 17, 171, 99, 88, 179, 87, 82, 51, 85, 59, 73, 167, 181, 152, 34, 24, 67, 66, 27, 3, 184, 151, 122, 160, 69, 183, 30, 21, 38, 47, 140, 154, 97, 26, 125, 170, 115, 180, 155, 71, 40, 60, 45, 134, 175, 197, 6, 29, 132, 103, 178, 65, 177, 138, 158, 145, 28, 149, 13, 146, 116, 147, 121, 198, 96, 120, 133, 136, 172, 8, 117, 72, 89, 57, 185, 76, 104, 190, 70, 187, 81, 94, 105, 61, 196, 114, 10, 54, 162, 192, 80, 127, 129, 90, 153

### ILS (segment replacement, size 4)

TSPA (71484):

180, 132, 76, 4, 71, 157, 91, 80, 48, 31, 60, 116, 149, 63, 168, 49, 108, 152, 100, 123, 83, 160, 97, 127, 69, 129, 104, 171, 2, 189, 187, 30, 141, 87, 45, 73, 135, 114, 181, 192, 158, 58, 84, 134, 72, 176, 150, 106, 113, 89, 42, 151, 182, 57, 64, 107, 88, 78, 193, 153, 170, 146, 159, 130, 47, 147, 101, 29, 178, 184, 136, 186, 164, 1, 169, 3, 50, 93, 85, 174, 8, 54, 9, 33, 131, 36, 177, 52, 179, 53, 140, 144, 67, 16, 51, 156, 35, 185, 102, 28

TSPB (48165):

179, 88, 99, 171, 17, 74, 20, 2, 14, 153, 90, 129, 127, 80, 192, 162, 54, 78, 10, 114, 196, 61, 105, 94, 81, 187, 70, 190, 104, 76, 185, 57, 89, 48, 96, 198, 121, 42, 147, 116, 37, 146, 13, 149, 28, 145, 158, 177, 125, 170, 115, 6, 29, 132, 197, 36, 175, 134, 45, 157, 60, 40, 71, 155, 97, 154, 140, 47, 38, 21, 30, 183, 69, 160, 172, 136, 133, 120, 8, 117, 72, 46, 86, 184, 3, 151, 27, 66, 67, 24, 34, 152, 181, 167, 73, 59, 85, 51, 82, 87

## Solution check

Checks in the notebook (cell "Solution check"), all passed:

- each best solution has 100 different nodes from 0..199,
- its objective computed from scratch with plain loops is equal to the reported one,
- the best solutions of the local search methods, MSLS and ILS are local optima (every neighbor was built and evaluated from scratch),
- every ILS run took at least the time limit and at most 5 ms more.

## Source code

https://github.com/Adam-Mazur/evolutionary-computation-2026 (this assignment: `a6/main.ipynb`). The instance files `TSPA.csv` and `TSPB.csv` (provided with the task, not in the repository) are read from the root of the repository or from `data/`.

## Conclusions

- ILS is clearly better than MSLS in the same time: 71659 vs 73605 on TSPA (2.6% better) and 48276 vs 50232 on TSPB (3.9% better). The worst ILS run is better than the best MSLS run on both instances.
- The average of ILS is better than the best single solution of the earlier methods in the table (71955 on TSPA, 49346 on TSPB).
- ILS makes 3.5-3.7 times more runs of the local search than MSLS in the same time (about 1400-1480 vs 400). A local search after a small perturbation starts from an almost good solution, so it is much shorter than one from a random solution.
- MSLS is still much better than one run of the local search (73605 vs 76107 on TSPA, 50232 vs 52529 on TSPB), but each run starts from zero and nothing from the earlier runs is used.
- The size of the perturbation matters. Too small gives worse results even with many more local search runs (random moves with size 4: about 2700-3000 runs), probably because the local search often goes back to the same solution. Too large also gives worse results: the solution is damaged more and there is time for fewer local search runs (random moves with size 32, segment replacement with size 8).
- Perturbations that change the set of the selected nodes worked better than the one that changes only the order (segment shuffle). Segment replacement with size 4 and random moves with size 8-16 gave almost the same results.
- Only about 30 of about 1400 local search runs in ILS give a better solution.
