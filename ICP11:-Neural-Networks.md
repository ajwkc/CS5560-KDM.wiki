## Neural Networks with TensorFlow

While I've built neural networks in PyTorch before, I hadn't used TensorFlow before this assignment. Despite some syntactic differences, they are very similar. They both do a good job at setting up fast neural networks for training on and evaluating sample datasets.

We'll use the CIFAR-10 dataset, which contains thousands of 32x32 RGB pictures that fall into ten categories. We'll push the pixel data from each picture, along with its label, push through the linear network, and output to 10 nodes, which will indicate the predicted label.

![](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP11/01.png)

Here we import our modules, load the training and testing sets, and set the label strings.

![](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP11/02.png)

Here is our model architecture. It features three convolutional layers, two pooling layers, and a flattening layer that turns all of the pixel data into a single, long vector, and then further reducing it to only ten nodes.

![](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP11/03.png)

This image shows the model training under the training data set. The accuracy increases dramatically from the first epoch to the last. Initially, I was using the `Sequential()` method incorrectly, in a syntax used for PyTorch (and accuracy never breached 0.10, i.e., it wasn't training correctly but guessing randomly). When I switched to the model.add() format, the model trained correctly.

![](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP11/04.png)

Finally I pick 10 images form the test set, compare their actual labels to their predicted labels. I modified this part of the code from the sample code, which was instead predicting MNIST handwritten digits.

### Observations

Both PyTorch and TensorFlow have incredible features that I have just barely began to use. I hope to use this exercise as a springboard for further experimentation, as well as comparison between the two modules.