# GradABM_ESR inputs

Before running the model **GradABM_ESR**, we need to create the inputs from the synthetic population (e.g., the population can be created from [Syspop](https://github.com/jzanetti/Syspop/tree/main)). The inputs can be written using two scripts:

- ``cli/cli_diary.py``: Creating people's movement (diary) records
- ``cli/cli_input.py``: Based on the people's diary, creating the input for **GradABM_ESR**.

## 1. cli_diary.py

## 2. cli_input.py

### 2.1: Agents output:
The script mainly will rewrite the ID of individual people based on the number of rows. For example, the output would look like:

| id      | area   | ...| gender | ethnicity | vaccine |
| ------- | ------ | --- | ------ | --------- | ------- |
| 0       | 146100 | ...   | female | European  | yes     |
| ...     | ...    | ... | ...    | ...       | ...     |
| 526334  | 166400 | ...  | male   | European  | yes     |
| 526335  | 166400 | ... | female | European  | yes     |

### 2.2: Interaction output:

This interaction illustrates the collaborative space where one agent engages with another. The identifiers, denoted as ``id_x`` and ``id_y``, correspond to the respective IDs of the above agents.

|   id_x  |   id_y  |  spec  | group |
|---------|---------|----------|----------|
|  167944 |  166708 |    0     |112303_2|
|  166709 |  166708 |    0     |car_1230|
|  165922 |  166708 |    0     |supermarket_13|
|  167945 |  166708 |    0     |423432_13|

where ``id_x`` and ``id_y`` represent the nodes interact with each other, and ``spec`` represents the venue type (as an ID) where the interaction happens. The lookup table for ``spec`` can be found in ``LOC_INDEX`` in ``input/__init__.py``. Corresponding to ``spec``, ``group`` represents the actual venue where the interaction happens.

> Please be aware that for each individual (from ``cli_diary.py``), certain venue types, such as "supermarket" or "restaurant," may have multiple values associated with them (e.g., the individual may have the five nearest supermarkets). In such cases, "cli_input.py" will randomly choose one value from the available options.

Note that the above is not the inputs for a graph neural network.
