# Online Shopper Purchase Intention Prediction

## Project Overview
A predictive analytics project investigating whether
online customers will complete a purchase based on
their website browsing behaviour.

The dataset consists of 12,330 online shopping
sessions with 17 original predictor variables.

## Business Objective
- Understand customer purchasing behaviour.
- Identify factors associated with online conversions.
- Explore predictive models to support marketing
  and sales decision-making.

## Technologies Used
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Jupyter Notebook

## Methodology
- Exploratory data analysis (EDA)
- Data quality assessment
- Correlation and conversion rate analysis
- One-hot encoding and feature scaling
- Logistic Regression
- Support Vector Machines (SVM)
- Gaussian Naive Bayes
- Stratified five-fold cross-validation
- Hyperparameter tuning using GridSearchCV
- Feature selection and model evaluation

## Model Performance

| Model (baseline) | Test accuracy | F1 score |
|---|---:|---:|
| Logistic Regression | 87.15% | 49.95% |
| Support Vector Machine | 87.47% | 49.59% |
| Gaussian Naive Bayes | 75.63% | 47.33% |

## Refined SVM Performance

| Metric | Test result |
|---|---:|
| Accuracy | 88.28% |
| Precision | 74.60% |
| Recall | 45.01% |
| F1 score | 56.15% |

## Key Findings
- Page values, product engagement and exit rates
  were associated with purchasing behaviour.
- SVM achieved the strongest F1 score after tuning
  among the three models.
- Feature selection improved SVM recall and F1
  relative to the original baseline model.

## Business Applications
- Customer conversion analysis
- Targeted marketing campaigns
- Customer behaviour analysis
- E-commerce optimisation
- Sales opportunity identification

## Limitations
Class imbalance and relatively low purchase recall
remain challenges. Further independent validation
is needed, including checking whether PageValues
is available before a purchase occurs.

## Dataset
The notebook requires the Online Shoppers
Purchasing Intention dataset
(online_shoppers_intention.csv).
