# 🧬 Cancer Detection in Histopathology Images (PCam)

![Python](https://img.shields.io/badge/Python-3.9-blue)
![PyTorch](https://img.shields.io/badge/PyTorch-Deep%20Learning-orange)
![Status](https://img.shields.io/badge/Project-Research%20Prototype-green)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

Deep learning pipeline for **binary classification of histopathology image patches** to detect cancer using the **PatchCamelyon (PCam) dataset**.

This project focuses not only on model accuracy but also on **robust evaluation and interpretability**, which are essential requirements in **medical AI systems**.

---

# 📌 Overview

Histopathology image analysis plays an important role in **early cancer detection**.
This project implements an **end-to-end deep learning pipeline** that classifies image patches as **tumor or normal tissue**.

Key features of the project:

* Binary classification of histopathology patches
* Two-stage training pipeline
* Transfer learning using ResNet18
* Model interpretability using Grad-CAM
* Clinically meaningful evaluation metrics

---

# 📊 Dataset

**PatchCamelyon (PCam)**

* Derived from the **Camelyon16 dataset**
* Large-scale dataset of histopathology image patches
* Used for tumor detection research

Dataset properties:

Image size:
96 × 96 × 3

Task:
Binary classification *(Tumor / Normal)*

Format:
HDF5 (.h5)

Dataset split:

* Training set
* Validation set
* Test set *(never used during training)*

---

# 🧠 Model Architecture

The training pipeline is implemented in **two stages**.

## Stage 1 — Baseline CNN

A custom convolutional neural network was implemented to validate the pipeline.

Architecture pattern:

Convolution → BatchNorm → ReLU → Pooling

Purpose:

* Validate preprocessing pipeline
* Test training loop
* Establish baseline performance

---

## Stage 2 — Fine-tuned ResNet18

Transfer learning using **ResNet18 pretrained on ImageNet**.

Modifications:

* Final fully connected layer replaced
* Output adapted for binary classification

Fine-tuning strategy:

**Stage 2A**

Freeze backbone and train classifier head.

**Stage 2B**

Unfreeze deeper layers and fine-tune end-to-end.

This approach allows the model to adapt to histopathology features while preserving pretrained knowledge.

---

# 🔁 Data Preprocessing & Augmentation

## Training augmentations

* Random horizontal flips
* Random vertical flips
* 90° rotations *(safe for histopathology)*
* Gaussian noise
* Normalization

## Validation & Test

Only normalization is applied.

This ensures:

* No data leakage
* Fair model evaluation

---

# 📈 Evaluation Metrics

Performance is measured using metrics relevant to medical ML systems.

Metrics used:

* ROC-AUC
* Accuracy
* Precision
* Recall (Sensitivity)
* F1-score
* Confusion Matrix

---

# 📊 Final Test Performance

*(Stage 2 — ResNet18)*

| Metric    | Score     |
| --------- | --------- |
| ROC-AUC   | **0.923** |
| Accuracy  | 0.810     |
| Precision | 0.954     |
| Recall    | 0.652     |
| F1 Score  | 0.775     |

Confusion Matrix

[[15874   517]
[ 5698 10679]]

High ROC-AUC indicates strong discriminative ability of the model.

Precision-recall tradeoffs are discussed from a **clinical perspective**, where minimizing false positives and false negatives is critical.

---

# 🔍 Model Interpretability (Grad-CAM)

To understand model decision making, **Grad-CAM** visualization is applied to the final convolutional layers.

Observed behaviors:

* Focus on nuclei-dense regions
* Attention near tumor–normal boundaries
* Minimal reliance on background artifacts

Interpretability improves **trust and transparency**, which are essential for medical AI systems.

---

# 🧪 Training Strategy

Training configuration:

Loss Function
Binary Cross Entropy

Optimizer
Adam

Regularization Techniques

* Learning rate scheduling
* Early stopping based on validation ROC-AUC
* Best model checkpointing

Training was performed locally on **CPU**, demonstrating efficient resource usage despite dataset scale.

---

# ⚠️ Limitations

* Patch-level classification *(not whole-slide inference)*
* No multi-instance learning (MIL)
* No clinical validation

This project is intended for **research and educational purposes**.

---

# 🛠️ Tech Stack

* Python
* PyTorch
* Torchvision
* NumPy
* OpenCV
* Matplotlib
* Jupyter Notebook

---

# 📁 Project Structure

```
cancer_pcam/
│
├── data/
│   └── raw/
│
├── src/
│   ├── dataloader.py
│   ├── transforms.py
│   ├── model.py
│   ├── train.py
│   └── evaluation.py
│
├── notebooks/
│   └── exploration.ipynb
│
├── best_models/
│
├── README.md
└── requirements.txt
```

---

# 🚀 Key Takeaways

* Built an end-to-end medical imaging ML pipeline
* Achieved **ROC-AUC > 0.92** on unseen test data
* Implemented proper evaluation methodology
* Integrated interpretability techniques (Grad-CAM)

Focus was placed on **correct ML engineering practices rather than shortcuts**.

---

# 📌 Disclaimer

This project is intended **for research and educational purposes only**.

It is **not a medical diagnostic system** and should not be used for clinical decision making.
