## Squares with at least one solution
In order to find some path from every square, and given the symmetry of the chessboard, in reality it is enough to calculate just the paths of an octant of the board. In the case of a 7x7 board, the octant is formed of 10 elements: (1,1), (1,2), (1,3), (1,4), (2,2), (2,3), (2,4), (3,3), (3,4), (4,4).

Below there is a list of the path found for some elements of the octant using Warnsdorff heuristic:

```
List((1,1), (3,2), (1,3), (2,1), (4,2), (6,1), (7,3), (6,5), (7,7), (5,6), (3,7), (1,6), (2,4), (1,2), (3,1), (5,2), (7,1), (6,3), (7,5), (6,7), (4,6), (2,7), (1,5), (3,6), (1,7), (2,5), (3,3), (1,4), (2,6), (4,7), (6,6), (7,4), (5,5), (7,6), (5,7), (4,5), (6,4), (7,2), (5,1), (4,3), (2,2), (3,4), (5,3), (4,1), (6,2), (5,4), (3,5), (2,3), (4,4))
209 ms

List((2,2), (1,4), (2,6), (4,7), (6,6), (7,4), (6,2), (4,1), (5,3), (6,1), (7,3), (6,5), (7,7), (5,6), (3,7), (1,6), (2,4), (1,2), (3,1), (5,2), (7,1), (6,3), (7,5), (6,7), (4,6), (2,7), (1,5), (3,6), (1,7), (2,5), (1,3), (2,1), (4,2), (3,4), (5,5), (7,6), (5,7), (4,5), (3,3), (5,4), (3,5), (4,3), (6,4), (7,2), (5,1), (3,2), (1,1), (2,3), (4,4))
228 ms

List((3,3), (1,2), (3,1), (5,2), (7,1), (6,3), (7,5), (6,7), (4,6), (2,7), (1,5), (3,6), (1,7), (2,5), (3,7), (1,6), (2,4), (3,2), (1,1), (2,3), (4,2), (2,1), (1,3), (3,4), (2,6), (4,7), (6,6), (7,4), (6,2), (4,1), (2,2), (1,4), (3,5), (5,4), (7,3), (6,1), (5,3), (7,2), (5,1), (4,3), (5,5), (7,6), (5,7), (4,5), (6,4), (5,6), (7,7), (6,5), (4,4))
225 ms

List((4,4), (6,5), (7,7), (5,6), (3,7), (1,6), (2,4), (1,2), (3,1), (5,2), (7,1), (6,3), (7,5), (6,7), (4,6), (2,7), (1,5), (3,6), (1,7), (2,5), (1,3), (2,1), (4,2), (6,1), (7,3), (5,4), (6,6), (4,7), (2,6), (1,4), (2,2), (4,1), (6,2), (7,4), (5,5), (3,4), (5,3), (7,2), (5,1), (3,2), (1,1), (2,3), (3,5), (4,3), (6,4), (7,6), (5,7), (4,5), (3,3))
19 ms

List((1,3), (2,1), (4,2), (6,1), (7,3), (6,5), (7,7), (5,6), (3,7), (1,6), (2,4), (1,2), (3,1), (5,2), (7,1), (6,3), (7,5), (6,7), (4,6), (2,7), (1,5), (3,6), (1,7), (2,5), (3,3), (1,4), (2,6), (4,7), (6,6), (7,4), (6,2), (5,4), (3,5), (4,3), (2,2), (4,1), (5,3), (3,4), (5,5), (7,6), (5,7), (4,5), (6,4), (7,2), (5,1), (3,2), (1,1), (2,3), (4,4))
482 ms

List((2,4), (1,6), (3,7), (2,5), (1,7), (3,6), (5,7), (7,6), (6,4), (7,2), (5,1), (6,3), (7,1), (5,2), (7,3), (6,1), (4,2), (2,1), (1,3), (3,2), (1,1), (2,3), (1,5), (2,7), (4,6), (6,7), (7,5), (5,4), (6,6), (4,7), (2,6), (1,4), (2,2), (4,1), (6,2), (7,4), (5,5), (3,4), (5,3), (4,5), (3,3), (1,2), (3,1), (4,3), (3,5), (5,6), (7,7), (6,5), (4,4))
3468 ms
```

No path has been found for the following squares: **(1,2), (1,4), (2,3), (3,4)**.

According to this result, the solutions of the squares alternate between solution-no solution, starting with solution at (1,1). In other words, only squares of the same colour as (1,1) have solution.


### Square (1,2)

Program running for 1 week, from 24/02/2019 21:40 until 3/3/2019 19:28, on an AWS instance of type `c5.xlarge` with 4 cores Intel(R) Xeon(R) Platinum 8124M CPU @ 3.00GHz.

The program ran 3 different threads in parallel, each of them trying to find a path via one of the 3 neighbours of (1,2) - (3,1), (2,4) and (3,3) - by using the Warnsdorff heuristics


## Solutions for a given square using the method of permutation rotation

Although the Warnsdorff heuristic is widely used, not all solutions are Warnsdorff. The non-Warnsdorff solutions can be found with a regular backtracking algorithm.

In order to maximise the rate of non-Warnsdorff solutions found, we can permute the series of possible moves of the Knight and calculate one path for that permutation.

The list of possible moves is (2, 1), (1, 2), (-1, 2), (-2, 1), (-2, -1), (-1, -2), (1, -2), (2, -1) and therefore there are 8! (40320) permutations. Thus, this is the maximum number of solutions that can be found with this method.

The motivation behind this method is that, when using the regular backtracking algorithm, the Knight can get stuck in a branch of the possible paths for a long time before finding any solution. By using the permutation rotation method, the Knight is forced to try different branches at the same time. It's also possible to find repeated solutions.

