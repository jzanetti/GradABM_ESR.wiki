# Modelling

The model of infectious disease can be described in the following figure:

![Example Image](https://github.com/jzanetti/GradABM_ESR/blob/master/etc/gradabm_illustration.PNG)

In the codes: the model goes through the following steps subsequently:

## Step 1: Prepare the model:

The first step for the modelling is to prepare the model runtime environment, which include:

### 1.1: Reading the training configuration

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