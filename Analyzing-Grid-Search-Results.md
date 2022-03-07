## Comparing Training Results

Training results from the grid search can be analyzed using the `compare_trainings.py` script under the `scripts` directory. This script takes one command line argument: Path to the grid-search directory where all models (together with their `history.pkl` files) are located. The script will produce and save plots, comparing the saved training metrics across different models. These metrics are typically the loss and accuracy (separate for training and validation).

The script can be run as follows:

```
./compare_trainings.py <path_to_gridsearch_dir>
```

The plots will be saved in the grid search directory, on a separate sub-directory called `plots`.

