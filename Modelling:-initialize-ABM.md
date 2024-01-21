# Modelling: initialize ABM

## 1. Initializing GNN

The ABM must be initialized using the provided parameters, which contain:

- **all_agents**: the agents to be used (from the model inputs, see [here](https://github.com/jzanetti/GradABM_ESR/wiki/Model-inputs#21-agents-output)),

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
  


