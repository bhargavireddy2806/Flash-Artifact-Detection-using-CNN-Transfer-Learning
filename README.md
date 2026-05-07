# Flash Artifact Detection using CNN & Transfer Learning

## Overview

This project focuses on detecting flash/glare affected images using deep learning techniques.

The objective is to classify images into:

- Flash
- Non-Flash

The dataset contains images with varying resolutions, lighting conditions, reflections, and brightness distributions.

The project explores:

- CNN architecture design
- Transfer learning
- Dataset bias
- Shortcut learning
- Error analysis
- Precision-recall tradeoffs

---

# Problem Statement

Images affected by flash artifacts often contain:

- Harsh glare
- Overexposed regions
- Washed-out lighting
- Bright hotspots

The goal was to build a computer vision system capable of automatically distinguishing flash-affected images from naturally illuminated images.

---

# Dataset

Dataset Structure:

flash/
non_flash/

The dataset contains images of varying resolutions and lighting conditions.

A corrupted non-image `.ini` file was identified and removed during preprocessing.

---

# Tech Stack

- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- PIL

---

# Project Workflow

1. Data Cleaning
2. Image Visualization & EDA
3. Image Resizing & Normalization
4. Baseline CNN Development
5. Data Augmentation
6. Transfer Learning using MobileNetV2
7. Model Evaluation
8. Error Analysis
9. Model Comparison

---

# Baseline CNN

A custom CNN architecture was built using:

- Conv2D
- MaxPooling
- GlobalAveragePooling
- Dense Layers
- Dropout

The model learned brightness-related flash patterns but occasionally misclassified naturally bright scenes.

---

# Transfer Learning

MobileNetV2 pretrained on ImageNet was used as a feature extractor.

The pretrained backbone helped learn richer visual representations and reduced false positives caused by naturally bright images.

---

# Data Augmentation

To improve generalization on the small dataset, the following augmentations were applied:

- Horizontal Flip
- Rotation
- Zoom
- Contrast Adjustment

---

# Results

| Model | Accuracy | Flash Recall | Non-Flash Recall |
|------|----------|--------------|------------------|
| Custom CNN | 89% | 1.00 | 0.82 |
| MobileNetV2 | 89% | 0.75 | 1.00 |

---

# Key Insights

- The custom CNN showed high sensitivity to bright regions and achieved perfect flash recall.
- Naturally bright scenes such as snow and sky reflections occasionally caused false positives.
- MobileNetV2 reduced false positives by learning richer feature representations.
- The project demonstrated how small datasets can encourage shortcut learning and dataset bias.
- Transfer learning improved feature robustness but introduced a precision-recall tradeoff.

---

# Error Analysis

Misclassified images were primarily:

- Snow scenes
- Bright sky reflections
- Water reflections

These images shared luminance characteristics similar to flash artifacts, causing confusion for the CNN.

This highlighted the importance of:

- Dataset diversity
- Context-aware feature extraction
- Robust representation learning

---

# Future Improvements

- Increase dataset diversity
- Fine-tune MobileNetV2 layers
- Add Grad-CAM explainability
- Deploy using Streamlit
- Expand dataset with varied environmental lighting conditions

---

# Project Learnings

Through this project, the following concepts were explored:

- CNN architecture design
- Transfer learning
- Data augmentation
- Overfitting
- Dataset bias
- Shortcut learning
- Precision-recall tradeoffs
- Error analysis

---

# Author

Bhargavi Reddy
