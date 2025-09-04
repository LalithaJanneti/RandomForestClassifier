# RandomForestClassifier
Random Forest Classifier using Credict card fraud detection dataset rom kaggle
🕵️‍♂️ Credit Card Fraud Detection using Random Forest
📌 Project Overview

Credit card fraud is a major financial problem where fraudulent transactions occur among millions of legitimate ones.
This project uses the Credit Card Fraud Detection dataset (Kaggle) and applies a Random Forest Classifier to detect fraudulent transactions.

Since fraud cases are extremely rare (~0.17%), this project focuses on handling imbalanced data and evaluating models using metrics beyond accuracy.

⚙️ Project Workflow

Data Preprocessing 
 Load dataset
Handle class imbalance
 Train-test split
Model Training
 Random Forest Classifier
Hyperparameter tuning with RandomizedSearchCV
  Stratified K-Fold cross-validation
Model Evaluation
  ROC-AUC
  Precision-Recall AUC (PR-AUC)
 Confusion Matrix
 Classification Report
 Prediction
 Probability of fraud (predict_proba)
 Final fraud detection system

📊 Evaluation Metrics
Since frauds are rare, accuracy is misleading. Instead, we use:
ROC-AUC → Measures overall separability of fraud vs legit.
PR-AUC → Focuses on fraud detection performance.
Recall → Ability to catch fraud cases.
Precision → Ensures flagged frauds are truly fraud.

