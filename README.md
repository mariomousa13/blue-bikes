# Bluebikes 2025: Temporal, Spatial, and Membership Patterns

**DATA 6150 — Data Science Foundations**

This project examines Bluebikes trip records from 2025 to investigate how usage varies over time, across stations and routes, and between membership categories. The study covers the Metro Boston system rather than only the City of Boston.

The analysis uses Python, NumPy, Pandas, and Matplotlib in Jupyter notebooks.

## Research questions

1. **When:** How does Bluebikes usage vary by month, day of the week, and hour?
2. **Where:** Which stations and directed routes account for the most trips?
3. **Who:** How do trip characteristics differ between members and casual users?

Membership categories describe subscription types. The data do not identify individual riders or provide demographic information.

## Data sources

Monthly trip files are publicly available through Bluebikes:

- [Bluebikes System Data](https://bluebikes.com/system-data)
- [Trip Data Repository](https://s3.amazonaws.com/hubway-data/index.html)

The project combines the twelve monthly files for 2025, approximately 194 MB compressed. Filenames follow `YYYYMM-bluebikes-tripdata.zip`, except November: `202511-bluebikes-tripdata.csv.zip`.

## Repository structure

```text
blue-bikes/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   └── 00_data_preparation.ipynb
├── data/
│   ├── raw/
│   └── processed/
└── figures/
```

`00_data_preparation.ipynb` contains the shared data preparation workflow and its recorded outputs. Separate notebooks for temporal, spatial, and membership analyses are planned.

Data files are excluded from version control. The data directories are created by the preparation notebook and may be absent from a fresh clone.

## Data preparation

Preparation consists of the following steps:

1. Download and load the twelve monthly ZIP files.
2. Combine the monthly tables with Pandas while preserving source-file information.
3. Examine missing values, duplicate rows, repeated trip IDs, and category values.
4. Parse timestamps and calculate trip duration.
5. Retain trips starting in 2025 with valid timestamps and positive durations.
6. Derive calendar variables and verify daily coverage.
7. Export the common analytical dataset in Parquet format.

### Quality checks and exclusions

| Check | Result |
| --- | ---: |
| Original records | 4,614,300 |
| Exact duplicate rows | 0 |
| Repeated trip IDs | 0 |
| Invalid timestamps | 0 |
| Records excluded for starts outside 2025 | 33 |
| Records excluded for nonpositive duration | 51 |
| Retained records | 4,614,216 |
| Days with records in 2025 | 365 |

The exported dataset contains **4,614,216 rows and 20 columns**. Records on every calendar day establish daily presence, but do not demonstrate that all system trips were captured.

Missing values are concentrated in station information and destination coordinates. These records remain in the common dataset because they can support analyses that do not require those fields. Long trips are also retained. Any additional station or duration filters belong to the relevant analysis and require documentation.

Some source files include trips that started in the preceding month. Calendar summaries therefore use actual start timestamps rather than source filenames.

### Derived variables

| Variable | Definition |
| --- | --- |
| `duration_min` | Elapsed trip duration in minutes |
| `date` | Start date normalized to midnight |
| `month` | Month of trip start, 1–12 |
| `hour` | Hour of trip start, 0–23 |
| `weekday` | Day of trip start, Monday = 0 through Sunday = 6 |
| `is_weekend` | Indicator for Saturday or Sunday |
| `source_month` | Month indicated by the source filename; provenance rather than the analytical trip month |

Station IDs are stored as text. Membership categories are `member` and `casual`; bicycle types are `classic_bike` and `electric_bike`.

## Reproducibility

### Environment

Dependencies are listed in `requirements.txt`. Installation from the repository root:

```sh
python -m pip install -r requirements.txt
```

The notebooks can be opened in VS Code with its Python and Jupyter extensions, or through JupyterLab:

```sh
python -m jupyterlab
```

The notebook kernel must use the Python environment containing the installed dependencies. Parquet support is provided by `pyarrow`.

### Rebuilding the analytical dataset

Running all cells of `notebooks/00_data_preparation.ipynb` in order downloads the source files and produces:

```text
data/processed/bluebikes_2025_clean.parquet
data/processed/missing_values_before_cleaning.csv
```

The workflow requires an internet connection for the initial download and several GB of available memory. Existing ZIP files are reused. The annual dataset requires `months = range(1, 13)`; a single-month trial is insufficient for the reported annual results.

### Loading an existing analytical dataset

The preparation workflow can be skipped when an existing copy of the common Parquet file is available. The file must be placed at `data/processed/bluebikes_2025_clean.parquet`. It is approximately 243 MB and is distributed separately from the Git repository.

**Dataset:** [Download bluebikes_2025_clean.parquet from Google Drive](https://drive.google.com/file/d/1OZ9FNI3_-puaEAS-Po-g12ixKt_UYW6A/view?usp=drive_link). Access is subject to the file's Google Drive sharing permissions.

After download, the expected local path is `data/processed/bluebikes_2025_clean.parquet`. The file is loaded locally by Pandas; it does not need to be uploaded to GitHub.

The following cell supports execution from either the repository root or the `notebooks` directory:

```python
from pathlib import Path
import pandas as pd

ROOT = Path.cwd().parent if Path.cwd().name == 'notebooks' else Path.cwd()
df = pd.read_parquet(ROOT / 'data/processed/bluebikes_2025_clean.parquet')

print(df.shape)  # Expected: (4614216, 20)
display(df.head())
```

## Analysis plan

The temporal analysis will examine seasonal, weekly, and hourly patterns. The spatial analysis will examine station activity and directed origin–destination routes. The membership analysis will compare duration, timing, and bicycle type between subscription categories.

Pandas operations will include grouping, pivot tables, MultiIndex summaries, merges, and time-series aggregation. NumPy will support numerical summaries and filtering, while Matplotlib will support visualization. Comparisons will use appropriate denominators, such as trips per day and within-category percentages.

The three components will contribute to a common account of when and where usage occurs and how those patterns differ by membership category. Findings will describe associations rather than causal effects.

## Version control

The repository stores notebooks, documentation, dependency specifications, and selected figures. `.gitignore` excludes the contents of `data/raw/` and `data/processed/`, notebook checkpoints, and local environment files. Large datasets are distributed separately or regenerated through the preparation notebook.
