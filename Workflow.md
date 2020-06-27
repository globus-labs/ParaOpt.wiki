After creating a ParslRunner for experiment, we are ready to start the whole process. By running
`
ParslRunner.run()
`
, we could start the process. There are several steps for the process:
1. get configuration from optimizer for current trial
2. create scripts for current trial based on the configuration
3. create runconfig and pass to objective function
4. run the trial and calculate the result for objective function
5. validate and store result
6. update optimizer
7. Go back to 1 if necessary, or stop