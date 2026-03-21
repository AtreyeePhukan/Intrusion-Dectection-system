# Intrusion Detection System (IDS) — Review & Comparative Analysis

> A comprehensive experimental study evaluating **40+ Machine Learning and Deep Learning algorithms** on the UNSW-NB15 dataset for binary classification of network traffic (Normal vs. Attack).

---

## Table of Contents

- [Project Overview](#project-overview)
- [Dataset](#dataset)
- [Code Description](#code-description)
- [Algorithms Evaluated](#algorithms-evaluated)
- [Metrics Computed](#metrics-computed)
- [Sample Data](#sample-data)
- [Sample Output](#sample-output)
- [How to Run](#how-to-run)
- [Dependencies](#dependencies)
- [Notes](#notes)
- [Author](#author)

---

## Project Overview

This project presents a **review and experimental validation** of Intrusion Detection Systems (IDS) using the [UNSW-NB15 dataset](https://research.unsw.edu.au/projects/unsw-nb15-dataset). A wide range of ML and DL algorithms are trained, tested, and compared across multiple performance dimensions including accuracy, speed, and robustness.

The primary goal is **comparative evaluation** — no single "best" model is assumed. Instead, the results provide actionable insights into which approaches are most suitable for real-world IDS deployment.

This work contributes as a **review paper with experimental validation** (currently unpublished academic work).

---

## Dataset

| Split | File |
|---|---|
| Training | `datasets/UNSW_NB_15_train_JA_SMOTE_ENN.csv` |
| Testing | `UNSW_NB_15_test_JA.csv` |

The datasets are stored in the `datasets/` folder. Training data has been pre-processed using balancing techniques:

- **SMOTE** — Synthetic Minority Over-sampling Technique
- **ENN** — Edited Nearest Neighbours
- **IPF** — Iterative Partitioning Filter

### Label Encoding

| Label | Class |
|---|---|
| `0` | Normal |
| `1` | Attack |

### Categorical Features

- `proto` — Network protocol
- `service` — Application-layer service
- `state` — Connection state

---

## Code Description

**Main script:** `UNSW_NB_15_Train_Test_Validation_60_20_20_ML_Algos.py`

The script performs the following steps:

1. **Loads** the selected dataset and **splits** it into Train / Test / Validation sets using a **60 / 20 / 20** ratio.
2. **Trains and evaluates** 40+ ML and DL algorithms.
3. **Computes** a comprehensive set of performance metrics for each algorithm.
4. **Saves** all metrics into a single CSV file for side-by-side comparison.
5. **Generates** confusion matrix plots (`.png`) for each algorithm.

---

## Algorithms Evaluated

### Classical Machine Learning

- Decision Tree, Logistic Regression, Random Forest, KNN, SVM
- Gradient Boosting, XGBoost, LightGBM
- Naive Bayes, Passive Aggressive Classifier, Ridge Classifier
- Nearest Centroid, Extra Trees
- Cost-sensitive learning methods

### Neural Networks (Shallow & Deep)

- ANN, DNN, CNN
- RNN variants: **LSTM**, **GRU**
- Feedforward Neural Networks
- Autoencoders
- Deep Belief Networks (DBN)
- Restricted Boltzmann Machines (RBM)
- Stochastic Gradient-based models

### Ensemble Methods

- Bagging, AdaBoost
- Cost-Sensitive Boosting Classifier (CSBC)
- Ensemble of Deep Learning Networks (EDLNs)

### Advanced / Hybrid Methods

- Domain Adversarial Neural Networks (DANN)
- Fuzzy C-Means Clustering
- Gaussian Mixture Models (GMM)
- Extreme Learning Machines (ELM)

---

## Metrics Computed

For each algorithm, the following metrics are recorded:

| Category | Metrics |
|---|---|
| **Classification** | Accuracy, Precision, Recall, F1-Score |
| **Robustness** | Balanced Accuracy, Cohen's Kappa, Matthews Correlation Coefficient |
| **Loss-based** | Hamming Loss, Zero-One Loss |
| **Similarity** | Jaccard Score |
| **Regression-style** | Mean Absolute Error (MAE), RMSE, R² Score |
| **Timing** | Training Time (sec), Prediction Time (sec) |
| **Validation** | Validation Accuracy |

---

## Sample Data

First two rows of the dataset:

```csv
srcip,sport,dstip,dsport,proto,state,dur,sbytes,dbytes,attack_cat,label
149.171.126.14,513,175.45.176.3,21,tcp,FIN,0,20,40,Normal,0
175.45.176.2,49154,149.171.126.6,80,tcp,CON,1,500,1000,Generic,1
```

---

## Sample Output

Excerpt from the generated metrics CSV:

```csv
algo vs matrices,time to train(sec),time to predic(sec),accuracy_score,precision_score,recall_score,f1_score,val accuracy
Random Forest,12.45,0.56,0.957,0.955,0.958,0.956,0.954
XGBoost,14.21,0.62,0.962,0.961,0.963,0.962,0.960
CNN,320.54,2.35,0.971,0.972,0.971,0.971,0.969
```

_Example output filename:_
`UNSW_NB_15_train_JA_SMOTE_ENN_Train_Test_Validation_60_20_20_Metrics_output.csv`

---

## How to Run

### 1. Prepare the Dataset

Place all dataset files inside the `datasets/` folder:

```
datasets/
├── UNSW_NB_15_train_JA_SMOTE_ENN.csv
├── UNSW_NB_15_train_JA_SMOTE_IPF.csv
└── UNSW_NB_15_test_JA.csv
```

### 2. Select Dataset Variant

Open the main script and choose your desired pre-processing variant:

```python
# In UNSW_NB_15_Train_Test_Validation_60_20_20_ML_Algos.py
# Toggle between SMOTE_ENN or SMOTE_IPF dataset
dataset_path = "datasets/UNSW_NB_15_train_JA_SMOTE_ENN.csv"
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Script

```bash
python UNSW_NB_15_Train_Test_Validation_60_20_20_ML_Algos.py
```

### 5. Collect Outputs

After execution, the following files will be generated:

```
outputs/
├── UNSW_NB_15_..._Metrics_output.csv   # Full metrics comparison table
├── confusion_matrix_RandomForest.png    # Confusion matrix per algorithm
├── confusion_matrix_XGBoost.png
├── confusion_matrix_CNN.png
└── ...
```

---

## Dependencies

Install all required packages using:

```bash
pip install -r requirements.txt
```

| Library | Purpose |
|---|---|
| `numpy`, `pandas` | Data handling |
| `scikit-learn` | Classical ML algorithms & metrics |
| `xgboost`, `lightgbm` | Gradient boosting frameworks |
| `tensorflow`, `keras` | Deep learning models |
| `matplotlib`, `seaborn` | Visualization & confusion matrices |
| `scikit-fuzzy` | Fuzzy C-Means clustering |

---

## Notes

- The base datasets and partial code were received during internship work. This project **customizes and significantly extends** them for a comprehensive IDS review.
- The majority of the training, testing, and algorithm implementations were **added independently** for the purpose of finding the best-performing algorithm for IDS.
- This project is part of an **academic review paper** (currently unpublished).
- No single "best" model is assumed — the goal is holistic, empirical comparison across diverse algorithmic families.

---

## Author

**Atreyee Phukan**

_Academic project — Intrusion Detection System Review Paper (unpublished)_
