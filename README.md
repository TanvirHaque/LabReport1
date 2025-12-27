# Diabetes Prediction using Linear Regression

# Project Description
Linear regression is typically used for predicting continuous values, but in this lab, we adapted it for a binary classification task. We rounded the model’s continuous predictions to either 0 or 1 to classify whether a patient has diabetes or not. This allowed us to explore how a regression-based classifier performs on biomedical data while practicing careful data preprocessing. 

# Objectives
1. Follow preprocessing instructions precisely 
2. Train a linear regression model to predict a binary outcome 
3. Round model predictions to 0 or 1 for classification 

#  Preprocessing Steps
Handling zero values: 
Certain features like Glucose, Blood Pressure, Skin Thickness, Insulin, and BMI contained zeros that represented missing data. We replaced these zeros with the median value of their respective columns. 

First-row glucose adjustment: 
After the zero-replacement step, we set the glucose value in the first row to the maximum glucose value in the dataset. 

Glucose adjustment for youngest patients: 
For all patients with the minimum age in the dataset, we set their glucose values to the minimum glucose value in the column. If the first row also had the minimum age, the rule from step 2 took priority (glucose set to max). 
#  Model
- Algorithm: Linear Regression
- Feature Scaling: StandardScaler
- Train-Test Split: 80/20

##  Results
Accuracy:  0.7597
Precision: 0.6800
Recall:    0.6182
F1-Score:  0.6476

Confusion Matrix:
[[83 16]
 [21 34]]
