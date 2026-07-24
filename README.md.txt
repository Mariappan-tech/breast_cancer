🩺 Breast Cancer Survival Prediction using Machine Learning

An end-to-end Machine Learning classification project that predicts breast cancer survival status using clinical and patient-related features.

📌 Project Overview

Breast cancer survival prediction is an important healthcare analytics problem that helps in understanding patient outcomes based on medical and clinical attributes.

This project implements a complete Machine Learning workflow to predict breast cancer survival status using two powerful ensemble learning algorithms:

Random Forest Classifier
XGBoost Classifier

The project includes data preprocessing, exploratory data analysis, feature encoding, model training, evaluation, and model saving for future deployment.

🎯 Objectives
Build a machine learning model for breast cancer survival prediction.
Analyze important clinical features affecting survival outcomes.
Compare Random Forest and XGBoost performance.
Implement a complete ML pipeline from data processing to prediction.
Prepare trained models for deployment.
📊 Dataset Information

The dataset contains patient demographic and clinical information.

Features Used:
Feature	Description
Age	Patient age
Race	Patient race information
Marital Status	Patient marital status
N Stage	Lymph node stage
6th Stage	Cancer staging information
Differentiate	Tumor differentiation level
Grade	Tumor grade
A Stage	Cancer stage
Tumor Size	Size of tumor
Estrogen Status	Estrogen receptor status
Progesterone Status	Progesterone receptor status
Regional Node Examined	Number of examined regional nodes
Regional Node Positive	Number of positive regional nodes
Survival Months	Survival duration
Target Variable:

Status

0
1
⚙️ Machine Learning Workflow

The project follows these steps:

Data Collection
      ↓
Data Cleaning
      ↓
Exploratory Data Analysis
      ↓
Categorical Feature Encoding
      ↓
Train-Test Split
      ↓
Model Training
      ↓
Model Evaluation
      ↓
Model Saving
🤖 Machine Learning Models
1. Random Forest Classifier

Random Forest is an ensemble learning algorithm that combines multiple decision trees to improve prediction accuracy and reduce overfitting.

2. XGBoost Classifier

XGBoost is a gradient boosting algorithm known for high performance and efficiency in structured data problems