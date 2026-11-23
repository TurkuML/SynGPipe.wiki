## Prerequisites

Install either [Miniconda](https://docs.conda.io/en/latest/miniconda.html) or [Anaconda](https://www.anaconda.com/). The repository also requires Git to clone the source code.

The documented Conda environment uses **Python 3.10**.

## 1. Check that Git is installed

Open the Anaconda Prompt on Windows, or a terminal on macOS/Linux, and run:

```bash
git --version
```

If Git is not installed, the repository README documents this Conda command:

```bash
conda install git
```

## 2. Clone the SynGPipe repository

```bash
git clone https://github.com/TurkuML/SynGPipe.git
```

## 3. Change to the repository directory

```bash
cd SynGPipe
```

Use the actual directory name created by your clone operation if it differs in letter case.

## 4. Create the Conda environment

### Option A — automated setup (recommended)

Run the setup script from the repository directory:

```bash
python setup_env.py syngpipe_env
```

When setup finishes, activate the environment:

```bash
conda activate syngpipe_env
```

### Option B — manual setup

Run the following commands in order:

```bash
conda create -n syngpipe_env python=3.10 git
conda activate syngpipe_env
pip install -r requirements.txt
python -m ipykernel install --user --name syngpipe_env --display-name "Python (syngpipe_env)"
```

## 5. Launch JupyterLab

With `syngpipe_env` activated, run:

```bash
jupyter lab
```

In JupyterLab, open **`SynGPipe.ipynb`** from the file browser.

## 6. Run the notebook

1. Select the **Python (syngpipe_env)** kernel.
2. Run the notebook cell by pressing **Shift+Enter**.
3. Scroll to the top of the notebook output if the first pipeline step is not immediately visible.
4. Start at **1. Upload a CSV file for the Real dataset**.

The current notebook is designed to display its graphical interface while hiding the code cell. To reveal the code cell, right-click and select **Clear Output of All Cells**.

## Common setup checks

| Situation | Check or action |
|-----------|-----------------|
| `git` is not recognised | Check `git --version`; install Git if needed. |
| The notebook cannot find its packages | Confirm that the selected kernel is **Python (syngpipe_env)**. |
| The interface appears to start partway down the page | Scroll up to the first pipeline step. |
| You need to inspect the notebook code | Right-click the notebook and choose **Clear Output of All Cells**. |

## Next step

Continue with the [End-to-end workflow](End-to-end-workflow).