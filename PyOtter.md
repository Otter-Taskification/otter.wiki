PyOtter is the visualisation & reporting tool for use with Otter trace data.

## Pre-requisites

See the [pre-requisites](Home/#pre-requisites) section for instructions on installing PyOtter dependencies.

## Installing PyOtter

To obtain the latest version of PyOtter:

    git clone -b dev https://github.com/Otter-Taskification/pyotter.git
    pip install pyotter/

## Invoking PyOtter

To process an Otter trace with pyotter and produce a report:

```bash
python3 -m otter path/to/anchor-file.otf2 --report my-report-name
```

This will create a folder `./my-report-name` containing the report output. If the folder already exists, pyotter will fail unless the `--force` option is specified.

The `--logdir` and `--loglevel` options control where log files are created and the verbosity of logging.

Use `python3 -m otter --help` to see all available arguments.
