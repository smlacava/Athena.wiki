# <span style="color:blue"></span>
<p align="center">
  <img src="https://github.com/smlacava/Athena/blob/master/docs/logo.png" width="300" title="hover text">
</p>

## The classification
The **classification** is the machine learning problem of identifying the **class** (category) to which a new observations belong, on basis of a set of observations whose class membership is known (**training set**).

Since the class of each observation of the training set is known, the classification is considered as a supervised learning technique.

The **classifier** is an algorithm that implements classification and, after a fit phase in which it is trained with the training set, is able to classify unknown data and assign them some category.

An observation is called **sample** (or **example**) and consist of a set of **features**, variariables which compose the **pattern** of this one, and has a label which identify the class to which it belongs to.

<br>

There are various methods which can be used in order to evaluate the performance of a classifier, as well as various parameters.

To have a look of these techniques and parameters, you can read the [Performance](https://github.com/smlacava/Athena/wiki/Performance) page of the wiki.


<br><br><br><br>

## The dataset

_Athena_ composes the dataset used for the classification with a combination of the measures extracted, and each sample correspond to a subject, while the classes correspond to the different groups of subjects.

Before selecting the classifier type, you have to insert the main data directory (if you did not have inserted it before in a previous step), and to select the wished measures and their spatial parameters: the toolbox will automatically use the previously extracted measures which corresponds to these choices, and will create the dataset composed by a table where the first column represents the class label of each sample, while the other columns represents a different feature.

So, in each row there will be the class label as first element, while the other elements represent the pattern when they are considered together:

| group | feature 1 | feature 2 | ... | feature _n_ |
|-------|-----------|-----------|-----|-----------|
|   1   | 0.101032 | 0.450403 | ... | 0.342202 |
|   0   | 0.213402 | 0.481221 | ... | 0.483222 |
|   0   | 0.983832 | 0.130399 | ... | 0.102393 |
|   ...   | ... | ... | ... | ... |
|   1   | 0.100193 | 0.091128 | ... | 0.109132 |

You can also choose if you want to consider all the values relative to all the selected measures, or only the ones resulted as significant in previous statistical analysis, because they generally show a better discriminant capability.

<p align="center">
  <img src="https://github.com/smlacava/Athena/blob/master/docs/classification/merging.png" width="1000" title="hover text">
</p>

Now, you can _RUN_ the creation of the dataset, and on this one you can perform a **PCA** (**Principal Component Analysis**) in order to reduce the number of features: _Athena_ will show you the resulting graph, and then you can select a percentage of the whole variability of the dataset, in order to select enough features to obtain it and create the final dataset with them.

<p align="center">
  <img src="https://github.com/smlacava/Athena/blob/master/docs/random_forest/pca.png" width="1000" title="hover text">
</p>

After this operation (or after you jumped it), you can press the _Classification >_ button in order to go on and select the wished classifier.

<br><br><br><br>

## The classifiers

After you click on the _Classification >_ button, _Athena_ will open another interface where you can select the wished classifier.

<p align="center">
  <img src="https://github.com/smlacava/Athena/blob/master/docs/classification/classifiers.png" width="1000" title="hover text">
</p>

Currently, you can select:
 - The [Random Forest classifier](https://github.com/smlacava/Athena/wiki/Random-Forest-classifier), an ensamble classifier obtained by aggregating more decision tree classifiers (here, you can also use a decision tree classifier)
 - The [Neural Network classifier](https://github.com/smlacava/Athena/wiki/Neural-Network-classifier), a classifier composed of a multilayer artificial neural network, resulting by a set of preceptrons.

Finally, you can try them by changing their parameters, or you can return to the [analysis](https://github.com/smlacava/Athena/wiki/Random-Forest-classifier) list.
