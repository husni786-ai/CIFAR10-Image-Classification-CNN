# 🖼️ CIFAR-10 Image Classification with Convolutional Neural Networks (CNN)

This project implements a robust **Convolutional Neural Network (CNN)** using TensorFlow/Keras to perform image classification on the widely used **CIFAR-10** dataset. The notebook details the entire deep learning workflow, from data loading and preprocessing to advanced model building techniques, training, and evaluation.

---

## 🎯 Project Goals

The main objective is to design, train, and evaluate a CNN model capable of accurately classifying 32x32 RGB images into one of 10 categories (e.g., airplane, car, bird, cat, deer, dog, frog, horse, ship, truck).

The notebook covers the following key deep learning practices:
1.  **Data Handling:** Load and preprocess the CIFAR-10 dataset.
2.  **Model Architecture:** Define a multi-layered CNN with modern components.
3.  **Regularization:** Utilize techniques like **Dropout** and **Batch Normalization** to improve model stability and generalization.
4.  **Data Augmentation:** Implement real-time image augmentation to artificially expand the training dataset.
5.  **Training & Evaluation:** Train the model with callbacks and evaluate performance.

## ⚙️ Technology Stack and Dependencies

This project is built using the industry-standard libraries for deep learning.

| Library | Role |
| :--- | :--- |
| **`tensorflow` / `keras`** | Core framework for defining and training the CNN model. |
| **`Conv2D`, `MaxPooling2D`** | Core CNN layers for feature extraction. 

[Image of Convolutional Neural Network architecture]
 |
| **`ImageDataGenerator`** | Utility for implementing data augmentation (shifting, flipping, etc.). |
| **`to_categorical`** | Utility for converting integer labels to one-hot encoding. |
| **`EarlyStopping`** | Callback to prevent model overfitting during training. |

### Installation

```bash
pip install tensorflow numpy
