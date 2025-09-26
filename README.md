# Survival_predictiom
Comprehensive Titanic Survival Analysis
Project Overview
This repository contains a machine learning project focused on predicting passenger survival on the Titanic. The goal was to build a highly accurate classifier by emphasizing advanced feature engineering and conducting a multi-model performance benchmark.

Key Highlights
Multi-Model Benchmarking: Compared four high-performance algorithms: Logistic Regression, Random Forest, Support Vector Machine (SVC), and XGBoost Classifier.

Advanced Feature Engineering (The Differentiator): Extracted crucial predictive features like Passenger Title and Family Size.

Best-in-Class Performance: Achieved top accuracy using the Support Vector Machine (SVC) model.

Task 1: Titanic Survival Classification Results
Methodology Summary
Preprocessing: Handled missing values (Age, Embarked, Fare) using imputation techniques (median/mode).

Feature Engineering:

Family Size: Combined SibSp and Parch to create a FamilySize feature.

Title Extraction: Used regex to extract and group social titles (e.g., 'Master', 'Mrs.') from the Name column, creating a powerful socio-economic indicator.

Modeling: Used StandardScaler within a Pipeline for the SVC model and compared all four classifiers.

Model Comparison Table
The following table summarizes the performance (Accuracy on the test set) of the four trained models based on the titanic_survival_analysis.ipynb execution:

Model

Technique

Key Accuracy

Support Vector Machine (SVC)

Scaled Kernelized Boundary

0.8212

Logistic Regression

Linear Classifier

0.8156

Random Forest

Ensemble Tree

0.8156

XGBoost Classifier

Gradient Boosting

0.8101

🥇 Best Performing Model: Support Vector Machine (SVC)

Top Predictors
Analysis showed the most critical factors influencing survival prediction were:

Sex (Female): The overwhelming factor due to the "women and children first" protocol.

Title: The engineered feature proved highly influential, acting as a proxy for social status and age.

Fare / Passenger Class: Indicators of socio-economic status.

How to Run the Analysis
The entire project is ready to run in Google Colab.

Open the Notebook: Open the titanic_survival_analysis.ipynb file in Google Colab.

Run All Cells: Execute all cells sequentially. The notebook handles all steps from data loading and feature engineering to multi-model comparison and final result output.
