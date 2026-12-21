# DLC Assignment 1 • Network intrusion detection

The notebook compares logistic regression, histogram-based gradient boosting and a PyTorch multilayer perceptron (MLP) on CIC-IDS2017 network flows. Each model predicts whether a flow is benign (0) or an attack (1). A separate experiment measures train–test overlap when duplicate flows are retained.

## Prepare the data

Obtain the CIC-IDS2017 machine learning CSV archive and its MD5 checksum from the Canadian Institute for Cybersecurity at the University of New Brunswick. The dataset is excluded from the submission.

Place the following files in the project folder that contains the notebook.

| Relative path | Contents |
| --- | --- |
| `data/MachineLearningCSV.zip` | Original archive |
| `data/MachineLearningCSV.md5` | Archive checksum |
| `data/extracted/MachineLearningCVE/` | Eight extracted CSV files with their original names |

## Set up a new environment

Use Windows, Python 3.13.5 and VS Code with the Python and Jupyter extensions. The reference environment uses the CUDA 12.8 build of PyTorch. All Python package versions are pinned in `requirements.txt`.

Open PowerShell in the project root. For a fresh installation, run the following commands.

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install torch==2.10.0+cu128 --index-url https://download.pytorch.org/whl/cu128
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pip check
```

## Run the notebook

1. Open the project folder in VS Code and select `DLC_Assignment_1.ipynb`.
2. Select `.venv\Scripts\python.exe` as the notebook kernel.
3. Choose **Restart Kernel**, then **Run All**. Run Tasks 1–6 in order because later cells reuse earlier variables. A rerun can replace locally generated results.
4. Check the split counts and evaluation files below. The notebook displays results and saves tables and figures under `results/`.

## Reproducibility

| Setting | Reference run |
| --- | --- |
| Hardware | CPU for scikit-learn, NVIDIA GeForce GTX 1660 SUPER (6 GiB) for the MLP |
| Framework | PyTorch 2.10.0+cu128, CUDA 12.8 |
| Split and classical model seed | 42 |
| MLP seeds | 42, 123, 2026. Seed 42 is used for the test comparison. |
| Clean split | 70% training, 15% validation, 15% testing |
| Clean row counts | 1,539,412 training, 329,874 validation, 329,874 testing |
| Runtime | Allow at least 30 minutes on similar hardware. The three MLP runs took 27.70 minutes in total. Data preparation, classical model selection and evaluation take additional time. |

## Check the results

- `split_manifest.csv` records the clean split assignment for each retained row.
- `results/mlp/mlp_seed_results.csv` contains the three training runs.
- `results/evaluation/final_model_comparison.csv` contains the main test metrics. The notebook selects each decision threshold by maximizing validation F1. The primary metric is area under the precision–recall curve (PR-AUC).
- `results/leakage/clean_vs_naive_metrics.csv` and `results/leakage/clean_vs_naive_summary.csv` compare the two pipelines.

The reference clean run had zero matching test rows in training. HistGradientBoosting achieved a test PR-AUC of 0.999791. Task 6 deliberately fits preprocessing on all rows and retains duplicates. In that experiment, 58,883 of 424,612 test rows matched training features. Use the clean evaluation for the main results.

Project Structure
DLC_Assignment_1.ipynb — Main notebook containing Tasks 1–6.
requirements.txt — Required Python libraries and versions.
split_manifest.csv — Saved training, validation and test split assignments.
results/ — Generated experiment results and visualizations.
data/ — Local dataset directory, excluded from GitHub.

Experimental Results
Three models were evaluated on the cleaned CIC-IDS2017 dataset.

| Model | PR-AUC | F1-Score | Recall |
|---|---|---|---|
| Logistic Regression | 0.976519 | 0.935050 | 0.937831 |
| HistGradientBoosting | 0.999791 | 0.994974 | 0.993178 |
| MLP | 0.999551 | 0.993506 | 0.992028 |

HistGradientBoosting achieved the best overall performance.
However, detecting Bot traffic remained challenging, with
a recall of 52.38%.

Data Leakage Experiment
The naive pipeline contained 58,883 overlapping test samples
(13.87%), while the clean pipeline had zero overlap between
the training, validation and test sets.
