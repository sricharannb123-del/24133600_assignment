From Pixels to Feature Maps: A Practical Tutorial on Convolutional Neural Networks
# Overview
This repository contains a machine learning tutorial on Convolutional Neural Networks (CNNs). The tutorial explains how a CNN learns from handwritten digit images by converting image pixels into feature maps and then using those features to predict the correct digit class.
The main focus is not only accuracy. The tutorial also explains what happens inside a CNN, especially how convolution filters, feature maps, pooling and dense layers work together.
# Tutorial Aim
The main question explored in this tutorial is:
How does a CNN convert image pixels into feature maps before predicting a digit?
# Dataset
The tutorial uses the handwritten digits dataset from scikit-learn.
The dataset contains small grayscale images of handwritten digits from 0 to 9. Each image has a size of 8 × 8 pixels. This dataset was selected because it is small, fast to run and suitable for explaining CNN concepts clearly.
# What the Tutorial Covers
This tutorial explains:
What a CNN is
Why image structure matters
How convolution filters scan an image
What feature maps show
How ReLU activation works
How max pooling reduces feature maps
How dense and softmax layers produce predictions
How to understand training accuracy and loss
How to visualise feature maps from convolution layers
# Files Included
cnn-feature-map-tutorial/
│
├── README.md
├── LICENSE
├── 24133600_code.ipynb
│
└── figures/
    ├── figure_1_sample_digit_images.png
    ├── figure_2_cnn_workflow.png
    ├── figure_3_training_validation_accuracy.png
    ├── figure_4_training_validation_loss.png
    ├── figure_5_test_digit_predictions.png
    ├── figure_6_first_convolution_feature_maps.png
    └── figure_7_second_convolution_feature_maps.png
# How to Run
Open the notebook file:
24133600_code.ipynb
Then run the notebook cells from top to bottom.
The dataset is loaded directly from scikit-learn, so no manual dataset download is needed.
