---
name: c-algorithms-and-containers
description: >-
  Guides designing and implementing generic C data structures and algorithms—
  linked lists, stacks, queues, sets, chained and open-addressed hash tables,
  AVL trees, binary heaps/priority queues, graphs (BFS, DFS, Dijkstra, MST,
  topological sort), and sorting—based on Kyle Loudon's Mastering Algorithms
  with C. Use when building reusable C containers, managing void* ownership and
  comparators, or selecting algorithms in pure C.
---

# C Data Structures, Generic Containers, and Algorithms (Loudon)

Production-grade C container interfaces and algorithms distilled from Kyle Loudon's *Mastering Algorithms with C* (O'Reilly).

## Core C Container Design Principles

### 1. Generic Container Strategies in C (Loudon Ch. 2, 5–11)
C has no templates; choose between three clean polymorphism patterns depending on performance and ergonomics:
1. **`void *` payload + function-pointer callbacks (Loudon's standard ADT):**
   - Container nodes store `void *data` and accept function pointers at initialization:
     - `void (*destroy)(void *data)` — `NULL` if caller owns element memory, `free` (or custom teardown) if the container owns element memory.
     - `int (*compare)(const void *key1, const void *key2)` — returns `< 0`, `0`, or `> 0` (matches `stdlib` `qsort`/`bsearch`).
     - `int (*match)(const void *key1, const void *key2)` — returns `1` on equality, `0` otherwise.
   - *Tradeoff:* Simple, single compiled implementation; costs one pointer indirection per element.
2. **Intrusive containers (Linux kernel / embedded style):**
   - Embed link pointers (`struct list_node link;`) directly inside the caller's struct and recover the enclosing struct via `offsetof` (`container_of`).
   - *Tradeoff:* Zero extra heap allocations per node and superior cache locality.
3. **Flat typed dynamic arrays (`T *data`, `size_t len`, `size_t cap`):**
   - Default first choice whenever sequential access, binary search, or binary heap ordering fits—dramatically faster on modern CPU caches than pointer-chasing nodes.

### 2. Data Structure Selection Matrix

| Structure | Lookup | Insert / Delete | Best Fit & Key C Caveats |
| :--- | :---: | :---: | :--- |
| Dynamic Array | `O(1)` idx / `O(log n)` sorted | `O(1)` amort. tail / `O(n)` mid | Default sequence container; guard `cap * 2` against `SIZE_MAX` overflow |
| Singly / Doubly List | `O(n)` | `O(1)` given node | O(1) splice/FIFO queue (`head` + `tail` pointers); poor cache locality |
| Chained Hash Table | `O(1)` avg | `O(1)` avg | General key-value lookup when load factor `n / buckets <= 1.0` |
| Open-Addressed Hash | `O(1)` avg | `O(1)` avg | Cache-friendly flat table; **requires tombstone (`vacated`) sentinel on delete** so probe chains stay intact (Loudon Ch. 8) |
| AVL Balanced BST | `O(log n)` worst | `O(log n)` worst | Ordered iteration, range queries, worst-case latency guarantees (LL/LR/RR/RL rotations) |
| Binary Heap | `O(1)` top | `O(log n)` | Priority queues, timers, top-`k`; stored in a flat array (`parent = (i-1)/2`, `children = 2i+1, 2i+2`) |
| Adjacency-List Graph | `O(V + E)` walk | `O(1)` vertex/edge | Sparse graphs (`E << V^2`): BFS, DFS, topological sort, Prim's MST, Dijkstra |

### 3. Memory Ownership Invariants (Loudon Ch. 5)
- **Never free data still referenced inside a container**—remove it from the container first (`list_rem_next`, `chtbl_remove`), then free if caller-owned.
- Document explicitly on every `insert` function whether the container **borrows** the caller's pointer, **takes ownership** of a heap pointer, or **copies** bytes internally.
- When growing array-backed heaps or open-addressed hash tables, check `new_cap > SIZE_MAX / sizeof(Elem)` before multiplying.

## Verification Workflow

Test every container under AddressSanitizer + LeakSanitizer across empty, single-element, duplicate-key, resize-boundary, and full-teardown cases:

```sh
cc -std=c11 -Wall -Wextra -Wpedantic -Wconversion -fsanitize=address,undefined -g test_containers.c -o test_containers && ./test_containers
```

## References
- [Generic C Containers: Linked Queue, Double-Hashed Table & Binary Heap](./references/generic-containers.md) — Compile-verified C implementations with explicit ownership contracts and tombstone probing.
- [AVL Trees, Graph Algorithms & Sorting Recipes](./references/trees-graphs-and-sorting.md) — AVL rotation mechanics, adjacency-list graph algorithms (BFS/DFS/toposort/Dijkstra), and `O(n log n)` / `O(n)` sorting guide.
