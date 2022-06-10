Using the `stack_plot.py` script, a stack plot of different processes can be produced using the input ROOT files. The stack plot can be created in two ways:

- Applying the analysis weights only (i.e. `total_weight * xs / sumw`), this is what is being used in analysis.
- Applying the normalization together with the analysis weights, this additional normalization is done before feeding data into the neural network to balance the classes.

## Fill Histograms

First step is to fill the histograms. This can be done with the `fill` command. The script should be pointed to the input directory where the ROOT files are located, and `-n`, or `--normalize` flag should be given to the `fill` command to make the additional normalization. It works as follows:

```
# No additional normalization
./stack_plot.py fill /path/to/input/dir

# Do the additional normalization so that datasets are balanced
./stack_plot.py fill /path/to/input/dir -n
```
This will create a `histograms.pkl` cache object containing the histograms, under the output directory (which is named based on the input directory). If `-n` is specified, the cache file will be saved into a sub-directory called `normalized`.

## Plot Histograms

Once the histograms are filled and saved, the user can produce stack plots. For this, just point the script to the `histograms.pkl` cache file and call the `plot` command:

```
./stack_plot.py plot /path/to/output/histograms.pkl
```

This will save the plots as PDF files in `/path/to/output`.

  