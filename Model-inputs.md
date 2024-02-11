# GradABM_ESR input preprocessing:


## 1. Configuration

The input configuration looks like below:

```
ensemble:
  venue: 2  # for example, agents have options to go to different supermarkets, each ensemble will take one supermarket
  interaction: 2

interaction_ratio:
  household: 0.5 # 0.15
  supermarket: 0.03 # 0.01
  company: 0.1 # 0.05
  school: 0.1 # 0.03
  travel: 0.75 # 0.3
  restaurant: 0.03 # 0.01
  pharmacy: 0.5

runtime_attributes:
  vaccine:
    European: 0.75
    Maori: 0.47
    Pacific: 0.6
    Asian: 0.89
    MELAA: 0.75
```

The parameter ``<ensemble>`` governs the quantity of ensembles, with ``<venue>`` determining the frequency of random selections within a category (e.g., selecting one supermarket randomly from all available supermarkets). ``<interaction>`` indicates the frequency of random selections of interaction proportions, configured through paramater ``<interaction_ratio>``.

Furthermore, ``<runtime_attributes>`` dictates the additional attributes we wish to incorporate onto the raw agent input.

## 2. Input preprocessing:

In order to use the above (raw) inputs in the model, we need to process them into the formats that can be easily digested. There are two main purposes for the input processing:

- Filter raw input data (e.g., agents):
    Selecting the agents from required areas, and adding runtime attributes (e.g., vaccination)

- Subsampling the raw input data (e.g., diary):
    The sheer volume of raw input data can be extensive, especially considering the multitude of interactions among individuals. Through the process of input subsampling, we selectively choose a specific percentage of interactions, thereby managing the data load more efficiently.

- Creating Ensembles (e.g., diary):
    Given the random selection of a proportion of interactions from the raw inputs, we iterate through the process multiple times to generate distinct scenarios. Furthermore, considering that an individual may have various options within the same categories (e.g., an agent having multiple supermarkets in the neighbourhood), we create ensemble members by randomly selecting one of these options. This approach enhances the diversity and robustness of the model by accounting for different possible paths within the given parameters.

The processed inputs are provided by ``process/input_wrapper.py``, which can be run as:

```
    input_wrapper(
        <WORKING DIRECTORY>,
        <SYNTHETIC POPULATION INPUT PATH>, 
        <DIARY INPUT PATH>,
        <INPUT CONFIGURATION FILE>, 
        target_path=<TARGET DATA PATH>,
        target_index_range=<TARGET DATA RANGE TO BE USED>,
        geography_ancillary_path=<GEOGRAPHY ANCILLARY DATA PATH>,
        dhb_list=<GEOGRAPHY/DHB SELECTION,  e.g., used in New Zealand>
    )
```

The processed model input (with all ensembles) from ``input_wrapper`` will be stored in ``<WORKING DIRECTORY>``. For example

```
-rw-rw-r-- 1 zhangs zhangs   6429621 Feb  7 16:57 agents.parquet
-rw-rw-r-- 1 zhangs zhangs 372872916 Feb  7 16:56 interaction_graph_cfg_member_0_0.parquet
-rw-rw-r-- 1 zhangs zhangs 373839792 Feb  7 16:57 interaction_graph_cfg_member_0_1.parquet
-rw-rw-r-- 1 zhangs zhangs 373276876 Feb  7 16:59 interaction_graph_cfg_member_1_0.parquet
-rw-rw-r-- 1 zhangs zhangs 374602892 Feb  7 17:00 interaction_graph_cfg_member_1_1.parquet
-rw-rw-r-- 1 zhangs zhangs      1384 Feb  8 14:51 target.parquet
```

In the above directory, we can see:
- the agents, e.g., ``agents.parquet``.
- the ensemble of interactions, e.g., ``interaction_graph_cfg_member_1_0.parquet`` etc.
- the training target, e.g., ``target.parquet``.

### 2.1 processed agents:
The agents dataset has the filename of ``agents.parquet``, the dataset looks like:

| id      | area   | ...| gender | ethnicity | vaccine |
| ------- | ------ | --- | ------ | --------- | ------- |
| 0       | 146100 | ...   | female | European  | yes     |
| ...     | ...    | ... | ...    | ...       | ...     |
| 526334  | 166400 | ...  | male   | European  | yes     |
| 526335  | 166400 | ... | female | European  | yes     |

### 2.2: Interaction output:

This interaction illustrates the collaborative space where one agent engages with another. 

The ensemble of interactions is denoted by the filename pattern ``interaction_graph_cfg_member_<PLACE_ENS_ID>_<SELECTION_ENS_ID>.parquet``, with ``<PLACE_ENS_ID>`` representing diverse potential interaction spaces (e.g., various supermarkets or restaurants), and ``<SELECTION_ENS_ID>`` signifying the randomly chosen proportion of interactions.

The interaction dataset looks like

|   id_x  |   id_y  |  spec  | group |
|---------|---------|----------|----------|
|  167944 |  166708 |    0     |112303_2|
|  166709 |  166708 |    0     |car_1230|
|  165922 |  166708 |    0     |supermarket_13|
|  167945 |  166708 |    0     |423432_13|

where ``id_x`` and ``id_y`` represent the nodes interact with each other (they correspond to the ID in ``agents.parquet``), and ``spec`` represents the venue type (as an ID) where the interaction happens. The lookup table for ``spec`` can be found in ``LOC_INDEX`` in ``input/__init__.py``. Corresponding to ``spec``, ``group`` represents the actual venue where the interaction happens.

### 2.3 Target dataset:
The target dataset is used if we need to train the model, the dataset looks like:

|  target  |
|:--------:|
|   5.0    |
|   17.0   |
|   15.0   |
| ...      |
|  103.0   |
|  106.0   |









