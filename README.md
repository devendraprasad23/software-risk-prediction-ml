# 🛡️ Software Risk Prediction System

![Python](https://img.shields.io/badge/Python-3.10-blue?style=flat&logo=python)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-ML-orange?style=flat&logo=scikit-learn)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=flat)
![Accuracy](https://img.shields.io/badge/Accuracy-92.07%25-success?style=flat)

> Final Year Project — Predicting software design phase risks using Machine Learning

---

## 📌 Overview

A machine learning system that analyzes survey responses from software professionals and predicts whether **risk factors in the software design phase** will cause project problems.

Built using a **Random Forest Classifier** with hyperparameter tuning and class imbalance handling.

---

## ⚙️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python | Core language |
| Pandas / NumPy | Data preprocessing |
| Scikit-learn | ML model (Random Forest + GridSearchCV) |
| imbalanced-learn | SMOTE for class imbalance |
| Matplotlib | Accuracy visualization |
| Joblib | Model saving/loading |

---

## 📊 Dataset

- **100 survey responses** from software professionals
- **64 features** covering 7 risk categories:

| Category | Features |
|----------|----------|
| Requirements Document | RD1 – RD8 |
| Architectural Design | AD1 – AD8 |
| Programming Language | PL1 – PL8 |
| Physical Model | PM1 – PM7 |
| Verifying Design | VD1 – VD7 |
| Specifying Design | SD1 – SD9 |
| Documenting Design | DD1 – DD8 |

---

## 🤖 Model Performance

| Metric | Value |
|--------|-------|
| Optimized Accuracy | **92.07%** |
| Class Imbalance Handling | SMOTE |
| Hyperparameter Tuning | GridSearchCV (cv=5) |
| Train/Test Split | 70% / 30% |

---

## 🚀 How to Run

**1. Clone the repository**
```bash
