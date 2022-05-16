# Preprocessing of the images

The goal of this part of the code is to preprocess/rotate all the (phi, eta) images of the input root files before training on a model. It consists of rotating the image to set the leading jet in the center right. It uses two transformations according to the cylindrical symmetry of the detector : 
- a phi-rotation to set the leading jet at phi = 0 on the vertical center
- an eta-inversion to set the leading jet at eta > 0 on the right side (if it wasn't already)

The hope is to increase performance of the CNN through this process. 

usage : config files ! 