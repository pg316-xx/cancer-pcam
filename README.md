🧬 Cancer Detection in Histopathology Images (PCam)
📌 Overview

This project focuses on binary classification of histopathology image patches to detect the presence of cancer using deep learning.
We use the PatchCamelyon (PCam) dataset and develop a two-stage training pipeline with CNNs and transfer learning, achieving strong performance and interpretable results using Grad-CAM.

The goal is not just accuracy, but robust evaluation and model interpretability, which are critical in medical AI systems.

📊 Dataset

PatchCamelyon (PCam)

Image size: 96 × 96 × 3

Task: Binary classification (Tumor / Normal)

Format: HDF5 (.h5)

Large-scale histopathology dataset derived from Camelyon16

Dataset split:

Training set

Validation set

Test set (never used during training)

🧠 Model Architecture
🔹 Stage 1: Baseline CNN

Custom multi-layer CNN

Convolution → BatchNorm → ReLU → Pooling

Used to validate data pipeline, preprocessing, and metrics

🔹 Stage 2: Fine-tuned ResNet18

Backbone: ResNet18

Pretrained on ImageNet

Final fully connected layer replaced for binary classification

Two-phase fine-tuning:

Stage 2A: Freeze backbone, train classifier head

Stage 2B: Unfreeze deeper layers and fine-tune end-to-end

🔁 Data Preprocessing & Augmentation
Training:

Random horizontal & vertical flips

90° rotations (histopathology-safe)

Gaussian noise

Normalization

Validation & Test:

Only normalization (no augmentation)

This ensures no data leakage and fair evaluation.

📈 Evaluation Metrics

The model is evaluated using clinically relevant metrics:

ROC-AUC

Accuracy

Precision

Recall (Sensitivity)

F1-score

Confusion Matrix

Final Test Performance (Stage 2 – ResNet18)
ROC-AUC      : 0.923
Accuracy     : 0.810
Precision    : 0.954
Recall       : 0.652
F1-score     : 0.775

Confusion Matrix:
[[15874   517]
 [ 5698 10679]]


High AUC indicates strong discriminative ability, while precision–recall trade-offs are discussed as part of clinical considerations.

🔍 Model Interpretability (Grad-CAM)

To understand what the model learns, Grad-CAM is applied to the final convolutional layers.

Grad-CAM visualizations show:

Focus on nuclei-dense regions

Attention near tumor–normal boundaries

No reliance on background artifacts

This improves trust and transparency, which are essential for medical AI.

🧪 Training Strategy

Binary Cross Entropy loss

Adam optimizer

Learning rate scheduling

Early stopping based on validation AUC

Best model checkpointing

Training was performed locally on CPU due to dataset size constraints, demonstrating efficient resource usage.

⚠️ Limitations

Patch-level classification (not whole-slide inference)

No multi-instance learning (MIL)

Not clinically validated

Intended as a research / learning project, not a diagnostic tool

🛠️ Tech Stack

Python

PyTorch

Torchvision

NumPy

OpenCV

Matplotlib

Jupyter Notebook

📁 Project Structure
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

🚀 Key Takeaways

Built an end-to-end medical imaging pipeline

Achieved strong ROC-AUC (>0.92) on unseen test data

Implemented proper evaluation and interpretability

Focused on correct ML practices, not shortcuts

📌 Disclaimer

This project is for educational and research purposes only and is not intended for clinical use