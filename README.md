# Algorithm & Data Structures Collection

A comprehensive repository dedicated to the implementation, analysis, and optimization of core Computer Science algorithms and foundational concepts. This repository tracks mathematical computations, dynamic programming blueprints, advanced graph traversal techniques, and introductory neural networks.

---

## Directory & File Overview

The source files in this repository are categorized by their programmatic design patterns and algorithmic paradigms.

### Foundational Data Structures & Sorting
*   **DynamicArrays.ipynb:** Implementation of dynamic array resizing mechanics, amortized time complexity, and memory allocation.
*   **MergeSort.ipynb:** A divide-and-conquer sorting algorithm demonstrating $O(N \log N)$ time complexity and stable sorting behavior.

### Searching & Graph Algorithms
*   **BinarySearch.ipynb:** Optimized logarithmic search implementation on sorted contiguous memory spaces.
*   **Dijkstra.ipynb:** Single-source shortest path algorithm utilizing priority queues for weighted directed/undirected graphs.
*   **TreemGraph_final.ipynb:** Comprehensive structural operations, traversals (BFS/DFS), and properties of trees and graph networks.

### Dynamic Programming (DP)
*   **DynamicProgrammingRodCutting.ipynb:** Optimization problem for cutting rods to maximize revenue, demonstrating top-down memoization and bottom-up tabular approaches.
*   **Dynamic_programming_Knapsack_problem.ipynb:** The classic 0/1 Knapsack optimization problem using 2D state matrices.
*   **Dynamic_programming_coin_changing.ipynb:** Combinatorial and optimization problem for finding the minimum number of coins or total ways to make change.
*   **LongestCommonSubsequence.ipynb:** Sequence alignment algorithm used for string matching and computational biology.

### Advanced & Mathematical Algorithms
*   **FFT_|_FastFourierTransform.ipynb:** Efficient $O(N \log N)$ computation of the Discrete Fourier Transform (DFT), optimized for signal processing and polynomial multiplication.
*   **Karatsuba_Multiplication_Algorithm.ipynb:** A fast divide-and-conquer multiplication algorithm that reduces the complexity of multiplying two $n$-digit numbers from $O(n^2)$ to $O(n^{\log_2 3}) \approx O(n^{1.585})$.

### Machine Learning Foundations
*   **nn_basic.ipynb:** Scratch-built implementation of basic artificial neural networks, backpropagation mechanics, and weight optimization.

---

## Technical Specifications & Paradigm Matrix

| Algorithm Type | Core Paradigm | Average Time Complexity | Space Complexity |
| :--- | :--- | :--- | :--- |
| **Binary Search** | Decrease and Conquer | $O(\log N)$ | $O(1)$ |
| **Merge Sort** | Divide and Conquer | $O(N \log N)$ | $O(N)$ |
| **Dijkstra** | Greedy Strategy | $O((V + E) \log V)$ | $O(V + E)$ |
| **Knapsack / Coin Change** | Dynamic Programming | $O(N \cdot W)$ / $O(N \cdot A)$ | $O(N \cdot W)$ / $O(N \cdot A)$ |
| **Karatsuba** | Divide and Conquer | $O(N^{1.585})$ | $O(\log N)$ |
| **Fast Fourier Transform** | Divide and Conquer (Cooley-Tukey) | $O(N \log N)$ | $O(N)$ |

---

## How to Use

Each file is self-contained within a Jupyter Notebook (`.ipynb`). To run the implementations locally or in a cloud environment:

1. Clone the repository:
   ```bash
   git clone https://github.com
   ```
2. Open the notebooks via Jupyter Lab, Jupyter Notebook, or VS Code:
   ```bash
   jupyter lab
   ```
3. Alternatively, upload the specific notebook directly to **Google Colab** to execute the code blocks cell by cell without local configuration.

---

## License

This project is licensed under the MIT License - see the LICENSE file for details.
