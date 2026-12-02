# Competitive Programming

A collection of Python 3 solutions and practice scripts from programming contests.

## Topics covered

- **Graph algorithms** — adjacency lists, breadth-first search, shortest paths in weighted and unweighted graphs, and path reconstruction.
- **Searching and sorting** — binary search on the answer, two-pointer scans, and sort-based pairing.
- **Prefix and suffix techniques** — prefix sums, range frequency queries, subarray counting, and prefix and suffix GCDs.
- **Strings and counting** — substring and subsequence processing, grouping repeated characters, frequency maps, and sets.
- **Greedy reasoning and simulation** — sequence partitioning, selection under constraints, and step-by-step state updates.
- **Recursion and constructive algorithms** — backtracking, combinatorial enumeration, and constructing arrays and matrices under constraints.
- **Number theory and discrete math** — divisibility, modular arithmetic, primality tests, sieving, parity, and pair counting.

## Selected examples

| Example | Approach |
| --- | --- |
| [Message Route](message_route.py) | Breadth-first search with parent tracking to reconstruct a shortest path in an unweighted graph. |
| [Dijkstra's Algorithm](dijkstra.py) | Heap-based shortest-path distances in a weighted graph. |
| [GCD on Blackboard](exercises/gcd_on_blackboard.py) | Prefix and suffix GCDs to find the best result after removing one element. |
| [Backtracking](practice/backtracking.py) | Recursive generation of all strings of a given length over `0`, `1`, and `2`. |

Browse [exercises](exercises/) for individual problems, [practice](practice/) for algorithm drills, and [rcp_08](rcp_08/) and [rcp_1120](rcp_1120/) for contest sets.

## Running an example

Run a script with Python 3 from the repository root.

```text
python exercises/gcd_on_blackboard.py
```

Enter the following two lines. The script prints `6`, the greatest common divisor of `12` and `18` after removing `15`.

```text
3
12 15 18
```
