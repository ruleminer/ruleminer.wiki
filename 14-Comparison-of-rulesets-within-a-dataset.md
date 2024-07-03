## Comparison of rulesets within a dataset

The application allows the generation of multiple rulesets based on different answers in the survey or with different algorithm parameters set. It is also possible to create rulesets manually or import rulesets from other systems. Therefore, a single dataset can be associated with several rulesets. To facilitate easy comparison of rulesets and selecting the set with the best parameters, the "Compare" option was added. By right-clicking on the "Rulesets" element in the tree, the option "Compare" will appear.

![Compare option.](https://github.com/ruleminer/ruleminer/assets/18016634/90bddfae-f24d-48b5-98c0-920842f4fcad)

After selecting this option, a new tab will open:

![Compare rulesets window.](https://github.com/ruleminer/ruleminer/assets/18016634/b348288b-76e1-4c96-9afa-6c2e70583a96)

In the first section of the tab, you can compare the characteristics of rulesets related to knowledge discovery. You can analyze information about, among other things, the number of rules and their average precision.  

In the second section, the predictive capabilities of the rulesets can be compared. The first table displays the indicator values based on the prediction made on the training set (the dataset to which the rulesets for which the comparison is made are attached). In the second, the indicators for the prediction made on the test set. The test set can be selected from a drop-down list of datasets that match the training set (i.e., those with the same attributes). You can also select which rulesets you want to compare. This can be useful when there are many sets - the more sets you select, the longer you will have to wait for the results. 
