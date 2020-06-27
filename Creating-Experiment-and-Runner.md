There are several parts to create a Runner:
* `command_template_string`(optional: `setup_template_string` and `finish_template_string`)
* `compute`
* `experiment_inst`
* `storage`
* `optimizer`

To make this process clear, we optimize running time for an example.

#### command_template_string
This is the command template for the experiment. By substituting the value of parameter, we create a script for one trial. A simple example for changing running time is
```bash
#!/bin/bash
sleep ${myParam}
sleep ${myParamB}
sleep ${myParamC}
```
We could also run some other things such as a python script.
For the optional part, `setup_template_string` and `finish_template_string` will run before and after command_template_string separately. An example for `setup_template_string`:
```bash
conda activate paropt
```
and for `finish_template_string`:
conda deactivate
"""
```

#### compute