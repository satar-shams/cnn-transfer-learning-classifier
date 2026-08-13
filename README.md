# CNN Transfer Learning Classifier

A university deep learning lab project focused on binary image classification of cats and dogs using Convolutional Neural Networks (CNNs) and Transfer Learning.

## Overview

This project contains two related deep learning experiments:

- **Lab 5 — CNN from Scratch:** Build and train a CNN with three convolutional layers for cats-vs-dogs classification.
- **Lab 6 — Transfer Learning:** Use pretrained ImageNet models, including VGG16 and MobileNet, and add custom classification layers for the same task.

The experiments cover image preprocessing, model training, validation, test evaluation, visualization of training performance, and prediction on a custom image.

## Tasks

### Lab 5 — CNN From Scratch

- Prepare the Cats vs Dogs dataset.
- Preprocess images using `ImageDataGenerator`.
- Build a CNN with three convolutional layers.
- Train the model with different numbers of epochs.
- Evaluate performance on the test set.
- Plot loss and accuracy.
- Compare results across different training durations.

### Lab 6 — Transfer Learning

- Load pretrained VGG16 weights from ImageNet.
- Freeze the pretrained convolutional layers.
- Add custom classification layers for binary classification.
- Evaluate the VGG16-based model.
- Build a second transfer-learning model using MobileNet.
- Evaluate the MobileNet-based model.
- Compare transfer learning with the CNN trained from scratch.
- Test the final model on a custom cat image.

## Dataset

The project uses a Cats vs Dogs image dataset divided into:

- `train`
- `validation`
- `test`

The task is binary classification:

- `cats`
- `dogs`

Images are resized and normalized before being passed to the models.

## Models

### CNN From Scratch

The custom CNN contains:

- 3 convolutional layers
- Max-pooling layers
- Flatten layer
- Fully connected layer
- Dropout
- Sigmoid output layer

### VGG16

A pretrained VGG16 network with ImageNet weights is used as a frozen feature extractor. New fully connected layers are added for the Cats vs Dogs classification task.

### MobileNet

A pretrained MobileNet model with ImageNet weights is used as another feature extractor, followed by custom classification layers.

## Results

The best recorded test accuracy for each approach was:

| Model | Test Accuracy |
|---|---:|
| CNN — 10 epochs | 72.40% |
| CNN — 15 epochs | 77.60% |
| CNN — 20 epochs | **83.33%** |
| VGG16 Transfer Learning | 78.12% |
| MobileNet Transfer Learning | **95.66%** |

The MobileNet transfer-learning model achieved the best recorded performance.

## Technologies

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- OpenCV
- Pillow

## Repository Contents

The main work is contained in the Jupyter Notebook, including:

- Data preparation
- CNN implementation
- Transfer learning experiments
- Training and evaluation
- Performance plots
- Model predictions
- Custom image classification

## Key Takeaway

The experiments demonstrate the difference between training a CNN from scratch and reusing features learned by pretrained ImageNet models. Transfer learning, particularly with MobileNet in this experiment, achieved substantially better classification performance.

## Note

This repository is a university laboratory exercise and is intended for demonstrating fundamental concepts in CNNs and transfer learning rather than production deployment.
