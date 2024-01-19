# Graph Neural Network inputs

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

## GNN inputs:

The graph inputs are written in the format as:

|   id_x  |   id_y  |  spec_x  |
|---------|---------|----------|
|  167944 |  166708 |    0     |
|  166709 |  166708 |    0     |
|  165922 |  166708 |    0     |
|  167945 |  166708 |    0     |

where ``id_x`` and ``id_y`` represent the nodes interact with each other, and ``spec_x`` represents the venue (as an ID) where the interaction happens. The lookup table for ``spec_x`` can be found in ``LOC_INDEX`` in ``input/__init__.py``.


