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

The file `output.txt` will contain the values of the three metrics of the network represented in the file `edgelist.tsv` of which the value was queried:

    2590 
    19306
    0.00287912


