# Otter Project Wiki

Developed under the [ExCALIBUR task parallelism cross-cutting research theme](https://excalibur.ac.uk/projects/exposing-parallelism-task-parallelism/), Otter is a tool designed to facilitate data-driven parallelisation of serial code. Otter allows HPC developers to:

- Annotate, trace & visualise loop/task-based serial code as a directed graph;
- Recommend strategies for transforming serial code into effective task-based parallel code;
- Non-invasively trace & visualise loop/task-based OpenMP 5.x programs.

This wiki introduces the Otter toolset and explains how to use features above.

## Otter Toolset

The Otter toolset is comprised of 3 primary components:

### Otter-Serial

**Otter-Serial** provides an API and runtime library allowing HPC developers to annotate and trace the structure of serial code in order to facilitate data-driven parallelisation of the target application. Using the API, developers may annotate regions of code which are candidates for parallelisation as well as task regions, loops and synchronisation constraints. By re-compiling and linking the annotated executable to the `otter-serial` library, the loop- or task-based structure of the annotated code can be traced at runtime. The recorded trace may then be used to visualise the annotated code as a directed graph and to recommend a parallelisation strategy.

### Otter-OMPT

**Otter-OMPT** is an OMPT tool for tracing & visualising the structure of loop- & task-based OpenMP programs, allowing HPC developers to see the structure of their OpenMP 5.x programs from the perspective of the OpenMP runtime, without any modification of the target application. Otter uses the OpenMP Tools interface in [OpenMP 5.0](https://www.openmp.org/spec-html/5.0/openmpch4.html) to observe OpenMP runtime events, extracting from this data the structure of the target application independent of the particular scheduling of tasks at runtime.

### PyOtter

**PyOtter** is Otter's post-processing tool. It visualises Otter trace data in the form of a directed graph and produces a report summarising the structure of the target application. When used with Otter-Serial, PyOtter can also recommend strategies for parallelising the serial target application.

## Issues, Questions and Feature Requests

For **Otter-Serial** or **Otter-OMPT**, please post [here](https://github.com/Otter-Taskification/otter/issues).

For **PyOtter**, please post [here](https://github.com/Otter-Taskification/pyotter/issues).

## Licensing

Otter is released under the BSD 3-clause license. See [LICENCE](LICENCE) for details.

Copyright (c) 2021, Adam Tuft
All rights reserved.

## Acknowledgements

Otter was conceived and developed as the subject of a final project and dissertation for the the [Scientific Computing and Data Analysis MSc](https://miscada.phyip3.dur.ac.uk/) (MISCADA) at Durham University, UK. The author is grateful for the guidance and support of his supervisor Prof. Tobias Weinzierl and for the invaluable assistance provided by Dr. Holger Schulz.