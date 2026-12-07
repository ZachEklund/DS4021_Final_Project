# World Happiness Report 2026 | DS 4021 Final Project

**Group members:** Zach Eklund, Angel Lai, and Isabelle Lee  
**Course:** DS 4021, University of Virginia

## Research Question

Using data from 2019 to 2025, which model best predicts national life evaluation from six country-level factors (GDP, healthy life expectancy, social support, freedom to make life choices, generosity, and perceptions of corruption), and how large is GDP's contribution relative to the other five?

In our research question, a factor's "contribution" is the World Happiness Report's published contribution score for that factor. It is measured in points on the 0–10 life evaluation scale, relative to the report's benchmark (the lowest observed value on each factor). We compare the average contributions of the six factors to see how large GDP's contribution is relative to the others, and we evaluate which regression model best predicts national life evaluation from those scores. We also measure each factor's predictive contribution with permutation importance (the drop in R² when that feature is shuffled) from the neural network across the grouped cross-validation folds, and we compare the full network with a GDP-only network.

## Repository Contents

The repository contains the original data and the project’s working and reporting
sets. It also houses the descriptive analysis, individual modeling notebooks,
final reporting-set evaluation, and final report.

### 1. Software and Platform

- **Python:** 3.10–3.13 (Zach: 3.13.5; Angel: 3.10.12; Isabelle: [VERSION])
- **Notebook environment:** Jupyter Notebook
- **Operating system:** macOS and Windows 
- **Packages:** pandas, NumPy, scikit-learn (1.6+), Matplotlib, seaborn, and PyTorch (2.4+)

To install the project packages in your Python environment:

```bash
python -m pip install notebook pandas numpy scikit-learn matplotlib seaborn torch
```

Open the repository in Jupyter and select the Python kernel where the packages
are installed. Run each notebook from top to bottom.

### 2. Map of Project Files

The tree below shows the repository layout

```text
.
├── README.md
├── Data/
│   ├── raw/
│   │   └── WHR26_Data_Figure_2.1.xlsx
│   ├── working_set.csv
│   ├── reporting_set.csv
│   └── reporting_set.sha256
├── NOTEBOOKS/
│   ├── descriptive_analysis.ipynb
│   ├── zach_ridge_svr.ipynb
│   ├── isabelle_randforest_gradboosting.ipynb
│   ├── Angel_Lai_Neural_Network.ipynb
│   └── final_reporting_evaluation.ipynb
├── OUTPUT/                          # Figures and tables saved by the notebooks
│   ├── fig_average_contributions.png
│   ├── fig_correlation_heatmap.png
│   ├── fig_country_extremes.png
│   ├── fig_feature_distributions.png
│   ├── fig_predictor_vs_target.png
│   ├── fig_target_distribution.png
│   ├── final_learning_curve.png
│   ├── final_model_comparison.csv
│   ├── final_model_comparison.png
│   ├── final_reporting_pred_vs_actual.png
│   └── final_reporting_results.csv
├── src/
│   └── make_split.py
└── final_report.pdf
```

### 3. Group Member Responsibilities

| Group member | Individual modeling assignment | Notebook |
| --- | --- | --- |
| Zach Eklund | Penalized linear regression (Ridge) and Support Vector Regression (SVR) | `NOTEBOOKS/zach_ridge_svr.ipynb` |
| Angel Lai | Neural network implemented and trained in PyTorch | `NOTEBOOKS/Angel_Lai_Neural_Network.ipynb` |
| Isabelle Lee | Bagging-type model (Random Forest) and Boosting-type model (Gradient Boosting) | `NOTEBOOKS/isabelle_randforest_gradboosting.ipynb`|

## Data and Evaluation

The original workbook contains 2,116 country-year rows. The outcome is the
three-year average national life evaluation score from the Gallup World Poll.
The six predictors are the published `Explained by` contributions for log GDP
per capita, social support, healthy life expectancy, freedom to make life choices,
generosity, and perceptions of corruption.

- **Working set (`Data/working_set.csv`):** 1,692 rows from the original split.
  Use this file for descriptive analysis, training, cross-validation, and model
  selection. The modeling analysis focuses on 2019–2025 observations with all
  six contribution scores and the outcome available.
- **Reporting set (`Data/reporting_set.csv`):** The original 424 held-out rows,
  selected with `random_state=42` and stratified by `Year`. Use this file only
  for the final evaluation, after selecting the model and its hyperparameters
  using the working set.
- **Split script (`src/make_split.py`):** Documents how the original 80/20
  split was created.

To verify the reporting-set checksum from the repository root:

```bash
sha256sum -c Data/reporting_set.sha256
```

### Data Source

[World Happiness Report 2026 — Data for Figure 2.1](https://www.worldhappiness.report/data-sharing/)  
[World Happiness Report 2026 — Chapter 2 and variable definitions](https://files.worldhappiness.report/WHR26_Ch02.pdf)
