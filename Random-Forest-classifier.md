# <span style="color:blue"></span>
<p align="center">
  <img src="https://github.com/smlacava/Athena/blob/master/docs/logo.png" width="300" title="hover text">
</p>

The **Random Forest classifier** is an ensamble classifier obtained by aggregating more decision tree classifiers.

Before starting the classification process, it may be useful to introduce the Decision Tree and the Random Forest concepts (if you already know them, you can jump directly to the procedure paragraph).

<br><br><br><br>

## Decision Tree classifier

A [Decision Tree classifier](https://www.jstor.org/stable/2530946?origin=crossref&seq=1) is a Supervised Machine Learning where the data is continuously split according to a certain parameter, and consists of a set of **nodes**, which corresponds to the tests for the value of a certain feature and where a split of the data is computed dependently by the result of the test, and the **branches** which connect a node to another node.

The final nodes (the nodes not connected to following nodes) are called **leaf nodes** and predict the outcome of the classification, assigning the class label to any tested sample.

The first node, which represent the first test, is called **root** node.

<br>

However, before the classification step, the Decision Tree classifier have to be built.

A training set is used in order to fit a Decision Tree classifier, and the algorithm simply consist in identify the better split value on the better feature to split (the one which is able to better discriminate between the classes), splitting the data based on the result of the test and repeat it for each nodes until samples belonging to only one class are present on a node, or until this path is **pruned** (in this case will be used the majority rule on the node) in order to prevent overfitting or in case of reaching a maximum depth value.

<br>

Now, the classification step only consists in applying these tests on each test sample, which will reach a leaf node and it will be so classified.

<br><br><br><br>

## Random Forest classifier

 <a href="https://link.springer.com/article/10.1023/A:1010933404324" onclick="window.open('https://web.archive.org/web/20160417030218/http://ect.bell-labs.com/who/tkh/publications/papers/odt.pdf');
return true;">Random Forests</a> are a combination of tree predictors such that each tree depends on the values of a random vector sampled independently and with the same distribution for all trees in the forest. 

These decision trees are fitted with different sets, which can mean different samples (however belonging to the same overall training set) or different features.

In the classification step, each tree will classify any test sample, and the final class chosen by the Random Forest classifier can be decided in different ways.

_Athena_ simply uses the majority rule to assign the final class label, which consists in assigning the most frequently predicted label.


This classifier tends to reduce the probability of overfitting respect to the Decision Tree classifier, and generally provides better performance.

<p align="center">
  <img src="https://github.com/smlacava/Athena/blob/master/docs/classification/classifiers.png" width="1000" title="hover text">
</p>

Currently, you can select:
 - The [Random Forest classifier](https://github.com/smlacava/Athena/wiki/Random-Forest-classifier), an ensamble classifier obtained by aggregating more decision tree classifiers (here, you can also use a decision tree classifier)
 - The [Neural Network classifier](https://github.com/smlacava/Athena/wiki/Neural-Network-classifier), a classifier composed of a multilayer artificial neural network, resulting by a set of preceptrons.

Finally, you can try them by changing their parameters, or you can return to the [analysis](https://github.com/smlacava/Athena/wiki/Random-Forest-classifier) list.
