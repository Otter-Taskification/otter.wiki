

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
