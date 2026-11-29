# AVL Trees, Graph Algorithms, and Sorting in C (Loudon Ch. 9, 11–12, 16)

## 1. AVL Self-Balancing BST Rotations (Loudon Ch. 9)

Each node tracks balance factor `bf = height(left) - height(right)` in `{-1, 0, +1}` (Loudon encodes `AVL_LFT_HEAVY = +1`, `AVL_BALANCED = 0`, `AVL_RGT_HEAVY = -1`).

When an insertion pushes a node's balance factor to `+2` or `-2`, restore `O(log n)` height with one of four `O(1)` pointer rotations:

| Imbalance at `node` | Child Lean | Rotation | Result Balance Factors |
| :--- | :--- | :--- | :--- |
| Left-heavy (`+2`) | `left` is `+1` (LL) | Single **Right Rotation** at `node` | Both `0` |
| Left-heavy (`+2`) | `left` is `-1` (LR) | **Left-Right Double Rotation** (`rotate_left(node->left)`, then `rotate_right(node)`) | Depends on `grandchild->bf` before rotation |
| Right-heavy (`-2`) | `right` is `-1` (RR) | Single **Left Rotation** at `node` | Both `0` |
| Right-heavy (`-2`) | `right` is `+1` (RL) | **Right-Left Double Rotation** (`rotate_right(node->right)`, then `rotate_left(node)`) | Depends on `grandchild->bf` before rotation |

---

## 2. Graph Representations & Classic Algorithms (Loudon Ch. 11 & 16)

### Representation Choice
- **Adjacency List (Loudon's `Graph`):** List/array of vertices, each owning a set/array of outgoing neighbor edges (`O(V + E)` memory). Ideal for sparse graphs (networks, dependency DAGs, road maps).
- **Adjacency Matrix (`V x V` bitset or weight array):** `O(1)` edge existence check, `O(V^2)` memory. Ideal only when `V` is small (`<= 2000`) or graph is dense.

### Core Graph Algorithm Blueprints

| Problem | Algorithm | Complexity | Key Data Structures |
| :--- | :--- | :---: | :--- |
| Unweighted shortest hops | **Breadth-First Search (BFS)** | `O(V + E)` | FIFO `Queue` + vertex color (`WHITE` / `GRAY` / `BLACK`) + `hops` |
| Cycle check & topological order | **Depth-First Search (DFS)** | `O(V + E)` | Recursion / stack + 3-color state (`GRAY` back-edge = cycle!); prepend `BLACK` finish to list for topological sort |
| Minimum Spanning Tree (undirected, weighted) | **Prim's Algorithm** | `O((V + E) log V)` | Min-`PQueue` keyed by lightest edge connecting tree to non-tree vertex |
| Single-source shortest paths (non-negative weights) | **Dijkstra's Algorithm** | `O((V + E) log V)` | Min-`PQueue` keyed by tentative distance `d[v]`; relax `d[u] + w(u,v) < d[v]` |

---

## 3. Sorting & Searching Tradeoffs in C (Loudon Ch. 12)

| Algorithm | Time (Avg / Worst) | Extra Space | Stable? | When to Choose in C |
| :--- | :---: | :---: | :---: | :--- |
| `<stdlib.h>` `qsort` | `O(n log n)` | `O(log n)` | Not guaranteed | Default general-purpose sort |
| Insertion Sort (`issort`) | `O(n^2)` (`O(n)` nearly sorted) | `O(1)` | Yes | Small arrays (`n <= 24`) or nearly sorted streams |
| Quicksort w/ median-of-3 (`qksort`) | `O(n log n)` / `O(n^2)` | `O(log n)` stack | No | Custom inline typed sort avoiding function-pointer overhead; recurse on smaller partition first to bound stack to `O(log n)` |
| Merge Sort (`mgsort`) | `O(n log n)` / `O(n log n)` | `O(n)` (`O(1)` on linked lists!) | Yes | Linked lists (zero extra memory!) or when stability + worst-case `O(n log n)` are required |
| Counting Sort (`ctsort`) | `O(n + k)` | `O(n + k)` | Yes | Integer keys in bounded range `[0, k)` |
| LSD Radix Sort (`rxsort`) | `O(p(n + k))` | `O(n + k)` | Yes | Fixed-width 32/64-bit integers (apply stable counting sort byte-by-byte, `k = 256`) |

**Safe Binary Search Midpoint Idiom:**
Always compute `mid = low + (high - low) / 2`—never `(low + high) / 2`, which overflows when `low + high` exceeds `INT_MAX` / `SIZE_MAX`.
