# GradABM_ESR inputs

Before running the model **GradABM_ESR**, we need to create the inputs from the synthetic population (e.g., the population can be created from [Syspop](https://github.com/jzanetti/Syspop/tree/main)). The inputs can be written using two scripts:

- ``cli/cli_diary.py``: Creating people's movement (diary) records
- ``cli/cli_input.py``: Based on the people's diary, creating the input for **GradABM_ESR**.

## 1. cli_diary.py

The **Synthetic Diary** section describes the movement of agents, particularly their interactions within shared spaces at various times. The script used to create the diary is located in ``cli/cli_diary.py``.

### 1.1 Configuration of synthetic diary

Given the absence of extensive research in this area, the diary for each agent is constructed using intuitive reasoning. The configuration file for the diary can be found at ``process/diary/__init__.py``. For instance:

```
DIARY_CFG = {
    "worker": {
        "household": {"weight": 0.25, "time_ranges": [(0, 8), (15, 24)]},
        "travel": {"weight": 0.15, "time_ranges": [(7, 9), (16, 19)]},
        "company": {"weight": 0.4, "time_ranges": [(9, 17)]},
        "supermarket": {"weight": 0.1, "time_ranges": [(8, 9), (17, 20)]},
        "restaurant": {"weight": 0.1, "time_ranges": [(7, 8), (18, 20)]},
    },
    "student": {
        "household": {"weight": 0.3, "time_ranges": [(0, 8), (15, 24)]},
        "school": {"weight": 0.5, "time_ranges": [(9, 15)]},
        "supermarket": {"weight": 0.1, "time_ranges": [(8, 9), (17, 20)]},
        "restaurant": {"weight": 0.1, "time_ranges": [(7, 8), (18, 20)]},
    },
    "default": {
        "household": {"weight": 0.6, "time_ranges": [(0, 24)]},
        "supermarket": {"weight": 0.2, "time_ranges": [(8, 9), (17, 20)]},
        "restaurant": {"weight": 0.2, "time_ranges": [(7, 8), (18, 20)]},
    },
}
```

The configuration keys represent different types of agents (e.g., ``worker``, ``student``, etc.), and the corresponding values denote the types of activities (i.e., where the agent might spend time during a day). Each activity is primarily controlled by two arguments:

- ``weight``: This argument influences the likelihood of an agent engaging in the activity. It’s a relative value, meaning it’s used to determine the probability of an activity when an agent has multiple possible activities at the same time.
- ``time_ranges``: This represents the time window for the activity to occur. For instance, ``(7, 11)`` implies that the agent may engage in the activity between +7:00 and +11:00 of the day.

### 1.2 Output:

The output columns include the ``id`` representing the individual and their respective locations for each hour within the time span from T+0 to T+24. Here's an illustrative example:

|  id |  0 | 1  | 2 | ... | 23 |
| ----| ---|--- |---| ----| ---|
|0|household|household|supermarket|...|household|
|1|supermarket|household|restauraut|...|company|
| ...| ...|... |...| ...| ...|
|100|supermarket|household|travel|...|household|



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
