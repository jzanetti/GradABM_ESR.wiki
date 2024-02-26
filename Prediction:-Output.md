# Prediction: Output

The output from prediction includes:

- ``obs``: it contains the actual (observed) value over the simulation period, e.g.,
    ```
    array([ 22.,  35.,  22.,  53.,  76., 103., 106.,  91., 102.,  67.,  55.,
            38.,  53.,  36.,  25.,  14.,  28.,  13.,  12.,   9.,   4.])
    ``` 

- ``pred``: it contains the predicted value over the simulation period, e.g., 
    ```
    array([  8.28,  17.84,  29.38,  61.27, 66.73, 116.75, 93.52, 125.76,
             84.22 ,  93.54,  59.05, 59.90, 36.43, 35.77, 20.15, 19.18,
             10.56, 9.67, 5.43, 5.22, 2.69])
    ``` 

- ``stages``:

    - ``all_records``: it contains all the stages of each agent over the simulation period, e.g.,
        ```
        array([[0., 0., 0., ..., 0., 0., 0.],
               [0., 0., 0., ..., 0., 0., 0.],
               [0., 1., 0., ..., 1., 0., 0.],
               ...,
               [3., 3., 3., ..., 3., 0., 3.],
               [3., 3., 3., ..., 3., 0., 3.],
               [3., 3., 3., ..., 3., 0., 3.]])
        ```
        ``all_records`` has the shape of ``<number of timesteps> * <number of agents>``, e.g., if there are 21 time steps and 5000 agents, the shape of ``all_records`` will be 21 * 5000. Each row represents the stage of all agents at one time step.

        The stage of agents is defined in ``process/model/__init__.py``, for example:
        ```
        STAGE_INDEX = {
            "susceptible": 0,
            "exposed": 1,
            "infected": 2,
            "recovered_or_death": 3,
            "death": 4,
        }
        ```

    - ``all_indices``: a list contains the index of target agents (e.g., the agents being infected) over the simulation period, e.g.,
        ```
        [
            array([]),
            array([]),
            array([447755,  23840]),
            array([461836, 396715, 143454, 264059]),
            ...
            array([267670, 290282, 472965, 472990, 287593, 327596, 153233, 423349])
            ...
        ]
        ```
       each item of the list represents the collection of indices at one time step.

- ``agents``:
    - ``area``: the area ID for each agent, e.g.,
        ```
        [146100, 146100, 146100, 146100, 146100, 146100, 146100, 146100, 146100, 146100, 146100, 146100, 146100, 146100, ...]
        ```
        It has the shape of ``<number of agents> * 1``. Each item corresponds to the area of one agent.

    - ``ethnicity``: the ethnicity for each agent, e.g.,
        ```
        [0, 0, 0, 2, 0, 2, 0, 0, 2, 1, 2, 1, 1, 1, ...]
        ```
        Each item corresponds to the ethnicity of one agent.




