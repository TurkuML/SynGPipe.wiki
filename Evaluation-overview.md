SynGPipe provides three evaluation reports to assess the quality of the generated synthetic data: **Fidelity**, **Privacy**, and **Utility**.

These reports provide complementary perspectives on how well synthetic data resembles the real dataset, the potential privacy risks associated with the generated records, and its usefulness for downstream data analysis and predictive modeling.

Users can select and run each report independently through the SynGPipe interactive interface.

## 1. Fidelity Report

The **Fidelity Report** evaluates the similarity between the real and synthetic datasets at different levels:

* **Univariate Resemblance:** Compares the distributions of individual continuous and categorical variables.
* **Bivariate Resemblance:** Examines relationships between pairs of variables, including correlations and categorical associations.
* **Multivariate Resemblance:** Assesses overall similarity using propensity score analysis, data-labeling analysis, and dimensionality-reduction visualizations.

The report provides statistical metrics, tables and visualizations to help identify differences between the real and synthetic datasets.

[Go to Fidelity Report](Fidelity-report)

## 2. Privacy Report

The **Privacy Report** assesses potential privacy risks by examining the proximity of records between the real and synthetic datasets and evaluating an adversary-based DCR attack.

The evaluation includes:

* **Distance to Closest Record (DCR):** Measures record-level proximity between the training, holdout and synthetic datasets.
* **Absolute and Relative DCR Metrics:** Examines record proximity and matching patterns across dataset comparisons.
* **Adversary DCR Attack:** Evaluates how closely records in attacker datasets match synthetic records.
* **Precision at K (Precision@K):** Assesses the precision of identifying records based on their proximity to synthetic records.

These analyses provide indicators of potential disclosure risks. A low DCR alone does not imply identity disclosure and should be interpreted as a record-proximity indicator rather than evidence of a privacy breach.

[Go to Privacy Report](Privacy-report)

## 3. Utility Report

The **Utility Report** evaluates whether synthetic data preserves information useful for downstream analysis and predictive modeling.

The evaluation includes:

* **Summary Statistics:** Compares descriptive statistics of the real and synthetic datasets.
* **Downstream Model Training and Evaluation:** Compares models trained on real and synthetic data and evaluated on the real test dataset:
  * **TRTR:** Train on Real data and evaluate on Real data.
  * **TSTR:** Train on Synthetic data and evaluate on Real data.
* **SHAP Values Analysis:** Compares feature contributions and feature importance between models trained on real and synthetic data.

The report provides performance metrics and visualizations to assess whether synthetic data can support similar downstream modeling tasks.

[Go to Utility Report](Utility-report)

## Running the Evaluation Reports

After generating a synthetic dataset, select one of the available reports in the SynGPipe interface:

1. Select **Fidelity**, **Privacy**, or **Utility**.
2. Review the evaluation results displayed in the notebook.
3. Save the corresponding report using the report-saving option.
4. Access the generated HTML report in the dataset-specific `Results` folder.

Each report can be generated independently, allowing users to examine different aspects of synthetic data quality and privacy.

## Important Considerations

* Evaluation results depend on the input dataset, metadata configuration, selected synthesizer and its parameters.
* No single metric is sufficient to establish the overall quality or privacy of synthetic data.
* Privacy indicators should be interpreted together rather than considered individually.
* Differential privacy guarantees apply only to the synthesizers and configurations that implement differential privacy, with their corresponding privacy budgets.

The three reports should be considered complementary components of a broader synthetic data evaluation process.

---

**Note:** SynGPipe is a prototype under active development. The available evaluation methods and metrics may evolve as the project develops.