# Network Intrusion Detection with UNSW-NB15

Data Mining course project. The goal is to build a classification model that separates normal network traffic from attack traffic.

## Dataset

UNSW-NB15 from the University of New South Wales.

- Training set: 175,341 rows
- Testing set: 82,332 rows
- 49 features plus the target columns label and attack_cat
- label: 0 = normal, 1 = attack
- Source: https://research.unsw.edu.au/projects/unsw-nb15-dataset

## Steps

1. Load the two CSV files.
2. Preprocessing:
   - Drop id and attack_cat so the model does not learn from them.
   - Remove duplicate rows.
   - Replace the missing service value with unknown.
   - Clip outliers in the numeric columns using the IQR rule.
   - One-hot encode the categorical columns.
   - Drop features that are highly correlated with others.
   - Scale the features with StandardScaler.
3. Balance the training set with SMOTE.
4. Train two models: Gaussian Naive Bayes and K-Nearest Neighbors with k = 5.
5. Evaluate on the official test set with accuracy, precision, recall, F1 and a confusion matrix.

## Results

| Model | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|
| Naive Bayes | 0.6518 | 0.9979 | 0.0488 | 0.0931 |
| KNN (k=5) | 0.8047 | 0.6656 | 0.9376 | 0.7785 |

KNN detects most of the attacks while Naive Bayes predicts almost everything as normal. Naive Bayes assumes the features are independent and normally distributed, which does not hold for network traffic data.

## Files

- Classification.ipynb - the notebook with all the steps
- DataSet/ - the training and testing CSV files
- confusion_matrices.png - confusion matrix for both models
- model_comparison.png - bar chart comparing the metrics
