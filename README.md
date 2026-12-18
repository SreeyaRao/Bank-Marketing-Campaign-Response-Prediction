# Bank Marketing Campaign Response Prediction using Machine Learning

Predicting customer responses to bank marketing campaigns using machine learning classification algorithms, feature preprocessing, model evaluation, and hyperparameter tuning to identify customers most likely to subscribe to a term deposit.

## Overview

This project develops a machine learning classification system to predict whether a customer will subscribe to a term deposit following a bank's direct marketing campaign.

Using the **Bank Marketing Dataset**, the project analyzes customer demographics, financial attributes, previous campaign interactions, and economic indicators to understand factors influencing campaign responses.

The workflow includes data cleaning, categorical encoding, feature scaling, model training, hyperparameter tuning, and performance evaluation. Six machine learning classification algorithms are implemented and compared to identify the best-performing model for predicting customer responses.

**XGBoost** achieves the highest classification accuracy of **90.84%** after hyperparameter tuning.

---

## Highlights

- Analyzed the Bank Marketing dataset containing 41,188 customer records
- Performed data cleaning and missing value handling
- Applied Label Encoding to categorical variables
- Standardized numerical features using StandardScaler
- Implemented six machine learning classification algorithms
- Performed hyperparameter tuning for KNN, Decision Tree, Random Forest, and XGBoost
- Evaluated models using Accuracy, Precision, Recall, and F1-Score
- Achieved **90.84% classification accuracy** using XGBoost
- Compared model performance using confusion matrices and ROC curves

---

## Project Features

- Data cleaning and preprocessing
- Exploratory data analysis
- Missing value handling
- Categorical variable encoding
- Feature scaling
- Binary classification
- Multiple machine learning models
- Hyperparameter tuning
- Confusion matrix visualization
- ROC Curve and AUC analysis
- Model performance comparison

---

## Dataset

The project uses the **Bank Marketing Dataset (bank-additional-full.csv)**, which contains information collected from direct marketing campaigns conducted by a Portuguese banking institution.

### Dataset Information

- **Total Records:** 41,188
- **Total Features:** 21
- **Predictor Variables:** 20
- **Target Variable:** `y` (Yes / No)
- **Training Data:** 70%
- **Testing Data:** 30%

### Features

- **Customer Demographics:** Age, Job, Marital Status, Education
- **Financial Information:** Default, Housing Loan, Personal Loan
- **Campaign Information:** Contact, Month, Day of Week, Campaign, Pdays, Previous, Poutcome
- **Economic Indicators:** Employment Variation Rate, Consumer Price Index, Consumer Confidence Index, Euribor 3-Month Rate, Number of Employees
- **Target Variable:** `y` (Whether the customer subscribed to a term deposit)

---

## Project Workflow

### 1. Data Preprocessing

- Loaded the Bank Marketing dataset
- Examined dataset dimensions and data types
- Identified unknown values in categorical variables
- Replaced unknown values with NaN
- Removed records containing missing values
- Applied Label Encoding to categorical variables
- Separated independent features and the target variable

### 2. Feature Scaling

- Applied StandardScaler to standardize numerical features
- Prepared scaled features for machine learning algorithms, particularly Logistic Regression and KNN

### 3. Train-Test Split

Split the dataset into training and testing sets using:

- **Training Data:** 70%
- **Testing Data:** 30%
- **Random State:** 42

### 4. Model Development

Implemented and compared six machine learning classification algorithms:

- Logistic Regression
- Gaussian Naive Bayes
- K-Nearest Neighbors (KNN)
- Decision Tree
- Random Forest
- XGBoost

### 5. Model Evaluation

Evaluated model performance using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- ROC Curve
- Area Under the Curve (AUC)

### 6. Hyperparameter Tuning

Experimented with different hyperparameters to improve model performance.

- **Random Forest:** Tuned the number of estimators and maximum tree depth.
- **KNN:** Tested different neighbor values (K = 3, 5, 7, 9, 11).
- **Decision Tree:** Experimented with different maximum tree depths.
- **XGBoost:** Tuned learning rate and number of estimators.

Best XGBoost parameters:
- Learning Rate: 0.05
- Number of Estimators: 200

---

## Results

The six classification algorithms were evaluated and compared based on their performance on the test dataset.

### Model Performance Comparison

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| XGBoost | **90.84%** | 66.97% | 56.35% | **61.20%** |
| Decision Tree | 90.59% | 65.98% | 54.90% | 59.93% |
| Random Forest | 90.29% | 64.65% | 53.62% | 58.62% |
| Logistic Regression | 90.04% | 68.30% | 41.69% | 51.77% |
| KNN | 89.24% | 64.74% | 35.38% | 45.76% |
| Naive Bayes | 36.13% | 16.57% | 98.64% | 28.37% |

### Key Findings

- **XGBoost:** Achieved the highest overall accuracy of 90.84% and an F1-score of 61.20%.
- **Decision Tree:** Achieved 90.59% accuracy, demonstrating competitive classification performance.
- **Random Forest:** Achieved 90.29% accuracy with a balanced precision and recall.
- **Logistic Regression:** Achieved 90.04% accuracy and the highest positive-class precision of 68.30%.
- **Naive Bayes:** Achieved the highest positive-class recall of 98.64%, but had significantly lower precision and accuracy.

**Best Performing Model:** XGBoost, with 90.84% classification accuracy after hyperparameter tuning.

---

## Technologies & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost

---

## Machine Learning Techniques

- Data Cleaning and Preprocessing
- Label Encoding
- Feature Scaling
- Logistic Regression
- Gaussian Naive Bayes
- K-Nearest Neighbors (KNN)
- Decision Tree Classification
- Random Forest Classification
- XGBoost Classification
- Hyperparameter Tuning
- Confusion Matrix
- ROC Curve and AUC
- Classification Metrics
