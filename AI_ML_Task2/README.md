# Sciqus AI/ML Assessment – Task 2

## Overview

This project focuses on identifying and correcting issues in a machine learning classification task where the original model achieved misleadingly high accuracy.

The objective is to improve the reliability of model evaluation by identifying target leakage, addressing class imbalance, and using appropriate evaluation metrics.

## Problem Identification

The original dataset contained two major issues:

### 1. Target Leakage

The `feature_4` column was an exact copy of the `target` variable. This allowed the model to access the target information directly during training, resulting in misleading performance.

**Solution:** Removed `feature_4` from the input features before training the model.

### 2. Class Imbalance

The dataset contained approximately:
- 98% negative samples
- 2% positive samples

Due to this imbalance, a model could achieve high accuracy simply by predicting the majority class.

**Solution:** Used stratified train-test splitting and balanced class weights to address the class imbalance.

## Methodology

The following steps were performed:

1. **Data Inspection:** Examined dataset structure, columns, missing values, duplicate records, and target distribution.
2. **Leakage Detection:** Identified that `feature_4` was identical to the target variable.
3. **Data Preparation:** Removed the leakage column from the feature set.
4. **Data Splitting:** Applied an 80:20 stratified train-test split.
5. **Baseline Model:** Implemented a Dummy Classifier to establish a baseline.
6. **Model Training:** Trained a Random Forest Classifier using balanced class weights.
7. **Model Evaluation:** Compared both models using multiple evaluation metrics.
8. **Cross-Validation:** Applied 5-fold Stratified Cross-Validation to assess model performance consistency.

## Models Used

| Model | Purpose |
|---|---|
| Dummy Classifier | Establishes a baseline using the majority class |
| Random Forest Classifier | Evaluates classification performance with balanced class weights |

## Evaluation Metrics

The models were evaluated using:

- **Accuracy:** Overall percentage of correct predictions.
- **Precision:** Proportion of predicted positive samples that are actually positive.
- **Recall:** Proportion of actual positive samples correctly identified.
- **F1-Score:** Harmonic mean of precision and recall.
- **Confusion Matrix:** Summarizes correct and incorrect predictions.
- **Classification Report:** Provides class-wise performance metrics.
- **Stratified Cross-Validation:** Evaluates consistency across multiple data splits.

## Key Findings

The remaining features (`feature_1`, `feature_2`, and `feature_3`) were randomly generated and have no intentional predictive relationship with the target variable.

Therefore, strong predictive performance should not be expected after removing the leakage feature.

This demonstrates why a high accuracy score does not necessarily indicate a reliable machine learning model, particularly when the dataset is imbalanced.

## Conclusion

The original model produced misleadingly high accuracy because of target leakage and class imbalance.

These issues were addressed by removing the leakage feature, applying stratified data splitting, establishing a baseline model, and training a Random Forest classifier with balanced class weights.

The experiment highlights the importance of preventing data leakage, handling imbalanced datasets, and evaluating models using multiple performance metrics rather than relying only on accuracy.

## Technologies Used

- Python
- NumPy
- Pandas
- Scikit-learn
- Jupyter Notebook

## Project Structure

```text
Sciqus_Task/AI_ML_Task2
│
├── AI_ML_Task2.ipynb
└── README.md
```

---

**Task:** AI/ML Technical Assessment – Task 2  
**Focus:** Data Leakage Detection, Class Imbalance, Classification, and Model Evaluation
