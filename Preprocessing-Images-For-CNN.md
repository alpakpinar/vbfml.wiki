
The goal of this part of the code is to preprocess/rotate all the (eta, phi) images of the input root files before training on a model. It consists of rotating the image to set the leading jet in the center right. It uses two transformations according to the cylindrical symmetry of the detector: 
- a phi-rotation to set the leading jet at phi = 0 on the vertical center
- an eta-inversion to set the leading jet at eta > 0 on the right side (if it wasn't already)

The hope is to increase performance of the CNN through this process. 

## Preprocess 

The function `rotate` applies the transformation described above to a simple root file. Taking as input via `-i` the root file, the code duplicates all the data and adds an extra branch `JetImage_pixels_preprocessed` with the new images. The new root file is saved in a new directory renamed with the extension "_preprocessed". The command is: 

```
./preprocess_image.py rotate -i /path/to/root/file/
```

To preprocess all the root files from a directory, `rotate-all` can be applied to call `rotate` iteratively over the directory. (The code runs for about 45 min to preprocess ~1 million images)

```
# Will loop over each ROOT file in the given directory to compute and save rotated images
./preprocess_image.py rotate-all -i /path/to/dir/with/root/files/
```

### Use of Preprocessed Images For Training 

In order to use the new preprocessed images for the CNN, adjust the `features` field in `config/convolutional_model.yml` file to `JetImage_pixels_preprocessed`. Then, for training and analyzing, just point to the good directory with preprocessed root files. 

Every model has a `feature.pkl` file quoting if normal or preprocessed images were used. All other functions are looking at this file to know what kind of images to read (so no need to clarify anything in the `config/convolutional_model.yml` later on).

## Plot Images

To see the result for a given kind of event, the function `plot-rotation` allow to plot images before and after preprocessing. The function is called by pointing with `-i` to a newly preprocessed root file:

```
./preprocess_image.py plot-rotation -i /path/to/preprocessed/root/file/ 
```

The code will produce 5 pairs (w/o preprocessing) of images picked randomly among the root files. 

A few options:
- `--num-events (int)` lets the user to choose the number of pairs plotted.
- `--ievent (int)` lets user to specify a single event index to plot (in this case, number of events becomes 1).
- `-n (str)` or `--name-save (str)` changes the name of the directory where the images will be saved.

### Plot Images From All Datasets

The function `plot-rotation-all` use iteratively `plot-rotation` over all root files from a directory, to directly produce 5 random pairs of images from all datasets.

```
./preprocess_image.py plot-rotation-all -i /path/to/the/directory/with/preprocessed/root/file/
```


## Check Preprocessing 

Several small checks can be done to ensure the accuracy of the preprocessing. The function `check-met` compute the Missing Transverse Energy (MET) of an event from both normal and preprocessed images in order to check that MET is conserved during the rotation. The new images can be checked one by one through this process and this allows to spot any bug in the rotation. 

```
./preprocess_image.py check-met -i /path/to/processed/root/file/ 
```

Please note that the ROOT file specified with `-i` **must** be an output of the `rotate` command, so that it contains both the regular pixels and the rotated pixels. An error message will be raised with any mismatching and all MET values will be saved in a pkl file. 

The process can be quite long, especially on big root files (~an hour per 100000 images). Therefore 2 options can be used to split the job:
- `--start (int)` say where to start reading in the root file (default = 0)
- `--stop (int)` say where to end reading in the root file (default = last image)

### Plotting The MET Distribution

`plot-met` reads a directory with pkl files produced from `check-met` to plot the MET distribution for normal and preprocessed images. The differences of the two is also plotted as an histogram. 

```
./preprocess_image.py plot-met -i /path/to/dir/with/met/pkl/files/
```

