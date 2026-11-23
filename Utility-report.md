## Purpose

The utility report evaluates whether the synthetic dataset supports downstream modelling tasks. It compares models trained on real data with models trained on synthetic data, using real holdout data for evaluation.

## Summary statistics

The report first compares summary statistics for the real and synthetic datasets. The comparison covers the continuous and categorical variables included in the modelling data.

## Downstream model training and evaluation

The notebook provides two evaluation settings:

- **TRTR — Train on Real, Test on Real:** train the model using the real training set and evaluate it using the real holdout/test set.
- **TSTR — Train on Synthetic, Test on Real:** train the model using the synthetic dataset and evaluate it using the same real holdout/test set.

The user selects a target variable and an estimator. The notebook initially proposes the last column as the target, but the user can choose another eligible variable. The available estimator options depend on the selected target and its data type.

The current notebook includes these estimator families:

| Task | Estimators in the current notebook |
|------|------------------------------------|
| Regression | Linear Regression, KNN Regressor, Random Forest Regressor |
| Classification | Logistic Regression, Multi Logistic Regression, KNN Classifier, Random Forest Classifier |

The evaluation displays task-appropriate classification or regression metrics for the real-trained and synthetic-trained models.

## SHAP analysis

The report also compares SHAP (SHapley Additive exPlanations) values for models trained on real and synthetic data.

The current implementation includes:

- SHAP value distribution plots (beeswarm plots) for the real-trained and synthetic-trained models; and
- feature-importance comparisons based on mean absolute SHAP values.

For classification tasks, the interface can display the selected target class. If the synthetic data does not contain all classes needed for a like-for-like comparison, the notebook may skip the SHAP comparison.

## Saving the utility report

Select **Save Utility Report**. The combined HTML report is saved as:

`Results/<dataset_name>/utility_report.html`

Supporting summary tables, downstream evaluation results, and SHAP figures are stored in the `utility/` subfolder.

## Interpretation notes

- A good TRTR result provides a reference for model performance on real training data.
- TSTR performance indicates how well the synthetic data supports the selected downstream task when tested on real holdout data.
- Compare the two settings using the same target, estimator, and real test data.
- Utility is task-dependent; one model and target do not establish usefulness for every possible analysis.
- Consider utility together with fidelity and privacy results.