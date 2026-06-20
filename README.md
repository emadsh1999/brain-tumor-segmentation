# 🧠 Brain Tumor Segmentation from MRI Scans

Automatically detecting brain tumors from 3D MRI scans using a 2D U-Net 
trained on the BraTS 2020 dataset.

## What this project does
Takes a brain MRI scan as input and highlights the tumor region automatically,
trained to replicate expert doctor annotations.

## Dataset
BraTS 2020 — 369 patients, each with 4 MRI modalities (T1, T1ce, T2, FLAIR)
and expert tumor segmentation masks.

## Model
2D U-Net built with MONAI — a deep learning framework for medical imaging.
- Trained on: 10 patients, 300 slices
- Epochs: 10
- Final loss: 0.0763

## Results
| | |
|---|---|
| MRI + Tumor Overlay | Predictions vs Ground Truth |
| ![overlay](result.png) | ![predictions](prediction.png) |

## Loss Curve
![loss](loss_curve.png)

## Limitations & Next Steps
- Trained on a small subset (10/369 patients) — more data would improve results
- 10 epochs is a starting point — 200+ epochs used in research
- Next: train on full dataset, add 3D U-Net, compare Dice scores with literature

## How to run
Open the notebook in Google Colab:
1. Upload your kaggle.json
2. Run all cells in order

## Tools used
Python · PyTorch · MONAI · nibabel · NumPy · Matplotlib
