# Heart-Disease-Prediction
Heart Disease Prediction using Machine Learning and Exploratory Data Analysis
# Heart Disease Prediction Using Machine Learning

## Project Overview

This project aims to predict the presence of heart disease using machine learning algorithms and patient medical data.

**Domain:** Healthcare  
**Project ID:** PRCP-1016  
**Project Grade:** A

## Dataset

- Total patient records: 180
- Predictor features: 13
- Target variable: heart_disease_present
- Problem type: Binary Classification

Dataset source: [DrivenData – Machine Learning with a Heart](https://www.drivendata.org/competitions/54/machine-learning-with-a-heart/page/107/)

## Project Workflow

1. Data collection and integration
2. Data cleaning and outlier analysis
3. Exploratory data analysis
4. Feature encoding and scaling
5. Stratified train-test splitting
6. Machine learning model building
7. Cross-validation
8. Hyperparameter tuning
9. Model evaluation and comparison
10. Feature importance analysis
11. Hospital recommendations

## Machine Learning Models

- Logistic Regression
- Random Forest
- Support Vector Machine
- Gradient Boosting
- Dummy Classifier (Baseline)

## Best Model Performance

**Best Model: Logistic Regression**

| Metric | Score |
|---|---:|
| Accuracy | 88.89% |
| Precision | 83.33% |
| Recall | 93.75% |
| Specificity | 85.00% |
| F1-score | 88.24% |
| ROC-AUC | 0.9656 |
| Cross-validation ROC-AUC | 0.8780 |

## Key Findings

- Reversible thallium defects, exercise-induced angina and ST depression showed important associations with heart disease.
- Logistic Regression provided strong predictive performance and interpretability.
- The model correctly identified 15 out of 16 heart disease cases in the test dataset.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- Joblib

## Conclusion

Logistic Regression was selected as the preferred model based on cross-validation performance and interpretability.

The project demonstrates the potential of machine learning in supporting heart disease detection. However, additional patient data and independent clinical validation are required before real-world healthcare implementation.

## Author

Mahesh
