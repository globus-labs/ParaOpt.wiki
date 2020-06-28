Compute contains information about the computing resource. The basic attributes include:
* id
* type

There are different types of compute, including
* EC2Compute
* LocalCompute
* PBSProCompute

#### EC2Compute
[EC2Compute](https://github.com/globus-labs/ParaOpt/blob/121c344ee013f5a1fed3e19513bef181f6b6f227/paropt/storage/entities/compute.py#L18) is used to run trial on AWS. It also includes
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

For each compute type, we create a configuration in `paropt/runner/parsl/config.py`, so that we could translate the information to the format that Parsl needs.

### Customizing Compute
Create a compute and create Parsl_config in `paropt/runner/parsl/config.py`.