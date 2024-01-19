# GradABM_ESR inputs

## Introduction

To create a graph neural network, we would need a graph as input. A graph is a collection of **nodes** and **edges** that connect them. 
- **Node**: The nodes represent the entities, and
- **Edge**: The edges represent the relationships between nodes.

For example, in a social network, the nodes could represent individuals, and the edges could represent the relationships (e.g., friendships) between individual people.

Here is a simple example of a graph neural network. Let’s say we have a graph of 5 nodes and 6 edges, as shown below:

```
    1
   / \
  2 - 3
 / \ / \
4 - 5   6
```

- Each node has a feature vector associated with it, which represents its attributes. For example, 

    - **node 1** could have a feature vector of ``[1, 0, 0]``, 
    - **node 2** could have ``[0, 1, 0]``, and so on. 

- The edges also have feature vectors associated with them, which represent their attributes. [For example, 

    - the edge between **nodes 1** and **2** could have a feature vector of ``[0, 1]``, and
    - the edge between **nodes 2** and **3** could have a feature vector of [1, 0].

## GradABM_ESR inputs:

The graph inputs are written using ``cli/cli_input.py`` using the outputs from ``cli/cli_diary.py``, in the format as:

|   id_x  |   id_y  |  spec  | group |
|---------|---------|----------|----------|
|  167944 |  166708 |    0     |112303_2|
|  166709 |  166708 |    0     |car_1230|
|  165922 |  166708 |    0     |supermarket_13|
|  167945 |  166708 |    0     |423432_13|

where ``id_x`` and ``id_y`` represent the nodes interact with each other, and ``spec`` represents the venue type (as an ID) where the interaction happens. The lookup table for ``spec`` can be found in ``LOC_INDEX`` in ``input/__init__.py``. Corresponding to ``spec``, ``group`` represents the actual venue where the interaction happens.

> Please be aware that for each individual (from ``cli_diary.py``), certain venue types, such as "supermarket" or "restaurant," may have multiple values associated with them (e.g., the individual may have the five nearest supermarkets). In such cases, "cli_input.py" will randomly choose one value from the available options.

Note that the above is not the inputs for a graph neural network.
