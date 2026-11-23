## Results folder

For each dataset, SynGPipe creates a dedicated folder:

```text
Results/
└── <dataset_name>/
```

The folder name is based on the selected demo dataset or the uploaded CSV filename (sanitised for use as a folder name).

## Files saved by the pipeline

The current notebook stores the main run artefacts in the dataset folder:

| File or folder | Contents |
|----------------|----------|
| `<dataset_name>_metadata.json` | Automatically inferred metadata and user-modified configuration, including the selected seed and column properties. |
| `train_<dataset_name>.csv` | Real training split. |
| `test_<dataset_name>.csv` | Real test/holdout split. |
| Synthetic CSV file(s) | Generated synthetic dataset(s), named according to the selected synthesizer and dataset. DP file names also include the reported epsilon value. |
| `fidelity/` | Supporting fidelity plots and tables. |
| `privacy/` | Supporting privacy plots and tables. |
| `utility/` | Supporting utility tables and figures. |
| `fidelity_report.html` | Combined fidelity report, when saved. |
| `privacy_report.html` | Combined privacy report, when saved. |
| `utility_report.html` | Combined utility report, when saved. |

The exact synthetic file name depends on the selected method and the current notebook implementation.

## Reproducibility

The selected random seed is used for the 50/50 train/test split, non-DP synthesizers, and evaluation operations that use random operations.

**DP synthesizer training is intentionally not seeded.** The notebook reports this distinction in the run information. Therefore, repeating a DP run with the same selected seed does not reproduce the same DP noise or necessarily the same synthetic dataset.

For a reproducible record of an experiment, retain at least:

- the source dataset/version and its preprocessing decisions;
- the metadata JSON file;
- the selected random seed;
- the chosen synthesizer and, for DP methods, epsilon and delta information;
- the train/test splits;
- the generated synthetic dataset; and
- the evaluation reports.

## Avoid overwriting previous runs

If a folder with the same dataset name already exists, the notebook warns that **Delete and continue** permanently removes the previous files in that folder, including metadata, train/test splits, synthetic datasets, and reports.

To preserve the previous run:

1. Select **Cancel** in the notebook.
2. In the JupyterLab file browser, rename the existing folder, for example from `Results/demo_data/` to `Results/demo_data_run1/`.
3. Return to SynGPipe and continue. The notebook will create a new folder using the original dataset name.

## Reports

Each report is available interactively and can be saved as an HTML file. Use the corresponding report page for details:

- [Fidelity report](Fidelity-report)
- [Privacy report](Privacy-report)
- [Utility report](Utility-report)