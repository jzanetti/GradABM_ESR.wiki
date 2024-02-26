# Prediction: Output

The output from prediction includes:

- ``y``: it contains the actual (observed) value over the simulation period, e.g.,
    ```
    array([ 22.,  35.,  22.,  53.,  76., 103., 106.,  91., 102.,  67.,  55.,
            38.,  53.,  36.,  25.,  14.,  28.,  13.,  12.,   9.,   4.])
    ``` 

- ``pred``: it contains the predicted value over the simulation period, e.g., 
    ```
    array([  8.28160223,  17.84678613,  29.38235124,  61.27852216,
             66.73291075, 116.75258801,  93.52809479, 125.76766548,
             84.2229612 ,  93.54476468,  59.0547586 ,  59.9015891 ,
             36.43371546,  35.77025377,  20.15723313,  19.18371145,
             10.56537741,   9.67520519,   5.43438472,   5.2210101 ,
             2.69052053])
    ``` 

- ``all_records``: it contains all the stages of each agent over the entire simulation period, e.g.,
    ```
    array([[0., 0., 0., ..., 0., 0., 0.],
           [0., 0., 0., ..., 0., 0., 0.],
           [0., 1., 0., ..., 1., 0., 0.],
            ...,
           [3., 3., 3., ..., 3., 0., 3.],
           [3., 3., 3., ..., 3., 0., 3.],
           [3., 3., 3., ..., 3., 0., 3.]])
    ```
    ``all_records`` has the shape of ``<simulation period> * <number of agents>``, e.g., if there are 21 time steps and 5000 agents, the shape of ``all_records`` will be 21 * 5000. Each row represents the stage of all agents at one time step.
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

- ``all_target_indices``: a list contains the index of target agents (e.g., the agents being infected) over every time step, e.g.,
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





- ``y``

- ``all_target_indices``

- ``agents_area``

- ``agents_ethnicity``