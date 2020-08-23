# <span style="color:blue"></span>
<p align="center">
  <img src="https://github.com/smlacava/Athena/blob/master/docs/logo.png" width="300" title="hover text">
</p>



In the **Network Measures** section, it is possible to compute some network metrics on the previously extracted connectivity measures.

Currently, you can compute:

 - **Betweenness Centrality**
 
 - **Closeness Centrality**

 - **Clustering Coefficient**

 - **Eigenvector Centrality**

 - **Katz Centrality**

 - **Strength**

 - **Subgraph Centrality**

In particular, it is possible to select the connectivity measure, the frequency band to analyze and the network measure to extract: Athena will automatically extract the connectivity matrix (averaged between the epochs) from each subject, in order to use it as the adjacency matrix on which execute the computations.

At the end of the computation, the resulting vector (locations x 1) related to each subject will be saved in a subfolder of the chosen connectivity measure, named _Networks_, and in particular inside a subdirectory which will have the name of the analyzed network measure.

Each resulting file will be a _.mat_ file which contains a single variable named _data_, representing the metrics vector, while the files will be named as the name of the frequency band (for example, _4-13Hz_) followed by the subject name.

Following, you can find a brief introduction on the adjacency matrix and the network measures, but if you already feel comfortable with them, you can go further and extract some network measure on your connectivity data, or go back to the [analysis list](https://github.com/smlacava/Athena/wiki/Analysis).