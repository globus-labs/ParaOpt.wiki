There are several parts to create a Runner:
* `command_template_string`(optional: `setup_template_string` and `finish_template_string`)
* `compute`
* `parameters`
* `experiment_inst`
* `storage`
* `optimizer`

To make this process clear, we optimize running time for an example.

#### command_template_string
This is the command template for the experiment. By substituting the value of parameter, we create a script for one trial. A simple example for changing running time is
```python
command_template_string = """
#! /bin/bash
sleep ${myParam}
sleep ${myParamB}
sleep ${myParamC}
"""
```
Here we have three parameters to change, which corresponds to the parameters part. We could also run some other things such as a python script.
For the optional part, `setup_template_string` and `finish_template_string` will run before and after command_template_string separately. An example for `setup_template_string`:
```python
setup_template_string = """
conda activate paropt
"""
```
and for `finish_template_string`:
```python
finish_template_string = """
conda deactivate
"""
```

#### compute
We have three different types of computing resource. Here are examples for each of the three types:
```python
PBS_compute = PBSProCompute(cpus_per_node=1, walltime='1:00:00', scheduler_options='#PBS -P 12345678\n#PBS -l select=1:mem=1G\n#PBS -N PBSPro_paraopt_test', worker_init='module load openmpi\nsource activate paropt')

# run on AWS (need a server to run paraopt_service, and submit experiment via paropat_sdk)
AWS_compute = EC2Compute(instance_family='c5', instance_model='c5.2xlarge', ami='xxxxxxxx')

# run locally
LOCAL_compute = LocalCompute(max_threads=8)
```

#### parameters
Since we use three parameters in the command_template_string, we need to specify three parameters and their attributes:
```python
parameters = [
        Parameter(name="myParam", type=PARAMETER_TYPE_INT, minimum=5, maximum=10),
        Parameter(name="myParamB", type=PARAMETER_TYPE_FLOAT, minimum=3, maximum=5),
        Parameter(name="myParamC", type=PARAMETER_TYPE_INT, minimum=3, maximum=5)
        ]
```
Here the name should correspond to the name in command_template_String. The type of parameter is specified by `type`, and the bound of parameters are set by `minimum` and `maximum`.