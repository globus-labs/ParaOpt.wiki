There are several parts to create a Runner:
* command_template_string
* compute
* experiment_inst
* storage
* optimizer

To make this process clear, we optimize running time for an example.

#### command_template_string
This is the command template for the experiment. By substituting the value of parameter, we create a script for one trial. A simple example for changing running time is
```bash
#! /bin/bash
sleep ${myParam}
sleep ${myParamB}
sleep ${myParamC}
```