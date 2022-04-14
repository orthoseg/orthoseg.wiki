I first looked around to several sources to find the most promising neural networks to use for image segmentation.

Interesting pages I found in this search are the following:
* A very interesting comparison of the performance of different DNNs: [Benchmark Analysis of Representative Deep Neural Network Architectures](https://arxiv.org/pdf/1810.00736.pdf). Not specific to image segmentation though, rather object classification, but interesting to choose a good backbone DNN for the segmentation.
* This is an overview of the accuracy and network size of the different pretrained neural networks that are available in keras: [Keras models](https://keras.io/api/applications/).

Based on the tests I did, inceptionresnetv2 gives the best results, so I always use it as backbone for image segmentations.
