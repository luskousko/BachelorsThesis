# EEG-Based Cognitive Load Detection in Drivers

**Author:** Lucia Kačmárová  
**Institution:** Faculty of Informatics and Information Technologies, Slovak University of Technology in Bratislava  
**Year:** 2026

ฅ^•ﻌ•^ฅ

This repository contains the implementation for a bachelor's thesis on detecting driver cognitive load from EEG signals using two methodologically distinct approaches: an interpretable feature-based classifier (XGBoost + SHAP) and a hybrid neural network (EEGConvBiGRU). Both models are evaluated using Leave-One-Subject-Out (LOSO) cross-validation on the CL-Drive dataset.

---

## Repository Structure

```
BachelorsThesis/
├── code/
│   ├── feature_outputs/          #outputs from the preprocessing notebook
│   │   ├── feature_df_full.pkl   #full feature dataset (all extracted features)
│   │   ├── X_feat_df.pkl         #feature dataset used for classification
│   │   ├── y.npy                 #binary labels (0 = low load, 1 = high load)
│   │   └── groups.npy            #subject identifiers for LOSO splitting
│   │
│   └── notebooks/
│       ├── preprocessing_feature_extraction.ipynb   #[1] Signal preprocessing + feature extraction + basic eda
│       ├── XGBoost_LOSO.ipynb                       #[2] XGBoost LOSO classification
│       └── CNNBiGRU_LOSO.ipynb                      #[3] CNN+BiGRU LOSO classification
│
├── data/
│   ├── EEG/                      #raw EEG recordings (not included in repository)
│   ├── Labels/                   #PAAS cognitive load labels
│   └── README_data.md            #instructions for downloading the CL-Drive dataset
│
├── figures/                      #output figures (SHAP plots, confusion matrices, training curves, mne visualisations...)
├── results/
│   ├── cnn/                      #per-fold CNN+BiGRU models (.pt) and metrics
│   └── xgb/                      #per-fold XGBoost models (.json) and metrics
├── environment.yml               #conda environment with pinned dependencies
└── README.md
```

---

## Notebook Execution Order

>  **Important:** Notebooks must be run in the order listed below. The preprocessing notebook generates intermediate files required by both classification notebooks.

| Step | Notebook | Description |
|------|----------|-------------|
| 1 | `preprocessing_feature_extraction.ipynb` | Loads raw EEG from CSV, applies MNE conversion, linear interpolation, baseline z-score normalization, sliding window segmentation, PAAS label assignment, and extracts 112 features (time-domain, frequency-domain, complexity). Outputs saved to `feature_outputs/`. |
| 2 | `XGBoost_LOSO.ipynb` | Loads feature outputs, runs 7-step per-fold preprocessing (variance filtering, correlation pruning, SelectKBest, stability filter), trains XGBoost with conservative regularization, performs threshold tuning, computes SHAP values, and exports results to `results/xgb/`. |
| 3 | `CNNBiGRU_LOSO.ipynb` | Loads raw EEG directly, applies bandpass (0.4–75 Hz) and notch (60 Hz) filtering, segments into 7-second windows with 75% overlap, trains EEGConvBiGRU end-to-end with early stopping and per-fold seed reset, and exports results to `results/cnn/`. |

---

## Setup

### 1. Download the dataset

See `data/README_data.md` for instructions on downloading the CL-Drive dataset. Raw EEG files must be placed in `data/EEG/` and label files in `data/Labels/` before running any notebook.

### 2. Create the conda environment

```bash
conda env create -f environment.yml
conda activate <env-name>
```

> Replace `<env-name>` with the name defined in the first line of `environment.yml` (mne_env)

### 3. Run the notebooks

Open the notebooks in JupyterLab or VS Code and run them in the order specified above.

---

## Models & Results

Trained models are saved after each LOSO fold:

- **XGBoost:** `results/xgb/xgb_fold_XX_<subject_id>.json`
- **CNN+BiGRU:** `results/cnn/cnn_fold_XX_<subject_id>.pt`

Summary metrics are available in:

- `results/xgb/xgb_summary.json` — aggregated XGBoost metrics (all folds + valid folds)
- `results/cnn/cnn_summary.json` — aggregated CNN+BiGRU metrics
- `results/xgb/xgb_per_fold_metrics.csv` — per-subject XGBoost results
- `results/cnn/cnn_per_fold_metrics.csv` — per-subject CNN+BiGRU results

---

## Key Results

| Model | Macro F1 (all folds) | Macro F1 (valid folds) | Aggregate Macro F1 |
|-------|---------------------|----------------------|-------------------|
| XGBoost | 0.542 ± 0.088 | 0.560 ± 0.084 | — |
| CNN+BiGRU | 0.500 ± 0.213 | 0.515 ± 0.228 | 0.583 |

Valid folds = subjects where the minority class represents ≥ 8% of test windows (17 out of 21 subjects).

---

## Reproducibility

All experiments are fully reproducible:

- **XGBoost:** fixed `RANDOM_STATE = 32` propagated to all pipeline components
- **CNN+BiGRU:** fixed `SEED = 31` with per-fold seed reset, deterministic cuDNN, and DataLoader worker seeding
- **Feature selection:** stability-filtered feature list (stability ≥ 0.40) is hardcoded into the pipeline — independent of fold-specific randomness
- **Dependencies:** pinned in `environment.yml`

---

## Dataset

This project uses the publicly available **CL-Drive** dataset:

> Angkan, P. et al. "Multimodal brain–computer interface for in-vehicle driver cognitive load measurement: dataset and baselines." *IEEE Transactions on Intelligent Transportation Systems*, vol. 25, no. 6, pp. 5949–5964, 2024.

GitHub: https://github.com/Prithila05/CL-Drive

Raw data is **not redistributed** in this repository. See `data/README_data.md` for download instructions.

---

## License

Source code is released for academic use. The CL-Drive dataset is subject to its own license — please refer to the original repository.
