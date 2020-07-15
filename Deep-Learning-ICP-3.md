# Deep Learning: Word Embedding

## Objective

In this ICP, we have discussed about word embedding, why do we need word embedding in NLP(Natural Language Processing), Idea behind word embedding and how can we best numerically represent textual input ? Performed some of the tasks like finding out mistakes in the code provided and to run the code successfully, adding an embedded layer and to check any improvement, Applying the same code on the newsgroup data set and evaluate the performance of the model.

## In this ICP we have discussed about
* Word Embedding
* Bags-of-words Model
* One_Hot Encoding
* Count Based Model
* TFIDF Based Model
* Idea Behind Word Embedding
* Types of Word Embeddings: Frequency based Embedding and Prediction based Embedding
* How to overcome Overfitting in Machine Learning
* Use case Description about Sentiment Classification in IMDB data set

## Tasks performed in this ICP

**1. In the code provided, there are three mistake which stop the code to get run successfully; find those mistakes and explain why they need to be corrected to be able to get the code run.**

### Code:

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%203/Documentation/task%201/task1_code_1.PNG)

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%203/Documentation/task%201/task1_code_2.PNG)

### Output:

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%203/Documentation/task%201/task1_output.PNG)

Loss: 1.075

Accuracy: 0.506

**2. Add embedding layer to the model, did you experience any improvement?**

### Code:

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%203/Documentation/task%202/task2_code_1.PNG)

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%203/Documentation/task%202/task2_code_2.PNG)

### Output:

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%203/Documentation/task%202/task2_output.PNG)

Loss After Adding Embedded Layer: 0.839

Accuracy After Adding Embedded Layer: 0.515

Loss has been decreased and Accuracy has slightly increased after an embedding layer to the model.

**3. Apply the code on 20_newsgroup data set we worked in the previous classes.**

`from sklearn.datasets import fetch_20newsgroups`

`newsgroups_train = fetch_20newsgroups(subset='train', shuffle=True, categories=categories,)`

**Bonus Question:**

**1. Plot the loss and accuracy using history object**

### Code:

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%203/Documentation/task%203/task3_code_1.PNG)

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%203/Documentation/task%203/task3_code_2.PNG)

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%203/Documentation/task%203/task3_code_3.PNG)

### Output:

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%203/Documentation/task%203/task3_output_1.PNG)

Loss: 0.581

Accuracy: 0.833

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%203/Documentation/task%203/task3_output_2.PNG)

Model Accuracy:

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%203/Documentation/task%203/Model%20Accuracy.png)

Model Loss:

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%203/Documentation/task%203/Model%20Loss.png)


[YouTube Video Link](https://youtu.be/kwx54tOQRxE)