Once a model is trained, an error analysis can be conducted to examine what types of errors the classifier is making. Specifically for H(inv) convolutional neural network classifiers, we can be interested in two things:

- How does the model predictions look like in terms of high-level variables (e.g. `mjj`)?
- What does the averaged out image per class look like in a certain phase space (e.g. `detajj > 4`)?

Asking these types of questions can lead to a better understanding of the model at hand, and these can be currently achieved with the `err_analysis` script, located under the `scripts` directory.

## Making Predictions

The first thing to do is to load the pre-trained model, make predictions on some data, and save all the information. The predictions will only be done on the **validation** set, so that the model is not evaluated on the data it has been trained on. This is achieved via the `predict` command, as follows:

```
./err_analysis predict -i /path/to/input.root -m /path/to/training/dir --tag "jobTag"
```
Note that the `-t` or `--tag` argument must be given to the script to identify the job. This way, the output directory will be named as `predictions_<jobTag>`.


This command will save the predictions and other high-level features (e.g. mjj) within a cache in a sub-directory within `path/to/training/dir`. This cache can be later loaded into the program for the `plot` command. 

Note that in order to save image pixels as a separate cache, the user needs to specify `--save-images` flag when running the `predict` command. If the user is planning to use `average` command later in the pipeline, the images are needed and this flag should be specified. 

### Support For Multiple Files
In the `v0.3.x` releases, `predict` command can be run on either a single ROOT file, or multiple ROOT files at once. Running on multiple ROOT files is possible via specifying a wildcard pattern to `-i` command line option, for example:

```
./err_analysis predict -i '/path/to/inputs/*pattern*.root' ...
``` 

The command will process any file that matches this input pattern.

**Note:** Please note that if you are using wildcards, make sure to specify `-i` option within single quotes, as can be seen in the example above.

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

## Comparing Loss/Accuracy For Different Models

The function `compare-hist` allows to plot simultaneously multiple training loss, accuracy loss and validation in order to compare performance between models. You can call as many models as wanted by the use of `-i` option with multiple directories. The function will compare the last epochs of different trainings. A general command line looks like this for 3 different models: 

``` 
./err_analysis compare-hist -i /path/to/model1 -i /path/to/model2 -i /path/to/model3 -n 5 --save-name "3models"
```

`-i` should give the path to the model directory were the `history.pkl` file is. 

`-i` can also point to a directory with several models and by the use of the flag `--is-parent`, the function will compare the full directory.

`-n` or `--number-epochs` tells how many epochs you want to plot starting from the end. In the example above, the plot contains the five last epochs of the 3 models. The default value is 10 epochs.

The plots will be save next to the first model called under the name "comparison_{save_name}" ("comparison_3models" in our example). `-s` or `--save-name` is optional.

## Plotting ROC Curve 

The code allows to plot ROC curve (and computes area under curve, AUC) of a model out of the selected events from `predict` function. You can plot several ROC curves in the same graph in order to compare them. For that purpose, 2 functions are implemented: `roc` to compute the ROC data for one model and `plot-roc` to plot this data for one or several models.

The usage is the following: You compute the data for every single model with the command below. The data will be save under `roc.pkl` in the prediction directory.

```
./err_analysis roc -i path/to/prediction/dir/of/model
```

Then you call the second function and point at every model's `roc.pkl` with `-i`.

```
./err_analysis plot-roc -i path/to/prediction/dir/of/model1 -i path/to/prediction/dir/of/model2 -i path/to/prediction/dir/of/model3 --save-name "3models"
```

### Comparison With A Simple Cut

In order to appreciate the performance of the model, the code allows to plot 2 additional ROC curves on top of the model associated to simple cuts on `mjj` and `detajj`. When using `plot-roc` function, add the option `--simple-cut` to display the 2 curves. The distribution of `mjj` and `detajj` according to their true label will also be saved.

## Score Correlation With Feature Variables

To have a sight of what the model is learning, the function `plot-correl` displays the scatter correlation plot of the score with several features variables of interest. A summary table of the Pearson correlation between scores and these features is also computed. The command line needs to point with `-i` to the `predict_cache.pkl` from `predict` function: 

```
./err_analysis plot-correl -i /path/to/predictions/dir/of/model
```

## Plotting distribution after a cut 

`cut-and-plot` allows to plot the distributions of the result of a prediction along a given variable, after that a cut was applied along another variable. For instance, it is possible to look at the score distribution with a cut of 700GeV on `mjj`. The plot displays 3 different density distributions : vbfh signal, EWK bkg and QCD bkg.

```
./err_analysis cut-and-plot -i /path/to/predictions/dir/of/model -c "cut-variable" -t cut-value -p "plot-variable"
```

`-i` point to the `predict_cache.pkl` from `predict` function.

`-c` or `--cut-variable` give a string with the name of variable to cut on. `-t` or `--threshold` is the value of the cut as an float. ('mjj' and cut at 0 by default)

`-p` or `--plot-variable` is a string for the name of the variable on which the distribution will be plotted. ('score' by default )

By default, the 3 distribution will be shown, but you can specify channels you want with `-d` or `--datasets` plus the name of the channel with this syntax : 'qcd_v', 'ewk_v', 'vbf_h'

Here is an example for the use of this function

```
./err_analysis cut-and-plot -i /path/to/predictions/dir/of/model -c "mjj" -t 700  -p "score" -d "vhf_h" -d "ewk_v" -s "test_ewk_vbfh_only"
```

The EWK bkg and VBFH signal score distribution are plotted with only events passing the cut `mjj > 700 GeV`. The plot will be save as `score_density_cut_mjj_700_test_ewk_vbfh_only.pdf`.
