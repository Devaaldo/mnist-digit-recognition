# MNIST Digit Recognition with TensorFlow

A beginner-friendly implementation of a neural network for handwritten digit recognition using the MNIST dataset. This project demonstrates fundamental deep learning concepts including data preprocessing, model architecture design, and training.

## Overview

This project implements a simple yet effective feedforward neural network using TensorFlow/Keras to classify handwritten digits from the MNIST dataset. The model achieves high accuracy with minimal complexity, making it ideal for learning neural network fundamentals.

## Dataset

The MNIST dataset contains 70,000 images of handwritten digits (0-9):
- 60,000 training images
- 10,000 test images
- Image size: 28×28 pixels (grayscale)

## Model Architecture

The neural network consists of:
- Input layer: Flatten (28×28 images)
- Hidden layer: Dense (128 units, ReLU activation)
- Output layer: Dense (10 units, Softmax activation)

Optimizer: Adam
Loss function: Sparse Categorical Crossentropy

## Requirements

- Python 3.8+
- TensorFlow 2.0+
- NumPy
- Matplotlib

## Installation

```bash
pip install tensorflow numpy matplotlib
```

## Usage

Run the Jupyter notebook to execute the complete pipeline:

```bash
jupyter notebook mnist_tensor_basics.ipynb
```

The notebook includes:
1. Data loading and exploration
2. Normalization
3. Model definition and compilation
4. Training on 5 epochs
5. Visualization of sample predictions

## Results

The model achieves approximately 97-98% accuracy on the test set within 5 training epochs.

## License

This project is provided as-is for educational purposes.
