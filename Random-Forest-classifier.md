# <span style="color:blue"></span>
<p align="center">
  <img src="https://github.com/smlacava/Athena/blob/master/docs/logo.png" width="300" title="hover text">
</p>

The **Random Forest classifier** is an ensamble classifier obtained by aggregating more decision tree classifiers.

Before starting the classification process, it may be useful to introduce the Decision Tree and the Random Forest concepts (if you already know them, you can jump directly to the procedure paragraph).

<br><br><br><br>

## Decision Tree classifier


<br><br><br><br>

## Random Forest classifier

 <a href="https://link.springer.com/article/10.1023/A:1010933404324" onclick="window.open('https://web.archive.org/web/20160417030218/http://ect.bell-labs.com/who/tkh/publications/papers/odt.pdf');
return true;">Random Forests</a>
<a href="https://link.springer.com/article/10.1023/A:1010933404324" onclick="            window.open('https://web.archive.org/web/20160417030218/http://ect.bell-labs.com/who/tkh/publications/papers/odt.pdf','','width=700,height=500'); "
               >Random Forest</a>`
</ul> are a combination of tree predictors such that each tree depends on the values of a random vector sampled independently and with the same distribution for all trees in the forest. The generalization error for forests converges a.s. to a limit as the number of trees in the forest becomes large. The generalization error of a forest of tree classifiers depends on the strength of the individual trees in the forest and the correlation between them. 

<p align="center">
  <img src="https://github.com/smlacava/Athena/blob/master/docs/classification/classifiers.png" width="1000" title="hover text">
</p>

Currently, you can select:
 - The [Random Forest classifier](https://github.com/smlacava/Athena/wiki/Random-Forest-classifier), an ensamble classifier obtained by aggregating more decision tree classifiers (here, you can also use a decision tree classifier)
 - The [Neural Network classifier](https://github.com/smlacava/Athena/wiki/Neural-Network-classifier), a classifier composed of a multilayer artificial neural network, resulting by a set of preceptrons.

Finally, you can try them by changing their parameters, or you can return to the [analysis](https://github.com/smlacava/Athena/wiki/Random-Forest-classifier) list.
