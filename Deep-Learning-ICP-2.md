# Deep Learning: Basics in Keras

## Objective
In this ICP, we have discussed about Neural Network, Backpropagation, Activation Function, Linear Regression, Cost/Loss Functions, Gradient Descent (Optimization Algorithm) and Learning Rate. Performed some of the tasks like plotting the loss and accuracy for both training data and validation data in a data set, plot one of the images in the test data and then do inferencing to check what is the prediction of the model on that single image in the test data, Adding more hidden layers and changing the activatation function to tanh or sigmoid, Run the same code without scaling the images and analyse the accuracy.

## In this ICP we have discussed about

* Neural Network
* Backpropagation
* Gradient Descent (Optimization Algorithm)
* Cost/Loss Functions
* Activation Function
* Linear Regression 
* Cost/Loss Functions
* Learning Rate

## Tasks performed in this ICP

**1 & 2. Using the history object in the source code, plot the loss and accuracy for both training data and validation data. Plot one of the images in the test data, and then do inferencing to check what is the prediction of the model on that single image in the test data.**

### Code:

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%20%202/Documentation/task%201%262/task1-2_code_1.PNG)

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%20%202/Documentation/task%201%262/task1-2_code_2.PNG)

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%20%202/Documentation/task%201%262/task1-2_code_3.PNG)

### Output:

**First Image in the training data set.**

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%20%202/Documentation/task%201%262/task1-2_output_1.png)

**Digit from the test data set**

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%20%202/Documentation/task%201%262/task1-2_output_2.png)

**Accuracy of train data and test data**

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%20%202/Documentation/task%201%262/task1-2_output_3.png)

**Loss of train data and test data**

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%20%202/Documentation/task%201%262/task1-2_output_4.png)

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%20%202/Documentation/task%201%262/task1-2_output_5.PNG)

**Evaluation Result on Test Data: Loss - 0.11, Accuracy - 0.96**

**Predicted Digit is 6.**

**3. We had used 2 hidden layers and Relu activation. Try to change the number of hidden layer and the activation to tanh or sigmoid and see what happens ?**

### Code:

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%20%202/Documentation/task%203/task3_code_1.PNG)

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%20%202/Documentation/task%203/task3_code_2.PNG)

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%20%202/Documentation/task%203/task3_code_3.PNG)

### Output:

**First Image in the training data set.**

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%20%202/Documentation/task%203/task3_output_1.png)

**Accuracy of train data and test data**

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%20%202/Documentation/task%203/task3_output_2.png)

**Loss of train data and test data**

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%20%202/Documentation/task%203/task3_output_3.png)

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%20%202/Documentation/task%203/task3_output_4.PNG)

**Evaluation Result on Test Data: Loss - 0.10, Accuracy - 0.97**

**4. Run the same code without scaling the images, how the accuracy changes ?**

### Code:

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%20%202/Documentation/task%204/task4_code_1.PNG)

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%20%202/Documentation/task%204/task4_code_2.PNG)

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%20%202/Documentation/task%204/task4_code_3.PNG)

### Output:

**First Image in the training data set.**

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%20%202/Documentation/task%204/task4_output_1.png)

**Digit from the test data set**

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%20%202/Documentation/task%204/task4_output_2.png)

**Accuracy of train data and test data**

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%20%202/Documentation/task%204/task4_output_3.png)

**Loss of train data and test data**

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%20%202/Documentation/task%204/task4_output_4.png)

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%20%202/Documentation/task%204/task4_output_5.PNG)

**Evaluation Result on Test Data: Loss - 0.18, Accuracy - 0.94**

**Predicted Digit is 6.**

**Observation: If the Scaling of Images is not done then Loss will be increased and Accuracy of the model will be decreased.**

[Link for YouTube video](https://youtu.be/5jtYJBVSoxI)