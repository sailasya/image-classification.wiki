**Introduction: What is image classification**

Image classification is a procedure in image processing to automatically classify a large number of  images  based on its visual content. The intent of the classification process is to categorize similar images into predefined meaningful classes.

**Image Classification Application:**
1. Remote sensing
2. Agriculture
3. Medicine
4. Military
5. Food Processing
6. Industrial Automation

**Literature Review**

Earlier machine learning algorithms were used for image classification which showed a notable accuracy. Tanmpy Das used five classification schemes, namely Nearest Class Centroid classifier, Nearest Subclass Centroid classifier using the number of classes in the subclasses in the set, Nearest Neighbour classifier, Perceptron trained using Backpropagation, Perceptron trained using MSE.


**Deep Learning based Image Classification**

1. Deep Learning is a subset of Machine Learning Algorithms that is very good at recognizing patterns but typically requires a large number of data.

2. Deep learning excels in recognizing objects in images as it’s implemented using 3 or more layers of artificial neural networks where each layer is responsible for extracting one or more feature of the image (more on that later).

3. Neural Network is a computational model that works in a similar way to the neurons in the human brain. Each neuron takes an input, performs some operations then passes the output to the following neuron.

**Why does it work so well?**

![](images/image.png)

**Why choose deep learning?** 

1. After going through all the options available to us for image classification , we found out that deep learning suits the best for large scale image classification.
2. This is because of the huge advantage of multi-layered models such as the CNNs where in each layer, different level of visual information is processed.
3. Lower layers process (detect) very local features; just small parts of curves etc. The higher you get, the more complex features are concerned. And you can still interpret the functionality of the network relatively well.
4. Commonly, to adapt a model to new purpose, its lower layers are kept and you only train the higher ones to infer the features for the particular case. That speeds the training.

**Ensemble Learning** 

Ensemble learning is one of the various prototypes of deep learning which is advantageous in various machine learning applications. Ensemble method can be thought of as a machine learning model that involves a set of various individual models working parallelly on the same dataset to produce a better accuracy result as compared to any of the individual models working alone . This ensemble model comprises of three individual models – Convolutional Neural Network(CNN), Long Short Term Memory networks(LSTM) and Multi-layer Perceptron Network (MLP).. We would be using this powerful tool to categorise images in the Fashion MNIST dataset which comprises of 60,000 training dataset images and 10,000 test images.

**Dataset** 

1. Fashion MNIST dataset comprises of 60,000 test set images each of which has 784 features (i.e. 28×28 pixels).
2. Each pixel has a value between 0 to 255 where 0 is for white and 255 signifies black.
3. All the images in the dataset have light gray background((hexadecimal color: #fdfdfd) and the products fall in different categories like -  men, women, kids and neutral.
4. All the images of Fashion MNIST dataset  are classified into one of the following 10 categories - t-shirts, trousers, pullovers, dresses, coats, sandals, shirts, sneakers, bags, and ankle boots.

**Convolutional Neural Network(CNN)**

1. Convolutional Neural Network is a  deep learning archetype that is predominantly used to classify images and group them based on similarity in features.
2. It encompasses three types of layers - convolutional layers, pooling layers and fully-connected layers.
3. Extraction of high-level features from the image is done by the convolutional layer.
The Pooling layer is liable for reducing the spatial size of the resultant feature from Convolutional layer.
4. The fully connected layer performs the combination matching and classification by revising the nonlinear activation function.
5. It is one of the highly sought-after image classification algorithms and is rooted on the idea that local understanding of image is enough to predict good results. 

**CNN Architecture Used**

1. The architecture we experimented with consists of 3 layers: 2 Convolutional, 2 Pooling and 2 Fully connected layers.
2. Filters of dimensions 5x5 and 3x3 are used in the 2 convolutional layers to produce feature maps.
3. ReLU activation function is used in these two layers to add non-linearities. 
Each convolutional layer is followed by a Max Pooling layer to downsample the data.
4. A dense layer of 128 neurons with ReLU activation is added to make the network more sophisticated. 
5. A fully connected layer with softmax activation serves as the output layer.

**Long Short-Term Memory (LSTM)** 

1. LSTM models have evidently outperformed RNNs on learning context-free and context-sensitive languages.
2. The key difference between traditional RNNs and LSTMs is that later can avoid the long-term dependency issue and work for either long or short time spans
3. An LSTM unit is composed of a cell, an input gate, an output gate and a forget gate.
The cell is responsible for collecting the value and the three gates modulate the flow of information into and out of the cell.
4. LSTM networks are expedient to carry out classification, processing and prediction chores based on time series data.

**LSTM Architecture Used**

1. LSTM has been known to perform well on data which have periodic patterns. 
2. The image data can be comprehended as each image representing 28 inputs for 28 time steps. 
3. The model has only 1 LSTM layer followed by the fully connected output layer with softmax activation.

**Multi-Layer Perceptron (MLP)**

1. A multi-layer perceptron(MLP) network belongs to the class of feedforward artificial neural network. 
2. It comprises of input layer, hidden layers and an output layer.
3. MLP employs a supervised learning mechanism namely backpropogation for training.
4. It has two common activation functions hyperbolic tangent which ranges from -1 to 1 and logistic function which ranges from 0 to 1.

**MLP Architecture Used**

1. Each input vector is mapped to a class label, belonging to one of the categories. Since MLP needs the input as a vector, images need to be pre-processed. 
2. Each 28x28 grayscale image has 28*28 = 764 pixel values. 
Therefore, each image is flattened and 764 features contribute as the input vector for the MLP. 
3. The MLP model has 3 dense layers with 512 neurons and ReLU activation, each followed by a dropout layer to prevent overfitting. 
4. The output layer is a fully connected layer with softmax activation. 

**Ensemble Voting Classifier**

1. The three individual base models have softmax activation function in the output layer. The trained models are used to predict the probabilities of the 10 classes for the image data. For selecting the class predicted by the ensemble classifier, two different techniques are used: Hard voting and Soft voting. 

2. Hard voting predicts the class which was predicted by the majority of the base models. In the case when each of the models predicts a different class and there is no unique mode, the class with the highest probability is selected. 

3. Soft voting takes the mean of probabilities of each class for the three base models, and predicts the class with the highest mean. We used weighted mean of the probabilities for soft voting in order to vary the contribution of the individual models in the ensemble.

**Activation Functions**

In artificial neural networks, the activation function of a node defines the output of that node, or "neuron," given an input or set of inputs. This output is then used as input for the next node and so on until a desired solution to the original problem is found.  It maps the resulting values into the desired range such as between 0 to 1 or -1 to 1 etc. (depending upon the choice of activation function). For example, the use of the logistic activation function would map all inputs in the real number domain into the range of 0 to 1. Activation functions are used to add non-linearities to the network.

**Rectified Linear Unit Function (ReLU)**

1. ReLU stands for rectified linear unit, and is a type of activation function. Mathematically, it is defined as y = max(0, x).
2. ReLU is the most commonly used activation function in neural networks, especially in CNNs. 
3. If you are unsure what activation function to use in your network, ReLU is usually a good first choice.
4. ReLU is linear (identity) for all positive values, and zero for all negative values.
5. ReLU has been used in the hidden layers in our architectures for activation.

**Softmax Function**

1. The softmax function, also known as softargmax or normalized exponential function is a function that takes as input a vector of K real numbers, and normalizes it into a probability distribution consisting of K probabilities. 

2. That is, prior to applying softmax, some vector components could be negative, or greater than one; and might not sum to 1; but after applying softmax, each component will be in the interval and the components will add up to 1, so that they can be interpreted as probabilities.

3. Furthermore, the larger input components will correspond to larger probabilities.
Softmax is often used in neural networks, to map the non-normalized output of a network to a probability distribution over predicted output classes.

**Experimental Results**

1. The proposed algorithm was implemented on all the above mentioned corpora and the results obtained are discussed in this section. 
2. The experiments were performed using Python 3.6 on a Dell hex core (2.4 GHz.) laptop with Nvidia GeForce GTX 1060 GPU. 
3. Under the given conditions, experimental evidence shows the ensemble algorithm performed quite robustly in almost all the cases and outperformed the established deep learning models in terms of accuracy. 
4. The accuracy obtained by individual models on test data are: 0.8687 for MLP, 0.8904 for LSTM and 0.9141 for CNN.
5. The accuracy for Ensemble model using hard voting comes out to be 0.9064 while it reaches 0.9178 for weighted soft voting.

The experiments show that CNN performs the best among the individual base learners for image classification of the Fashion MNIST dataset, while MLP performs the worst. The hard voting technique which takes the majority of the predictions is better than LSTM and MLP, however doesn’t match up to the accuracy of CNN. The soft averaging technique is comparable to the CNN in terms of performance. The soft voting technique is modified with weights associated with each of the models in the ratio 1:1:2 for MLP, LSTM and CNN respectively. The modified architecture shows improvement in accuracy and even outperforms the CNN, which is the most practiced image classification technique. 

**References**

1. Faliang Huang, Guoqing Xie, Ruliang Xiao. Research on Ensemble Learning
2. Han Xiao, Roland Vollgraf, Kashif Rasul. Fashion-MNIST: a Novel Image Dataset for Benchmarking Machine Learning Algorithms
3. Keiron Teilo O’Shea , Ryan Nash. An Introduction to Convolutional Neural Networks
Shuning Shen. Image Classification of Fashion-MNIST Dataset Using Long Short-Term Memory Networks 
4. Guifang Lin, Wei Shen . Research on convolutional neural network based on improved Relu piecewise activation function
5. Hassan Ramchoun, Mohammed Amine Janati Idrissi, Youssef Ghanou, Mohamed Ettaouil. Multilayer Perceptron: Architecture Optimization and Training
6. Has¸im Sak, Andrew Senior, Franc¸oise Beaufays. Long Short-Term Memory Recurrent Neural Network Architectures for Large Scale Acoustic Modeling.




 






















