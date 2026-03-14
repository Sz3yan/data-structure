# dsa-python

Data structures and algorithms implemented in Python, with security-domain applications demonstrating real-world usage.

---

## Structure

```
dsa-python/
├── structures/          # Core data structure implementations
├── algorithms/          # Algorithm implementations by category
├── problems/            # Competitive programming problems by pattern
├── applications/        # Security mini-projects using DSA
└── tests/               # Unit tests
```

---

## Data Structures

| Structure | File | Time (avg) | Space | Notes |
|---|---|---|---|---|
| Dynamic Array | `structures/arrays.py` | O(1) access, O(n) insert | O(n) | Amortised O(1) append |
| Singly Linked List | `structures/linked_list.py` | O(n) search, O(1) head insert | O(n) | |
| Stack / Queue | `structures/stack_queue.py` | O(1) push/pop/enqueue/dequeue | O(n) | Deque-backed |
| Binary Search Tree | `structures/trees.py` | O(log n) avg, O(n) worst | O(n) | Includes AVL variant |
| Graph (adj list) | `structures/graphs.py` | O(V+E) traversal | O(V+E) | Directed & undirected |
| Min/Max Heap | `structures/heaps.py` | O(log n) insert/extract | O(n) | |
| Hash Map | `structures/hash_maps.py` | O(1) avg get/set | O(n) | Open addressing + chaining |
| Trie | `structures/tries.py` | O(m) insert/search | O(m·n) | m = key length |
| Union-Find | `structures/union_find.py` | O(α(n)) ≈ O(1) | O(n) | Path compression + union by rank |
| Bloom Filter | `structures/bloom_filter.py` | O(k) insert/query | O(m) | Probabilistic, zero false negatives |

---

## Algorithms

### Sorting

| Algorithm | File | Best / Avg / Worst | Space | Stable |
|---|---|---|---|---|
| Bubble Sort | `algorithms/sorting/bubble_sort.py` | O(n) / O(n²) / O(n²) | O(1) | Yes |
| Merge Sort | `algorithms/sorting/merge_sort.py` | O(n log n) all | O(n) | Yes |
| Quick Sort | `algorithms/sorting/quick_sort.py` | O(n log n) / O(n log n) / O(n²) | O(log n) | No |
| Heap Sort | `algorithms/sorting/heap_sort.py` | O(n log n) all | O(1) | No |
| Counting Sort | `algorithms/sorting/counting_sort.py` | O(n+k) | O(k) | Yes |
| Radix Sort | `algorithms/sorting/radix_sort.py` | O(nk) | O(n+k) | Yes |
| Tim Sort | `algorithms/sorting/tim_sort.py` | O(n) / O(n log n) / O(n log n) | O(n) | Yes |

### Searching

| Algorithm | File | Time | Space |
|---|---|---|---|
| Binary Search | `algorithms/searching/binary_search.py` | O(log n) | O(1) |
| Linear Search | `algorithms/searching/linear_search.py` | O(n) | O(1) |
| Interpolation Search | `algorithms/searching/interpolation_search.py` | O(log log n) avg | O(1) |
| Exponential Search | `algorithms/searching/exponential_search.py` | O(log n) | O(1) |

### Graph Traversal

| Algorithm | File | Time | Space | Use case |
|---|---|---|---|---|
| BFS | `algorithms/graph_traversal/bfs.py` | O(V+E) | O(V) | Shortest path (unweighted) |
| DFS | `algorithms/graph_traversal/dfs.py` | O(V+E) | O(V) | Cycle detection, topo sort |
| Dijkstra | `algorithms/graph_traversal/dijkstra.py` | O((V+E) log V) | O(V) | Shortest path (non-negative weights) |
| Bellman-Ford | `algorithms/graph_traversal/bellman_ford.py` | O(VE) | O(V) | Negative weights, cycle detection |
| Floyd-Warshall | `algorithms/graph_traversal/floyd_warshall.py` | O(V³) | O(V²) | All-pairs shortest path |
| A* | `algorithms/graph_traversal/astar.py` | O(E) best | O(V) | Heuristic pathfinding |
| Topological Sort | `algorithms/graph_traversal/topological_sort.py` | O(V+E) | O(V) | DAG ordering |

### Dynamic Programming

| Problem | File | Time | Space |
|---|---|---|---|
| 0/1 Knapsack | `algorithms/dynamic_programming/knapsack.py` | O(nW) | O(nW) |
| Longest Common Subsequence | `algorithms/dynamic_programming/lcs.py` | O(mn) | O(mn) |
| Longest Increasing Subsequence | `algorithms/dynamic_programming/longest_increasing_subsequence.py` | O(n log n) | O(n) |
| Coin Change | `algorithms/dynamic_programming/coin_change.py` | O(n·amount) | O(amount) |
| Matrix Chain Multiplication | `algorithms/dynamic_programming/matrix_chain.py` | O(n³) | O(n²) |
| Edit Distance | `algorithms/dynamic_programming/edit_distance.py` | O(mn) | O(mn) |

### Backtracking

| Problem | File | Notes |
|---|---|---|
| N-Queens | `algorithms/backtracking/n_queens.py` | Constraint propagation |
| Sudoku Solver | `algorithms/backtracking/sudoku_solver.py` | Arc consistency |
| Permutations | `algorithms/backtracking/permutations.py` | Swap-based in-place |
| Combinations | `algorithms/backtracking/combinations.py` | With pruning |
| Word Search | `algorithms/backtracking/word_search.py` | Grid DFS with visited mask |

### Greedy

| Problem | File | Notes |
|---|---|---|
| Activity Selection | `algorithms/greedy/activity_selection.py` | Sort by end time |
| Huffman Coding | `algorithms/greedy/huffman_coding.py` | Min-heap driven |
| Interval Scheduling | `algorithms/greedy/interval_scheduling.py` | Maximise non-overlapping |
| Fractional Knapsack | `algorithms/greedy/fractional_knapsack.py` | Sort by value/weight ratio |

### Divide & Conquer

| Problem | File | Time |
|---|---|---|
| Merge Sort | `algorithms/divide_conquer/merge_sort_dc.py` | O(n log n) |
| Binary Search | `algorithms/divide_conquer/binary_search_dc.py` | O(log n) |
| Closest Pair of Points | `algorithms/divide_conquer/closest_pair.py` | O(n log n) |
| Strassen Matrix Multiplication | `algorithms/divide_conquer/strassen_matrix.py` | O(n^2.807) |

---

## Problems by Pattern

| Pattern | Directory | Key technique |
|---|---|---|
| Arrays & Strings | `problems/arrays_strings/` | Hash maps, prefix sums |
| Trees & Graphs | `problems/trees_graphs/` | BFS/DFS, recursion |
| Dynamic Programming | `problems/dp/` | Memoisation, tabulation |
| Intervals | `problems/intervals/` | Sort by start, greedy merge |
| Sliding Window | `problems/sliding_window/` | Expand/contract window |
| Two Pointers | `problems/two_pointers/` | Converging, fast/slow |
| Bit Manipulation | `problems/bit_manipulation/` | XOR, masks, shifts |

---

## Security Applications

Real-world security tooling built on top of these data structures.

| Project | Directory | DS used | What it does |
|---|---|---|---|
| IOC Lookup Engine | `applications/threat_detection/ioc_lookup.py` | Hash map | O(1) lookup of IPs, domains, hashes against threat feeds |
| Domain Threat Matcher | `applications/threat_detection/domain_matcher.py` | Trie | Prefix-match malicious domains and DGA subdomains |
| Malware Hash Screener | `applications/threat_detection/malware_screener.py` | Bloom filter | Probabilistic pre-filter before full DB lookup |
| Brute-Force Detector | `applications/log_analysis/brute_force_detector.py` | Sliding window | Flag N failed auth attempts within a rolling time window |
| Session Correlator | `applications/log_analysis/session_correlator.py` | Stack | Match open/close event pairs, surface unclosed sessions |
| Rate Limiter | `applications/log_analysis/rate_limiter.py` | Deque | Per-source sliding window rate limiting |
| CVE Timeline Analyser | `applications/log_analysis/cve_timeline.py` | Binary search | Range queries over sorted CVE records by date |
| Network Topology Mapper | `applications/network_scanning/topology_mapper.py` | Graph + BFS | Traverse host reachability from a seed node |
| Port Scanner Prioritiser | `applications/network_scanning/port_scanner.py` | Min-heap | Dijkstra-based scan ordering by weighted port priority |
| C2 Cluster Detector | `applications/network_scanning/c2_cluster.py` | Union-Find | Group hosts by shared indicators into C2 clusters |

---

## Running

```bash
pip install -r requirements.txt

# Run any application directly
python applications/threat_detection/ioc_lookup.py
python applications/log_analysis/brute_force_detector.py

# Run tests
pytest tests/
```

---

## File Template

Every implementation file follows this convention:

```python
"""
<Name>
======
<How it works and why it's designed this way.>

Time complexity:  O(...)
Space complexity: O(...)

When to use vs alternatives:
- Prefer over X when ...
- Prefer X when ...
"""
from typing import ...

class ...:
    def method(self) -> ...:
        """O(?) — why this operation costs what it costs."""
        ...

if __name__ == "__main__":
    # Worked examples covering normal cases and edge cases
    ...
```
