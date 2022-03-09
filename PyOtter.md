The contents of the trace can be converted into a graph with:

```bash
python3 -m otter trace/otter_trace.[pid]/otter_trace.[pid].otf2 -o graph.dot
```

The graph, saved to `graph.dot`, can then be visualised using the `dot` command line tool included with [Graphviz](https://graphviz.org/) or a graph visualisation tool such as [yEd-Desktop or yEd-Live](https://www.yworks.com/\#products).
