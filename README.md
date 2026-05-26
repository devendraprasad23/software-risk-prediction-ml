# software-risk-prediction-ml
Final Year Project – Software Risk Prediction using Machine Learning
# Software Risk Prediction System

A machine learning model that predicts whether software design phase 
risk factors will cause project problems.

## Tech Stack
- Python, Scikit-learn, Pandas, NumPy
- Random Forest Classifier with GridSearchCV
- SMOTE for class imbalance handling

## Dataset
100 survey responses from software professionals covering:
- Requirements Document risks (RD1–RD8)
- Architectural Design risks (AD1–AD8)
- Programming Language risks (PL1–PL8)
- Physical Model risks (PM1–PM7)
- Verifying Design risks (VD1–VD7)
- Specifying Design risks (SD1–SD9)
- Documenting Design risks (DD1–DD8)

## Model Performance
- Optimized Accuracy: 92.07%
- Handles class imbalance via SMOTE
- Hyperparameter tuning via GridSearchCV

## How to Run
1. Install dependencies: `pip install -r requirements.txt`
2. Run: `python software_risk_prediction.py`
3. Enter the prompted inputs to get a prediction
