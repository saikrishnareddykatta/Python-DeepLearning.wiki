# Python Programming - Machine Learning Classification Algorithms
## Objective
In this ICP we have discussed about Classification Algorithms of Supervised Learning in Machine Learning. Performed some of the tasks to find correlation between target column and a featured column, finding which classification algorithm is providing the better accuracy on a given data set, apart from that evaluation of model on testing part using score and providing the classification report.

## In this ICP we have discussed about
* What is Machine Learning ?
* Machine Learning Uses
* Types of Algorithms in Machine Learning
* Terminology used in Machine Learning
* Techniques in Machine Learning - Classification, Clustering, Regression
* Types of Classification Algorithm - K-NN (K-Nearest Neighbors), Naive Bayes Classifier, SVM (Support Vector Machines)
* Evaluating a Model
* Use Case description about Titanic Survivor 
## Tasks performed in this ICP
**1. find the correlation between ‘survived’ (target column) and ‘sex’ column for the Titanic use case in class. Do you think we should keep this feature?**
### Code:
![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/ICP%204/Documents/knn_and_correlation.PNG)
### Output:
![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/ICP%204/Documents/knn_and_correlation_output.PNG)
### Visualisation:
![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/ICP%204/Documents/knn_and_correaltion_visualisation.png)

**Yes, we should keep this feature due to the strong correlation with between the two columns.**

**2. Use dataset available in https://umkc.box.com/s/ea6wn1cidukan67t02j60nmp1ljln3kd**
* Implement Naïve Bayes method using scikit-learn library
* Use train_test_split to create training and testing part
* Evaluate the model on testing part using score and classification Report
### Code:
![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/ICP%204/Documents/naive_bayes_classification_and_accuracy.PNG)
### Output:
![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/ICP%204/Documents/naive_bayes_classification_and_accuracy_output.PNG)

**3. Implement linear SVM method using scikit library**
* Use the same dataset above
* Use train_test_split to create training and testing part
* Evaluate the model on testing part using score and Classification Report

**Which algorithm you got better accuracy? Can you justify why?**

### Code:
![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/ICP%204/Documents/svm_classification_and_accuracy.PNG)
### Output:
![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/ICP%204/Documents/svm_classification_and_accuracy_output.PNG)

### For the given data set https://umkc.box.com/s/ea6wn1cidukan67t02j60nmp1ljln3kd Naive Bayes algorithm has an accuracy of 46.15 where as SVM Method has an accuracy of 40.0, So Naive Bayes algorithm has better accuracy when compared to SVM method for the given data set.

[Link for the Youtube video](https://www.youtube.com/watch?v=Wl4kYLDhTZU&t=4s)