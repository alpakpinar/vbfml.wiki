## Grid search on HTCondor

Using the `vbfml` source code, parallelized grid search can be executed using multiple job submissions to HTCondor GPU nodes. This can be done by using the `gridsearch search` command.

### Specifying The Parameter Grid

To specify the set of parameters the user wants to perform grid search on, a `param_grid.yml` should be prepared, where the set of parameters will be listed under a branch called `param_grid`. This file is typically located at `config/gridsearch` directory, and can be directly modified there. If the user wants to use a different `.yml` file with a different path, this new path can be specified to the `search` script via the `-p` option as follows:

```
./gridsearch ... search ... -p /path/to/param_grid.yml
```

### Execution

`gridsearch search` command will do two things in sequence:
- For each combination of parameters in the parameter grid, it will set up and save a model in the working area, together with the training and validation sequences.
- Then, it will submit training jobs using HTCondor for each model created, and once the training is finished, it will receive back the trained model directory as output.

This command can be executed as following:

```
cd scripts/
./gridsearch --tag <job_tag> search 
```

The `<job_tag>` parameter will be used to identify a unique identifier for the job, and the working area will be named as `gridsearch_{job_tag}`. Every model and the training results will be saved under that directory.

`gridsearch` script takes a number of additional arguments. Some important arguments are:

- `-i` : Path to the input directory containing the ROOT files.
- `-n` : Number of epochs for the training, defaults to 20.
- `--dryrun`: If this flag is specified, all job files will be created but no submission will be done.
- `--test`: If this flag is specified, only `5` jobs will be prepared and submitted for testing.

An example command would be:

```
# Prepare all job files, but do not submit!
./gridsearch -i /path/to/dir/with/root/files --tag <job_tag> search --dryrun
```

For more arguments, user should consult:

```
./gridsearch --help
./gridsearch search --help
``` 

## Training a model on HTCondor

Using the `mlsubmit` Python3 executable, a model (as specified in the model configuration `yml` file) can be set up in a specified training area, and a job can be submitted to HTCondor nodes for running training. Please note that this is **only supported on LXPlus machines** for the time being. The workflow is described below.

### Workflow
To run the training on HTCondor nodes, first the model needs to be compiled and saved to a training area, together with the training and validation sequence objects. Then, the submission will be done to a HTCondor node for the training. `mlsubmit` command achieves both of these with a single call as follows:

```
cd execute/
./mlsubmit -i /path/to/dir/with/root/files -m /path/to/model/config --name "job_name"
```

`mlsubmit` must be pointed to the directory where the ROOT files are located, using the `-i` flag. The model configuration .yml file should be specified with the `-m` flag. The `--name` flag specifies the unique name for this job, which will be used to name the output directory.

`mlsubmit` accepts some additional optional arguments, including the following:

- `-n`: This is the number of epochs for training, defaults to 20.
- `--dryrun`: Dry run, creates the data and submission files, but won't actually submit to HTCondor.
- `--overwrite`: If a training directory with the same name exists, `mlsubmit` will raise a `RuntimeError` by default, refusing to overwrite the existing directory. If this flag is specified, it will instead overwrite the directory.
 
For more command line options, the user can consult the output of `./mlsubmit --help`.

Submission data will be saved under a sub-directory of `submission` directory. To see the status of the jobs, the user can execute `condor_q`.