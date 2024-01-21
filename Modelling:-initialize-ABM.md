# Modelling: initialize ABM

The model initialization mainly includes three components:

- GNN initialization
- Parameter model initialization
- Loss function initialization

## 1. Initializing GNN

The ABM must be initialized using the provided parameters, which contain:

- **all_agents**: the agents to be used (from the model inputs, see [here](https://github.com/jzanetti/GradABM_ESR/wiki/Model-inputs#21-agents-output)). All the agents information (e.g., id, age, gender, ethnicity, vaccine and area), and the total number of agents will be stored as part of the model

- **all_interactions**: the interactions to be used (from the model inputs, see [here](https://github.com/jzanetti/GradABM_ESR/wiki/Model-inputs#22-interaction-output)),

- For model training:

    - **infection_cfg**: the infection configuration (user defined, which includes ``scaling_factor`` and ``outbreak_ctl``),
        
- For model prediction:

    - **scaling_factor_update**: do we need to update scale factor (e.g., from the prediction configuration)

    - **outbreak_ctl_update**: do we need to update outbreak control configuration (e.g., from the prediction configuration)

    - **initial_infected_ids**: any initial infected agents at t=0
    
    - **use_random_infection**: if use random infection in the prediction

The above information will be included as part of the GNN model that we will use as part of the model initialization.

## 2. Initializing parameter model
The parameter model will be created based on the learnable parameters including:

- vaccine_efficiency_spread
- vaccine_efficiency_symptom
- contact_tracing_coverage
- initial_infected_percentage
- random_infected_percentgae
- exposed_to_infected_time
- infected_to_recovered_or_death_time
- infection_gamma_shape
- infection_gamma_scale
- infection_gamma_scaling_factor

The output from this initialization looks like:

```
TemporalNN(
  (temporal_model): LSTM(1, 240, num_layers=30, batch_first=True, bidirectional=True)
  (fc): Sequential(
    (0): Linear(in_features=480, out_features=240, bias=True)
    (1): ReLU()
    (2): Linear(in_features=240, out_features=120, bias=True)
    (3): ReLU()
    (4): Linear(in_features=120, out_features=60, bias=True)
    (5): ReLU()
    (6): Linear(in_features=60, out_features=6, bias=True)
  )
  (sigmod): Sigmoid()
)
```


## 3. Initializing loss function

The loss function must be defined as part of the initialization process. The output of loss function initialization from this process looks like:

```
'loss_func': MeanSquaredError()
'opt': SGD (
    Parameter Group 0
    dampening: 0
    differentiable: False
    foreach: None
    initial_lr: 0.1
    lr: 0.1
    maximize: False
    momentum: 0
    nesterov: False
    weight_decay: 0
)
'loss_weight': tensor([[[1.],  [1.], [1.], ... [1.], [1.], [1.]]], device='cuda:0')
'lr_scheduler': <torch.optim.lr_scheduler.StepLR object at 0x7f6c0276e090>
'loss_func_scaler': None
```
  


