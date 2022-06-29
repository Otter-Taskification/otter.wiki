This is a simple example program for calculating the nth Fibonacci number annotated with the Otter API.

### Annotated Source Code

```c
#include <stdio.h>
#include <stdlib.h>
#include <otter-serial.h>

int fib(int n);

int main(int argc, char *argv[]) {

    if (argc != 2) {
        fprintf(stderr, "usage: %s n\n", argv[0]);
        return 1;
    }

    int n = atoi(argv[1]);
    int fibn = 0;

    otterTraceInitialise(OTTER_SRC_ARGS());

    // start of a region we want to parallelise
    otterThreadsBegin(OTTER_SRC_ARGS());
    {
        // a task that must be executed once
        otterTaskBegin(OTTER_SRC_ARGS());
            fibn = fib(n);
        otterTaskEnd();
    }
    // end of a region we want to parallelise
    otterThreadsEnd();

    printf("f(%d) = %d\n", n, fibn);

    otterTraceFinalise();

    return 0;
}

int fib(int n) {
    if (n<2) return n;
    int i, j;

    // a task
    otterTaskBegin(OTTER_SRC_ARGS());
        i = fib(n-1);
    otterTaskEnd();

    // a task
    otterTaskBegin(OTTER_SRC_ARGS());
        j = fib(n-2);
    otterTaskEnd();

    // child tasks of the enclosing tasks must synchronise here
    otterSynchroniseTasks(otter_sync_children);

    return i+j;
}
```