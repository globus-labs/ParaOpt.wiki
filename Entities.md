To make the dataflow more smooth, we define several data entities, including parameter, parameter_config, trial, compute, and experiment.

### parameter
Parameter is the basic entity for a parameter. There are several attributes:
* id
* name
* type
* minimum
* maximum
* experiment_id

### parameter_config
Parameter_config is a set of configuration. It includes parameters, their values, and some other attributes.
* parameter_id
* parameter
* trial_id
* value

### trial
Trial is a single experiment with certain configuration. This is the basic part for an experiment. There are several attributes:
* id
* experiment_id
* run_number
* outcome
* parameter_configs
* timestamp
* obj_parameters

### compute
Compute contains information about the computing resource. The attributes include:
* id
* type

There are different types of compute, including
* EC2Compute
* LocalCompute
* PBSProCompute

#### EC2Compute
EC2Compute is used to run trial on AWS. It also includes
* instance_family
* instance_model
* ami
to specify the details. Also, if using AWS, other environment variables are necessary. It's much easier to use paropt-service and paropt-service-sdk to submit jobs using AWS.

#### LocalCompute
LocalCompute uses local computing resources. It has
* max_threads
to specify the maximum number of threads to use.

#### PBSProCompute
PBSProCompute is used to run trial on HPC using PBSPro for job scheduling. It includes
* cpus_per_node
* walltime
* scheduler_options
* worker_init
to manage the computing resource.

### experiment
Experiment includes the following attributes:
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
