# ASA Projects – Análise e Síntese de Algoritmos 2024/2025

This repository contains the three reports developed for the course *Análise e Síntese de Algoritmos* (ASA) during the academic year 2024/2025.  
Each project explores a different class of algorithmic problems, ranging from dynamic programming and graph traversal to linear optimization.

---

## Description of the Work

The set of projects covers three major algorithmic paradigms:

1. **Project 1:** Evaluation of arithmetic expressions using dynamic programming to determine if a target value can be obtained from a sequence of numbers and a matrix of binary operations.
2. **Project 2:** Representation of a metro network as a graph to compute the minimum number of line changes between stations using breadth-first search (BFS).
3. **Project 3:** Optimization of Christmas gift distribution among factories, countries, and children using binary linear programming.

These projects collectively demonstrate the application of theoretical concepts such as algorithmic complexity analysis, optimization modeling, and experimental performance evaluation.

---

## Combined Problem Overview

Across all three projects, the main goal was to implement algorithmic solutions that are both theoretically sound and empirically efficient. Each problem presents a unique computational challenge:

1. **Combinatorial Search (Project 1):** Determining feasible operations to reach a target value.
2. **Graph Exploration (Project 2):** Finding optimal paths with minimal transitions.
3. **Constraint Satisfaction (Project 3):** Maximizing an objective while respecting a set of linear constraints.

Despite their distinct formulations, each problem emphasizes the relationship between algorithmic design, complexity analysis, and experimental verification.

---

## Unified Solution Approach

### 1. Dynamic Programming – Expression Evaluation

The first project focuses on a recursive decomposition of the input sequence into smaller subproblems.  
For each interval of the sequence, the algorithm evaluates all possible partitions and combinations based on the operation matrix.

- **Algorithm Type:** Bottom-up Dynamic Programming  
- **Core Idea:** Avoid redundant computation by storing intermediate results in a DP table.  
- **Complexity:**
  - Input reading: O(n² + m)
  - DP table filling: O(m³ · n²)
  - Expression reconstruction and output: O(m)
  - **Overall:** O(m³ · n²)

Although the theoretical complexity is cubic, experimental data show subcubic practical performance due to early termination and pruning optimizations.

---

### 2. Graph Modeling and BFS – Metro Network

The second project converts a metro system into a graph representation.  
Each station and line is mapped to nodes and edges that capture connectivity between lines passing through the same station.

- **Algorithm Type:** Graph Traversal using BFS  
- **Core Idea:** Build a “line graph” where nodes represent metro lines, and edges represent shared stations. Then perform BFS to compute the minimum number of line changes.  
- **Complexity:**
  - Input reading: O(m)
  - Line graph construction: O(n · l²)
  - BFS traversal: O(l³)
  - **Overall:** O(m + n·l² + l³)

Experimental analysis showed linear correlation between predicted and observed runtime growth. The BFS implementation successfully scales with network size and line density.

---

### 3. Linear Optimization – Gift Distribution Problem

The third project models an allocation problem as a binary linear program.  
The objective is to maximize the number of children receiving gifts, considering:
- Factory stock capacities
- Country export limits
- Minimum quotas of gifts per country
- Valid assignments between factories and children

- **Algorithm Type:** Binary Linear Programming (solved with PuLP)  
- **Variables:**
  - `x_i` – Binary variable indicating whether child *i* is served.
  - `y_ij` – Binary variable indicating whether factory *j* serves child *i*.
- **Objective Function:**
  - Maximize Σ x_i (maximize the total number of children served)
- **Constraints:**
  - Each child can be served by at most one valid factory.
  - Factory capacity (stock limit) cannot be exceeded.
  - Each country must reach its minimum number of gifts.
  - Export limits per country cannot be exceeded.

- **Complexity:**
  - Number of variables: O(t·n + t)
  - Number of constraints: O(t + n + m)
  - **Overall:** O(t·n + m)

Experimental evaluation confirmed the expected linear behavior between the number of entities (factories, countries, children) and execution time.

---

## Theoretical Complexity Comparison

| Project | Paradigm | Core Algorithm | Theoretical Complexity |
|----------|-----------|----------------|------------------------|
| 1 | Dynamic Programming | Interval combination with memoization | O(m³ · n²) |
| 2 | Graph Theory | BFS over line graph | O(m + n·l² + l³) |
| 3 | Linear Optimization | Binary linear model (PuLP) | O(t·n + m) |

Each project follows the same methodological framework:
1. Define the mathematical model or algorithmic formulation.
2. Analyze asymptotic complexity.
3. Implement and test experimentally.
4. Compare empirical results to theoretical predictions.

---

## Experimental Evaluation Summary

Across all three projects:
- Test instances were systematically generated to increase problem size in controlled increments.
- Execution time was recorded for each instance and compared to theoretical expectations.
- All three algorithms displayed strong agreement between theoretical and empirical complexity.

While Project 1 demonstrated near-logarithmic practical growth due to optimizations, Projects 2 and 3 maintained the expected linear or polynomial scaling trends.

---

## Tools and Implementation Details

- **Programming Language:** Python 3  
- **Libraries and Frameworks:**
  - `PuLP` – Linear programming solver (Project 3)
  - `collections.deque` – Efficient BFS traversal (Project 2)
  - `matplotlib`, `numpy` – Experimental data visualization and analysis
- **Development Environment:**  
  - Linux-based setup
  - Git and GitHub for version control

---

## Structure and Execution

Each project is structured as an independent Python module:

project1/
main.py
input/
output/
project2/
main.py
input/
output/
project3/
main.py
input/
output/


To execute a project:
```bash
python3 projectX/main.py < input/inputX.txt > output/outputX.txt
