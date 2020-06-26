# Python Programming - Machine Learning Clustering
## Objective
In this ICP we have discussed about Clustering of Unsupervised Learning Algorithm in Machine Learning. Performed some of the tasks remove any values in the data set and replace them with mean value, use the elbow method to find good number of clusters with K-Means Algorithm. Calculating the silhouette score 
for the clustering. Try feature scaling to improve silhouette score. Applying PCA on data set. Apply K-Means Algorithm on the PCA result and report the observation if the score improved or not. Also we can try different variation like PCA + KMEANS, SCALING + PCA + KMEANS. Visualize the clustering of different variations.
## In this ICP we have discussed about
* Clustering
* K-Means Clustering
* K-Means Evaluation
* Dimensionality Reduction
* Principal Component Analysis(PCA)
* Feature Scaling
* Silhouette Score
* Elbow Plot
## Tasks performed in this ICP
**1. Apply K means clustering in this data set provided: https://umkc.box.com/s/a9lzu9qoqfkbhjwk5nz9m6dyybhl1wqy**
* Remove any null values by the mean.
* Use the elbow method to find a good number of clusters with the KMeans algorithm
### Code:
![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/ICP%206/Documents/Question_1.PNG)
### Output:
![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/ICP%206/Documents/output_1.PNG)

**CREDIT_LIMIT and MINIMUM_PAYMENTS has null values and they have been removed**

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/ICP%206/Documents/output_2.PNG)

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/ICP%206/Documents/Figure_1.png)

### From the above plot, at k=3 seem like data slowly not changed hence choose k=3

**2. Calculate the silhouette score for the above clustering**
### Code:
![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/ICP%206/Documents/Question_2.PNG)
### Output:
![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/ICP%206/Documents/output_3.PNG)

**3. Try feature scaling to see if it will improve the Silhouette score**
### Code:
![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/ICP%206/Documents/Question_3.PNG)
### Output:
![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/ICP%206/Documents/output_3.PNG)

**4. Apply PCA on the same dataset**
### Code:
![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/ICP%206/Documents/Question_4.PNG)

**Bonus points**

**1. Apply kmeans algorithm on the PCA result and report your observation if the score improved or not?**
* You can try different variation like PCA+KMEANS , SCALING+PCA+KMEANS

**2.Visualize the clustering of first bonus question**

### Code:
![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/ICP%206/Documents/Bonus%20Questions.PNG)
### Output:
![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/ICP%206/Documents/output_4.PNG)
![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/ICP%206/Documents/Figure_2.png)
![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/ICP%206/Documents/Figure_3.png)

[YouTube Video Link](https://youtu.be/5lQ6sWvq8cY)