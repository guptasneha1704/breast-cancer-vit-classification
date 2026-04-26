# Breast Cancer Classification using Vision Transformer (ViT)

## Overview

This project focuses on classifying breast cancer histopathological images using deep learning techniques. A Vision Transformer (ViT)-based model is implemented using transfer learning and compared with a CNN-based ResNet50 model to evaluate performance.

---

## Objective

To develop and compare deep learning models for accurate classification of breast cancer images using the BreakHis dataset.

---

## Dataset

* Source: BreakHis (Breast Cancer Histopathological Dataset)
* Contains microscopic images of breast tumor tissue
* Used for classification of cancerous patterns

---

## Methodology

### Data Preprocessing

* Image resizing and normalization
* Data preparation using PyTorch DataLoader
* Handling dataset for training and validation

### Model Development

* Implemented a pre-trained Vision Transformer (ViT) using transfer learning
* Implemented ResNet50 for performance comparison

### Training Details

* Framework: PyTorch
* Loss Function: CrossEntropyLoss
* Optimizer: Adam

### Model Evaluation

* Evaluated using:

  * Accuracy
  * Precision
  * Recall
  * F1-score

---

## Results

| Model    | Validation Accuracy |
| -------- | ------------------- |
| ResNet50 | 97.72%              |
| ViT      | 93.36%              |

### Best Model

ResNet50 achieved the highest validation accuracy, outperforming the Vision Transformer model in this task.

---

## Technologies Used

* Python
* PyTorch
* Torchvision
* NumPy
* Matplotlib
* Scikit-learn

---

## Project Structure

* breast_cancer_vit.ipynb: Main notebook with training and evaluation
* Dataset: BreakHis histopathological dataset

---

## How to Run

1. Download the BreakHis dataset
2. Update dataset paths in the notebook
3. Run all cells sequentially

---

## Key Highlights

* Implemented Vision Transformer (ViT) using transfer learning
* Compared transformer-based and CNN-based architectures
* Achieved high accuracy with ResNet50 (97.72%)
* Worked on real-world medical imaging dataset

---

## Future Improvements

* Hyperparameter tuning for improved ViT performance
* Use of larger datasets for better generalization
* Deployment as a web application

---

## Author

Sneha Gupta
B.Tech Computer Science Student
Aspiring Data Analyst / Data Scientist
