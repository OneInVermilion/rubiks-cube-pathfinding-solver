# Rubik's Cube Solver using Classical Search Algorithms

A comparative implementation of multiple pathfinding and state-space search algorithms for solving the **3×3 Rubik's Cube**. This project explores how uninformed and informed search techniques perform on a complex combinatorial puzzle, with a focus on solution quality, search efficiency, and computational cost.

The project serves as both an educational implementation of classical AI search algorithms and the experimental foundation for a research-style paper analyzing their performance.

---

## Overview

The Rubik's Cube can be modeled as a large state-space search problem, where each cube configuration represents a state and each valid rotation represents an action leading to another state.

This project implements several search algorithms to find a sequence of moves that transforms a scrambled cube into its solved state. Each algorithm is evaluated based on metrics such as execution time, number of expanded states, memory usage, and solution length.

---

## Implemented Algorithms

### Depth-First Search (DFS)

* Explores one branch of the search tree as deeply as possible before backtracking.
* Low memory requirements.
* Does not guarantee the shortest solution.
* Primarily included for comparison purposes.

### Breadth-First Search (BFS)

* Explores states level by level.
* Guarantees the shortest solution in terms of number of moves.
* Requires significant memory due to storing the frontier.
* Suitable only for shallow search depths.

### Heuristic Search

* Uses domain-specific heuristic functions to estimate how close a cube state is to the solved configuration.
* Prioritizes more promising states.
* Reduces unnecessary exploration compared to uninformed search.

### A* Search

* Combines actual path cost (`g(n)`) with heuristic estimation (`h(n)`).
* Finds optimal solutions when using an admissible heuristic.
* Generally provides the best balance between search efficiency and solution quality among the implemented methods.

---

## Features

* Complete Rubik's Cube state representation
* Legal cube move generation
* State expansion and traversal
* Multiple search algorithm implementations
* Performance benchmarking
* Solution path reconstruction
* Comparative algorithm analysis
---

## License

This project is intended for educational and research purposes.
