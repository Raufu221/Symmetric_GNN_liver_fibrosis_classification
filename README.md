# Symmetric GNN-Based Multimodal Liver Fibrosis Classification

Official implementation for the paper:
**"Symmetric Graph Neural Network (GNN) Based Multimodal Liver Fibrosis Classification with Explainable AI"**


---

## 📓 View Notebooks in Google Colab

All 8 experiment notebooks include full training outputs and visualisations.
Click any link below to open directly in your browser — no installation required.

### Ultrasound Models (F0–F4, 5-class)

| Model | Description | Open in Colab |
|-------|-------------|---------------|
| GAT-DenseNet | Graph Attention Network + DenseNet-121 | [▶ Open Notebook](https://colab.research.google.com/drive/1bwrGMx-n5snk54RcmduHhnUDtfnFHiVI) |
| GCN-DenseNet | Graph Convolutional Network + DenseNet-121 | [▶ Open Notebook](https://colab.research.google.com/drive/1qHhs03fYs0zTD5-bj2keONpUeQDjygp7) |
| SGN-DenseNet | Spatial Graph Network + DenseNet-121 | [▶ Open Notebook](https://colab.research.google.com/drive/1OwViKRiitpMkysZmJM7CeAuWNejwIb96) |
| LGCN-DenseNet | Local Graph Conv Network + DenseNet-121 | [▶ Open Notebook](https://colab.research.google.com/drive/1tioFoiXZUOWvH-qB8DcD22wpRZh4yZMV) |

### MRI Models (F0–F3, 4-class)

| Model | Description | Open in Colab |
|-------|-------------|---------------|
| GAT-DenseNet | Graph Attention Network + DenseNet-121 | [▶ Open Notebook](https://colab.research.google.com/drive/1pHgX3n9pbivhHggDi4a_aCH0uk7ySukm) |
| GCN-DenseNet | Graph Convolutional Network + DenseNet-121 | [▶ Open Notebook](https://colab.research.google.com/drive/1JJVZ6LMdsD4nxrhd-5mG7I4DBjJJum7M) |
| SGN-DenseNet | Spatial Graph Network + DenseNet-121 | [▶ Open Notebook](https://colab.research.google.com/drive/1KfvODgWPllZElrv7jIZbG5VXoU5jVDAp) |
| LGCN-DenseNet | Local Graph Conv Network + DenseNet-121 | [▶ Open Notebook](https://colab.research.google.com/drive/18V2SK_pnZkuhedK5Rz2wq3O7s4jSBpBd) |

---

## 📁 Datasets

| Dataset | Modality | Source |
|---------|----------|--------|
| Liver Histopathology Fibrosis Ultrasound | B-mode Ultrasound | [Kaggle](https://www.kaggle.com/datasets/vibhingupta028/liver-histopathology-fibrosis-ultrasound-images) |
| CirrMRI600+ Liver MRI Fibrosis | T2-weighted MRI | [OSF](https://doi.org/10.17605/OSF.IO/CUK24) |

---

## 📊 Results Summary

| Model | Modality | Ensemble Accuracy | QWK |
|-------|----------|-------------------|-----|
| GAT-DenseNet | Ultrasound | 99.05% | 0.9982 |
| GCN-DenseNet | MRI | 99.26% | 0.9936 |

---

## ⚙️ Requirements
Python 3.9+
PyTorch >= 1.12
PyTorch Geometric
Albumentations
scikit-learn
numpy
pandas
matplotlib
