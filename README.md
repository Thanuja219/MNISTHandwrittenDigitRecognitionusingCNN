# MNISTHandwrittenDigitRecognitionusingCNN

# 🔢 Handwritten Digit Recognition using CNN

A deep learning project built with **TensorFlow** and **Keras** to recognize handwritten digits (0–9) from the **MNIST dataset**.  
This model uses a **Convolutional Neural Network (CNN)** architecture to achieve high accuracy in classifying handwritten digits.

---

## 📘 Overview

This project demonstrates the application of **Convolutional Neural Networks (CNNs)** for image classification tasks.  
The goal is to train a model capable of identifying handwritten digits from grayscale 28×28 pixel images with minimal error.

The model is trained on the **MNIST dataset**, which contains **70,000 labeled images** of handwritten digits.

---

## 🔍 Model Summary

| Layer (type) | Output Shape | Parameters |
|---------------|--------------|-------------|
| Conv2D (64 filters, 2×2) | (28, 28, 64) | 320 |
| MaxPooling2D | (14, 14, 64) | 0 |
| Dropout (0.3) | (14, 14, 64) | 0 |
| Conv2D (32 filters, 2×2) | (14, 14, 32) | 8,224 |
| MaxPooling2D | (7, 7, 32) | 0 |
| Dropout (0.3) | (7, 7, 32) | 0 |
| Flatten | (1568) | 0 |
| Dense (256) | (256) | 401,664 |
| Dropout (0.5) | (256) | 0 |
| Dense (10) | (10) | 2,570 |
| **Total Params** | **≈ 412,778** |  |

---

## ⚙️ Technologies Used

- **Python 3.x**
- **TensorFlow / Keras** – Deep Learning framework
- **NumPy / Pandas** – Data handling
- **Matplotlib / Seaborn** – Visualization
- **scikit-learn** – Evaluation metrics

---

