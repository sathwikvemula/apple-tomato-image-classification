# Apple vs Tomato Image Classification

## About the Project

This project uses a Convolutional Neural Network (CNN) to classify fruit images into two categories: apples and tomatoes.

The model was built and trained using TensorFlow and Keras in Google Colab.

## Dataset

Dataset: [Apples or Tomatoes Image Classification](https://www.kaggle.com/datasets/samuelcortinhas/apples-or-tomatoes-image-classification)

The dataset contains:

- Apples: 218 images
- Tomatoes: 173 images
- Total: 391 images

The dataset is divided into training and testing folders.

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab

## Model Architecture

The CNN model includes:

- Image rescaling
- Convolutional layers
- Max pooling layers
- Flatten layer
- Dense layer
- Dropout
- Sigmoid output layer

The model takes images resized to 180 × 180 pixels and predicts whether the image contains an apple or a tomato.

## Model Performance

Test Accuracy: **74.23%**

The model was evaluated using test accuracy, a classification report, and a confusion matrix.

## What I Learned

- Loading and preparing image datasets
- Building a CNN using TensorFlow and Keras
- Training and validating an image classification model
- Evaluating model performance
- Visualizing accuracy and confusion matrix
- Making predictions on new images

## Project Notebook

The complete code, model training process, and evaluation are available in the Jupyter Notebook in this repository.
