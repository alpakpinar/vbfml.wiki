Configurations for different types of models can be specified externally using `.yml` files. These files specify several features about the model and the training itself. These include:

- Model architecture
- Training set size (as a percentage of full data)
- Batch size for training/validation

These files are typically placed under the `config` directory, and there are currently two `.yml` files ([link](https://github.com/alpakpinar/vbfml/tree/main/vbfml/config) to directory):
- `dense_model.yml` file specifies the configuration for fully-connected neural network models
- `convolutional_model.yml` file specifies the configuration for convolutional neural network models

It is recommended that for a custom training of one of these two models, the existing `.yml` files should be used, rather than creating new ones from scratch. These files can be then passed to training scripts to set up the training area, for example, as explained [here](https://github.com/alpakpinar/vbfml/wiki/Running-Locally#setting-up-the-training-area). 

## Configuration Parameters

The `.yml` files contain several mandatory parameters, and these **cannot** be renamed, or removed from the configuration. These parameters are listed below:

| Parameter | Explanation |
| --------- | ----------- |
| architecture | "dense" for fully-connected NNs, "conv" for convolutional NNs |
| batch_size   | Specifies the batch size, must be present under **both** "training_parameters" and "validation_parameters" |  
| batch_buffer_size | Specifies the batch buffer size, the number of batches loaded into the memory at once. Must be included in both "training_parameters" and "validation_parameters" |
| train_size | The % of full data to be used for training. Must be included under "training_parameters" |
| shuffle    | Whether to shuffle the data (recommended to be `true`). Must be included in both "training_parameters" and "validation_parameters" |
| weight_expression | The mathematical expression for event weight. Recommended value is `weight_total*xs/sumw` |
| features | List of features to use in training |
| arch_parameters | Architecture parameters to use for the model, such as the number of layers and nodes. The parameters here depend on the type of model and see the model functions [here](https://github.com/alpakpinar/vbfml/blob/main/vbfml/models.py) for parameter names. |

It is recommended to examine the `dense_model.yml` and `convolutional_model.yml` configuration files for more details.  