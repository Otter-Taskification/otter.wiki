# Overview

As part of the [ExCALIBUR cross-cutting task parallelism research theme](https://excalibur.ac.uk/projects/exposing-parallelism-task-parallelism/), the Otter-Serial API is designed to facilitate data-driven parallelisation of serial code. Using the API, developers may annotate regions of code to be parallelised as well as task regions, loops and synchronisation constraints. By re-compiling and linking the annotated executable to the Otter-Serial runtime library, the loop/task-based structure of the annotated code can be traced. The recorded trace data is used by PyOtter to visualise the annotated code as a task graph and to report the recommended parallelisation strategy.

[This video](https://www.youtube.com/watch?v=XR6mRvD7-Cg) explains the vision behind the Otter API.

### Contents

[Using Otter-Serial](#using-otter-serial)

[Examples](#examples)

# Using Otter-Serial

### 1. Annotate a target application

### 2. Compile the annotated target

### 3. Obtain a trace

### 4. Process a trace

# Examples

[Fibonacci](Fibonacci)