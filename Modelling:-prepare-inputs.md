# Modelling: prepare inputs

The first step of running the model is to prepare the model runtime environment:

## 1: Reading training configuration

The training configuration contains the information:

 - **Infection control**:
     - Scaling the possibility of being infected for different groups of people
     - Any outbreak control that may be in place
 - **Interaction control**:
     - If we use all the interactions from the input dataset
     - How often people may interact with each other in different places within a day
     - How intense people may interact with each other in different places
 - **Learnable parameters control**:
     - The range of different parameters to be learned by GNN
 - **Target control**:
     - Which period of the target that the model to learn (e.g., the timesteps to be included in the target)
 - **Prerun-parameters control**:
     - Which parameters to be applied in the sensitivity studies

## 1.2: Preparing inputs for the model

The model requires the following inputs, and they are produced based on the above configurations:

### 1.2.1 Target data:

The produced target data will be something as below:

```
tensor([ 17.,  15.,  23.,  22.,  35.,  22.,  53.,  76., 103., 106.,  91., 102.,
         67.,  55.,  38.,  53.,  36.,  25.,  14.,  28.,  13.,  12.,   9.,   4.,
          5.,   0.], device='cuda:0', dtype=torch.float64)
```

### 1.2.2 Agent data:

The produced agent data will be something as below:

```
            id age  gender  ethnicity    area  vaccine
0            0   0       1          0  146100        1
1            1   0       0          0  146100        1
2            2   0       0          0  146100        1
3            3   0       1          0  146100        0
4            4   0       0          0  146100        1
...        ...  ..     ...        ...     ...      ...
526334  526334   6       0          0  166400        1
526335  526335   6       1          0  166400        1
```

### 1.2.3 Interaction data:

The interaction dataset contains a few components:

1. **network_type_dict** / **network_type_dict_inv**: This is simply just show the mapping between the column index of ``agents_mean_interactions_mu`` and venue type. For example, **network_type_dict** may look like:

    ```
    {'household': 0, 'supermarket': 1, 'company': 2, 'school': 3, 'travel': 4, 'restaurant': 5}
    ```
    The key represents different venues, and the value for each key corresponds to the column location of the interaction frequency in **agents_mean_interactions_mu**. The only difference between **network_type_dict_inv** and **network_type_dict** is the reversal between the key and value for the dictionary. For example, **network_type_dict_inv** looks like:

    ```
    {0: 'household', 1: 'supermarket', 2: 'company', 3: 'school', 4: 'travel', 5: 'restaurant'}
    ```

2. **agents_mean_interactions_mu** / **agents_mean_interactions_mu_split**: The mean interaction frequency for each individual and each venue, it has the shape of ``[number of people] x [all venues]``. For example, if we have 100 agents and there are 6 venues, the shape of ``agents_mean_interactions_mu`` is ``100 x 6``.

    ```
    tensor([[3.0000, 0.7500, 1.5000, 2.0000, 1.0000, 1.0000],
            [3.0000, 0.7500, 1.5000, 2.0000, 1.0000, 1.0000],
            ...,
            [3.0000, 0.7500, 1.5000, 2.0000, 1.0000, 1.0000]], device='cuda:0')
    ```

    **agents_mean_interactions_mu_split**: This is similar to **agents_mean_interactions_mu**, the only difference is that the above array will be split into different list items (the number of items is dependant on the number of venues (e.g., household, supermarket, school etc.)). One example is given below:
    ```
    [
        tensor([3., 3., 3.,  ..., 3., 3., 3.], device='cuda:0'), 
        tensor([0.75, 0.75, 0.75,  ..., 0.75, 0.75, 0.75], device='cuda:0'),
        ...
        tensor([1., 1., 1.,  ..., 1., 1., 1.], device='cuda:0')
    ]
    ```
    So if we have 100 agents and 6 venues, the above list will contain 6 tensor items, and each item will have the shape of [100].

3. **all_edgelist** / **all_edgeattr**: **all_edgelist** represents the edge between two nodes for a Graph Neural Network, it has the shape of ``2 x [number of interactions]``. For example:

    ```
    tensor([[388393, 206814, 276035,  ...,  64198, 325048, 448180],
            [384534, 206694, 276857,  ...,  64423, 338326, 470251]],
           device='cuda:0')
    ```
    So the first column, e.g., ``[388393, 384534]`` means that the agent A (located at 388393) and B (located at 384534) interact with each other.

    For **all_edgeattr**, this represents the attributes for different edges, it has the shape of ``n x [number of interactions]`` where ``n`` represents the number of attributes. For example:

    ```
    tensor([[0., 3., 0.,  ..., 3., 3., 3.],
            [5., 3., 5.,  ..., 3., 3., 3.]], device='cuda:0')
    ```

    In this example, the first row means the venue type (e.g., household, school etc.), and the second row means the contact intensity which is defined in the configuration.

    Upon examining both **all_edgelist** and **all_edgeattr**, the initial entry in the first column, ``[388393, 384534]``, signifies an interaction between two agents—Agent A, situated at location ``388393``, and Agent B, positioned at ``384534``. This interaction takes place in a venue of type ``0`` (e.g., household) with a contact intensity rating of ``5``.

