# Sockets, POSIX Shared Memory, and `pthreads` Synchronization

## 1. Protocol-Independent TCP Listening Socket (`getaddrinfo`)

```c
#define _POSIX_C_SOURCE 200809L
#include <netdb.h>
#include <string.h>
#include <sys/socket.h>
#include <sys/types.h>
#include <unistd.h>

int listen_tcp(const char *bind_host, const char *port, int backlog)
{
    struct addrinfo hints;
    struct addrinfo *res = NULL;
    memset(&hints, 0, sizeof(hints));
    hints.ai_family   = AF_UNSPEC;     /* IPv4 or IPv6 */
    hints.ai_socktype = SOCK_STREAM;
    hints.ai_flags    = AI_PASSIVE;    /* wildcard bind when bind_host == NULL */

    if (getaddrinfo(bind_host, port, &hints, &res) != 0) {
        return -1;
    }

    int listen_fd = -1;
    for (struct addrinfo *rp = res; rp != NULL; rp = rp->ai_next) {
        listen_fd = socket(rp->ai_family, rp->ai_socktype, rp->ai_protocol);
        if (listen_fd < 0) {
            continue;
        }
        int yes = 1;
        (void)setsockopt(listen_fd, SOL_SOCKET, SO_REUSEADDR, &yes, sizeof(yes));

        if (bind(listen_fd, rp->ai_addr, rp->ai_addrlen) == 0 &&
            listen(listen_fd, backlog) == 0) {
            break; /* bound & listening */
        }
        close(listen_fd);
        listen_fd = -1;
    }

    freeaddrinfo(res);
    return listen_fd;
}
```

---

## 2. Modern POSIX Shared Memory (`shm_open` + `mmap` over SysV `shmget`)

Prefer POSIX shared memory (`<sys/mman.h>`, `<fcntl.h>`) over legacy System V `shmget`/`shmat`:
1. `int fd = shm_open("/mypkg_arena", O_CREAT | O_EXCL | O_RDWR, 0600);`
2. `ftruncate(fd, arena_bytes);`
3. `void *addr = mmap(NULL, arena_bytes, PROT_READ | PROT_WRITE, MAP_SHARED, fd, 0);`
4. `close(fd);` (mapping remains valid after `fd` closes!)
5. Synchronize access using C11 `<stdatomic.h>` (lock-free) or process-shared `pthread_mutexattr_setpshared(&attr, PTHREAD_PROCESS_SHARED)` mutexes stored inside the mapped region.
6. Clean up with `munmap(addr, arena_bytes)` and `shm_unlink("/mypkg_arena")`.

---

## 3. Bounded Thread-Safe Work Queue (`pthread_mutex_t` + `pthread_cond_t`)

Demonstrates proper mutex pairing, `while`-loop condition waits (handling spurious wakeups), and clean graceful shutdown (`closed` broadcast):

```c
#define _POSIX_C_SOURCE 200809L
#include <pthread.h>
#include <stdbool.h>
#include <stddef.h>
#include <stdlib.h>

typedef struct {
    void **items;
    size_t cap;
    size_t head;
    size_t tail;
    size_t count;
    bool closed;
    pthread_mutex_t mtx;
    pthread_cond_t not_empty;
    pthread_cond_t not_full;
} WorkQueue;

bool wq_init(WorkQueue *wq, size_t cap)
{
    if (cap == 0) {
        return false;
    }
    wq->items = calloc(cap, sizeof(*wq->items));
    if (wq->items == NULL) {
        return false;
    }
    wq->cap = cap;
    wq->head = wq->tail = wq->count = 0;
    wq->closed = false;
    pthread_mutex_init(&wq->mtx, NULL);
    pthread_cond_init(&wq->not_empty, NULL);
    pthread_cond_init(&wq->not_full, NULL);
    return true;
}

bool wq_push(WorkQueue *wq, void *item)
{
    pthread_mutex_lock(&wq->mtx);
    while (wq->count == wq->cap && !wq->closed) {
        pthread_cond_wait(&wq->not_full, &wq->mtx);
    }
    if (wq->closed) {
        pthread_mutex_unlock(&wq->mtx);
        return false;
    }
    wq->items[wq->tail] = item;
    wq->tail = (wq->tail + 1u == wq->cap) ? 0u : wq->tail + 1u;
    wq->count++;
    pthread_cond_signal(&wq->not_empty);
    pthread_mutex_unlock(&wq->mtx);
    return true;
}

bool wq_pop(WorkQueue *wq, void **out_item)
{
    pthread_mutex_lock(&wq->mtx);
    while (wq->count == 0 && !wq->closed) {
        pthread_cond_wait(&wq->not_empty, &wq->mtx);
    }
    if (wq->count == 0) {
        pthread_mutex_unlock(&wq->mtx);
        return false; /* closed and drained */
    }
    *out_item = wq->items[wq->head];
    wq->head = (wq->head + 1u == wq->cap) ? 0u : wq->head + 1u;
    wq->count--;
    pthread_cond_signal(&wq->not_full);
    pthread_mutex_unlock(&wq->mtx);
    return true;
}

void wq_close(WorkQueue *wq)
{
    pthread_mutex_lock(&wq->mtx);
    wq->closed = true;
    pthread_cond_broadcast(&wq->not_empty);
    pthread_cond_broadcast(&wq->not_full);
    pthread_mutex_unlock(&wq->mtx);
}

void wq_destroy(WorkQueue *wq)
{
    pthread_cond_destroy(&wq->not_full);
    pthread_cond_destroy(&wq->not_empty);
    pthread_mutex_destroy(&wq->mtx);
    free(wq->items);
}
```
