PyOtter is the visualisation & reporting tool for use with Otter trace data.

## Pre-requisites

See the [pre-requisites](Home/#pre-requisites) section for instructions on installing PyOtter dependencies.

## Installing PyOtter

To obtain the latest version of PyOtter:

    git clone -b dev https://github.com/Otter-Taskification/pyotter.git
    pip install pyotter/

## Invoking PyOtter

To process an Otter trace with PyOtter:

```bash
python3 -m otter [-i | -o graph.dot | -r dir] anchorfile
```

The `anchorfile` argument should refer to the `.otf2` file created in the root folder of the recorded trace. 

At least one of `-i`, `-o` and `-r` is required:

- '`-i`' invokes Otter in interactive mode, which gives an interactive Python shell after processing the trace.
- '`-o graph.dot`' writes a representation of the trace's execution graph to `graph.dot`.
- '`-r dir`' writes a HTML report to the direrctory specified in the argument.

Use `python3 -m otter --help` to see all available arguments.
