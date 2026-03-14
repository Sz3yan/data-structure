# Complexity Reference

Quick-reference cheat sheet for all implementations in this repo.

## Data Structure Operations

| Structure       | Access  | Search  | Insert  | Delete  | Space  |
|----------------|---------|---------|---------|---------|--------|
| Array           | O(1)    | O(n)    | O(n)    | O(n)    | O(n)   |
| Linked List     | O(n)    | O(n)    | O(1)*   | O(1)*   | O(n)   |
| Stack           | O(n)    | O(n)    | O(1)    | O(1)    | O(n)   |
| Queue           | O(n)    | O(n)    | O(1)    | O(1)    | O(n)   |
| Hash Map        | -       | O(1)**  | O(1)**  | O(1)**  | O(n)   |
| BST             | O(log n)| O(log n)| O(log n)| O(log n)| O(n)  |
| Heap            | O(1)*** | O(n)    | O(log n)| O(log n)| O(n)   |
| Trie            | O(m)    | O(m)    | O(m)    | O(m)    | O(m·n) |
| Graph (adj list)| -       | O(V+E)  | O(1)    | O(E)    | O(V+E) |
| Union-Find      | -       | O(α(n)) | O(α(n)) | -       | O(n)   |
| Bloom Filter    | -       | O(k)    | O(k)    | -       | O(m)   |

\* at known node  
\*\* average; O(n) worst case  
\*\*\* min/max only

## Sorting Algorithms

| Algorithm    | Best       | Average    | Worst      | Space    | Stable |
|-------------|------------|------------|------------|----------|--------|
| Bubble Sort  | O(n)       | O(n²)      | O(n²)      | O(1)     | Yes    |
| Merge Sort   | O(n log n) | O(n log n) | O(n log n) | O(n)     | Yes    |
| Quick Sort   | O(n log n) | O(n log n) | O(n²)      | O(log n) | No     |
| Heap Sort    | O(n log n) | O(n log n) | O(n log n) | O(1)     | No     |
| Counting Sort| O(n+k)     | O(n+k)     | O(n+k)     | O(k)     | Yes    |
| Radix Sort   | O(nk)      | O(nk)      | O(nk)      | O(n+k)   | Yes    |
| Tim Sort     | O(n)       | O(n log n) | O(n log n) | O(n)     | Yes    |

## Graph Algorithms

| Algorithm       | Time             | Space | Notes                        |
|----------------|------------------|-------|------------------------------|
| BFS             | O(V+E)           | O(V)  | Shortest path (unweighted)   |
| DFS             | O(V+E)           | O(V)  | Cycle detection              |
| Dijkstra        | O((V+E) log V)   | O(V)  | Non-negative weights only    |
| Bellman-Ford    | O(VE)            | O(V)  | Handles negative weights     |
| Floyd-Warshall  | O(V³)            | O(V²) | All-pairs shortest path      |
| A*              | O(E log V)       | O(V)  | Requires admissible heuristic|
| Topological Sort| O(V+E)           | O(V)  | DAG only                     |

## When to Pick What

**Hash map vs Trie**: Use trie when you need prefix matching or autocomplete. Use hash map when you need exact O(1) lookups.

**BFS vs DFS**: BFS for shortest path in unweighted graphs. DFS for cycle detection, topological sort, or when memory is constrained.

**Dijkstra vs Bellman-Ford**: Dijkstra is faster (O((V+E) log V)) but requires non-negative edge weights. Use Bellman-Ford when negative weights are present.

**Heap vs Sorted Array**: Heap when you only need the min/max repeatedly. Sorted array when you need arbitrary access.

**Union-Find vs BFS for connectivity**: Union-Find is faster for dynamic connectivity (edges added incrementally). BFS/DFS is better for static graphs.
