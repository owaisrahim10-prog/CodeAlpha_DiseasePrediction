# CodeAlpha_DiseasePrediction

## Project Description
Supervised machine learning project predicting disease likelihood from medical data using **Logistic Regression**, **SVM**, **Random Forest**, and **XGBoost**, evaluated with Accuracy, Precision, Recall, F1-Score, ROC-AUC, cross-validation, confusion matrices, and feature importance analysis[cite: 3].

## Results Summary
- **Logistic Regression & SVM:** 0.9825 Accuracy, 0.9861 Precision, 0.9861 Recall, 0.9861 F1-Score, and ~0.995 ROC-AUC on the test split.
- **Random Forest & XGBoost:** 0.9474 Accuracy and >0.993 ROC-AUC on the test split.

## Files Included
- `DiseasePrediction.ipynb` — Preprocessing pipeline, model training, evaluation, and visualizations.
- `model_comparison.png` — Comparison of Accuracy, F1-Score, and ROC-AUC across models.
- `confusion_matrix.png` — Confusion matrix for the top-performing model.
