# GradABM_ESR inputs

There are four types of data that we need for running **GradABM_ESR**:

- Synthetic population
- Diary for the synthetic population
- Training target (optional)
- Geography data (optional)

## Synthetic population

Synthetic population is the dataset contains the basic information of each agent over an area. It can be created from [Syspop](https://github.com/jzanetti/Syspop/tree/main), and the data looks like:

|      id     |  area  | age | gender |   ...   |   secondary_hospital    |             supermarket             |                  restauraunt                   |         pharmacy         |
|:-----------:|:------:|:---:|:------:|:-------:|:-----------------------:|:------------------------------------:|:-----------------------------------------------:|:------------------------:|
|      0      | 110400 |  0  |  male  |   ...   | 111300_hospital_13_0   | supermarket_268,supermarket_267      | restaurant_3058,restaurant_1098,restaurant_109... | pharmacy_205,pharmacy_44 |
|      1      | 110400 |  0  | female |   ...   | 111300_hospital_13_0   | supermarket_268,supermarket_267      | restaurant_3058,restaurant_1098,restaurant_109... | pharmacy_205,pharmacy_44 |
|      3      | 110400 |  0  |  male  |   ...   | 111300_hospital_13_0   | supermarket_268,supermarket_267      | restaurant_3058,restaurant_1098,restaurant_109... | pharmacy_205,pharmacy_44 |
|      4      | 110400 |  0  | female |   ...   | 111300_hospital_13_0   | supermarket_268,supermarket_267      | restaurant_3058,restaurant_1098,restaurant_109... | pharmacy_205,pharmacy_44 |
|   1603016   | 166400 | 96  |  male  |   ...   | 166100_hospital_32_0   | supermarket_197,supermarket_183      | restaurant_215,restaurant_2899,restaurant_2056... | pharmacy_552,pharmacy_534 |

The base synthetic population usually contains attributes include: ``id``, ``area``, ``age``, ``gender``, ``ethnicity``, ``household``, ``social_economics``, ``area_work``, ``travel_mode_work``, ``company``, ``public_transport_trip``, ``school``, ``primary_hospital``, ``secondary_hospital``, ``supermarket``, ``restauraunt``, ``pharmacy``.

## Diary for the synthetic population

The diary data is also created by [Syspop](https://github.com/jzanetti/Syspop/tree/main), and the data looks like:

|         0         |         1         |         2         |         3         |         4         |         5         |         6         |  ...  |         18        |         19        |         20        |         21        |        22         |         23        |    id   |
|:-----------------:|:-----------------:|:-----------------:|:-----------------:|:-----------------:|:-----------------:|:-----------------:|:-----:|:-----------------:|:-----------------:|:-----------------:|:-----------------:|:------------------:|:-----------------:|:-------:|
|     household     |     household     |     household     |     household     |     household     |    restaurant     |     household     |  ...  |     household     |    supermarket    |     household     |    supermarket    |     household     |     household     |    0    |
|     household     |     household     |     household     |     household     |     household     |     household     |     household     |  ...  |    restaurant     |    supermarket    |     household     |     household     |    restaurant     |     household     |    1    |
|     household     |     household     |     household     |     household     |     household     |     household     |    restaurant     |  ...  |     household     |     household     |     household     |     household     |     household     |    restaurant     |    2    |
|     household     |     household     |     household     |     household     |     household     |     household     |     household     |  ...  |     household     |     household     |     household     |    supermarket    |     household     |     household     |    3    |
|     household     |     household     |     household     |     household     |     household     |     household     |     household     |  ...  |     household     |     household     |    supermarket    |     household     |     household     |     household     |    4    |
|        ...        |        ...        |        ...        |        ...        |        ...        |        ...        |        ...        |  ...  |        ...        |        ...        |        ...        |        ...        |        ...         |        ...        |  ...  |
|     household     |     household     |     household     |     household     |     household     |     household     |     household     |  ...  |    supermarket    |     household     |     household     |     household     |     household     |     household     | 1603016 |


Where each row represents one agent, and each column (except the column ``id``) represents the location of the agent at a particular hour.


The inputs can be written using two scripts:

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
