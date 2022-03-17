Once a model is trained, an error analysis can be conducted to examine what types of errors the classifier is making. Specifically for H(inv) convolutional neural network classifiers, we can be interested in two things:

- How does the model predictions look like in terms of high-level variables (e.g. `mjj`)?
- What does the averaged out image per class look like in a certain phase space (e.g. `detajj > 4`)?

Asking these types of questions can lead to a better understanding of the model at hand, and these can be currently achieved with the `err_analysis` script, located under the `scripts` directory.

## Making Predictions

The first thing to do is to load the pre-trained model, make predictions on some data, and save all the information. The predictions will only be done on the **validation** set, so that the model is not evaluated on the data it has been trained on. This is achieved via the `predict` command, as follows:

```
./err_analysis predict /path/to/input.root /path/to/training/dir -t "jobTag"
```
Note that the `-t` or `--tag` argument must be given to the script to identify the job. This way, the output directory will be named as `predictions_<jobTag>`.


This command will save the predictions and other necessary variables (e.g. image pixels) into a sub-directory within `path/to/training/dir`. Note that currently only a single ROOT file is supported as input. `predict` command also has a `-n` or `--n-events` (defaulting to 10000) option, which specifies the maximum number of events that the script will read from the input ROOT file.

## Plotting the Predictions

After computing the predicted classes, the user can make histograms of high-level features (e.g. `mjj`) for two different predicted classes, and plot them on the same figure to try to find patterns. This is achieved via `plot` command, as follows:

```
./err_analysis plot /path/to/sub/dir/for/predictions
```

Note that the plotting script must be pointed to the sub-directory created by the `predict` command earlier.

## Plotting Averaged Images on a Specific Phase Space 

The user might also be interested in how an averaged out image looks like per predicted class, for a specific phase space. As an example, examining averaged out images for `QCD V` and `EWK V` classes for `detajj > 4` can give an idea on why some events with high rapidity separation between the two leading jets are classified as `QCD V`.

This can be achieved with the `average` command, as follows: 

```
./err_analysis average /path/to/sub/dir/for/predictions -q quantity_name -t threshold
```

This script will compute, and plot the average `QCD V` and `EWK V` image for events where `quantity_name > threshold`. Note that similar to the `plot` command, it must be pointed to the sub-directory created by the `predict` command earlier.

## Evaluating A Model

The `err_analysis` script can also be used to run the pre-trained model on a full training or validation (default) sequence, to see the resulting loss and accuracy. This can be done with the `evaluate` command as follows:

```
./err_analysis evaluate /path/to/model/dir -s validation
```
In this example, since `-s validation` is given to the script, model will be run on the validation set. 
