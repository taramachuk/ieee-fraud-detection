# IEEE-CIS Fraud Detection — End-to-End Exploratory Data Analysis

## 📌 Project Overview

This project presents a structured, production-oriented Exploratory Data Analysis (EDA) of the IEEE-CIS Fraud Detection dataset.

The objective is to analyze transactional data under severe class imbalance and uncover statistically meaningful fraud risk signals, while emphasizing:

- Data quality auditing
- Missingness as signal
- Class imbalance diagnostics
- Temporal drift analysis
- Feature interaction structure
- Modeling implications

This repository is designed to reflect real-world Data Science and Machine Learning workflows rather than a Kaggle-style competition notebook.

---

## 🎯 Problem Statement

Fraud detection is a binary classification problem:

- **Target variable:** `isFraud`
- **Goal:** Identify fraudulent transactions
- **Challenge:** Severe class imbalance (~3–4% fraud rate)

In real-world systems:

- False Negatives → Financial loss  
- False Positives → Customer friction  

This project explores the statistical structure of fraud signals and discusses implications for model design and validation.

---

## 📂 Repository Structure

```
ieee-fraud-detection/
│
├── data/
│   ├── raw/           # (Not included in repo)
│   └── processed/
│
├── notebooks/
│   ├── 01_data_loading.ipynb
│   ├── 02_data_audit.ipynb
│   ├── 03_target_analysis.ipynb
│   ├── 04_feature_analysis.ipynb
│   ├── 05_temporal_analysis.ipynb
│   ├── 06_modeling_preview.ipynb
│
├── src/
│   ├── config.py
│   ├── utils.py
│
├── reports/
│   └── figures/
│
├── requirements.txt
└── README.md
```

---

## 📊 Dataset

This project uses the IEEE-CIS Fraud Detection dataset available on Kaggle:

🔗 https://www.kaggle.com/competitions/ieee-fraud-detection

Due to GitHub file size limitations and data governance practices, raw datasets are **not included** in this repository.

### How to Use the Dataset

1. Download the competition data from Kaggle.
2. Place the following files in:

```
data/raw/
```

Required files:

- `train_transaction.csv`
- `train_identity.csv`
- (optional) `test_transaction.csv`
- (optional) `test_identity.csv`

---

## 🔎 Key Analysis Components

### 1. Data Audit
- Feature type breakdown
- Missingness profiling
- Cardinality analysis
- Memory optimization
- Leakage risk inspection

### 2. Target-Centric Analysis
- Class imbalance diagnostics
- Fraud rate distribution
- Fraud rate over time
- Statistical separation analysis (KS-statistic)

### 3. Feature Structure Exploration
- Correlation clustering
- Multicollinearity analysis
- Dimensionality reduction (PCA / UMAP)
- Interaction discovery

### 4. Temporal Drift Analysis
- Fraud rate drift over time
- Feature stability comparison (early vs late)
- Discussion of validation strategy
- Justification for time-based split

### 5. Modeling Preview
- Baseline Logistic Regression
- Tree-based model (LightGBM)
- PR-AUC evaluation
- Feature importance
- SHAP interpretation

---

## ⚙️ Installation

Create a virtual environment and install dependencies:

```bash
pip install -r requirements.txt
```

Main libraries used:

- pandas
- numpy
- scikit-learn
- lightgbm
- shap
- matplotlib
- seaborn
- missingno
- scipy
- umap-learn

---

## 📈 Evaluation Philosophy

Because fraud detection is highly imbalanced:

- Accuracy is not meaningful.
- ROC-AUC alone is insufficient.
- PR-AUC is emphasized.
- Time-based validation is used to avoid leakage.

---

## 🧠 Production Considerations Discussed

- Data drift
- Concept drift
- Threshold tuning
- Cost-sensitive evaluation
- Calibration
- Monitoring strategy

---

## 🚀 Project Goals

This project aims to demonstrate:

- Statistical reasoning
- Proper ML validation discipline
- Data engineering awareness
- Feature interpretation ability
- Business framing of ML systems

---

## 📬 Author

Tara Machuk  
Data Science / Machine Learning

---

When you paste this into GitHub:

- Make sure `.gitignore` excludes `data/`
- Push again
- Confirm repo is clean