---
name: c-posix-processes-and-ipc
description: >-
  Guides UNIX/POSIX multi-process control (fork, exec, waitpid), reliable
  signals (sigaction), pipes/dup2, shared memory (shm_open/mmap), stream
  sockets, and POSIX threads (pthreads mutexes, condition variables, deadlock
  avoidance) based on A. D. Marshall's Programming in C: UNIX System Calls and
  Subroutines, modernized to POSIX.1-2008. Use when spawning child processes,
  handling signals safely, building IPC pipelines or TCP servers, or writing
  multithreaded C with pthreads.
---

# POSIX Processes, Signals, IPC, Sockets, and Threads in C

UNIX systems concurrency and interprocess communication distilled from A. D. Marshall's *UNIX System Calls and Subroutines using C*, updated to modern POSIX.1-2008 (`-D_POSIX_C_SOURCE=200809L`).

## Core Concurrency & IPC Rules

### 1. Process Lifecycle: `fork`, `exec`, and `waitpid`
- **`fork()` duplicates the process** (including buffered `stdio` data!):
  - Flush `stdout`/`stderr` (`fflush(NULL)`) *before* `fork()` so buffered text isn't printed twice.
  - Inside the child after `fork()`, if `exec*()` fails, call **`_exit(127)`**—never `exit()`, which flushes parent `stdio` buffers a second time and runs `atexit` handlers twice!
- **Always reap children with `waitpid`:** Unreaped terminated children remain `<defunct>` **zombies** consuming kernel process-table slots. Inspect status exclusively via `WIFEXITED(st)` / `WEXITSTATUS(st)` and `WIFSIGNALED(st)` / `WTERMSIG(st)`.
- **Close leaked descriptors across `exec`:** Open file descriptors with `O_CLOEXEC` (or `fcntl(..., F_SETFD, FD_CLOEXEC)`) so child processes don't accidentally inherit sockets/files.

### 2. Pipes & `dup2` Redirection
- `pipe(fds)` creates `fds[0]` (read end) and `fds[1]` (write end).
- **Deadlock trap:** A `read()` on a pipe **blocks forever** (never returns `0` EOF) as long as **any process—including the reader itself!—still holds `fds[1]` open**. Always close every unused pipe end in *both* parent and child immediately after `fork()`/`dup2()`.

### 3. Reliable Signals (`sigaction` over `signal`)
- Legacy `signal()` has unportable reset/restart semantics across UNIX variants; **always use `sigaction()`** (`SA_RESTART` where appropriate, explicit `sigemptyset(&sa.sa_mask)`).
- **Async-signal-safety rule:** Inside a signal handler, **never** call `printf`, `malloc`, `free`, `syslog`, or `pthread_mutex_lock` (deadlocks if the interrupted thread already holds the lock!).
  - Do one of two safe things: (a) set a `volatile sig_atomic_t` flag (preserving `int saved_errno = errno;` around any syscall!), or (b) write a byte to a self-pipe (`write()` is async-signal-safe) / block signals and handle synchronously via `sigwait()`.

### 4. Sockets & Network I/O
- Use protocol-independent `getaddrinfo()` (supports both IPv4 and IPv6) rather than deprecated `gethostbyname()`.
- Set `SO_REUSEADDR` before `bind()` on TCP servers so restarts don't fail with `EADDRINUSE` during `TIME_WAIT`.
- Ignore `SIGPIPE` (`signal(SIGPIPE, SIG_IGN)` or `MSG_NOSIGNAL`) in network daemons so writing to a peer-closed socket returns `-1` (`EPIPE`) instead of killing your process!
- Remember TCP `SOCK_STREAM` has **no message boundaries**—frame messages explicitly (length prefix or delimiter) and loop over partial `send()`/`recv()`.

### 5. POSIX Threads (`pthreads`) & Synchronization
- **Avoid data races:** Any memory shared across threads where at least one thread writes must be protected by a `pthread_mutex_t`, `pthread_rwlock_t`, or C11 `<stdatomic.h>`.
- **Prevent deadlocks with a strict lock hierarchy (Marshall Synchronization):** When acquiring multiple mutexes, **every thread must lock them in the exact same global order** (`lock(A)` then `lock(B)`).
- **Always wait on condition variables in a `while` loop—never `if`:**
  ```c
  pthread_mutex_lock(&q->mtx);
  while (q->count == 0 && !q->closed) {
      pthread_cond_wait(&q->not_empty, &q->mtx); /* handles spurious wakeups! */
  }
  ```

## Verification Workflow

Compile with `-pthread` and test multithreaded code with **ThreadSanitizer (`-fsanitize=thread`)** to catch data races and lock-order inversions automatically:

```sh
# ThreadSanitizer (note: incompatible with AddressSanitizer in the same build; run separately)
cc -std=c11 -D_POSIX_C_SOURCE=200809L -Wall -Wextra -Wpedantic -pthread -fsanitize=thread -g mt_app.c -o mt_app && ./mt_app
```

## References
- [Processes, Pipes & Reliable Signal Handling Blueprints](./references/processes-pipes-and-signals.md) — Compile-verified `fork` + `pipe` + `dup2` + `execvp` + `waitpid` pipeline and `errno`-preserving `sigaction` patterns.
- [POSIX Sockets, Shared Memory & `pthreads` Work Queue](./references/sockets-ipc-and-pthreads.md) — `getaddrinfo` TCP server skeleton, `shm_open`/`mmap` shared memory, and a thread-safe bounded `pthread` producer-consumer queue.
