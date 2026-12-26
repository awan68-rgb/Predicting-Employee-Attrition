# Predicting Employee Attrition

Kaggle Playground Series (December 2026). The goal is to predict the probability that an employee leaves. Submissions are scored with ROC AUC.

This project follows CRISP-DM, from Business Understanding to Evaluation.

## Data
- 699,689 training rows and 299,867 test rows
- 27 features (20 numeric, 7 categorical)
- No missing values; 17.8% of employees in the training set left

The data is not included in this repository. Download it from the competition page.

## Key findings
- Engagement and burnout are the strongest features. Across their combinations, attrition ranges from 1.1% to 56.6%.
- Onsite employees leave more often (23.8%) than Hybrid (17.1%) and Remote (11.3%).
- Train and test distributions are very similar.

## Results
Validation: Stratified 5-Fold, seed 42.

| Model | Mean CV AUC |
|---|---|
| Logistic Regression | 0.83105 |
| LightGBM | 0.83545 |
| LightGBM with engineered features | 0.83514 |
| LightGBM, tuned | 0.83586 |
| CatBoost | 0.83582 |
| **Ensemble (50:50 tuned LightGBM and CatBoost)** | **0.83616** |

Public leaderboard score of the ensemble: **0.83737**

The engineered features did not improve AUC, so the final models use the original features.

## How to run
1. Open `predicting-employee.ipynb` on Kaggle.
2. Add the competition data as input.
3. Run all cells. CatBoost on CPU takes the longest.

## Limitations
- The data is synthetic.
- The findings are associations, not causes.
- CV scores may be slightly optimistic because validation folds were also used for early stopping.
