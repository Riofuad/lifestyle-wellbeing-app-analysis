# Lifestyle App Usage and Well-Being: Data Analysis

Final report project for the course **Practical Fundamentals of Data Science**.
A Jupyter notebook that analyses a fictional lifestyle-app dataset (420 users, 37 columns) to find out which habits relate to **well-being** and which users **drop out** of the app.

## Questions

1. Which sleep, activity and app-usage habits are related to the well-being score, and how well can it be predicted? (regression)
2. Can we predict whether a user continues using the app? (classification)
3. Do users form natural lifestyle groups? (dimensionality reduction and clustering)

## Methods

| Step | Techniques |
|---|---|
| Exploration | Descriptive statistics, box plots, IQR outlier rule, Q-Q plots, correlations |
| Statistics | Standard error, 95% confidence intervals, Welch t-test, Cohen's d |
| Regression | Linear regression, confidence vs. prediction interval, k-NN, permutation importance |
| Classification | Logistic regression, confusion matrix, cross-validation, decision threshold, k-NN |
| Structure | PCA, t-SNE, k-means |

## Key findings

- Users form three well-being tiers: {Active, Balanced} > Indoor > {Irregular, Overloaded}. Dropout rises from 19% to 50% across the same order.
- Sleep quality (r = +0.59), stress (r = -0.55) and activity regularity (r = +0.54) are most strongly related to well-being. Linear regression reaches a test R² of 0.545.
- Dropout is only weakly predictable (cross-validated accuracy 0.70 vs. a 0.68 baseline). Notification count is the clearest dropout signal (odds x1.83 per standard deviation).
- k-means recovers the five lifestyle types for 88-95% of users, without using the labels.

These are associations in fictional, observational data, not causal effects.

## Repository contents

```
├── analysis-of-lifestyle-app-usage-and-well-being-dataset.ipynb               # full analysis with code, outputs and explanations
├── lifestyle_wellbeing_app.csv                                                # dataset
├── lifestyle_wellbeing_EN_README.md                                           # explanation about the dataset in English
├── lifestyle_wellbeing_JP_README.md                                           # explanation about the dataset in Japanese
└── README.md
```
Put `lifestyle_wellbeing_app.csv` in the same folder as the notebook, then run all cells from top to bottom. The random seed is fixed (`SEED = 2026`), so the results are reproducible.
