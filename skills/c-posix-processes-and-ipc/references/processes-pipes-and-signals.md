# Processes, Pipes, and Reliable Signal Handling (POSIX.1-2008)

## 1. Spawning a Child Command and Capturing `stdout` via `pipe` + `dup2`

Demonstrates all critical POSIX invariants: `fflush` before `fork`, closing unused pipe ends in both processes, guarding `dup2` when `fds[1] == STDOUT_FILENO`, calling `_exit` on `execvp` failure, and retrying `waitpid` on `EINTR`:

```c
#define _POSIX_C_SOURCE 200809L
#include <errno.h>
#include <stdio.h>
#include <sys/types.h>
#include <sys/wait.h>
#include <unistd.h>

int run_capture_stdout(char *const argv[], char *out_buf, size_t out_cap, ssize_t *out_len)
{
    int pipefd[2];
    if (pipe(pipefd) < 0) {
        return -1;
    }

    fflush(NULL); /* flush stdio before fork so buffers aren't duplicated */
    pid_t pid = fork();
    if (pid < 0) {
        close(pipefd[0]);
        close(pipefd[1]);
        return -1;
    }

    if (pid == 0) {
        /* Child: wire stdout to pipe write end */
        close(pipefd[0]);
        if (pipefd[1] != STDOUT_FILENO) {
            if (dup2(pipefd[1], STDOUT_FILENO) < 0) {
                _exit(126);
            }
            close(pipefd[1]);
        }
        execvp(argv[0], argv);
        _exit(127); /* NEVER exit() in child after failed exec! */
    }

    /* Parent: MUST close write end or read() will never see EOF */
    close(pipefd[1]);

    size_t total = 0;
    while (out_cap > 0 && total < out_cap - 1u) {
        ssize_t n = read(pipefd[0], out_buf + total, (out_cap - 1u) - total);
        if (n == 0) {
            break;
        }
        if (n < 0) {
            if (errno == EINTR) {
                continue;
            }
            close(pipefd[0]);
            return -1;
        }
        total += (size_t)n;
    }
    if (out_cap > 0) {
        out_buf[total] = '\0';
    }
    *out_len = (ssize_t)total;
    close(pipefd[0]);

    int status = 0;
    while (waitpid(pid, &status, 0) < 0) {
        if (errno != EINTR) {
            return -1;
        }
    }
    return (WIFEXITED(status) && WEXITSTATUS(status) == 0) ? 0 : -1;
}
```

---

## 2. Async-Signal-Safe Shutdown & `SIGCHLD` Reaping (`sigaction`)

```c
#define _POSIX_C_SOURCE 200809L
#include <errno.h>
#include <signal.h>
#include <sys/wait.h>
#include <unistd.h>

static volatile sig_atomic_t g_stop_requested = 0;

static void on_term_signal(int signo)
{
    (void)signo;
    g_stop_requested = 1; /* async-signal-safe atomic write only */
}

static void on_sigchld(int signo)
{
    (void)signo;
    int saved_errno = errno; /* MUST preserve errno across async handler! */
    while (waitpid(-1, NULL, WNOHANG) > 0) {
        /* reap all exited children (signals do not queue!) */
    }
    errno = saved_errno;
}

int install_daemon_signals(void)
{
    struct sigaction sa;

    /* Ignore SIGPIPE so closed client sockets return EPIPE instead of killing us */
    sa.sa_handler = SIG_IGN;
    sigemptyset(&sa.sa_mask);
    sa.sa_flags = 0;
    if (sigaction(SIGPIPE, &sa, NULL) < 0) {
        return -1;
    }

    /* Graceful shutdown on SIGINT / SIGTERM (no SA_RESTART so blocking poll wakes) */
    sa.sa_handler = on_term_signal;
    sigemptyset(&sa.sa_mask);
    sa.sa_flags = 0;
    if (sigaction(SIGINT, &sa, NULL) < 0 || sigaction(SIGTERM, &sa, NULL) < 0) {
        return -1;
    }

    /* Non-blocking zombie reaper on SIGCHLD */
    sa.sa_handler = on_sigchld;
    sigemptyset(&sa.sa_mask);
    sa.sa_flags = SA_RESTART | SA_NOCLDSTOP;
    if (sigaction(SIGCHLD, &sa, NULL) < 0) {
        return -1;
    }
    return 0;
}
```
*Why `while (waitpid(-1, NULL, WNOHANG) > 0)`?* Standard UNIX signals coalesce when multiple children exit simultaneously—calling `waitpid` only once leaves remaining children stranded as zombies!
