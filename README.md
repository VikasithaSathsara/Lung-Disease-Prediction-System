# Lung Disease Prediction System

## Overview

The Lung Disease Prediction System is a deep learning-based image classification prototype designed to identify lung diseases from chest X-ray images. The system employs a custom Convolutional Neural Network (CNN) to classify images into four categories: COVID-19, Tuberculosis, Pneumonia, and Normal.

The project explores the application of artificial intelligence in medical image analysis, focusing on automated feature extraction, image classification, and computer-assisted disease identification.

This project was developed as part of the Applied Artificial Intelligence module of the BSc (Hons) Computer Science programme at the University of Westminster.

## Key Features

- Automated classification of chest X-ray images into four categories.
- Custom Convolutional Neural Network (CNN) architecture.
- Image preprocessing and normalization.
- Data augmentation to improve model generalization.
- Class weighting to address dataset imbalance.
- Early stopping and adaptive learning rate reduction.
- Model evaluation using accuracy, precision, recall, and F1-score.
- Visualization of actual and predicted disease categories.

## System Workflow

The system follows a structured deep learning pipeline, beginning with dataset preparation, data splitting, and image preprocessing. Data augmentation is applied to the training images to improve model generalization. A custom CNN model is then constructed, trained, and evaluated before being used for disease classification.

![System Workflow](image/workflow.png)

## Model Architecture

The proposed model consists of multiple convolutional and max-pooling layers designed to extract relevant spatial features from chest X-ray images. ReLU activation is used within the network, while Softmax activation enables multi-class classification at the output layer. The model incorporates the Adam optimizer, categorical cross-entropy loss, class weighting, and training optimization techniques to improve classification performance.

## Results and Performance

## Results and Performance

The developed CNN model achieved an overall test accuracy of
**90.38%** on 634 test images, with a weighted-average
precision of **92%**, recall of **90%**, and F1-score of **91%**.

The experimental results demonstrate the potential of deep learning techniques for automated medical image classification while highlighting opportunities for further model optimization and validation.

## Technologies Used

- Python
- TensorFlow and Keras
- Scikit-learn
- NumPy
- Matplotlib
- Jupyter Notebook
- Google Colaboratory

## Disclaimer

This project was developed for academic and research purposes only. It is not clinically validated and is not intended to replace professional medical diagnosis.

## Author

**Vikasitha Sathsara Dambure Liyanage**

BSc (Hons) Computer Science – First Class Honours

University of Westminster, United Kingdom
