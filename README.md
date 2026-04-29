# Brain Tumor Segmentation using Attention U-Net (BraTS 2020)

**Developer:** Shalini Das

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Shalini%20Das-blue?logo=linkedin)](https://www.linkedin.com/in/shalini-d-b94919320/)
[![GitHub](https://img.shields.io/badge/GitHub-dshalini11-black?logo=github)](https://github.com/dshalini11)

---

## Overview

This project implements an **Attention U-Net** deep learning model for automatic brain tumor segmentation using the **BraTS 2020** (Brain Tumor Segmentation) dataset. The model learns to segment tumor regions from multi-modal MRI scans, helping in the analysis and diagnosis of brain tumors.

---

## Dataset

- **Source:** [BraTS 2020 Dataset – Training & Validation (Kaggle)](https://www.kaggle.com/datasets/awsaf49/brats20-dataset-training-validation)
- **Modalities used:**
  - FLAIR
  - T1
  - T1CE (T1 Contrast Enhanced)
  - T2
  - Segmentation mask (Ground Truth)
- **Format:** NIfTI (`.nii`) files
- **Patients used for training:** First 20 patients from the training set

---

## Project Structure

```
Brats_Brain_Tumor.ipynb   # Main Jupyter Notebook
README.md                 # Project documentation
```

---

## Workflow

### 1. Data Loading & Preprocessing
- Load multi-modal NIfTI MRI scans for each patient using `nibabel`
- Stack all 5 modalities (FLAIR, T1, T1CE, T2, Segmentation) per patient
- Convert data to `int16` and transpose to shape `(H, W, D, Channels)`

### 2. Data Concatenation
- Concatenate modality data across patients along the 0th axis
- Resulting combined shape: `(4800, 240, 155, 5)`
- Separate T1 modality and ground truth labels for model input/output

### 3. Visualization
- Visualize axial slices across all 5 modalities for a selected patient using `matplotlib`

### 4. Train / Validation / Test Split
- **80% Training**, **10% Validation**, **10% Test**
- Split performed using `sklearn.model_selection.train_test_split`

### 5. Image Resizing
- All images resized to `(128, 128, 1)` using `skimage.transform.resize` with `anti_aliasing=True`

### 6. Attention U-Net Model
The model follows an encoder-decoder (U-Net) architecture with skip connections:

| Block | Filters |
|-------|---------|
| Encoder Layer 1 | 64 |
| Encoder Layer 2 | 128 |
| Encoder Layer 3 | 256 |
| Encoder Layer 4 | 512 |
| Bottleneck | 1024 |
| Decoder Layer 1 | 512 |
| Decoder Layer 2 | 256 |
| Decoder Layer 3 | 128 |
| Decoder Layer 4 | 64 |
| Output | 1 (sigmoid) |

- **Optimizer:** Adam
- **Loss Function:** Binary Cross-Entropy
- **Epochs:** 5
- **Batch Size:** 8

### 7. Training & Learning Curves
- Model trained on resized training set with validation monitoring
- Learning curves plotted for both **accuracy** and **loss** (training vs. validation)

### 8. Evaluation
- Model evaluated on the test set reporting **Test Loss** and **Test Accuracy**
- Extended evaluation using per-class metrics:
  - Intersection over Union (IoU)
  - Dice Coefficient
  - Precision
  - Recall
  - F1 Score
- Metrics computed for 4 tumor sub-regions (background + 3 tumor classes)

---

## Libraries & Dependencies

| Library | Purpose |
|---------|---------|
| `numpy` | Numerical operations |
| `pandas` | Data handling |
| `matplotlib` | Visualization |
| `tensorflow` / `keras` | Deep learning model |
| `scikit-learn` | Train/test split |
| `nibabel` | Loading NIfTI MRI files |
| `opencv-python` (`cv2`) | Image processing |
| `scikit-image` | Image resizing & I/O |
| `nilearn` | Neuroimaging visualization |

---

## Hardware

- **Accelerator:** NVIDIA Tesla T4 GPU (Kaggle)
- **Runtime:** Python 3.10.14

---

## Results

### Dataset Shapes

| Split | X Shape | Y Shape |
|-------|---------|---------|
| Training | (2880, 240, 155) | (2880, 240, 155) |
| Validation | (960, 240, 155) | (960, 240, 155) |
| Test | (960, 240, 155) | (960, 240, 155) |

- Combined modalities array: `(4800, 240, 155, 5)`

---

### Training History (5 Epochs)

| Epoch | Train Accuracy | Train Loss | Val Accuracy | Val Loss |
|-------|---------------|------------|--------------|----------|
| 1 | 97.23% | 0.8086 | 98.59% | 0.0748 |
| 2 | 98.48% | 0.0905 | 98.63% | 0.0803 |
| 3 | 98.57% | 0.0792 | 98.63% | 0.0677 |
| 4 | 98.67% | 0.0634 | 98.63% | 0.0611 |
| 5 | 98.60% | 0.0619 | 98.63% | 0.0615 |

---

### Test Set Evaluation

| Metric | Value |
|--------|-------|
| Test Loss | 0.0628 |
| Test Accuracy | **98.59%** |

---

### Extended Evaluation Metrics

| Metric | Score |
|--------|-------|
| Accuracy | **99.02%** |
| Precision | **98.85%** |
| Sensitivity (Recall) | **99.02%** |
| Specificity | **99.62%** |

---

## Author

**Shalini Das**

- LinkedIn: [linkedin.com/in/shalini-d-b94919320](https://www.linkedin.com/in/shalini-d-b94919320/)
- GitHub: [github.com/dshalini11](https://github.com/dshalini11)
