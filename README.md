# Bluebikes 2025: Temporal, Spatial, and Membership Patterns

**DATA 6150 — Data Science Foundations**  
Wentworth Institute of Technology | Fall 2026  
Prof. Andrew Hua

## Project overview

This project analyzes over 4.6 million Bluebikes trips across Metro Boston in 2025 to understand temporal, spatial, and membership usage patterns.

The analysis combines exploratory data analysis, statistical summaries, visualizations, and supervised machine learning using Python, NumPy, Pandas, Matplotlib, and scikit-learn.

## Research questions

- **When:** How does Bluebikes usage vary by month, weekday, and hour?
- **Where:** Which stations and directed routes account for the most trips?
- **Who:** How do trip duration, timing, and bicycle choice differ between members and casual users?
- **Machine Learning:** Can temporal, spatial, and trip characteristics distinguish between membership categories?

## Dataset

The project uses the twelve monthly Bluebikes trip files for 2025.

| Data quality check | Result |
|---|---:|
| Original records | 4,614,300 |
| Exact duplicate rows | 0 |
| Repeated trip IDs | 0 |
| Invalid timestamps | 0 |
| Trips starting outside 2025 | 33 |
| Nonpositive trip durations | 51 |
| Retained trips | 4,614,216 |
| Variables after preparation | 20 |
| Calendar days covered | 365 |

Missing station information and long trips are retained in the common dataset. Additional filters are applied only where necessary and documented in the analysis.

Calendar variables are derived from actual trip start timestamps rather than source filenames.

**Official data sources:**

- [Bluebikes System Data](https://bluebikes.com/system-data)
- [Trip Data Repository](https://s3.amazonaws.com/hubway-data/index.html)
- [Data License Agreement](https://bluebikes.com/data-license-agreement)

## Repository structure

```text
blue-bikes/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   ├── 00_data_preparation.ipynb
│   └── 01_bluebikes_2025_analysis.ipynb
└── data/
    ├── raw/
    └── processed/
```

- `00_data_preparation.ipynb`: Data retrieval, cleaning, validation, feature creation, and Parquet export.
- `01_bluebikes_2025_analysis.ipynb`: Complete temporal, spatial, membership, and machine learning analysis, including visualizations and conclusions.

Data files and local virtual environments are excluded from version control. The required data directories are created during preparation.

## Methodology

The project follows four main analytical steps:

1. **Temporal analysis:** Monthly, weekly, and hourly patterns, daily averages, and rolling averages.

2. **Spatial analysis:** Station rankings, directed routes, geographic visualization, and arrival-departure balances.

3. **Membership analysis:** Trip composition, duration distributions, hourly activity, weekend usage, and bicycle choice.

4. **Machine learning:** Classification using Logistic Regression, Random Forest, and Gradient Boosting, compared against a majority-class baseline.

The machine learning analysis uses a reproducible sample of 200,000 trips, divided into 70% training, 15% validation, and 15% testing.

Feature engineering includes log-transformed trip duration, combined weekday-hour information, same-station trips, and geographic distance.

Model and classification threshold selection are performed using validation data rather than test data.

## Main findings

| Dimension | Key finding |
|---|---|
| When | September had the highest average daily activity, with approximately 19,564 trips per day. |
| Where | MIT at Mass Ave / Amherst St was the busiest departure station, with 78,210 departures. |
| Who | Members accounted for 71.37% of trips. Median duration was 9.37 minutes for members and 14.68 minutes for casual users. |
| Machine Learning | Gradient Boosting achieved a test ROC AUC of 0.7468. |

### Final model performance

| Metric | Test result |
|---|---:|
| Accuracy | 70.64% |
| Balanced Accuracy | 67.67% |
| ROC AUC | 0.7468 |
| Member Recall | 74.6% |
| Casual Recall | 60.7% |

The selected classification threshold is 0.30.

Trip duration is the strongest predictor, followed by temporal and spatial characteristics.

## Reproducing the project

### 1. Prerequisites

- Python 3.12.10 (tested version).
- VS Code with the Python and Jupyter extensions, or JupyterLab.
- Internet connection for the initial dataset download.
- Sufficient memory and storage to process the annual dataset.

The project was developed using Python 3.12.10. Exact package versions are specified in `requirements.txt` to support reproducibility.

### 2. Create a virtual environment

Open a terminal from the repository root.

Check that the Python version is compatible before creating the virtual environment.

**Windows (PowerShell):**

```powershell
python --version
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m ipykernel install --user --name bluebikes-2025 --display-name "Python (Bluebikes 2025)"
```

**macOS / Linux:**

```bash
python3 --version
python3 -m venv .venv
./.venv/bin/python -m pip install -r requirements.txt
./.venv/bin/python -m ipykernel install --user --name bluebikes-2025 --display-name "Python (Bluebikes 2025)"
```

The virtual environment keeps the project dependencies separate from other Python installations.

The `.venv` directory is excluded from version control.

### 3. Select the correct notebook kernel

**Using VS Code:**

1. Open the repository folder in VS Code.
2. Install the Python and Jupyter extensions if necessary.
3. Open the Jupyter notebook.
4. Click **Select Kernel** in the upper-right corner.
5. Select **Python (Bluebikes 2025)** or the Python interpreter inside `.venv`.

**Using JupyterLab:**

On Windows:

```powershell
.\.venv\Scripts\python.exe -m jupyterlab
```

On macOS / Linux:

```bash
./.venv/bin/python -m jupyterlab
```

Open the notebook and select **Python (Bluebikes 2025)** from the kernel menu.

To verify the selected Python environment, run the following in a notebook cell:

```python
import sys
print(sys.executable)
```

The displayed path should point to the project's `.venv` environment.

### 4. Prepare the dataset

Run all cells in:

`notebooks/00_data_preparation.ipynb`

The notebook downloads the twelve monthly ZIP files, combines the records, performs data cleaning and validation, and generates:

```text
data/processed/bluebikes_2025_clean.parquet
data/processed/missing_values_before_cleaning.csv
```

The source files require approximately 194 MB of compressed storage. The cleaned Parquet file is approximately 243 MB.

The cleaned dataset should contain **4,614,216 rows and 20 columns**.

If a locally generated copy of the cleaned dataset already exists at the expected path, this step can be skipped.

### 5. Run the complete analysis

Open:

`notebooks/01_bluebikes_2025_analysis.ipynb`

Select the correct kernel, restart it, and run all cells from top to bottom.

The notebook reproduces the complete analysis, including:

- Data inspection and validation.
- Temporal usage patterns.
- Station and route analysis.
- Membership behavior analysis.
- Machine learning model development and evaluation.
- Feature importance analysis.
- Conclusions, limitations, and future work.

Fixed random seeds are used where relevant to support reproducibility.

### Troubleshooting

| Problem | Solution |
|---|---|
| `ModuleNotFoundError` | Verify that the notebook uses the project environment and that all dependencies are installed. |
| Kernel not available | Run the `ipykernel` registration command again and reopen the notebook. |
| Dataset not found | Run the data preparation notebook and verify the Parquet file path. |
| Insufficient memory | Close unnecessary applications and restart the notebook kernel. |
| PowerShell activation error | Use the environment's Python executable directly, as shown above. |

## Limitations and responsible use

The data represent trips rather than individual riders. Demographic information, travel purposes, and actual routes are unavailable.

The results describe associations rather than causal relationships.

The classification model analyzes completed trips and does not predict membership before departure. Its performance indicates that riding characteristics provide useful information, although membership categories cannot be perfectly distinguished.

The original and processed datasets are not included in the repository. They can be obtained or reproduced from the official Bluebikes source, subject to the Bluebikes Data License Agreement.