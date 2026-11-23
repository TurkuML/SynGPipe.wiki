## Purpose

The fidelity report compares the real training dataset with the generated synthetic dataset. The current notebook groups the analyses into **univariate**, **bivariate**, and **multivariate** resemblance.

## Univariate resemblance

The report plots the distribution of each continuous and categorical/ordinal variable in the real training data and the synthetic data.

For both continuous and categorical variables, the current implementation reports:

- **Total Variation Distance (TVD)**
- **Hellinger distance**
- **Jensen–Shannon distance**

The report also displays per-variable distribution plots and metric tables. Distance values should be interpreted comparatively: smaller distances indicate more similar distributions for the metric being used.

## Bivariate resemblance

### Continuous and ordinal variables

The notebook compares pairwise **Spearman correlation matrices** for the real training data and synthetic data. It also calculates the **Frobenius norm** of the difference between the two correlation matrices.

### Nominal and ordinal variables

The notebook compares pairwise association matrices based on **Cramér's V**. It also displays similarity measures based on two-way contingency tables.

## Multivariate resemblance

The current report contains several complementary analyses:

### Propensity score analysis

A logistic-regression propensity model is used to distinguish real training records from synthetic records. The report displays the in-sample AUC and propensity-score mean squared error (pMSE).

### Data-labeling analysis

The notebook trains classifiers to distinguish real from synthetic records and reports classification metrics. The current implementation uses five-fold cross-validation for this analysis.

The notebook's interpretation note states that AUC values near 0.5 indicate that real and synthetic records are difficult to distinguish. Precision and recall describe how well the classifiers identify real records.

### Dimensionality-reduction visualizations

The current notebook includes visual comparisons using:

- Principal Component Analysis (PCA)
- t-distributed Stochastic Neighbor Embedding (t-SNE)
- Uniform Manifold Approximation and Projection (UMAP)

These plots provide visual context for how the real and synthetic records are distributed in lower-dimensional representations. They should be interpreted alongside the numerical metrics rather than as standalone evidence of fidelity.

## Saving the fidelity report

Select **Save Fidelity Report**. The combined HTML report is saved as:

`Results/<dataset_name>/fidelity_report.html`

Supporting plots and tables are stored in the `fidelity/` subfolder.

## Interpretation notes

- Compare several metrics rather than relying on one summary value.
- Inspect individual variables and pairs; aggregate scores can hide local mismatches.
- Distributional similarity does not establish privacy.
- Fidelity should be considered together with the [Privacy report](Privacy-report) and [Utility report](Utility-report).