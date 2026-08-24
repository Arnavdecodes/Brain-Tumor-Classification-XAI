# Brain Tumor Classification using CNN and Explainable AI

## Overview

This project presents a deep learning-based approach for classifying brain MRI images into four categories:

- Glioma
- Meningioma
- No Tumor
- Pituitary

A CNN-based classification model with an attention mechanism is developed to improve the model's ability to focus on relevant image regions.

The project also incorporates Explainable AI techniques to understand the reasoning behind model predictions.

## Explainable AI Methods

- Grad-CAM
- Attention Maps
- LIME

These methods are used to visualize the regions of the MRI image that contribute to the model's prediction.

## Model Architecture

The project uses:

- Convolutional Neural Network
- Attention mechanism
- Softmax classification

## Dataset

The dataset contains four brain MRI categories:

- Glioma
- Meningioma
- No Tumor
- Pituitary

The dataset is not included in this repository due to size/licensing considerations.

## Workflow

MRI Image
↓
Preprocessing
↓
CNN + Attention Model
↓
Tumor Classification
↓
Explainability
↓
Grad-CAM / Attention Map / LIME

## Results

### Training Performance

![Accuracy and Loss](outputs/accuracy_loss.png)

### Confusion Matrix

![Confusion Matrix](outputs/confusion_matrix.png)

### Grad-CAM

![Grad-CAM](outputs/gradcam.png)

### Attention Map

![Attention Map](outputs/attention_map.png)

### LIME Explanation

![LIME](outputs/lime.png)

### Explainability Comparison

![Explainability Comparison](outputs/explainability_comparison.png)

## Technologies

- Python
- TensorFlow / Keras
- OpenCV
- NumPy
- Matplotlib
- Scikit-learn
- LIME

## How to Run

1. Clone the repository.
2. Install the required dependencies.
3. Download and place the dataset in the required directory structure.
4. Open the Jupyter Notebook.
5. Run the notebook cells sequentially.

## Disclaimer

This project is intended for educational and research purposes and should not be used as a medical diagnostic system.