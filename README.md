MNIST From Scratch — Deep Learning Model Implementation

This repository contains a from-scratch implementation of a neural network trained on the MNIST handwritten digits dataset, without relying on high-level deep-learning frameworks.
It is designed for educational purposes—to help you understand how forward propagation, backpropagation, optimization, and training loops work under the hood.

🚀 Project Features

✔️ Fully manual implementation of:

1. Linear layers

2. Activation functions (ReLU/Softmax)

3. Backpropagation

4. Gradient descent optimization

✔️ Trains on the MNIST dataset

✔️ Achieves 83% accuracy without PyTorch

✔️ Jupyter Notebook for step-by-step explanation

<b>How the Model Works</b>
1. Data Loading: MNIST dataset (28×28 grayscale images) is loaded and normalized between 0 and 1.

2. Model Architecture
   A simple feed-forward neural network such as:

  Input Layer: 784 nodes
  Hidden Layer: 128 nodes (ReLU)
  Output Layer: 10 nodes (Softmax)

3. Training Pipeline

4. Forward propagation

5. Loss calculation
  Backpropagation to compute gradients
  Weight updates using gradient descent

<b>Technologies Used</b>

Python

NumPy — for tensor operations

Matplotlib — for visualization

Jupyter Notebook
