# Overview

As part of the [ExCALIBUR cross-cutting task parallelism research theme](https://excalibur.ac.uk/projects/exposing-parallelism-task-parallelism/), the Otter-Task-Graph API is designed to facilitate data-driven parallelisation of multi-threaded code. Using the API, developers annotate regions of code which conceptually may represent tasks, along with any synchronisation constraints between tasks. By re-compiling and linking to the Otter-Task-Graph library, the task-based structure of the annotated code can be traced. The recorded trace data is used by PyOtter to visualise the annotated code as a task graph and to report the recommended parallelisation strategy.

[This video](https://www.youtube.com/watch?v=XR6mRvD7-Cg) explains the vision behind the Otter API.

## The Otter-Task-Graph API

The API is exposed through `otter/otter-task-graph.h`.

Before the API can be used it must be initialised with `otterTraceInitialise()` and when tracing is complete it must be finalised with `otterTraceFinalise()`.

Otter uses an `otter_task_context` handle to refer to instances of annotated tasks and the dependencies between them. These handles must be managed by the calling code in order to guarantee the integrity of the resulting trace.

The `otterTaskBegin` function records the start of a task region and returns a handle to the corresponding task. The same task is marked as complete when its handle is passed to `otterTaskEnd`.

A call to `otterSynchroniseTasks` records that either the immediate child tasks or all descendant tasks of the task which encounters the call must be synchronised at this point.

A stub version of `otter-task-graph.h`, which provides a stub version of the API, is installed alongside Otter-Task-Graph and is also available [here](https://github.com/Otter-Taskification/otter/blob/dev/include/otter/otter-task-graph-stub.h) for use by users of software which itself includes or uses Otter but does not require it's own users to install Otter. This file is placed into the public domain (see the license in that file).

## Using Otter-Task-Graph

This page explains how to use Otter to annotate and trace the structure of a simple [example program](Fibonacci) which calculates the nth Fibonacci number.

The program to be annotated is:

```c
#include <stdio.h>
#include <stdlib.h>

int fib(int n);

int main(int argc, char *argv[]) {

    if (argc != 2) {
        fprintf(stderr, "usage: %s n\n", argv[0]);
        return 1;
    }

    int n = atoi(argv[1]);
    int fibn = 0;

    // The main calculation which we'd like to annotate as a task
    fibn = fib(n);

    printf("f(%d) = %d\n", n, fibn);

    return 0;
}

int fib(int n) {
    if (n<2) return n;
    int i, j;

    // Each call to fib() spawns 2 further calls
    i = fib(n-1);
    j = fib(n-2);

    // Output dependency on i and j
    return i+j;
}
```

### 1. Annotate the target application

Before the API can be used it must be initialised with `otterTraceInitialise()` and it must be finalised with `otterTraceFinalise()` immediately before the program exits. All call to the API must occur between these initialisation & finalisation calls. The API can therefore be initialised in this way:

```c
#include <otter/otter-task-graph.h>

int main(int argc, char *argv[]) {

    otterTraceInitialise();

    // Main body of program
    {
        fibn = fib(n);
    }

    otterTraceFinalise();

    return 0;
}
```

Each section of code representing a potential task should be annotated with calls to `otterTask[Begin|end]()` e.g.

```c
otterTraceInitialise();
{
    otter_task_context *root = otterTaskBegin(OTTER_SRC_ARGS(), NULL);
    fibn = fib(n);
    otterTaskEnd(root);
}
otterTraceFinalise();
```

In this example, each recursive call to `fib()` can be considered as a task. In order to record parent-child links between these calls, it is necessary to modify the signature of `fib` to accept the handle of an enclosing task. In addition, because there is an output dependency on `i` and `j`, each call to `fib()` must wait for the result of the tasks it spawns. This constraint is specified with `otterSynchroniseTasks(..., otter_sync_children)`:

```c
int fib(int n, otter_task_context *parent) {
    if (n<2) return n;
    int i, j;

    // indicate a task
    otter_task_context *child_1 = otterTaskBegin(OTTER_SRC_ARGS(), parent);
    i = fib(n-1, child_1);
    otterTaskEnd(child_1);

    // indicate a task
    otter_task_context *child_2 = otterTaskBegin(OTTER_SRC_ARGS(), parent);
    j = fib(n-2, child_2);
    otterTaskEnd(child_2);

    // Indicate a synchronisation constraint
    otterSynchroniseTasks(parent, otter_sync_children);

    return i+j;
}
```

### 2. Compile the annotated target

The annoted program `fib.c` can be compiled with:

```
clang fib.c -lotf2 -lotter-task-graph -o fib
```

Use `-L` to specify the installation directories for OTF2 and Otter-Serial if these were not installed to a standard location.

### 3. Obtain a trace

Running the annotated executable will cause a trace to be generated. The location of the trace can be controlled using the `OTTER_TRACE_PATH` and `OTTER_TRACE_NAME` environment variables. By default, trace files are written to `trace/`. If either OTF2 or Otter-Serial cannot be loaded, use `LD_LIBRARY_PATH` to specify their location at runtime:

The program will report the location of the generated trace file:

```
OTTER_TRACE_FOLDER=trace/otter_trace.[pid]
```

## Examples

[Fibonacci](Fibonacci)

### Next: [processing the trace with PyOtter](PyOtter).