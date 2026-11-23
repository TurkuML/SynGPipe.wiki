This page describes the current SynGPipe workflow in the order presented by `SynGPipe.ipynb`.

## Step 1 — Access the real dataset

At the first interface step, select one of the following:

- **Demo data:** loads the repository's `./datasets/demo_data.csv` example.
- **Upload File:** upload one CSV file from your computer.

The input must be a pseudonymized tabular dataset. Direct identifiers are assumed to have been removed before upload. Rows containing one or more missing (`null`/NaN) values are removed by the current notebook.

## Step 2 — Prepare the data

SynGPipe asks for a random seed and then infers column metadata. Review the detected data types and their properties, and mark variables that should be treated as quasi-identifiers.

The notebook then saves the metadata and divides the real dataset into two equally sized subsets:

- **Train (Real):** used to train the synthesizer.
- **Test (Real) / holdout:** retained for evaluation tasks that require data not used to train the synthesizer.

For continuous variables, select how min/max boundaries or discretization ranges should be determined. Read [Data preparation and metadata](Data-preparation-and-metadata) before choosing an option.

## Step 3 — Select and train a synthesizer

Select one of the synthesizers listed in [Available synthesizers](Available-synthesizers), then select **Train Synthesizer**.

The synthesizer is trained on the Train (Real) dataset. The notebook generates a synthetic dataset with the same number of rows as the training set and saves it under the dataset's `Results` folder.

For DP methods, specify the privacy budget, epsilon (ε). Depending on the selected method and preprocessing, delta (δ) may also be reported. The budget used for differentially private range estimation is included in the total budget shown by the notebook.

## Step 4 — Evaluate the synthetic data

After synthetic data has been generated, select one of the report types:

- **Fidelity** — compare distributions and relationships between real training data and synthetic data.
- **Privacy** — inspect record proximity and membership-disclosure vulnerability.
- **Utility** — compare summary statistics and downstream predictive performance.

Each report can be generated and saved separately. The report pages describe the metrics and the output files:

- [Fidelity report](Fidelity-report)
- [Privacy report](Privacy-report)
- [Utility report](Utility-report)

## Recommended run sequence

1. Confirm that the uploaded CSV is pseudonymized and contains no direct identifiers.
2. Review and save the metadata.
3. Choose range/discretization settings with the privacy implications in mind.
4. Select and train a synthesizer.
5. Run the evaluation reports relevant to the intended use.
6. Review the saved results and retain the metadata, train/test splits, synthetic dataset, and reports needed to document the run.

## Re-running a dataset

SynGPipe creates a folder under `./Results/` using the dataset name. If that folder already exists, the notebook warns that continuing with deletion will permanently remove the previous contents of that dataset folder.

To preserve a previous run, choose **Cancel** and rename the existing folder in the JupyterLab file browser (for example, `Results/dataset_run1/`). Then continue with the new run.

See [Results and reproducibility](Results-and-reproducibility) for details.