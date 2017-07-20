# Python Programming for Data Scientists & Engineers Lab #06
## Lab #06-1 Linear Regression in Tensorflow + Training & Testing Cost

> ### DATASET : [Forest File from UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/Forest+Fires)

<hr>

> ### I split the datasets into 85% training and 15% testing and ran the linear regression, optimization using tensorflow in python.
> ### There is still a lot of noise in the data so the Absolute Mean Square Difference between training and testing is still high. Some ways to improve is to retrain the data and adjust based on the testing result so the accuracy can be improved. From training and testing plot, we can see that the data is improving (Error is less than the raw data) but still not good enough. There is definitely more training to be done!

<hr>

> ### * Training Cost
![](https://github.com/datarocksAmy/BigDataSpring2017/blob/master/BigData-Lab%20Assignment%20%2307/Documentation/Training%20Cost.png)<br><br>

<hr>

> ### * Training Result
![](https://github.com/datarocksAmy/BigDataSpring2017/blob/master/BigData-Lab%20Assignment%20%2307/Documentation/Training%20Result.png)<br><br>

<hr>

> ### * Testing Result
![](https://github.com/datarocksAmy/BigDataSpring2017/blob/master/BigData-Lab%20Assignment%20%2307/Documentation/Testing%20Result.png)<br><br>

<hr>

> ### * TensorFlow Final Result
![](https://github.com/datarocksAmy/BigDataSpring2017/blob/master/BigData-Lab%20Assignment%20%2307/Documentation/TensorFlow%20Result.png)<br><br>
<hr>

## Lab #06-1-2 K-Mean Clustering
### DATASET : [tshirt-H.csv](https://archive.ics.uci.edu/ml/datasets/Forest+Fires)http://www.kosbie.net/cmu/fall-10/15-110/handouts/notes-clustering/notes-clustering.html)

![](https://github.com/datarocksAmy/APL_Python/blob/master/Lab%20Assignment/Lab06/Results/KM_Tshirt_Size.png)<br><br>
> ### A small dataset ( 23 people ) with their names, heights and weights is used in this case. For siplicity on clustering a fairly small dataset, one iteration of K-mean Clustering was simutated throughout the process into 4 Clusters. The labeling will be assigned back to the data so each person will know what size of the T-shirt they're having! And for the company, they'll be able to determine the quantity and size range based on customers' weights and heights.

<hr>

## Lab #06-2 Spectral + Hierarchical Clustering
### Spectral Clustering a.k.a. Graphic Clustering
![](http://hdbscan.readthedocs.io/en/latest/_images/comparing_clustering_algorithms_21_0.png)
_source: http://hdbscan.readthedocs.io/en/latest/comparing_clustering_algorithms.html_

> ### For spatial data, a graph formed by distances of points will be induced.The Spectral Clustering will then look at eigenvectors of the Laplacian of the graph to attempt to find a good (low dimensional) embedding of the graph into Euclidean space. 
> ### This technique is to find a transfornation of the graph to present manifold thathe the data is assumed to land on.
> ### * Weaknesses : Partitioning is still polluting data with noise.
> ### * Intuitive Parameters : Clustering number must be specifyour or hopefully find a 'suitabele' one through a range of parameters.
> ### * Stability : A little bit more stable than K-mean due to the transformation but still suffer from some issues.
> ### * Performance : A slower algorithm since spatial data don't have a sparse grpah ( unless we prep it by ourselves).


<br>

> ### [Spectral Clustering Example](http://scikit-learn.org/stable/auto_examples/cluster/plot_segmentation_toy.html)

<hr>

### Hierarchical Clustering a.k.a. HCA
![](http://www.centerspace.net/blog/wp-content/uploads/2009/12/hierarchical21.png)<br>
_source: https://www.centerspace.net/clustering-analysis-part-iii-hierarchical-cluster-analysis_


> ### Build nested clusters by splitting or merging them successively. This algorithm is usually represented as a tree or dendrogram.
> ### * Two types : 
> ###  --- 1. Agglomerative - A "bottom up" approach, each observation starts in its own cluster and pairs of clusters are merged as one moves up the hierarchy.
> ### --- 2. Divisive - A "top down" approach, all observations start in one cluster and splits are performed recursively as one moves down the hierarchy.
> ### * Performance : Too slow for large datasets.

<br>

> ### [Hierarchical Clustering Example](http://scikit-learn.org/stable/auto_examples/cluster/plot_ward_structured_vs_unstructured.html#sphx-glr-auto-examples-cluster-plot-ward-structured-vs-unstructured-py)