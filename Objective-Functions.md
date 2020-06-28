Objective functions are one of the key part for optimization. Since the execution of trial is closely connected to collecting data and objective function computation, we combine the execution and objective function. All the objective functions are in [paropt/runner/parsl/lib.py](https://github.com/globus-labs/ParaOpt/blob/Chaofeng_modification/paropt/runner/parsl/lib.py).

There are some examples for objective functions. We take [timeCommand](https://github.com/globus-labs/ParaOpt/blob/Chaofeng_modification/paropt/runner/parsl/lib.py#L4) as an example.
```python
@python_app
def timeCommand(runConfig, **kwargs):
Parameters
----------
runConfig : RunConfig
    config for running the script
**kwargs : dict
    dictionary that contains parameters for objective function
```
Here we need the decoration `@python_app` to follow the requirement of Parsl. `runConfig` is
### Customized objective function