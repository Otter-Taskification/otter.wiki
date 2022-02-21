# Overview

The Otter API facilitates data-driven parallelisation of serial code. Using the interface, developers may annotate regions of code which are candidates for parallelisation. By linking the annotated executable to the Otter RTL, the code structure can be traced at runtime. The recorded trace data is used to visualise the annotated code as a task graph and to recommend a parallelisation strategy.

https://www.youtube.com/watch?v=XR6mRvD7-Cg

https://excalibur.ac.uk/projects/exposing-parallelism-task-parallelism/

# API Structure

WIP

# Using the API

1. Build Otter:

```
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

```
#include "otter/otter-serial.h"
```

3. Wrap the contents of `main` with this boilerplate code which initialises & finalises tracing:

```
 otterTraceBegin();
 otterParallelBegin();
 . . .
 otterParallelEnd();
 otterTraceEnd();
```

4. Annotate where required

5. Re-compile and link to Otter RTL

6. Run annotated executable to obtain trace file

7. Post-process for report & task graph