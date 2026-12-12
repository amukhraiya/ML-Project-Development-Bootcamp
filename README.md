# ML-Project-Development-Bootcamp
Hands-on 10-day Machine Learning development bootcamp using Python, Scikit-learn and real-world datasets.
# Day 01 – Dataset Exploration & Exploratory Data Analysis

## Objective
Develop practical skills in loading, inspecting, analyzing and understanding real-world datasets using Python.

## Dataset
Jobs in Data – Kaggle

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Tasks Completed
- Loaded and inspected a real-world CSV dataset.
- Analyzed dataset dimensions and feature types.
- Identified missing values and duplicates.
- Explored categorical and numerical features.
- Performed statistical analysis.
- Created visualizations using Matplotlib and Seaborn.
- Analyzed job title distributions.

## Project Structure
```text
Day01/
├── data/
├── 01_dataset_exploration.ipynb
└── README.md
```

## Key Learnings
- Practical Pandas operations.
- Dataset inspection and data quality analysis.
- Exploratory Data Analysis.
- Identifying patterns and anomalies in real-world data.

## Next Step: Day 02 – Data Preprocessing & Feature Engineering 🚀

- Performed data preprocessing and cleaning.
- Handled missing values and duplicate records.
- Detected and treated outliers using the **Quantile-based approach**.
- Encoded categorical features using **One-Hot Encoding**.
- Scaled numerical features (salary) using **StandardScaler**.
- Split the dataset into training and testing sets using **Train-Test Split**.

Moving one step closer to building a clean, structured, and ML-ready dataset! 📊
# Day 03 – Machine Learning Model Development

## Overview

The third day of the Machine Learning Development Bootcamp focused on building, training, evaluating, and comparing Machine Learning models using Scikit-learn.

The objective was to understand the complete supervised learning workflow and gain practical experience implementing both Classification and Regression algorithms.

## Learning Objectives

- Understanding features (X) and target variables (y).
- Differentiating between Classification and Regression problems.
- Performing Train-Test Split.
- Training ML models using Scikit-learn.
- Generating predictions on unseen data.
- Evaluating model performance using appropriate metrics.
- Comparing multiple ML algorithms.
- Saving and loading trained models using Joblib.

## Datasets Used

### 1. Breast Cancer Wisconsin Dataset
- Source: Scikit-learn built-in dataset.
- Problem Type: Binary Classification.
- Objective: Classify observations into malignant and benign categories.

### 2. Diabetes Dataset
- Source: Scikit-learn built-in dataset.
- Problem Type: Regression.
- Objective: Predict a quantitative measure of disease progression.

## Algorithms Implemented

### Classification
1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier

### Regression
1. Linear Regression

## Model Evaluation

### Classification Metrics
- Accuracy Score
- Precision Score
- Recall Score
- F1 Score
- Confusion Matrix
- Classification Report

### Regression Metrics
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

## Practical Implementation

- Loaded and explored datasets using Pandas.
- Separated independent features and dependent target variables.
- Performed 80:20 train-test splitting.
- Used stratified splitting for classification.
- Implemented feature scaling using StandardScaler.
- Developed reusable ML training and evaluation functions.
- Trained and compared multiple classification algorithms.
- Implemented a complete regression workflow.
- Visualized model performance using confusion matrices and Actual vs Predicted plots.
- Persisted trained models using Joblib.

## Technologies & Libraries

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Jupyter Notebook

## Key Learnings

- Understanding the end-to-end supervised ML workflow.
- Practical implementation of Classification and Regression.
- Understanding the `.fit()`, `.predict()` and `.predict_proba()` methods.
- Evaluating models beyond accuracy.
- Understanding precision-recall tradeoffs.
- Comparing different algorithms based on evaluation metrics.
- Understanding the importance of preprocessing pipelines and reproducibility.
- Saving trained models for future inference.

## Repository Structure

```text
Day03/
│
├── 03_model_development.ipynb
├── models/
│   └── logistic_model.pkl
└── README.md
```

## Next Step

**Day 04 – Advanced Model Development & Hyperparameter Optimization**

Topics: Cross-validation, Bias-Variance Tradeoff, Overfitting, Underfitting, GridSearchCV, RandomizedSearchCV, Feature Importance and Model Optimization.
# Day 4 – Advanced Model Development & Optimization

## 🎯 Learning Objectives

The objective of Day 4 was to move beyond basic model training and understand how to improve machine learning models through systematic experimentation, evaluation, and optimization.

## 📚 Concepts Covered

### 1. Overfitting and Underfitting
- Understanding overfitting and underfitting.
- Identifying the difference between training and testing performance.
- Understanding the bias-variance trade-off.
- Learning techniques to improve generalization.

### 2. Cross-Validation
- Understanding why a single train-test split may not be reliable.
- Introduction to K-Fold Cross-Validation.
- Understanding how cross-validation provides a more reliable estimate of model performance.

### 3. Hyperparameter Tuning
- Understanding parameters vs. hyperparameters.
- Introduction to GridSearchCV.
- Introduction to RandomizedSearchCV.
- Optimizing model configurations to improve predictive performance.

### 4. Feature Importance
- Understanding which features contribute most to model predictions.
- Identifying irrelevant or less useful features.
- Understanding how feature importance helps in model interpretation.

### 5. Data Leakage
- Understanding data leakage and why it produces misleading evaluation results.
- Learning how to prevent information from the test dataset leaking into training.
- Understanding the importance of preprocessing within cross-validation pipelines.

### 6. Handling Imbalanced Datasets
- Understanding class imbalance.
- Introduction to class weights and resampling techniques.
- Understanding why accuracy alone can be misleading.

## 🛠️ Practical Implementation

Working with the CareerLens AI dataset:

- Improved the baseline machine learning model.
- Experimented with different model configurations.
- Applied cross-validation to evaluate model stability.
- Explored hyperparameter optimization.
- Analyzed feature importance.
- Compared model performance using appropriate evaluation metrics.

## 📊 Key Takeaways

- A model with high training accuracy is not necessarily a good model.
- Generalization to unseen