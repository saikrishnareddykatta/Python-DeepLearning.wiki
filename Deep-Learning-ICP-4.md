# Deep Learning: Image Classification with CNN

## Objective
In this ICP, we have discussed about Convolutional Neural Network (CNN), Traditional Neural Network vs. Convolutional Neural  Network, Foundation of Convolutional Neural Networks and Convolution on Colour images. Performed some of the tasks like following the instructions provided and then report how the performance of the model changed, Visualize Loss and Accuracy using the history object, predict the first 4 image of the test data. Then, print the actual label for those 4 images (label means the probability associated with them) to check if the model predicted correctly or not.

## In this ICP we have discussed about
* Convolutional Neural Network (CNN)
* Traditional Neural Network vs. Convolutional Neural  Network
* Foundation of Convolutional Neural Networks
* Convolution on Colour Images
* Pooling Layer
* Why Convolutional ?
* Use Case: Image Classification on Cifar10 

## Tasks performed in this ICP

**1. Follow the instruction below and then report how the performance changed.(apply all at once)**

* Convolutional input layer, 32 feature maps with a size of 3×3 and a rectifier activation function.
* Dropout layer at 20%.
* Convolutional layer, 32 feature maps with a size of 3×3 and a rectifier activation function.
* Max Pool layer with size 2×2.
* Convolutional layer, 64 feature maps with a size of 3×3 and a rectifier activation function.
* Dropout layer at 20%.
* Convolutional layer, 64 feature maps with a size of 3×3 and a rectifier activation function.
* Max Pool layer with size 2×2.
* Convolutional layer, 128 feature maps with a size of 3×3 and a rectifier activation function.
* Dropout layer at 20%.
* Convolutional layer,128 feature maps with a size of 3×3 and a rectifier activation function.
* Max Pool layer with size 2×2.
* Flatten layer.
* Dropout layer at 20%.
* Fully connected layer with 1024 units and a rectifier activation function.
* Dropout layer at 20%.
* Fully connected layer with 512 units and a rectifier activation function.
* Dropout layer at 20%.
* Fully connected output layer with 10 units and a Softmax activation function

**Did the performance change?**

### Code - Without Additional Parameters:

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%204/Documentation/task%201%263/task1_code_1.PNG)

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%204/Documentation/task%201%263/task1_code_2.PNG)

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%204/Documentation/task%201%263/task1_code_3.PNG)

### Output:

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%204/Documentation/task%201%263/task1_output_1.PNG)

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%204/Documentation/task%201%263/task1_output_2.PNG)

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%204/Documentation/task%201%263/task1_output_3.PNG)

### Code - With Additional Parameters:

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%204/Documentation/task%201%263/task1-2_code_1.PNG)

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%204/Documentation/task%201%263/task1-2_code_2.PNG)

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%204/Documentation/task%201%263/task1-2_code_3.PNG)

### Output:

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%204/Documentation/task%201%263/task1-2_output_1.PNG)

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%204/Documentation/task%201%263/task1-2_output_2.PNG)

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%204/Documentation/task%201%263/task1-2_output_3.PNG)

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%204/Documentation/task%201%263/task1-2_output_4.PNG)

### Comparison of Model with and without Parameters

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%204/Documentation/task%201%263/task1-2_code_4.PNG)

Accuracy without additional parameters: 0.71%

Accuracy with additional parameters: 0.79%

Change in Accuracy: 0.08%

Loss without additional parameters: 0.87%

Loss with additional parameters: 0.62%

Change in Loss: -0.25%

### Observation: Accuracy has been Increased and Loss has been Decreased after adding additional parameters.

**2. Predict the first 4 image of the test data. Then, print the actual label for those 4 images (label means the probability associated with them) to check if the model predicted correctly or not.**

### Code: 

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%204/Documentation/task%202/task2_code_1.PNG)

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%204/Documentation/task%202/task2_code_2.PNG)

### Output:

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%204/Documentation/task%202/task2_output_1.PNG)

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%204/Documentation/task%202/task2_output_2.PNG)

**3. Visualize Loss and Accuracy using the history object.**

### Code:

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%204/Documentation/task%203/task3_code_1.PNG)

**The Loss and Accuracy for both validation data without additional parameters**

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%204/Documentation/task%201%263/Loss%20and%20Accuracy%20for%20Validaton%20Data%20without%20additional%20parameters.png)

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%204/Documentation/task%203/task3_code_2.PNG)

**The Loss and Accuracy for both validation data after applying additional parameters**

![](https://github.com/saikrishnareddykatta/Python-DeepLearning/blob/master/Deep%20Learning%20ICP%204/Documentation/task%201%263/Loss%20and%20Accuracy%20for%20Validation%20data%20with%20additional%20parameters.png)

[YouTube Video Link](https://youtu.be/LAVHDJ_Cjq0)