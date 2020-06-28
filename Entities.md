To make the dataflow more smooth, we define several data entities, including parameter, parameter_config, trial, compute, and experiment.

### parameter
[Parameter](https://github.com/globus-labs/ParaOpt/blob/Chaofeng_modification/paropt/storage/entities/parameter.py) is the basic entity for a parameter. There are several attributes:
* id
* name
* type
* minimum
* maximum
* experiment_id

### parameter_config
[Parameter_config](https://github.com/globus-labs/ParaOpt/blob/Chaofeng_modification/paropt/storage/entities/parameter_config.py) is a set of configuration. It includes parameters, their values, and some other attributes.
* parameter_id
* parameter
* trial_id
* value

### trial
[Trial](https://github.com/globus-labs/ParaOpt/blob/Chaofeng_modification/paropt/storage/entities/trial.py) is a single experiment with certain configuration. This is the basic part for an experiment. There are several attributes:
* id
* experiment_id
* run_number
* outcome
* parameter_configs
* timestamp
* obj_parameters

### compute
[Compute](https://github.com/globus-labs/ParaOpt/blob/Chaofeng_modification/paropt/storage/entities/compute.py) contains information about the computing resource. The attributes include:
* id
* type

There are different types of compute, including
* EC2Compute
* LocalCompute
* PBSProCompute
There are more details about [compute](https://github.com/globus-labs/ParaOpt/blob/Chaofeng_modification/paropt/storage/entities/compute.py).

### experiment
[Experiment](https://github.com/globus-labs/ParaOpt/blob/Chaofeng_modification/paropt/storage/entities/experiment.py) includes the following attributes:
* id
* tool_name
* command_template_string
* setup_template_string
* finish_template_string
* parameters
* trials
* compute_id
* compute
* hash
