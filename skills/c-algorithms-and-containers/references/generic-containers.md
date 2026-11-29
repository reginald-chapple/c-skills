# Generic C Containers: Queue, Open-Addressed Hash Table & Binary Heap (Loudon Ch. 5–10)

## 1. Generic Singly Linked Queue with Ownership Callback (Loudon Ch. 5–6)

```c
#include <stdbool.h>
#include <stddef.h>
#include <stdlib.h>

typedef struct list_elmt {
    void *data;
    struct list_elmt *next;
} ListElmt;

typedef struct queue {
    size_t size;
    void (*destroy)(void *data);
    ListElmt *head;
    ListElmt *tail;
} Queue;

void queue_init(Queue *q, void (*destroy)(void *data))
{
    q->size = 0;
    q->destroy = destroy;
    q->head = NULL;
    q->tail = NULL;
}

bool queue_enqueue(Queue *q, void *data)
{
    ListElmt *node = malloc(sizeof(*node));
    if (node == NULL) {
        return false;
    }
    node->data = data;
    node->next = NULL;

    if (q->size == 0) {
        q->head = node;
    } else {
        q->tail->next = node;
    }
    q->tail = node;
    q->size++;
    return true;
}

bool queue_dequeue(Queue *q, void **out_data)
{
    if (q->size == 0) {
        return false;
    }
    ListElmt *old = q->head;
    *out_data = old->data;
    q->head = old->next;
    if (q->head == NULL) {
        q->tail = NULL;
    }
    free(old);
    q->size--;
    return true;
}

void queue_destroy(Queue *q)
{
    void *data = NULL;
    while (queue_dequeue(q, &data)) {
        if (q->destroy != NULL) {
            q->destroy(data);
        }
    }
}
```

---

## 2. Open-Addressed Double-Hashing Table with Tombstones (Loudon Ch. 8)

Double hashing probes `(h1(key) + i * h2(key)) % positions`. To visit all `m` slots, choose `m` prime and ensure `1 <= h2(key) < m` (e.g., `1 + (k % (m - 1))`).
**Critical deletion rule:** Setting a removed slot to `NULL` breaks future lookups for keys that collided past that slot! Instead, mark deleted slots with a dedicated `&vacated_sentinel` address:
- **Insert:** may claim the *first* `NULL` or `vacated` slot (only after verifying the key isn't further along the probe chain!).
- **Lookup:** stops at `NULL`, skips past `vacated`.

```c
#include <stdint.h>

typedef struct ohtbl {
    size_t positions;
    void *vacated;
    size_t (*h1)(const void *key);
    size_t (*h2)(const void *key);
    int (*match)(const void *key1, const void *key2);
    size_t size;
    void **table;
} OHTbl;

static char g_vacated_marker; /* unique sentinel address for tombstones */

void *ohtbl_lookup(const OHTbl *htbl, const void *key)
{
    for (size_t i = 0; i < htbl->positions; i++) {
        size_t pos = (htbl->h1(key) + i * htbl->h2(key)) % htbl->positions;
        if (htbl->table[pos] == NULL) {
            return NULL; /* unoccupied slot ends probe chain */
        }
        if (htbl->table[pos] == htbl->vacated) {
            continue;    /* tombstone: keep probing */
        }
        if (htbl->match(htbl->table[pos], key)) {
            return htbl->table[pos];
        }
    }
    return NULL;
}

void *ohtbl_remove(OHTbl *htbl, const void *key)
{
    for (size_t i = 0; i < htbl->positions; i++) {
        size_t pos = (htbl->h1(key) + i * htbl->h2(key)) % htbl->positions;
        if (htbl->table[pos] == NULL) {
            return NULL;
        }
        if (htbl->table[pos] == htbl->vacated) {
            continue;
        }
        if (htbl->match(htbl->table[pos], key)) {
            void *removed = htbl->table[pos];
            htbl->table[pos] = &g_vacated_marker; /* leave tombstone */
            htbl->size--;
            return removed;
        }
    }
    return NULL;
}
```
*Maintenance note:* High tombstone accumulation degrades failed lookups; rehash into a fresh table when `(live + tombstones) / positions > 0.75`.

---

## 3. Array-Backed Binary Max-Heap / Priority Queue (Loudon Ch. 10)

Index arithmetic in 0-based C arrays:
- `parent(i) = (i - 1) / 2` (for `i > 0`)
- `left(i)   = 2 * i + 1`
- `right(i)  = 2 * i + 2`

```c
typedef struct heap {
    size_t size;
    size_t cap;
    int (*compare)(const void *a, const void *b); /* > 0 if a has higher priority than b */
    void **tree;
} Heap;

bool heap_insert(Heap *h, void *data)
{
    if (h->size == h->cap) {
        size_t new_cap = (h->cap == 0) ? 16u : h->cap * 2u;
        if (new_cap < h->cap || new_cap > SIZE_MAX / sizeof(*h->tree)) {
            return false;
        }
        void **tmp = realloc(h->tree, new_cap * sizeof(*h->tree));
        if (tmp == NULL) {
            return false;
        }
        h->tree = tmp;
        h->cap = new_cap;
    }

    /* Sift up from newly appended leaf */
    size_t ipos = h->size++;
    while (ipos > 0) {
        size_t ppos = (ipos - 1u) / 2u;
        if (h->compare(h->tree[ppos], data) >= 0) {
            break;
        }
        h->tree[ipos] = h->tree[ppos];
        ipos = ppos;
    }
    h->tree[ipos] = data;
    return true;
}

bool heap_extract(Heap *h, void **out_top)
{
    if (h->size == 0) {
        return false;
    }
    *out_top = h->tree[0];
    void *last = h->tree[--h->size];
    if (h->size == 0) {
        return true;
    }

    /* Sift down replacement item from root */
    size_t ipos = 0;
    for (;;) {
        size_t lpos = 2u * ipos + 1u;
        size_t rpos = 2u * ipos + 2u;
        size_t mpos = ipos;

        if (lpos < h->size && h->compare(h->tree[lpos], last) > 0) {
            mpos = lpos;
        }
        if (rpos < h->size && h->compare(h->tree[rpos], (mpos == ipos) ? last : h->tree[mpos]) > 0) {
            mpos = rpos;
        }
        if (mpos == ipos) {
            break;
        }
        h->tree[ipos] = h->tree[mpos];
        ipos = mpos;
    }
    h->tree[ipos] = last;
    return true;
}
```
