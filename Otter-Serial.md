# Overview

As part of the [ExCALIBUR cross-cutting task parallelism research theme](https://excalibur.ac.uk/projects/exposing-parallelism-task-parallelism/), the Otter API is designed to facilitate data-driven parallelisation of serial code. Using the API, developers may annotate regions of code to be parallelised as well as task regions, loops and synchronisation constraints. By re-compiling and linking the annotated executable to the Otter runtime library, the task-based structure of the annotated code can be traced. The recorded trace data is used to visualise the annotated code as a task graph and to recommend a parallelisation strategy.

[This video](https://www.youtube.com/watch?v=XR6mRvD7-Cg) explains the vision behind the Otter API.

# API Structure

The Otter API exposes functionality for tracing the structure of a serial program.

Before the API can be used it must be initialised with `otterTraceInitialise()` and when tracing is complete it must be finalised with `otterTraceFinalise()`.

The following pairs of functions exist for annotating the start and end of specific code regions:

```c
void otterParallel[Begin|End](void);
void otterTask[Begin|End](void);
void otterTaskSingle[Begin|End](void);
void otterLoop[Begin|End](void);
void otterLoopIteration[Begin|End](void);
```

The `otterSynchroniseChildTasks()` function specifies a task synchronisation constraint which synchronises all immediate child tasks of the innermost enclosing task or parallel region at that point. This is equivalent to the OpenMP `taskwait` barrier.

The `otterSynchroniseDescendantTasks[Begin|End]()` functions may be used to annotate a region within which all descendant tasks of the innermost enclosing task or parallel region must be complete before execution can continue. This is equivalent to the OpenMP `taskgroup` construct.

# Workflow

1. Build Otter:

```sh
git clone -b dev git@github.com:Otter-Taskification/otter.git otter/
mkdir -p otter/build && cd otter/build
cmake -DCMAKE_C_COMPILER=clang \
 -DOTTER_DEBUG_LEVELS="3,3,0" \
 -DCMAKE_C_FLAGS="-DTASK_SCHEDULE_SWITCH" \
 -DOTF2_INCLUDE_DIR=/opt/otf2/include \
 -DOTF2_LIB_DIR=/opt/otf2/lib \
 -DCMAKE_BUILD_TYPE=Debug -S ../
cmake --build .
```

2. In all source files containing code to be annotated, include the Otter API header:

```c
#include "otter/otter-serial.h"
```

1. Annotate the serial code, then re-compile and link to Otter RTL. Use the following build options to ensure that the Otter header is included and the Otter RTL is linked:

```
CXXFLAGS += -I<dir containing otter/otter-serial.h>
LDFLAGS  += -L<dir containing libotter-serial.so>
LDFLAGS  += -L<dir containing libotf2.so>
LIBS     += -lotter-serial -lotf2
```

2. Run annotated executable to obtain trace file. The `OTTER_TRACE_PATH` and `OTTER_TRACE_NAME` environment variables may be used to control the output location (see the [README](https://github.com/Otter-Taskification/otter/tree/dev#readme)).

3. Post-process for report & task graph.
