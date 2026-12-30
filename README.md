# CNN Image Recognition

[EDA Notebook](/notebooks/EDA.ipynb)

[CNN Notebook](/notebooks/CNN.ipynb)

## 📖 Overview

This project uses a Convolutional Neural Network (CNN) to classify images of a book into two categories:

- **Flip:** An image showing a book page being flipped.
- **Not Flip:** An image showing a book page that is not being flipped.

The objective is to develop an image classification model capable of recognising page-flipping movements from individual images.

<table>
  <tr>
    <td align="center">
      <strong>Flip Image</strong>
      <br><br>
      <img src="imgs/flip_1_17.jpg" width="250">
    </td>
    <td align="center">
      <strong>Not Flip Image</strong>
      <br><br>
      <img src="imgs/notflip_3_20.jpg" width="250">
    </td>
  </tr>
</table>

## 🎯 Project Objectives

- Develop a CNN capable of performing binary image classification.
- Prepare and preprocess image data for neural network training.
- Apply image augmentation techniques to improve model generalisation.
- Evaluate model performance using accuracy, loss and F1 score.
- Reduce overfitting and improve performance on previously unseen images.

## 📂 Dataset

The dataset consists of images that are frames from a video recording of someone flipping the pages of a book. They organised into two classes:

- `flip`
- `notflip`

The images are divided into separate training and testing datasets, with a validation dataset created from the training data.

## 🛠️ Data Preprocessing

[EDA Notebook](/notebooks/EDA.ipynb)

Several preprocessing steps are applied before training the model:

- Images are converted to greyscale.
- Images are resized to a consistent resolution of 128 × 128 pixels.
- Pixel values are prepared for input into the CNN.
- Images are assigned numerical class labels.

### Data Augmentation

Image augmentation is used to increase the variety of images presented to the model and improve its ability to generalise.

The augmentation techniques include:

- Random horizontal flipping.
- Image rotation at different angles.

Augmentation is performed on the existing training images rather than increasing the overall dataset size, and not applied to the validation or testing images.

## 🧠 Model Development

[CNN Notebook](/notebooks/CNN.ipynb)

A Convolutional Neural Network is developed using TensorFlow/Keras. It contains 3 convolutional layers, each followed by a max pooling layer. There is also a dropout layer, randomly deactivating 30% of neurons between each step.

<p align="center">
    <em>CNN Layers and Info</em>
    <br>
    <img src="imgs/cnn_layers.png" width="600">
</p>

The model is trained using the training dataset, with validation data used to monitor performance during training. Early stopping is implemented to help prevent overfitting by stopping training when validation loss stops improving.

## 📊 Model Evaluation

Model performance is evaluated using:

- **Accuracy:** The proportion of images correctly classified.
- **F1 Score:** The harmonic mean of precision and recall.
- **Loss:** A measure of the model's prediction error.

The final model is evaluated against a separate test dataset to assess its ability to classify previously unseen images.

### Results

| Metric   | Test Performance |
| -------- | ---------------- |
| Accuracy | 94.0%            |
| F1 Score | 93.8%            |
| Loss     | 0.268            |

## 💻 Technologies Used

- Python
- TensorFlow / Keras
