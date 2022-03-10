This is a simple example program for calculating the nth Fibonacci number annotated with the Otter API.

### Annotated Source Code

```c
#include <stdio.h>
#include <stdlib.h>
#include "otter/otter-serial.h"

int fib(int n);

int main(int argc, char *argv[]) {

    if (argc != 2) {
        fprintf(stderr, "usage: %s n\n", argv[0]);
        return 1;
    }

    int n = atoi(argv[1]);
    int fibn = 0;

    otterTraceInitialise();

    // start of a region we want to parallelise
    otterParallelBegin();
    {
        // a task that must be executed once
        otterTaskSingleBegin();
            fibn = fib(n);
        otterTaskSingleEnd();
    }
    // end of a region we want to parallelise
    otterParallelEnd();

    printf("f(%d) = %d\n", n, fibn);

    otterTraceFinalise();

    return 0;
}

int fib(int n) {
    if (n<2) return n;
    int i, j;

    // a task
    otterTaskBegin();
        i = fib(n-1);
    otterTaskEnd();

    // a task
    otterTaskBegin();
        j = fib(n-2);
    otterTaskEnd();

    // child tasks of the enclosing tasks must synchronise here
    otterSynchroniseChildTasks();

    return i+j;
}
```