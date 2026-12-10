
# Sciqus AI/ML Assessment – Task 1

## Industrial Machine Failure Prediction

## Overview

This project focuses on building a machine learning classification system to predict industrial machine failures using operational data.

The objective is to analyze machine-related features, identify patterns associated with failures, and train classification models to distinguish between normal and failure conditions.

The dataset contains approximately 10,000 records with 10 columns.

## Dataset Description

The dataset contains information related to industrial machine operations, including:

- Machine and product identifiers
- Machine or product type
- Operational and process-related measurements
- Failure-related information
- Target variable indicating machine failure

The target variable represents two classes:

- 0: No Failure
- 1: Failure

The dataset contains an imbalanced target distribution, with approximately:

- 9,661 non-failure records
- 339 failure records

## Methodology

The following steps were performed:

### 1. Data Inspection

- Loaded the dataset using Pandas.
- Examined dataset dimensions, column names, and data types.
- Checked for missing values and duplicate records.
- Analyzed the target variable distribution.

### 2. Exploratory Data Analysis

- Examined the distribution of machine failures.
- Analyzed categorical features such as machine type.
- Studied relationships between numerical features.

### 3. Data Preprocessing

- Separated independent features and the target variable.
- Excluded identifier columns that do not provide useful predictive information.
- Removed Failure Type from the input features to prevent target leakage.
- Identified categorical and numerical features.
- Applied One-Hot Encoding to categorical variables.
- Applied Standard Scaling for numerical features where required.

### 4. Model Training

Two classification algorithms were implemented:

| Model | Description |
|---|---|
| Logistic Regression | A baseline classification algorithm |
| Random Forest Classifier | An ensemble learning algorithm using multiple decision trees |

Class weights were used to help address the imbalanced target distribution.

### 5. Model Evaluation

Both models were evaluated using the following metrics:

- **Accuracy:** Measures the overall correctness of predictions.
- **Precision:** Measures how many predicted failures were actually failures.
- **Recall:** Measures how many actual failures were correctly identified.
- **F1-Score:** Balances precision and recall.
- **Confusion Matrix:** Summarizes correct and incorrect predictions.

Special attention was given to the recall and F1-score of the failure class because identifying actual machine failures is important.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Structure

```text
Sciqus_Task/
│
└── AI_ML_Task1/
    │
    ├── Dataset(1).csv
    ├── AI_ML_Task1.ipynb
    └── README.md
```

## Conclusion

This project demonstrates the application of machine learning techniques to industrial machine failure prediction.

Logistic Regression and Random Forest were implemented and evaluated using multiple classification metrics.

Since the dataset contains significantly fewer failure records than non-failure records, accuracy alone is not sufficient to evaluate model performance.

Precision, recall, and F1-score provide additional insights into the model's ability to identify machine failures.

The project highlights the importance of data preprocessing, handling class imbalance, selecting appropriate classification algorithms, and evaluating models using multiple performance metrics.

## Task Information

- **Task:** AI/ML Technical Assessment – Task 1
- **Domain:** Industrial Machine Failure Prediction
- **Focus:** Data Analysis, Data Preprocessing, Classification, and Model Evaluation
