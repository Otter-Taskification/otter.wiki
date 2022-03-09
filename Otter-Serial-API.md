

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