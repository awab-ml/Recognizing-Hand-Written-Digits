# Recognizing Hand-Written Digits

This project demonstrates how **scikit-learn** can be used to recognize images of hand-written digits (0-9). It uses a Support Vector Classifier (SVC) to train on digit images and predict their values.

## Dataset

- Each image is 8x8 pixels, represented as a grayscale array.
- `digits.images` contains the 8x8 arrays of grayscale values.
- `digits.target` contains the corresponding digit labels (0–9).

## Features

- Visualization of sample digits.
- Flattening 2D images into 1D feature vectors for classification.
- Train/test split (50% each) for model evaluation.
- Classification using Support Vector Machine (SVM).
- Performance metrics including classification report and confusion matrix.

## Setup Instructions

1. Clone this repository.
2. Activate the virtual environment:
   ```bash
   source Recognizing-hand-written-digits.venv/bin/activate  # Linux/Mac
   .\Recognizing-hand-written-digits.venv\Scripts\activate   # Windows
