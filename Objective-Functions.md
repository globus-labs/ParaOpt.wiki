Objective functions are one of the key part for optimization. Since the execution of trial is closely connected to collecting data and objective function computation, we combine the execution and objective function. All the objective functions are in [paropt/runner/parsl/lib.py](https://github.com/globus-labs/ParaOpt/blob/Chaofeng_modification/paropt/runner/parsl/lib.py).

There are some examples for objective functions. We take [timeCommand](https://github.com/globus-labs/ParaOpt/blob/Chaofeng_modification/paropt/runner/parsl/lib.py#L4) as an example. It is not necessary to follow the example, but some key points is necessary.
```python
@python_app
def timeCommand(runConfig, **kwargs):
"""
Parameters
----------
runConfig : RunConfig
    config for running the script
**kwargs : dict
    dictionary that contains parameters for objective function
Returns
-------
result : dict
    Contains 'returncode', 'stdout', 'obj_parameters', and 'obj_output' to indicate the result of the run
    If returncode is not 0, obj_output must be ignored.
    obj_output: the result of objective function, which is the final result to optimize to minimum
    obj_parameter: store the parameters used to calculate obj_output. which could be helpful afterwards.
"""
```
Here we need the decoration `@python_app` to follow the requirement of Parsl. All the objective function parameters in Runner will be passed to objective function in `**kwargs`.

```python
    import os
    import subprocess
    import time
    import sys
```
Since the function will be passed to Parsl, we need to import necessary packages inside the function. Then we define the function [timeScipt](https://github.com/globus-labs/ParaOpt/blob/Chaofeng_modification/paropt/runner/parsl/lib.py#L33) to run the job and collect data. It is also good to calculate the objective function output in this function.
```python
def timeScript(script_name, script_content):
"""Helper for writing and running a script"""
```

If we need to get some outputs of running the script, we could read them from the stdout. Please refer to [function in searchMatrix](https://github.com/globus-labs/ParaOpt/blob/2291bc37915c792deaaa8b6ddded430e883251e5/paropt/runner/parsl/lib.py#L120) and [function in variantCallerAccu](https://github.com/globus-labs/ParaOpt/blob/Chaofeng_modification/paropt/runner/parsl/lib.py#L223).

The other parts in the objective function includes running setup scripts, running the main scripts, running the finish scripts, and return the result.

### Customized objective function
TO customize an objective function, we need to create a function similar to the examples. There are several key points:
1. the decoration `@python_app` to satisfy Parsl requirement
2. keep the input same to example. i.e., `func(runConfig, **kwargs)`
3. import necessary packages inside the function
4. if we need to read result from scripts, one way is that let the scripts print the result to stdout and then read from stdout. some other way may include read from files.