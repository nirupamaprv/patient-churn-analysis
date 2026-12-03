# Patient Churn Analysis

A Jupyter notebook that estimates healthcare patient churn and compares modelling methods. It is organised as 23 questions in five parts:

1. **Exploratory data analysis**: data quality, class balance, feature distributions, churn rate by group, correlations
2. **Logistic regression**: baseline comparison, class weighting, cross-validation, odds ratios
3. **K-Means clustering**: choosing *k*, cluster profiles, clusters used as a churn predictor
4. **Comparison**: metrics table and ROC curves
5. **Additional methods**: random forest, gradient boosting, SVM, KNN, Naive Bayes, feature selection (lasso), threshold tuning and lift, calibration, survival analysis (Kaplan–Meier, Cox model)

## Key findings

- **Best model: logistic regression on numeric features (class-balanced).** Cross-validated ROC-AUC is 0.657 and balanced accuracy is 0.61.
- More flexible models (random forest, gradient boosting, SVM) and clustering do **not** beat it. The churn signal is weak and mostly linear.
- Main churn drivers: low overall and wait-time satisfaction, long gaps since the last visit, distance to the facility, missed appointments, out-of-pocket cost and billing issues.
- Every method tops out at a ROC-AUC of about 0.65, so better data would improve results more than a more complex algorithm.

See the conclusion sections (Q17 and Q23) in the notebook for details.

## Data

The dataset is **not included** in this repo. Download `patient_churn_dataset.csv` from Kaggle and put it in the repo root:

> nudratabbas (Kaggle user). *Patient Churn Prediction Dataset for Healthcare.* Kaggle.
> https://www.kaggle.com/datasets/nudratabbas/patient-churn-prediction-dataset-for-healthcare?select=patient_churn_dataset.csv

## Running the notebook

```bash
pip install -r requirements.txt
jupyter notebook Patient_Churn_Analysis.ipynb
```
