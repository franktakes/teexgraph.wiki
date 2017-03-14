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

Commands can be preceded by `scc_` or `wcc_` to indicate that they should be applied to the largest strongly connected component (directed graphs) or the largest weakly connected component (directed and undirected graphs). If omitted, the metrics are computed on the entire network. 

Some commands have *parameters*; in such cases this parameter is expected to be of the correct type. 
Here the teexGraph listener expects friendly input; faulty parameter types can cause unexpected behavior. 

The *output* of a command can be:

* A single value of type `int` or `double`. 
* An output of the form `distribution`; a list of pairs 'value frequency' separated by whitespace. 
* An output of the form `nodelist`; a list of nodes separated by whitespace. 
* An output of the form `nodevalues`; a list of pairs 'nodeID value' separated by whitespace. 

### Parameter-free commands 

The following commands are applicable to full network or the largest weakly (prepend `wcc_`) or strongly (prepend `scc_`) connected component:

| Command       | Output type   | Description  | Parameters   |
| :------------ |:-------------:|:-------------|:-------------| 
| nodes | `int` | number of nodes | None |
| edges | `int` | number of edges | None |
| selfedges | `int` | number of self-loops | None |
| density | `double` | fraction of edges compared to the maximum number of edges | None |
| reciprocity | `double` | fraction of links that is symmetric (in a directed network) | None |
| averagedegree | `double` | average number of (outgoing) connections of a node | None |
| graph_clustering | `double` | graph clustering coefficient, i.e., the percentage of closed triangles | None |
| avg_local_clustering | `double` | average local clustering coefficient, i.e., the average of the percentage of closed triangles among the neighbors of each node | None |
| dist_distri | `distribution` | frequency of pairwise node-to-node distances, from the count of nodes at distance  (this count is equal to node count) to the frequency of nodes at maximal distance 'diameter' (this count is equal to the periphery size) | None |

These metrics will automatically be applied to the largest (weakly) connected component of the network:

* diameter: `int` maximal distance, i.e., length of a longest shortest path, i.e. maximal eccentricity over all nodes (undirected graphs only)
* radius: `int` minimal eccentricity over all nodes (undirected graphs only)
* periphery: `int` number of nodes with eccentricity equal to diameter (undirected graphs only)
* center: `int` number of nodes with eccentricity equal to radius (undirected graphs only)

### Parameterized commands

When using these commands, parameters should be added, separated from the preceding command and from eachother by whitespace.

* load_directed [filename: `string`]: load a directed network from the edgelist provided in the file named 'filename'.
* load_undirected [filename: `string`] load an undirected network from the edgelist provided in the file named 'filename'.
* distance [source: `int` target: `int`]: `int` computes the distance from node 'source' to node 'target'.
* distances [source: `int`]: `nodevalues`  compute the distance from node 'source' to all other nodes.
* est_dist_distri [samplesize: `double`]: `distribution` frequency of pairwise node-to-node distances (like 'dist_distri'), but now with a parameter 'samplesize' that can be set to a value between 0 and 1 to indicate the percentage of nodes to be sampled, or to a value greater than 1 to indicate that exactly that many nodes need to be sampled. 