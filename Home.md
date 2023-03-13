# Otter Project Wiki

Developed under the [ExCALIBUR task parallelism cross-cutting research theme](https://excalibur.ac.uk/projects/exposing-parallelism-task-parallelism/), Otter is a tool designed to facilitate data-driven parallelisation of serial code. Otter allows HPC developers to:

- Annotate, trace & visualise loop/task-based serial code as a directed graph;
- Recommend strategies for transforming serial code into effective task-based parallel code;
- Non-invasively trace & visualise loop/task-based OpenMP 5.x programs.

This wiki introduces the Otter toolset and explains how to use features above.

## Otter Toolset

The Otter toolset includes:

- [**Otter-Task-Graph**](Otter-Task-Graph): an API and runtime library for annotating & tracing the task-graph of a (possibly parallel) target application.
- [**Otter-Serial**](Otter-Serial): an API and runtime library for annotating & tracing the structure of a serial target application.
<!-- -  in order to facilitate data-driven parallelisation of the target. -->
- [**Otter-OMPT**](Otter-OMPT): an OMPT tool for non-invasive tracing of the loop/task-based structure of OpenMP 5.x programs.
<!-- - , allowing HPC developers to observe OpenMP program structure from the perspective of the OpenMP runtime. -->
- [**PyOtter**](PyOtter): The visualisation & reporting tool for use with Otter trace data.

<!-- ### Otter-Serial

**Otter-Serial** provides an API and runtime library allowing HPC developers to annotate and trace the structure of serial code in order to facilitate data-driven parallelisation of the target application. Using the API, developers may annotate regions of code which are candidates for parallelisation as well as task regions, loops and synchronisation constraints. By re-compiling and linking the annotated executable to the `otter-serial` library, the loop- or task-based structure of the annotated code can be traced at runtime. The recorded trace may then be used to visualise the annotated code as a directed graph and to recommend a parallelisation strategy.

### Otter-OMPT

**Otter-OMPT** is an OMPT tool for tracing & visualising the structure of loop- & task-based OpenMP programs, allowing HPC developers to see the structure of their OpenMP 5.x programs from the perspective of the OpenMP runtime, without any modification of the target application. Otter uses the OpenMP Tools interface in [OpenMP 5.0](https://www.openmp.org/spec-html/5.0/openmpch4.html) to observe OpenMP runtime events, extracting from this data the structure of the target application independent of the particular scheduling of tasks at runtime.

### PyOtter

**PyOtter** is Otter's post-processing tool. It visualises Otter trace data in the form of a directed graph and produces a report summarising the structure of the target application. When used with Otter-Serial, PyOtter can also recommend strategies for parallelising the serial target application. -->

## Installation Guide

This section explains how to install Otter's pre-requisites, build the Otter-Serial & Otter-OMPT runtime libraries and obtain the PyOtter visualisation & reporting tool.

### Pre-requisites

Otter has several pre-requisites which must be installed before Otter itself can be build & used:

- [OTF2 v2.3](https://zenodo.org/record/4682684) (required by all Otter components)
- [`python-igraph` v0.9.1](https://pypi.org/project/python-igraph/0.9.1/) (required by PyOtter)
<!-- - [`pandas`](https://pandas.pydata.org/) (required by PyOtter) -->
- [Graphviz](https://graphviz.org/) (required by PyOtter)

A recent version of CMake is also required to build Otter itself. Otter-OMPT requires a compiler [supporting OpenMP 5.0 and the OMPT interface](https://www.openmp.org/resources/openmp-compilers-tools/) in particular (LLVM-based compilers such as Intel's or Clang are recommended).

### Installing OTF2

Otter depends on [OTF2 v2.3](https://zenodo.org/record/4682684). Full installation instructions for OTF2 are included with the OTF2 source. For Otter's purposes, OTF2 should be compiled as a shared library. The default installation location is `/opt/otf2` which can be overridden with the `--prefix` option. To build and install the OTF2 shared library and python package in the default location, run:

    wget https://zenodo.org/record/4682684/files/otf2-2.3.tar.gz
    tar -xzvf otf2-2.3.tar.gz && cd otf2-2.3
    ./configure --enable-shared
    make && sudo make install

This installation places the OTF2 Python package at `lib/python3.8/site-packages/` within the OTF2 installation folder.

For the OTF2 package to be available to Python, the package installation directory must be added to the `PYTHONPATH` environment variable. For example, if the default installation path `/opt/otf2` was used:

    export PYTHONPATH=${PYTHONPATH}:/opt/otf2/lib/python3.x/site-packages/

Where `3.x` should be replaced with the python version in use. If a non-standard installation path was specified with the `--prefix` option, the same path should be appended to the `PYTHONPATH` environment variable. It is recommended to append this line to the user's `~/.bashrc` or equivalent.

To check that the OTF2 package is available to Python:

```
$ python3 -c "import otf2;print(otf2.__file__)"
/opt/otf2/lib/python3.8/site-packages/otf2/__init__.py
```

### Installing `python-igraph`

The following command will install `python-igraph` v. 0.9.1 for the user only:

    pip install --user python-igraph==0.9.1

### Installing Graphviz

PyOtter uses graphviz software, in particular the [`dot`](https://graphviz.org/doc/info/command.html) command line tool, to save graph visualisations. Full installation instructions are available [here](https://graphviz.org/download/) but should be as simple as:

```
sudo apt install graphviz
```

### Building \& Installing Otter

To build the Otter-Serial and Otter-OMPT components, first obtain the latest version of the Otter repository:

    git clone --recurse-submodules -b dev https://github.com/Otter-Taskification/otter.git

Otter uses CMake to perform an out-of-source build:

    mkdir otter/build && cd otter/build
    cmake ../

Additional configuration options are documented [here](Otter-CMake-Build-Options).

In particular, you should specify with `-DCMAKE_C_COMPILER=` a C compiler which supports OpenMP 5.0 and the OMPT interface (see [pre-requisites](#pre-requisites)). If OTF2 was installed to a non-default location, this should be specified with `-DOTF2_INSTALL_DIR=`.

To build and install Otter:

    cmake --build . 
    cmake --install . [--prefix /path/to/install]

The installation path can be overridden with the `--prefix` installation option.

The following artefacts will be installed in the specified directory:

- `lib/libotter-task-graph.so`
- `lib/libotter-ompt.so`
- `lib/libotter-serial.so`
- `include/otter/otter-task-graph.h`
- `include/otter/otter-task-graph-stub.h` (for developers of software which may use Otter but who don't want to require it as a dependency for their users)
- `include/otter/otter-serial.h`
- `include/otter/otter_serial.mod` (the FORTRAN wrapper for `otter-serial.h`)
- `etc/modules/otter/otter` (to provide `module load otter` on machines which make use of modulefiles)

### Installing PyOtter

If you cloned the main Otter repository with `--recurse-submodules` into `~/otter`, install PyOtter using:

    pip install otter/modules/pyotter/

Otherwise, the latest version of PyOtter is obtained by running:

    git clone -b dev https://github.com/Otter-Taskification/pyotter.git
    pip install pyotter/

<!-- ```
git clone https://github.com/adamtuft/otter.git && cd otter
git checkout dev
mkdir build && cd build
cmake -DCMAKE_C_COMPILER=clang \
    -DCMAKE_INSTALL_PREFIX=<preferred-install-dir> \
    -DOTF2_INCLUDE_DIR=<otf2-include-dir> \
    -DOTF2_LIB_DIR=<otf2-library-dir> \
    ../
cmake --build . && cmake --install .
``` -->

## Issues, Questions and Feature Requests

For **Otter-Task-Graph**, **Otter-Serial** or **Otter-OMPT**, please post [here](https://github.com/Otter-Taskification/otter/issues).

For **PyOtter**, please post [here](https://github.com/Otter-Taskification/pyotter/issues).

## Licensing

Otter is released under the BSD 3-clause license. See [LICENCE](LICENCE) for details.

Copyright (c) 2021, Adam Tuft
All rights reserved.

## Acknowledgements

Otter's development started as the subject of a final project and dissertation for the the [Scientific Computing and Data Analysis MSc](https://miscada.phyip3.dur.ac.uk/) (MISCADA) at Durham University, UK. The current research is supported by EPSRC's Excalibur programme through its cross-cutting project EX20-9 *Exposing Parallelism: Task Parallelism* (Grant ESA 10 CDEL).
