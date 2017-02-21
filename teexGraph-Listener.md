This page describes the functionality of the listener option in teexGraph. 

## Installation

The regular executable of teexGraph merely executes precompiled C++ code.
To use the listener, instead of just typing `make`, compile the project using:

`make listener`

This will create an executable `teexgraph` that will execute commands and queries presented as standard input from the command line. 

## Usage

Apart from giving commands via keyboard input, it is of course also possible to input commands through a file via input/output redirection.
For example, if one has a file name `input.txt` containing

    load_undirected edgelist.tsv
    nodes 
    edges
    wcc_density

By running 

`./teexgraph < input.txt > output.txt`

The file `edgelist.tsv` is (silently) loaded after which `output.txt` will contain the values of the three requested metrics:

    2590 
    19306
    0.00287912

Any log messages or errors in executing the given commands are written to respectively standard log (clog) and standard error (cerror).

## Commands

Commands can be preceded by `scc_` or `wcc_` to indicate that they should be applied to the largest strongly connected component (directed graphs) or the largest weakly connected component (directed and undirected graphs). If ommitted, they are computed on the entire network. 

Some commands have parameters; in such cases this parameter is expected to be of the correct type. 
Here the teexGraph listener expects friendly input; faulty parameter types can cause unexpected behavior. 

### Parameter-free commands

* `[FWS0]` nodes: `int` number of nodes.
* `[FWS0]` edges: `int` number of esges.
* `[FWS0[` selfedges: `int` number of self-loops.
* `[FWS0]` density `double` fraction of edges compared to the maximum number of edges.
* `FWS0` reciprocity `double` fraction of links that is symmetric (in a directed network).
* `FWS0` averagedegree: `double` average number of (outgoing) connections of a node.
* `FWS0` graph_clustering: `double` graph clustering coefficient, i.e., the percentage of closed triangles.
* `FWS0` avg_local_clustering: `double` average local clustering coefficient, i.e., the average of the percentage of closed triangles among the neighbors of each node.
* `.W.0` diameter: `int` maximal distance, i.e., length of a longest shortest path, i.e. maximal eccentricity over all nodes (undirected graphs only)
* `.W.0` radius: `int` minimal eccentricity over all nodes (undirected graphs only)
* `.W.0` periphery: `int` number of nodes with eccentricity equal to diameter (undirected graphs only)
* `.W.0` center: `int` number of nodes with eccentricity equal to radius (undirected graphs only)

### Parameterized commands

* load_directed [filename: `string`] load a directed network from the edgelist provided in the file named 'filename'
* load_undirected [filename: `string`] load an undirected network from the edgelist provided in the file named 'filename'



