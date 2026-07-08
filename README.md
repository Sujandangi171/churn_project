# Telco Customer Churn Prediction

## Project Overview

This project predicts whether a telecom customer is likely to churn (leave the service) using machine learning classification algorithms.

The goal is to help telecom companies identify customers at risk of leaving so they can take proactive retention measures.

---

## Dataset

- Dataset: Telco Customer Churn
- Total Records: 7,043
- Features: 21
- Target Variable: `Churn`

After data cleaning, the final dataset contained **7,032** records.

---

## Problem Statement

Customer churn is one of the biggest challenges for telecom companies.

The objective of this project is to build a machine learning model that can predict customer churn based on customer demographics, account information, and subscribed services.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

---

## Project Workflow

1. Data Loading
2. Data Cleaning
3. Exploratory Data Analysis (EDA)
4. Data Preprocessing
5. Feature Encoding
6. Feature Scaling
7. Train-Test Split
8. Model Training
9. Model Comparison
10. Hyperparameter Tuning
11. Model Evaluation
12. Feature Importance Analysis

---

## Exploratory Data Analysis

The following analyses were performed:

- Missing value analysis
- Target variable distribution
- Numerical feature distributions
- Categorical feature analysis
- Churn vs Features analysis
- Outlier detection

---

## Models Trained

The following machine learning models were compared:

- Logistic Regression
- Decision Tree
- Random Forest
- K-Nearest Neighbors (KNN)
- Support Vector Machine (SVM)
- Naive Bayes
- Gradient Boosting

---

## Model Performance

| Model | Accuracy | F1 Score |
|--------|---------:|----------:|
| Logistic Regression | **80.4%** | **0.609** |
| Gradient Boosting | 79.5% | 0.580 |
| Random Forest | 78.8% | 0.563 |
| SVM | 78.7% | 0.551 |
| KNN | 75.3% | 0.535 |
| Decision Tree | 71.6% | 0.463 |
| Naive Bayes | 64.5% | 0.564 |

**Best Model:** Logistic Regression

---

## Feature Importance

The most influential features affecting customer churn were:

- Customer Tenure
- Total Charges
- Two-Year Contract
- Fiber Optic Internet Service
- One-Year Contract
- Online Security
- Tech Support
- Electronic Check Payment Method

---

## Key Business Insights

- Customers with shorter tenure are more likely to churn.
- Month-to-month contracts have the highest churn rate.
- Two-year contracts significantly reduce churn.
- Customers using Fiber Optic internet tend to churn more frequently.
- Customers with Online Security and Tech Support are less likely to churn.
- Electronic Check payment method is associated with higher churn.

---

## Results

The Logistic Regression model achieved:

- Accuracy: **80.4%**
- Precision: **64.8%**
- Recall: **57.5%**
- F1 Score: **60.9%**

---

## Future Improvements

- Hyperparameter tuning using RandomizedSearchCV
- XGBoost
- LightGBM
- CatBoost
- SMOTE for class imbalance
- Model deployment using Flask or Streamlit

---

## How to Run

```bash
git clone https://github.com/Sujandangi171/churn_project.git

cd telco-churn-prediction

pip install -r requirements.txt

python main.py
```

---

## Project Structure

```
Telco-Churn-Prediction/
│
├── data/
│   └── telco_churn.csv
│
├── notebooks/
│   └── churn_analysis.ipynb
│
├── models/
│   └── logistic_regression.pkl
│
├── README.md
│
└── requirements.txt
```

---

## Author

Sujan
