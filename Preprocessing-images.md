
The goal of this part of the code is to preprocess/rotate all the (phi, eta) images of the input root files before training on a model. It consists of rotating the image to set the leading jet in the center right. It uses two transformations according to the cylindrical symmetry of the detector : 
- a phi-rotation to set the leading jet at phi = 0 on the vertical center
- an eta-inversion to set the leading jet at eta > 0 on the right side (if it wasn't already)

The hope is to increase performance of the CNN through this process. 

## Preprocess 

The function `rotate` apply the transformation described above to a simple root file. Taking as input via `-i` the root file, the code duplicates all the data and add an extra branch `JetImage_pixels_preprocessed` with the new images. The new root file is saved in a new directory renamed with the extension "_preprocessed". The command is : 

```
./preprocess_image.py rotate -i /path/to/root/file/
```

To preprocess all the root files from a directory, `rotate-all` can be applied to call `rotate iteratively over the directory. (The code run for about 45 min to preprocess ~1 million images)

```
./preprocess_image.py rotate-all -i /path/to/dir/with/root/files/
```

### Use of preprocessed images for training 

In order to use the new preprocessed images for the CNN, adjust in `config/convolutional_model.yml` the `features` to `JetImage_pixels_preprocessed`. Then just point to the good directory with preprocessed root files when training, analyzing ... . 

Every model as a `feature.pkl` file quoting if normal or preprocessed images were used. All other function are looking at this file to know what kind of images to read (so no need to clarify anything in the `config/convolutional_model.yml` later on).

## Plot images

To see the result for a given kind of event, the function `plot-rotation` allow to plot images before and after preprocessing. The function is called by pointing with `-i` to the newly preprocessed root files :

```
./preprocess_image.py plot-rotation -i /path/to/preprocessed/root/file/ 
```

The code will produce 5 pairs (w/o preprocessing) of images picked randomly among the root files. 

A few option :
- `--num-events (int)` let choose the number of pairs plotted.
- `--ievent (int)` let specify which single image is plotted.
- `-n (str)` or `--name-save (str)` change the name of the directory where the images will be saved.

### plot images from all dataset

The function `plot-rotation-all` use iteratively `plot-rotation` over all root files from a directory, to directly produce 5 random pairs of images from all kind of events.

```
./preprocess_image.py plot-rotation-all -i /path/to/the/directory/with/preprocessed/root/file/
```


## Check preprocessing 

Several small check can be done to ensure the accuracy of the preprocessing. The function `check-met` compute the Missing Transverse Energy of an event from both normal and preprocessed images in order to check MET conservation. The new images are check one by one through this process and allows to spot any bug. 

```
./preprocess_image.py check-met -i /path/to/root/file/ 
```

An message error will raise if any mismatching and all MET will be saved in pkl file. 

The process can be quite long, especially on big root files (~an hour per 100'000 images). Therefore 2 options can be used to split the job :
- `--start (int)` say where to start reading in the root file (default = 0)
- `--stop (int)` say where to end reading in the root file (default = last image)

### MET distribution plot

`plot-met` reads a directory with pkl files produced from `check-met` to plot the MET distribution for normal and preprocessed images. The differences of the two is also plotted as an histogram. 

```
./preprocess_image.py plot-met -i /path/to/dir/with/met/pkl/files/
```

