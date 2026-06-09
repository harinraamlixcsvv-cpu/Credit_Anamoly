# Credit Anomaly Detector

## Overview

Credit Anomaly Detector is a machine learning system designed to identify potentially fraudulent credit card transactions from highly imbalanced financial datasets.

The project focuses on detecting rare fraudulent activities while minimizing false positives, a common challenge in real-world financial systems where fraud cases typically account for less than 1% of total transactions.

---

## Problem Statement

Financial institutions process millions of transactions every day.

Traditional rule-based systems often struggle to identify new fraud patterns while maintaining low false-positive rates.

This project aims to build a scalable anomaly detection pipeline capable of identifying suspicious transactions using machine learning techniques.

---

## Dataset

Dataset Source:
- Kaggle Credit Card Fraud Detection Dataset

Dataset Statistics:
- 284,807 transactions
- 492 fraudulent transactions
- Fraud rate: 0.172%

Challenges:
- Extreme class imbalance
- Privacy-preserved feature set
- High cost of false negatives

---

## Features

### Data Processing

- Missing value handling
- Feature scaling
- Exploratory Data Analysis
- Class imbalance analysis

### Fraud Detection Models

Implemented and evaluated:

- Random Forest Classifier
- Logistic Regression
- XGBoost (optional)
- Isolation Forest (optional)

### Imbalance Handling

- SMOTE Oversampling
- Random Undersampling
- Stratified Train-Test Splits

### Evaluation Metrics

Accuracy alone is insufficient for fraud detection.

Models were evaluated using:

- Precision
- Recall
- F1 Score
- ROC-AUC
- Confusion Matrix

---

## Project Pipeline

```text
Raw Transactions
        ↓
Data Cleaning
        ↓
Feature Engineering
        ↓
Class Rebalancing
        ↓
Model Training
        ↓
Fraud Prediction
        ↓
Performance Evaluation
```

---

## Technology Stack

### Machine Learning

- Scikit-Learn
- XGBoost

### Data Processing

- Pandas
- NumPy

### Visualization

- Matplotlib
- Seaborn

### Development

- Python
- Jupyter Notebook

---

## Results

Best Model:
- Random Forest Classifier

Performance:
- Accuracy: 99.9%
- High Recall on Fraudulent Transactions
- Strong ROC-AUC Performance

Note:
Due to severe class imbalance, Precision, Recall, and F1 Score were prioritized over raw accuracy.

---

## Future Improvements

### Version 2.0

- Real-time transaction monitoring
- Explainable AI using SHAP
- Streaming fraud detection
- Autoencoder-based anomaly detection

### Version 3.0

- Production deployment with FastAPI
- Dashboard for fraud alerts
- Live transaction scoring

---

## Key Learnings

- Handling highly imbalanced datasets
- Fraud detection workflow design
- Model evaluation beyond accuracy
- Practical challenges in financial anomaly detection

---

## Project Status

Current Version:
v1.0

Status:
Completed

Type:
Machine Learning / Anomaly Detection
