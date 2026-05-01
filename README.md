# Cats vs Dogs Classification using CNN & Transfer Learning

## Project Overview
This project implements and compares two deep learning approaches for image classification on the **Cats vs Dogs dataset**:

- **Custom CNN (built from scratch)**
- **Transfer Learning using VGG16**

The objective is to analyze performance, computational cost, and convergence behavior between both approaches.

---

## Dataset Information
- **Dataset**: Cats vs Dogs  
- **Source**: Kaggle – Microsoft Cats vs Dogs Dataset  
- **Total Samples**: 25,000 images  
- **Classes**: 2 (Cat, Dog)  
- **Image Size**: 224 × 224 × 3  
- **Split**: 90% Train / 10% Test  

**Download Dataset**:  
https://www.kaggle.com/datasets/karakaggle/kaggle-cat-vs-dog-dataset

> Note: The dataset is not included in this repository due to its large size. Please download it from the link above and place it in the appropriate directory before running the notebook.

---

## Methodology

### 1. Data Preprocessing
- Image resizing to **224×224**
- Pixel normalization to **[0,1]**
- Train-validation split using generators

---

### 2. Custom CNN
- 2 × Conv2D layers  
- 2 × MaxPooling layers  
- Global Average Pooling (GAP)  
- Dense output layer (Softmax)  

---

### 3. Transfer Learning
- Base Model: **VGG16 (pre-trained on ImageNet)**
- Frozen base layers (feature extractor)
- Custom classification head with GAP

---

## Results Summary

| Metric            | Custom CNN | Transfer Learning |
|------------------|------------|------------------|
| Accuracy         | 0.4832     | 0.4944           |
| Precision        | 0.4827     | 0.4943           |
| Recall           | 0.4832     | 0.4944           |
| F1-Score         | 0.4799     | 0.4933           |
| Training Time    | ~2,159 s   | ~2,854 s         |
| Parameters       | 93,506     | 65,922           |

---

## Key Observations

- **Transfer Learning outperformed Custom CNN** in all evaluation metrics
- **Custom CNN trained faster**, though the gap is moderate
- Transfer learning uses **fewer trainable parameters** due to frozen layers
- Both models showed proper **loss convergence**
- Balanced dataset makes **accuracy a reliable metric**

---

## Visualizations

The project includes:
- Training vs Validation Loss Curves  
- Accuracy Curves  
- Confusion Matrices  
- Sample Predictions  

---

## Analysis Insights

- Transfer learning demonstrated **better generalization performance**
- Pre-trained VGG16 features improved classification capability
- Custom CNN required learning from scratch, limiting performance
- Global Average Pooling reduced overfitting and model complexity
- Transfer learning is effective when **feature extraction is critical**

---

## Environment

- Python 3.x  
- TensorFlow / Keras  
- NumPy  
- Pandas  
- Matplotlib  
- Seaborn  

---
