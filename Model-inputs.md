# GradABM_ESR inputs

Contents:

* [Raw input](https://github.com/jzanetti/GradABM_ESR/wiki/Model-inputs#1-raw-input-for-gradabm_esr)
* [Processed input for GradABM_ESR](https://github.com/jzanetti/GradABM_ESR/wiki/Model-inputs#2-processed-input-for-gradabm_esr)
* [Input configuration](https://github.com/jzanetti/GradABM_ESR/wiki/Model-inputs#3-input-configuration)


## 1. Raw input for GradABM_ESR:
There are four types of data that we need for running **GradABM_ESR**:

- Synthetic population
- Diary for the synthetic population
- Training target (optional)
- Geography ancillary data (optional)

### 1.1 Synthetic population

Synthetic population is the dataset contains the basic information of each agent over an area. It can be created from [Syspop](https://github.com/jzanetti/Syspop/tree/main), and the data looks like:

|      id     |  area  | age | gender |   ...   |   secondary_hospital    |             supermarket             |                  restauraunt                   |         pharmacy         |
|:-----------:|:------:|:---:|:------:|:-------:|:-----------------------:|:------------------------------------:|:-----------------------------------------------:|:------------------------:|
|      0      | 110400 |  0  |  male  |   ...   | 111300_hospital_13_0   | supermarket_268,supermarket_267      | restaurant_3058,restaurant_1098,restaurant_109... | pharmacy_205,pharmacy_44 |
|      1      | 110400 |  0  | female |   ...   | 111300_hospital_13_0   | supermarket_268,supermarket_267      | restaurant_3058,restaurant_1098,restaurant_109... | pharmacy_205,pharmacy_44 |
|      3      | 110400 |  0  |  male  |   ...   | 111300_hospital_13_0   | supermarket_268,supermarket_267      | restaurant_3058,restaurant_1098,restaurant_109... | pharmacy_205,pharmacy_44 |
|      4      | 110400 |  0  | female |   ...   | 111300_hospital_13_0   | supermarket_268,supermarket_267      | restaurant_3058,restaurant_1098,restaurant_109... | pharmacy_205,pharmacy_44 |
|   1603016   | 166400 | 96  |  male  |   ...   | 166100_hospital_32_0   | supermarket_197,supermarket_183      | restaurant_215,restaurant_2899,restaurant_2056... | pharmacy_552,pharmacy_534 |

The base synthetic population usually contains attributes include: ``id``, ``area``, ``age``, ``gender``, ``ethnicity``, ``household``, ``social_economics``, ``area_work``, ``travel_mode_work``, ``company``, ``public_transport_trip``, ``school``, ``primary_hospital``, ``secondary_hospital``, ``supermarket``, ``restauraunt``, ``pharmacy``.

### 1.2 Diary for the synthetic population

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

### 1.3 Training target (optional)

The target data is only required if we want to train the model. The target dataset is usually the number of infected cases for a particular area over a period. Currently it only supports weekly data but more can be added in the future if there is a request. The data looks like 

|        Region         | Week_11 | Week_13 | Week_15 | Week_16 | Week_17 | Week_18 | Week_19 | Week_20 | Week_21 | Week_22 | ... | Week_40 | Week_41 | Week_42 | Week_43 | Week_44 | Week_45 | Week_46 | Week_47 | Week_48 | Week_49 | Week_50 |
|:---------------------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:---:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|
|      Waitemata       |   1.0   |    2    |   3.0   |   0.0   |   4.0   |   6.0   |    6    |    6    |    5    |    4    | ... |    18   |    6    |    17   |    7    |    4    |    8    |    5    |    3    |    5    |    4    |    1    |
|  Counties Manukau     |   0.0   |    0    |   0.0   |   0.0   |   0.0   |   1.0   |    2    |    2    |    1    |    3    | ... |    38   |    53   |    36   |    25   |    14   |    28   |    13   |    12   |    9    |    4    |    5    |
|       Waikato         |   0.0   |    0    |   0.0   |   0.0   |   0.0   |   0.0   |    1    |    0    |    0    |    0    | ... |    3    |    1    |    8    |    0    |    0    |    0    |    1    |    0    |    0    |    0    |    0    |
|    Bay of Plenty      |   0.0   |    0    |   0.0   |   2.0   |   0.0   |   3.0   |    2    |    1    |    1    |    0    | ... |    1    |    1    |    0    |    1    |    1    |    0    |    0    |    1    |    0    |    1    |    0    |
|      Canterbury       |  11.0   |    4    |   0.0   |   0.0   |   0.0   |   0.0   |    0    |    0    |    0    |    0    | ... |    1    |    0    |    0    |    0    |    0    |    0    |    0    |    0    |    0    |    0    |    0    |
|      Hutt Valley      |  NaN    |  None   |  NaN    |  NaN    |  NaN    |  NaN    |  None   |  None   |    2    |    1    | ... |    0    |    0    |    0    |    0    |    0    |    0    |    0    |    0    |    0    |    0    |  NaN    |

As above, if there is no data available, we can just fill the data with ``NaN`` or ``None``.

### 1.4 Geography ancillary  data (optional)
Ancillary geographical data becomes essential when extracting specific regions from the base synthetic population or the target dataset. This additional information is particularly valuable when the area types in the target data do not align with those in the synthetic population, necessitating a bridging link provided by geography ancillary data.

Using New Zealand as an illustrative example, consider a scenario where the target dataset categorizes areas as ``HDB region``, while the synthetic population uses the classification ``sa2`` for regions. In such cases, geography ancillary data plays a crucial role in establishing a connection between ``sa2`` and ``HDB``. This link enables the precise selection of agents residing exclusively in the specified areas, allowing focused modelling efforts.

The data looks like:

|    SA2    | DHB_code |                DHB_name                |
|:---------:|:--------:|:--------------------------------------:|
|  100100   |     1    |                Northland                |
|  100200   |     1    |                Northland                |
|  100500   |     1    |                Northland                |
|   ...     |   ...    |                  ...                     |
|  363500   |    99    | Area outside District Health Board     |
|  363600   |    99    | Area outside District Health Board     |


## 2. Processed input for GradABM_ESR:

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

## 3. Input configuration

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








