# ICP IS ABOUT CREATING A MODEL USING HYPER PARAMETERS
## Introduction:
### Deep Learning is becoming a very popular subset of machine learning due to its high level of performance across many types of data. A great way to use deep learning to classify images is to build a convolutional neural network (CNN). The Keras library in Python makes it pretty simple to build a CNN.
Performed the following tasks
1)Use the source code for CIFAR10 and run it on a different data set and reported the following:
a)accuracy of the model
b)Describe the Data set
c)Hyperparameters that you have used
d)Any other observation that you have made
## a)accuracy of the model
<img src="https://user-images.githubusercontent.com/46681107/115316168-718c5a80-a13e-11eb-980a-fc9845dba3a7.png" alt="alttext" width="700" height="350">

<img src="https://user-images.githubusercontent.com/46681107/115316207-8cf76580-a13e-11eb-84bd-3fe1a37c87d3.png" alt="alttext" width="700" height="350">

The accuracy of the model is comparatively less when we use the cifar10 data set.
# b)Describe the Data set
CIFAR-10 is an established computer-vision dataset used for object recognition. It is a subset of the 80 million tiny images dataset and consists of 60,000 32x32 color images containing one of 10 object classes, with 6000 images per class. It was collected by Alex Krizhevsky, Vinod Nair, and Geoffrey Hinton.

The CIFAR-10 dataset consists of 60000 32x32 color images in 10 classes, with 6000 images per class. There are 50000 training images and 10000 test images.

The dataset is divided into five training batches and one test batch, each with 10000 images. The test batch contains exactly 1000 randomly selected images from each class. The training batches contain the remaining images in random order, but some training batches may contain more images from one class than another. Between them, the training batches contain exactly 5000 images from each class.

The classes are completely mutually exclusive. There is no overlap between automobiles and trucks. "Automobile" includes sedans, SUVs, things of that sort. "Truck" includes only big trucks. Neither includes pickup trucks.
# IMPLEMENTATION
## Importing dataset from keras.io
<img src="https://user-images.githubusercontent.com/46681107/115316365-d6e04b80-a13e-11eb-9765-1d297c6cf15f.png" alt="alttext" width="700" height="350">

Reduce our input from 3072-> 1024->784 -> 512 -> 256 -> 128 -> 64, encoder path then expand it back up 64 -> 128 -> 256 -> 512 -> 784, decoder path

<img src="https://user-images.githubusercontent.com/46681107/115316448-01ca9f80-a13f-11eb-8924-3c089fe64540.png" alt="alttext" width="700" height="350">

Changed Parameters according to the model
# Creating Encoder
reducing our input from 3072-> 1024-> 784 -> 512 -> 256 -> 128 -> 64 (encoder path), then expand it back up 64 -> 128 -> 256 -> 512 -> 784(decoder path).
<img src="https://user-images.githubusercontent.com/46681107/115316602-42c2b400-a13f-11eb-95e8-cfe31c8f1d68.png" alt="alttext" width="700" height="350">
# ADAM optimizer
