# Training a model on HTCondor

Using the `mlsubmit` Python3 executable, a previously set up training area could be run on an HTCondor GPU node. The workflow for this is described below. Please note that this is **only supported on LXPlus machines** for the time being.

## Workflow
To run the training on GPU condor nodes, the user needs to execute two steps.

First, set up the working area using `train.py` Python3 script, located under the `scripts` directory. User can execute:

```
cd vbfml/scripts
./train.py --tag <job_tag> setup --model-config <path_to_model_config.yml> <other_args>
```

This command will compile and save the neural network model, together with the training and validation sequences saved in `pickle` format. The `--model-config` should be the path to one of the model configuration files located under `config` directory, depending on which neural network architecture is going to be set up.

After this has been done, `mlsubmit` can be executed for submission to Condor nodes, as follows:

```
cd vbfml/execute
./mlsubmit <path_to_training_directory> --jobname <job_name> <other_args>
``` 
The `mlsubmit` script **must** be pointed to the training directory, which was set up in the previous step. This way, the executable will pack the `vbfml` repository, together with the contents of this training directory, and send it to HTCondor GPU nodes for processing. The `--jobname` argument is used to identify a unique tag for this submission job. 

`mlsubmit` also accepts a `--dry` argument, which is used for dry run cases, where the job submission files will be created but the actual submission is not done. For more details on possible command line arguments, the user can take a look at the output of `./mlsubmit --help`.
