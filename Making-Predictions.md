# Making Predictions

Using the `make_predictions.py` script under `scripts`, it is possible to make predictions on a set of specified ROOT files, using a pre-trained model. This script will load the pre-trained model, make predictions and plot several high-level quantities such as `mjj`, `detajj` and jet properties.

## Workflow

Once a model is trained, `make_predictions.py` script could be used by giving it two arguments (order is important!):
- A glob specifying a list of input ROOT files, if there is a wildcard, provide it within quotes.
- Path to the directory where the model has been saved.

The script can be executed as follows:
```
cd vbfml/scripts
./make_predictions.py predict "my_input_files*.root" <path_to_model>
```

The script will save several histograms under the `plots/predictions` directory on the specified model directory.
