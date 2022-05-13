The function `compare-hist` allow to plot simultaneously multiple training loss, accuracy loss and validation in order to compare performance between models. You can call as many model as wanted by the use of multiple `-i`. The function will compare the last epochs of the training. A general command line looks like this for 3 different models: 

``` 
./err_analysis compare-hist -i /path/to/model1 -i /path/to/model2 -i /path/to/model3 -n 5 --save-name "3models"
```

`-i` should give the path to the model were the `history.pkl` file is. 
`-n` or `--number-epochs` tells how many epochs you want to plot starting from the end. In the example above, the plot contains the five last epochs of the 3 models. The default value is 10 epochs
The plots will be save next to the first model called under the name "comparison_{save_name}" ("comparison_3models" in our example). `-s`or `--save-names` is optional.