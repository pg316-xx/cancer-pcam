# 🧬 Cancer Detection in Histopathology Images (PCam)

An end-to-end deep learning framework for binary classification of metastatic cancer in histopathological image patches using PatchCamelyon (PCam). Features a two-stage transfer learning pipeline with **ResNet18**, comprehensive clinical evaluation metrics, and visual interpretability using **Grad-CAM**.

---

## 📌 Overview

Automated detection of cancerous tissue in histopathology slides can accelerate diagnostic workflows and reduce inter-observer variability. This project implements a robust machine learning pipeline designed around model reliability, proper dataset split isolation, and explainable AI (XAI).

* **Task**: Binary classification of 96×96 pixel histopathology patches (Metastatic Tissue vs. Normal).
* **Core Approach**: Transfer learning with ResNet18 utilizing a progressive two-stage unfreezing strategy.
* **Key Focus**: Clinically relevant metric evaluation (ROC-AUC, Precision-Recall) and visual validation via Grad-CAM heatmaps.

---

## 📊 Dataset

The model utilizes the **PatchCamelyon (PCam)** benchmark dataset, derived from the Camelyon16 challenge.

* **Dimensions**: 96 × 96 × 3 (RGB)
* **Format**: HDF5 (`.h5`)
* **Label**: `1` for tumor patch (contains metastasis in central 32×32 region), `0` for normal patch.
* **Splits**: Distinct train, validation, and test splits (test set strictly reserved for final performance assessment).

---

## 🧠 Model Architecture & Training Strategy

### 🔹 Stage 1: Baseline CNN
Custom multi-layer CNN (Conv → BatchNorm → ReLU → MaxPool) to validate input pipelines, check memory footprint, and set a baseline benchmark.

### 🔹 Stage 2: Fine-Tuned ResNet18
* **Stage 2A (Feature Extraction)**: Freeze the ResNet18 feature extractor; train only the updated classification head using Binary Cross-Entropy loss.
* **Stage 2B (Fine-Tuning)**: Unfreeze deep layers and fine-tune end-to-end with low learning rates ($10^{-4} \rightarrow 10^{-5}$).

---

## 🔁 Data Preprocessing & Augmentation

Histopathology patches are invariant to orientation, allowing heavy spatial augmentation without changing semantic meaning:

* **Training Transforms**:
  * Random Horizontal & Vertical Flips
  * 90° Rotations (0°, 90°, 180°, 270°)
  * Additive Gaussian Noise
  * ImageNet Normalization
* **Validation & Testing**:
  * Normalization only (prevents data leakage and ensures deterministic metrics)

---

## 📈 Performance & Results

Tested on unseen test dataset patches using the Stage 2 fine-tuned ResNet18 model:

| Metric | Score |
| :--- | :--- |
| **ROC-AUC** | **0.923** |
| **Accuracy** | **81.0%** |
| **Precision** | **0.954** |
| **Recall (Sensitivity)** | **0.652** |
| **F1-Score** | **0.775** |

### 🔹 Confusion Matrix

| | Predicted Normal | Predicted Tumor |
| :--- | :--- | :--- |
| **Actual Normal** | 15,874 | 517 |
| **Actual Tumor** | 5,698 | 10,679 |

* **High Precision (0.954)**: Exceptionally low false-positive rate (517 normal patches misclassified as tumor).
* **Clinical Trade-off**: Recall (0.652) reflects strict thresholding; further threshold adjustment can optimize sensitivity depending on diagnostic priorities.

---

## 🔍 Model Interpretability (Grad-CAM)

To ensure the model learns relevant biological structures rather than background artifacts, **Grad-CAM (Gradient-weighted Class Activation Mapping)** is applied to the final convolutional layer:

* **Nuclei Density**: High activation directly over regions with high cell packing and pleomorphism.
* **Boundary Focus**: Clear attention gradients along tumor–normal tissue interfaces.
* **Artifact Resistance**: Zero model attention on slide artifacts or blank regions.

---

## 📁 Project Structure

```text
cancer_pcam/
├── data/
│   └── raw/               # Local dataset directory (.h5 files)
├── src/
│   ├── dataloader.py      # HDF5 custom PyTorch Dataset & DataLoader
│   ├── transforms.py      # Augmentation and preprocessing pipelines
│   ├── model.py           # Custom CNN & ResNet18 network definitions
│   ├── train.py           # Training loops, loss calculation, & scheduling
│   └── evaluation.py     # Metrics generation (AUC, Confusion Matrix, Grad-CAM)
├── notebooks/
│   └── exploration.ipynb  # EDA, training visualization, and Heatmaps
├── best_models/           # Saved checkpoints (.pth)
├── requirements.txt       # Dependencies
└── README.md              # Project documentation
