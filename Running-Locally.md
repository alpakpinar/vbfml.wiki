# Running Locally

The `vbfml` training workflow consists of two steps, and can be ran either locally or on HTCondor GPU nodes (via `mlsubmit` command). 

## Workflow

The two steps to set up and train a model is as follows:
- Set up the training area: The training/validation sequences and the model.
- Run the training on the previously created training area.

### Setting up the Training Area

Using the model configurations under `config`, use the `setup` command to create the training area. This can be achieved as follows:

```
cd vbfml/scripts
./train.py --tag <jobTag> setup --model-config <my_model_config.yml>
```
The configuration file, which specifies the model architecture and training parameters (e.g. batch size), is passed via the `--model-config` command line parameter.

### Running the Training

Use the `train` command to run training on a training area that is previously set up. This can be achieved as follows:

```
cd vbfml/scripts
./train.py --tag <jobTag> train
```

Note that the `--tag` parameter will point the script to the training area created earlier. `train` command also accepts some arguments related to the specifics of the training, such as the number of batches in an epoch. See `train.py train --help` for further help.  
