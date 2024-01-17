# Input

**GradABM_ESR** asks for two types of inputs: ``agent`` and ``interaction``:

### Agents
``agent``: The agent dataset contains the basic information about each agent including:
    - ``age``: the age of agent
    - ``sex``: the sex/gender of agent
    - ``ethnicity``: the ethnicity of agent
    - ``area``": where the agent locates (e.g., for New Zealand, it will be the SA2 ID)
    - ``vaccine``: if the agent is vaccined or not

For example, an sample data is given below:

|      id     | age | sex | ethnicity |  area  | vaccine | row_number |
|------------|-----|-----|-----------|--------|---------|------------|
| 1014806    | 0   | 1   | 1         | 146100 | 1       | 0          |
| 1014807    | 0   | 0   | 0         | 146100 | 0       | 1          |
| 1014808    | 0   | 0   | 1         | 146100 | 1       | 2          |
| 1015562    | 1   | 0   | 0         | 146100 | 0       | 3          |
| 1015682    | 1   | 1   | 0         | 146100 | 1       | 4          |
| ...        | ... | ... | ...       | ...    | ...     | ...        |
