## What is SynGPipe?

**SynGPipe** implements a pipeline-based synthetic data generation tool developed as part of **PHASE-IV AI**. It is designed for users who have access to pseudonymized real cross-sectional tabular datasets and want to generate synthetic equivalents for experimentation and evaluation.

SynGPipe is a **prototype**. Its purpose is to support systematic experimentation with different synthetic data generation methods and to provide interactive assessments of the quality and privacy characteristics of the generated data.

## Installation at a glance

SynGPipe is implemented as an interactive Jupyter Notebook and runs within a Conda environment.

Before using SynGPipe, the following software is required:

* **Miniconda or Anaconda:** to create and manage the Python environment.
* **Git:** to clone the SynGPipe repository.
* **Python 3.10:** used by the SynGPipe environment.

Installation involves the following steps:

1. Clone the SynGPipe repository from GitHub.
2. Create the Conda environment and install the required dependencies using the automated setup script or the manual installation procedure.
3. Activate the `syngpipe_env` environment.
4. Launch JupyterLab and open `SynGPipe.ipynb`.
5. Select the `Python (syngpipe_env)` kernel and run the notebook.

For detailed instructions, including the automated and manual installation options, see [Installation](Installation).

## What does the pipeline do?

The current notebook organises the work into four stages:

1. **Access to real data:** load the built-in demo dataset or upload a CSV file.
2. **Data preparation:** inspect and adjust metadata, choose a random seed, split the real data into training and test sets, and configure continuous-variable ranges or discretization.
3. **Modelling:** select and train a synthesizer using the training set and generate a synthetic dataset.
4. **Evaluation:** run the fidelity, privacy, and/or utility report.

See [End-to-end workflow](End-to-end-workflow) for the complete sequence.

## Input data and assumptions

- The input is a **tabular CSV dataset**.
- The input dataset is expected to be **pseudonymized**.
- **Direct identifiers must already have been removed** before the dataset is supplied to SynGPipe.
- Users review the automatically inferred metadata and can flag variables such as quasi-identifiers.

SynGPipe does not replace the upstream data governance, pseudonymization, or approval processes required for the source data.

## What is evaluated?

The notebook provides three interactive reports:

- **Fidelity:** compares real and synthetic distributions and relationships at univariate, bivariate, and multivariate levels.
- **Privacy:** examines distances between records and tests a membership-disclosure attack based on distance to the synthetic data.
- **Utility:** compares summary statistics and evaluates downstream models trained on real versus synthetic data, with SHAP-based feature explanations.

See [Evaluation overview](Evaluation-overview) for links to the report documentation.

## Important scope and limitations

- SynGPipe is a **research and testing prototype**, not a production service.
- Not every synthesizer in the notebook is differentially private. Differential privacy is available only for the explicitly labelled DP methods.
- A privacy report is an empirical assessment; it is not a certification that a dataset is anonymous or risk-free.
- The included demo dataset is provided for demonstration only and is not intended for clinical research or diagnostic use.
- Features may change as the prototype develops.