
# Cost-Sensitive Credit Card Fraud Detection

## Project Overview

A binary classification project for detecting fraudulent credit card
transactions under extreme class imbalance.

The project compares Logistic Regression, Random Forest, and XGBoost,
evaluating baseline models, class weighting, and SMOTE. It also explores
decision-threshold optimization and illustrative cost-sensitive evaluation.

## Dataset

- Original transactions: 284,807
- Original fraud cases: 492
- Original fraud prevalence: approximately 0.173%
- Duplicate rows removed before modeling: 1,081
- Final modeling samples: 283,726
- Features: 30
- Target: Class (0 = legitimate, 1 = fraud)

The dataset contains anonymized PCA-derived features V1–V28, along with
Time and Amount.

## Methodology

1. Data quality checks and exploratory analysis.
2. Duplicate removal before splitting.
3. Stratified train, validation, and test partitions.
4. Standardization of Time and Amount for Logistic Regression and SMOTE.
5. Comparison of:
   - Dummy Classifier
   - Logistic Regression
   - Random Forest
   - XGBoost
6. Imbalance handling:
   - Class weighting
   - SMOTE
7. Evaluation using precision, recall, F1, specificity, balanced accuracy,
   ROC-AUC, and Average Precision.
8. Validation-based threshold selection.
9. Illustrative cost-sensitive analysis.
10. Feature importance and error analysis.

SMOTE was applied only within the training pipeline.

## Final Model

Selected model: XGBoost

Selected validation threshold: 0.31

## Final Test Results

| Metric | Result |
|---|---:|
| Accuracy | 99.9554% |
| Precision | 96.4286% |
| Recall | 76.0563% |
| F1-score | 0.8504 |
| Specificity | 99.9953% |
| Balanced Accuracy | 0.8803 |
| ROC-AUC | 0.9776 |
| Average Precision | 0.8414 |

### Confusion Matrix

| | Predicted Legitimate | Predicted Fraud |
|---|---:|---:|
| Actual Legitimate | 42,486 | 2 |
| Actual Fraud | 17 | 54 |

## Important Findings

- Original XGBoost achieved the strongest validation F1 and Average Precision
  among the tested configurations.
- Class weighting and SMOTE increased recall in several experiments,
  but often caused substantially more false positives.
- The selected threshold was determined using validation data.
- V14 was the most important XGBoost feature in the fitted model.
- Error analysis showed that the missed fraud cases had substantially
  different average values for several important features.

## Limitations

- The dataset contains anonymized PCA-derived features, limiting
  business-level interpretation.
- The dataset is historical and does not establish performance on
  current real-world transaction distributions.
- The test set contains only 71 fraud observations.
- Cost ratios used in the cost-sensitive experiment are illustrative,
  not actual banking costs.
- Feature importance indicates model reliance, not causality.
- Model probabilities have not been independently calibrated.

## Reproducibility

The trained model is available under `models/`.
Model metadata and experiment details are available under `reports/`.

The decision threshold is 0.31.

## Technologies

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Imbalanced-learn
- Matplotlib
- Seaborn
