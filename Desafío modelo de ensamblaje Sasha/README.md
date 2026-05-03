# Customer Churn Prediction - Telecom Industry

## Business Problem
Telecom companies lose revenue when customers cancel their services.  
This project aims to identify customers with high probability of churn so the company can take preventive retention actions.

---

## Objective
Build classification models to predict customer churn and compare ensemble techniques to improve performance.

---

## Models Used
- Decision Tree (base model)
- Decision Tree + GridSearchCV
- SMOTE (class balancing)
- Bagging Homogeneous
- Bagging Heterogeneous
- Random Forest
- Random Forest + Hyperparameter tuning

---

## Metrics Evaluated
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- ROC Curve
- AUC Score

---

## Key Findings
The best model was Random Forest:

- Accuracy: 93%
- F1-score (churn class): 0.73
- Low false positives
- Identified key churn drivers:
  - Day Minutes
  - Monthly Charge
  - Customer Service Calls
  - Overage Fee

---

## Business Impact
This model can help telecom companies:

- Reduce customer loss
- Improve retention campaigns
- Detect high-risk customers earlier
- Optimize customer service operations

---

## Tech Stack
Python  
Pandas  
NumPy  
Scikit-learn  
Seaborn  
Matplotlib  
Imbalanced-learn  

---