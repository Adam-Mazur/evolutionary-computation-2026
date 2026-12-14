# Assignment 8: Global convexity (fitness-distance/similarity correlations) tests

Team:

- Adam Mazur 160297
- Jakub Jęsiek 160312

## Problem description

We are given three columns of integers with a row for each node. The first two columns contain x and y coordinates of the node positions in a plane. The third column contains node costs. The goal is to select exactly 50% of the nodes (if the number of nodes is odd we round the number of nodes to be selected up) and form a Hamiltonian cycle (closed path) through this set of nodes such that the sum of the total length of the path plus the total cost of the selected nodes is minimized.

The distances between nodes are calculated as Euclidean distances rounded mathematically to integer values. The distance matrix is calculated just after reading an instance and then only the distance matrix (no node coordinates) is accessed by the optimization methods.

## Experiment

For each instance:

```
for r = 0..999
    x_r := GreedyLS(random solution)                       (1000 local optima)
g := the best solution of 20 runs of ILS                   (very good solution)
for each similarity measure sim (common edges, common nodes)
    for each version (Average, Best of 1000, Very good)
        points := SimilarityPoints(x_0..x_999, g, sim) of this version
        draw the chart of the points and compute their correlation coefficient
```

This gives 12 charts: 2 instances, 2 similarity measures, 3 versions. The steps are described below.

### Local optima: greedy local search

The local search from assignment 3, greedy version, with two-edges exchange as the intra-route move. A solution is kept as two arrays: `sol` (the cycle) and `unsel` (the nodes that are not selected). The neighborhood:

- inter-route moves: exchange of a selected node `sol[i]` with a not selected node `unsel[k]` (100 * 100 moves),
- intra-route moves: two-edges exchange, edges `(sol[i], sol[i+1])` and `(sol[j], sol[j+1])` are replaced with `(sol[i], sol[j])` and `(sol[i+1], sol[j+1])`, i.e. `sol[i+1..j]` is reversed (4850 moves).

The moves are evaluated with deltas of the objective function. The first improving move found is applied:

```
GreedyLS(sol, unsel):
    moves := list of all inter-route and intra-route moves
    repeat
        found := false
        for t = 0 .. |moves| - 1
            r := random integer from t .. |moves| - 1
            swap moves[t] and moves[r]
            if delta(moves[t]) < 0
                apply moves[t] to sol, unsel
                found := true
                break
    until not found
    return sol
```

Both kinds of moves are in one list, which is browsed in a uniformly random order (lazy Fisher-Yates shuffle). The search stops when a whole pass over the neighborhood finds no improving move, so every result is a local optimum.

The starting solutions are 1000 random solutions for each instance (100 different random nodes in a random order).

### Very good solution: ILS

The best method so far is ILS from assignment 6 (the best version in assignments 6 and 7): steepest local search with the list of improving moves, perturbation - segment replacement of size 4 (4 consecutive nodes of the cycle are replaced with 4 random not selected nodes), only better solutions are accepted, random starting solution. It was run again: 20 runs for each instance, with the same settings as in assignments 6 and 7. The time limit is the average running time of MSLS (400 runs of the local search), measured again before ILS: 418.2 ms on TSPA and 413.3 ms on TSPB. The best of the 20 runs is the very good solution:

| | TSPA | TSPB |
|---|---|---|
| ILS, 20 runs: `average (min – max)` | 71569.10 (71484 – 71753) | 48233.50 (48150 – 48609) |
| Very good solution | 71484 | 48150 |

### Similarity measures

Two measures of the similarity of solutions `a` and `b` (cycles of 100 nodes):

- **common nodes** - the number of nodes selected in both solutions,
- **common edges** - the number of edges that are in both cycles. Edges are undirected: `{u, v}` is the same edge as `{v, u}`, so an edge counts as common also when the cycles go through it in opposite directions.

Both are between 0 and 100 (100 only for the same solution). For `a` we keep, for every node, its next and its previous node in the cycle (-1 if the node is not selected). Then the similarity is computed in one pass over `b`:

```
Neighbours(a):                           (positions modulo 100: a[100] = a[0], a[-1] = a[99])
    next_a[v] := -1 and prev_a[v] := -1 for every node v = 0..199
    for i = 0 .. 99
        next_a[a[i]] := a[i+1]
        prev_a[a[i]] := a[i-1]
    return next_a, prev_a

CommonNodes(a, b):
    next_a, prev_a := Neighbours(a)
    count := 0
    for i = 0 .. 99
        if next_a[b[i]] != -1                    (node b[i] is selected in a)
            count := count + 1
    return count

CommonEdges(a, b):
    next_a, prev_a := Neighbours(a)
    count := 0
    for i = 0 .. 99
        u, v := b[i-1], b[i]                     (edge {u, v} of b)
        if next_a[u] = v or prev_a[u] = v        (u and v are neighbours in a, in any direction)
            count := count + 1
    return count
```

### Three versions of the similarity

For the local optima `x_0, ..., x_999` of one instance, the very good solution `g` and one measure `sim`:

```
SimilarityPoints(x_0..x_999, g, sim):
    S[r][q] := sim(x_r, x_q) for all r, q = 0..999           (similarity matrix, S[r][r] = 100)
    b := the index of the local optimum with the lowest objective
    Average:       for r = 0..999:          point (f(x_r), (sum of S[r][q] for all q != r) / 999)
    Best of 1000:  for r = 0..999, r != b:  point (f(x_r), S[b][r])
    Very good:     for r = 0..999:          point (f(x_r), sim(g, x_r))
```

- **Average**: the average similarity to the 999 other local optima. The similarity of a solution to itself (`S[r][r] = 100`) is not included.
- **Best of 1000**: the similarity to `x_b`. The point of `x_b` itself is left out, because its similarity to itself is 100 (an outlier), so this chart has 999 points.
- **Very good**: the similarity to the ILS solution `g`. `g` is not one of the 1000 local optima (checked: its similarity to each of them is below 100 common edges), so nothing is left out and the chart has 1000 points.

Both measures are symmetric, so `S[r][q] = S[q][r]`. In the implementation `Neighbours(x_r)` is computed once for each row `r` of the matrix, so the matrix costs 1000 * 1000 passes over 100 nodes for each measure.

### Correlation coefficient

For the points `(f_1, s_1), ..., (f_N, s_N)` of a chart (N = 1000 or 999), where `f` is the objective and `s` the similarity, the Pearson correlation coefficient:

```
                     sum_i (f_i - mean(f)) * (s_i - mean(s))
r = -------------------------------------------------------------------
     sqrt( sum_i (f_i - mean(f))^2 )  *  sqrt( sum_i (s_i - mean(s))^2 )
```

It is between -1 and 1. The objective is minimized, so a negative `r` means that better (lower) local optima are more similar, which is what global convexity predicts; `r` close to 0 means no relation.

## Results

The 1000 local optima are all different. Their objective: TSPA 76231.06 (73524 – 79112), TSPB 52934.69 (50490 – 56698).

### Correlation coefficients

| Similarity to | TSPA, common edges | TSPA, common nodes | TSPB, common edges | TSPB, common nodes |
|---|---|---|---|---|
| Average (all other local optima) | -0.615 | -0.456 | -0.628 | -0.468 |
| Best of 1000 local optima | -0.414 | -0.438 | -0.502 | -0.594 |
| Very good solution (ILS) | -0.535 | -0.636 | -0.582 | -0.638 |

### Charts

x-axis: objective function of the local optimum, y-axis: its (average) similarity. Top row: common edges, bottom row: common nodes. Columns: average similarity to all other local optima, similarity to the best of the 1000 local optima, similarity to the very good solution from ILS. The correlation coefficient `r` is in the title of each chart.

![Charts, TSPA](charts_TSPA.png)

![Charts, TSPB](charts_TSPB.png)

## Very good solutions (ILS)

TSPA (71484):

180, 132, 76, 4, 71, 157, 91, 80, 48, 31, 60, 116, 149, 63, 168, 49, 108, 152, 100, 123, 83, 160, 97, 127, 69, 129, 104, 171, 2, 189, 187, 30, 141, 87, 45, 73, 135, 114, 181, 192, 158, 58, 84, 134, 72, 176, 150, 106, 113, 89, 42, 151, 182, 57, 64, 107, 88, 78, 193, 153, 170, 146, 159, 130, 47, 147, 101, 29, 178, 184, 136, 186, 164, 1, 169, 3, 50, 93, 85, 174, 8, 54, 9, 33, 131, 36, 177, 52, 179, 53, 140, 144, 67, 16, 51, 156, 35, 185, 102, 28

TSPB (48150):

81, 187, 70, 190, 104, 76, 185, 57, 89, 48, 96, 198, 121, 42, 147, 116, 37, 146, 13, 149, 28, 145, 158, 177, 125, 170, 115, 180, 6, 29, 132, 197, 36, 175, 134, 45, 157, 60, 40, 71, 155, 97, 154, 140, 47, 38, 21, 30, 183, 69, 160, 172, 136, 133, 120, 8, 117, 72, 46, 184, 3, 151, 27, 66, 67, 24, 34, 152, 181, 167, 73, 59, 85, 51, 82, 87, 179, 88, 99, 171, 17, 74, 20, 2, 14, 153, 90, 129, 127, 80, 192, 162, 54, 78, 10, 114, 196, 61, 105, 94

## Solution checker

Both very good solutions were checked with the provided solution checker (Solution checker.xlsx): each solution was put into the sheet of its instance, the sheet was recalculated, and in both cases the objective value of the checker is equal to ours.

Additional checks in the notebook, all passed:

- the very good solutions have 100 different nodes from 0..199, their objective computed from scratch with plain loops is equal to the reported one, and they are local optima (every neighbor was built and evaluated from scratch); the same for 5 random local optima of each instance,
- for every local optimum, the objective after the local search is equal to the objective of the starting solution plus the sum of the deltas of the applied moves,
- the similarity functions give the same values as a plain implementation with Python sets (500 random pairs of local optima for each instance and measure, and every local optimum with the very good solution).

## Source code

https://github.com/Adam-Mazur/evolutionary-computation-2026 (this assignment: `a8/main.ipynb`). The instance files `TSPA.csv` and `TSPB.csv` (provided with the task, not in the repository) are read from the root of the repository or from `data/`.

## Conclusions

- All 12 correlation coefficients are negative, between -0.41 and -0.64: local optima with a lower (better) objective are on average more similar to the other local optima and to the good solutions. So both instances are globally convex for both similarity measures. The correlations are moderate, not very strong: points with the same objective have quite different similarities.
- Common edges: the average similarity to all other local optima gives the strongest correlation (-0.615 and -0.628) and the similarity to the best of 1000 the weakest (-0.414 and -0.502). This is the same order as in the experiment of Boese, Kahng and Muddu for the TSP (lecture).
- Common nodes: the order is different. The average similarity gives the weakest correlation (-0.456 and -0.468) and the similarity to the very good solution the strongest (-0.636 and -0.638).
- The similarity to the very good solution from ILS gives a stronger correlation than the similarity to the best of 1000 in all 4 cases. The ILS solution is much better than the best local optimum (71484 vs 73524 on TSPA, 48150 vs 50490 on TSPB), and the local optima are on average more similar to it than to the best local optimum (50.3 vs 47.4 common edges on TSPA, 46.4 vs 44.4 on TSPB).
- The local optima differ much more in their edges than in their nodes. Two local optima have on average 41-43 common edges, but about 86 (TSPA) and 82 (TSPB) common nodes of 100. Even the local optima most similar to the very good solution have only 63-64 of its 100 edges.
- According to the lecture, the observed correlation for both features means that operators which keep the common edges and the common nodes of good solutions (recombination or destroy-repair guided by other solutions) are reasonable for this problem.
