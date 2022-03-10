Using the `analyze_training.py` script under `scripts` directory, it is possible to analyze the training output from a single training run. 

## Workflow
This analysis is achieved in two steps:
- Call the `analyze` command to compute the metrics of interest (e.g. score histograms) and save them into a cache file
- Call the `plot` command to read the cache, and plot the contents

The first step can be achieved by calling the script as follows:

```
cd scripts/
# Just point the script to the directory where the training results have been saved
./analyze_training.py analyze /path/to/training/dir
```

Once this is achieved, call the `plot` command to read the cache and plot results:

```
./analyze_training.py plot /path/to/training/dir
``` 

And voila, you are done! The `plot` command will save the plots in PDF format under a sub-directory called `plots`. The full path for the plots will be: `/path/to/training/dir/plots`.
