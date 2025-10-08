Interpretable Thyroid Disease Classification

This repository contains the implementation of TXL, an interpretable ensemble machine learning model for thyroid disease diagnosis. The framework combines Random Forest, XGBoost, and Decision Tree classifiers using a Logistic Regression meta-learner to improve predictive accuracy and clinical reliability.

💡 Overview

Dataset: Publicly available thyroid disease dataset (Kaggle, 2023)

Techniques: Feature selection via Chi-Square, ANOVA, PCA, and LASSO

Model: Stacking ensemble with Logistic Regression meta-learner

Performance: Achieved 99.38% accuracy, 99.28% sensitivity, and 99.47% specificity

Interpretability: Applied SHAP and LIME to explain model decisions and highlight key biochemical features

⚙️ Requirements:

Python >= 3.8  
scikit-learn  
xgboost  
pandas  
numpy  
matplotlib  
lime  
shap  

🚀 How to Run

Clone this repository.

Install the required dependencies.

Run txl_train.py to train and evaluate the ensemble.

Use interpretability.py to generate SHAP and LIME explanations.

🧩 Results

The TXL framework demonstrates robust and interpretable performance, supporting early diagnosis and clinical decision-making for thyroid disorders.
