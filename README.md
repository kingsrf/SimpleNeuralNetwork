# AI-ML-Assignment-3-Simple-NN

* **Name:** King Sambonge
* **Framework Used:** TensorFlow / Keras

## Project Overview

This project involves building, training, and evaluating a simple Feedforward Neural Network to classify handwritten digits from the classic MNIST dataset. The goal is to understand the foundational concepts of Deep Learning, including data preprocessing, model architecture, activation functions, and model evaluation.

## Model Architecture

The model is a simple FNN created using Keras Sequential API.

* **Input Layer:** A dedicated `Input` object defining the input shape as (28, 28).
* **Flatten Layer:** Transforms the 2-dimensional image (28x28) into a 1-dimensional vector of 784 pixels.
* **Hidden Layer:** One `Dense` (fully connected) layer with **128 neurons**, using the **ReLU** (Rectified Linear Unit) activation function.
* **Output Layer:** A `Dense` layer with **10 neurons** (one for each class from 0-9), using the **Softmax** activation function to output a probability distribution.

## Final Test Set Accuracy

After training for 10 epochs, the model achieved the following performance on the 10,000-image test set:

* **Test Accuracy:** 97.94%