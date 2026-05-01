# Image Classification with Convolutional Neural Networks

![TensorFlow](https://img.shields.io/badge/TensorFlow-Keras-orange?style=flat-square&logo=tensorflow)
![NumPy](https://img.shields.io/badge/NumPy-scientific%20computing-013243?style=flat-square&logo=numpy)
![CIFAR-10](https://img.shields.io/badge/Dataset-CIFAR--10-blue?style=flat-square)

---

## Overview

This project explores **Convolutional Neural Networks (CNNs)** for image classification through a progressive, experiment-driven approach. Rather than focusing solely on model implementation, it emphasizes **understanding model behavior**, identifying limitations, and iteratively improving performance.

---

## Dataset — CIFAR-10

The experiments are conducted on the **CIFAR-10** dataset, which consists of **60,000 RGB images** (32×32 pixels) distributed across 10 classes:

> airplane, automobile, bird, cat, deer, dog, frog, horse, ship, truck

Compared to simpler datasets (e.g., MNIST), CIFAR-10 introduces:
- **Color channels (RGB)**  
- **Higher visual complexity**  
- **Lower resolution constraints**

These factors make the task significantly more challenging and require more advanced modeling strategies.

---

## Methodology

The project follows a structured improvement pipeline:

### 1. Baseline Model
A simple CNN is used as a starting point to establish reference performance.

### 2. Architectural Improvements
- Increasing **width** (more filters)
- Increasing **depth** (more layers)

→ Improves feature representation capacity

### 3. Improving Generalization and Training Stability
- **Batch Normalization** → stabilizes training  
- **Dropout** → reduces overfitting  
- **Data Augmentation** → increases data diversity  

→ Improves robustness and generalization


---

## Key Results

| Model                          | Test Accuracy |
|-------------------------------|--------------|
| Baseline CNN                  | ~65%         |
| Wider / Deeper CNN            | ~75%         |
| + Regularization (BN + Dropout)| ~85%         |
| + Data Augmentation           | ~85% (more robust) |

---

## Key Insights

- CNN performance improves significantly through **iterative design and analysis**.
- Increasing model capacity alone is not sufficient — **regularization is essential**.
- Data augmentation improves **generalization**, even if it slows convergence.
- A performance plateau (~85%) suggests the need for **stronger feature extractors**, motivating transfer learning.

---

## Resources

### Articles & Documentation

- [CNN Explainer](https://poloclub.github.io/cnn-explainer/)  
  An interactive, visual walkthrough of how CNNs work — layers, filters, and activations brought to life in the browser. Ideal for building intuition before diving into the code.

- [The CIFAR-10 Dataset](https://www.cs.toronto.edu/~kriz/cifar.html)  
  The official page for the CIFAR-10 dataset — covers its composition, class definitions, and download instructions.
  
- [TensorFlow — Convolutional Neural Network tutorial](https://www.tensorflow.org/tutorials/images/cnn)  
  Official Keras tutorial for building a CNN on CIFAR-10 — directly relevant to Part 2 of this project.