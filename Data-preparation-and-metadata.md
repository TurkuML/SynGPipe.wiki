Data preparation takes place before a synthesizer is selected. The purpose is to describe the input columns correctly and configure the ranges required by the generation methods.

## Input and missing values

- Upload a single CSV file or select the built-in demo dataset.
- The input is expected to be pseudonymized, with direct identifiers already removed.
- The current notebook removes rows containing at least one missing (`null`/NaN) value. The number of removed rows is displayed.

Check the impact of row removal on dataset size and class/category representation before proceeding.

## Random seed

The user selects a random seed after the dataset is loaded. In the current notebook, this seed is used for:

- the 50/50 train/test split;
- the non-DP synthesizers; and
- evaluation steps that use random operations.

**DP synthesizer training is intentionally not seeded.** Consequently, setting the same seed does not make DP synthesizer training reproducible.

## Metadata extraction and review

SynGPipe infers column metadata automatically and displays a form for review. The current interface supports these data types:

| Data type | Meaning in the interface |
|-----------|--------------------------|
| `numerical` | Numeric/continuous values. |
| `categorical` | Categorical values. |
| `datetime` | Date/time values. |
| `id` | Identifier-like values. |

Depending on the selected type, the form can also include a type property and property value, for example a numerical representation, date-time format, ordering field, or regular-expression format.

Review the inferred type for every column and correct it when necessary. A wrong type can affect how the column is transformed or modelled.

## Quasi-identifier flag

The metadata form includes a **Quasi-identifier** field with `No` and `Yes` options. Use it to mark variables that should be treated as personal information/quasi-identifiers in the range-preparation workflow.

The current DP-boundary workflow applies to continuous variables marked `Yes`. The flag also affects which variables are presented for manually supplied boundaries.

## Train/test split

After metadata is saved, SynGPipe splits the real dataset evenly:

- 50% is saved as the training dataset and used to train the synthesizer.
- 50% is saved as the test/holdout dataset for evaluation.

Both files are saved in the dataset's `Results` subfolder.

## Continuous-variable ranges and discretization

The notebook explains that continuous variables need to be discretized for marginal methods. It offers four choices:

### 1. Provide min/max boundaries

Enter the minimum and maximum values for the relevant continuous variables. The form initially displays boundaries derived from the training set. The notebook warns that leaving training-set-derived boundaries unchanged may pose a privacy risk.

Where relevant, supply externally justified or public bounds instead of exposing data-derived bounds.

### 2. Use min/max from the training set

The notebook can use the minimum and maximum values computed directly from the training subset. This is convenient, but it may pose a privacy risk because the boundaries are data-derived.

### 3. Compute boundaries using a DP cumulative distribution

For continuous variables marked as quasi-identifiers, the notebook can estimate ranges from a differentially private cumulative distribution. The user supplies public minimum and maximum values and a privacy budget for this range-estimation step.

The notebook divides the selected boundary-estimation epsilon across the continuous quasi-identifier variables being processed. The resulting budget is added to the budget for a subsequent DP synthesizer. This option may affect utility.

### 4. All categorical

Choose this when the dataset contains no continuous variables that require discretization. The notebook skips the continuous-variable discretization step.

## Results-folder behaviour

A folder is created at `./Results/<dataset_name>/`. If it already exists, the notebook asks whether to delete it and continue. Confirming deletion removes previous metadata, train/test splits, synthetic data, and reports in that folder.

To keep previous results, cancel and rename the existing folder before continuing.

## Before continuing

- [ ] Direct identifiers were removed before upload.
- [ ] Missing-value removal has been reviewed.
- [ ] Every column's data type and property are correct.
- [ ] Quasi-identifiers are appropriately flagged.
- [ ] The random seed has been recorded.
- [ ] The continuous-variable range strategy is appropriate for the data and privacy requirements.
- [ ] Previous results will not be overwritten unintentionally.