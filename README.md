
# Dog vs Cat Image Classification Using CNN

## Project Overview

This project focuses on building a Convolutional Neural Network (CNN) from scratch to classify images into two categories: **Dogs and Cats**.

The project uses TensorFlow for image preprocessing, data augmentation, and deep learning model development. It explores how image augmentation and CNN architectures can be used to solve binary image classification problems.

## Objectives

- Prepare and load the Dog vs Cat image dataset using TensorFlow.
- Split the training data into training and validation sets.
- Resize and normalize images for model training.
- Apply data augmentation to improve model generalization.
- Build a custom CNN model from scratch for binary image classification.

## Dataset

The dataset is obtained from the following GitHub repository:

[Dog vs Cat Full Dataset](https://github.com/laxmimerit/dog-cat-full-dataset)

### Download the Dataset

Clone the repository using:

```bash
git clone https://github.com/laxmimerit/dog-cat-full-dataset.git
```

### Directory Structure

```text
dog-cat-full-dataset/
│
└── data/
    ├── train/
    │   ├── cats/
    │   └── dogs/
    │
    └── test/
        ├── cats/
        └── dogs/
```

## Question 1: Dataset Preparation

The dataset is loaded using TensorFlow's `tf.keras.utils.image_dataset_from_directory()` function.

### Tasks Performed

1. Downloaded and loaded the training and test datasets.
2. Split the training dataset into:
   - 80% Training data
   - 20% Validation data
3. Resized all images to 224 × 224 pixels.
4. Displayed class names and sample counts for training, validation, and test datasets.
5. Normalized pixel values to the range [0, 1].
6. Used `prefetch()` to improve data-loading efficiency during model training.

### Technologies Used

- TensorFlow
- NumPy
- Matplotlib

## Question 2: Data Augmentation

Data augmentation is applied to increase the diversity of training images and help reduce overfitting.

### Augmentation Techniques

The augmentation pipeline includes:

- **Random Flip:** Randomly flips images horizontally.
- **Random Rotation:** Rotates images by a random angle.
- **Random Zoom:** Randomly zooms in or out of images.
- **Additional Augmentation:** An extra preprocessing transformation to increase image variability.

### Implementation

TensorFlow/Keras preprocessing layers are used to build the augmentation pipeline.

Augmentation is applied only during training. Validation and test images remain unchanged to ensure reliable model evaluation.

### Visualization

One original image is displayed alongside four augmented versions to demonstrate the effect of the augmentation pipeline.

## Question 3: Custom CNN Model

A Convolutional Neural Network (CNN) is developed from scratch for binary image classification.

The model is designed to learn visual patterns and distinguish between cats and dogs.

### Model Development

The custom CNN is implemented using TensorFlow/Keras layers.

The model development includes:

- Convolutional layers for extracting image features.
- Pooling layers for reducing spatial dimensions.
- Flattening or global feature aggregation.
- Dense layers for classification.
- An output layer for binary classification.

The model is trained to predict whether an input image belongs to the Cat or Dog class.

## Technologies and Libraries

| Technology | Purpose |
|---|---|
| Python | Programming language |
| TensorFlow | Deep learning framework |
| NumPy | Numerical operations |
| Matplotlib | Image visualization |
| Jupyter Notebook / Google Colab | Development environment |

## Project Workflow

1. Download the Dog vs Cat dataset.
2. Load training and test images.
3. Split training data into training and validation sets.
4. Resize and normalize images.
5. Optimize data pipelines using prefetching.
6. Build and visualize the augmentation pipeline.
7. Apply augmentation during training.
8. Develop a custom CNN model.
9. Train and evaluate the model.

## Expected Outcome

The project aims to develop a CNN-based image classification system capable of distinguishing between cats and dogs.

It demonstrates the complete workflow of an image classification task, from dataset preparation and augmentation to custom deep learning model development.

---

**Project Category:** Deep Learning | Computer Vision | Binary Image Classification

**Framework:** TensorFlow
