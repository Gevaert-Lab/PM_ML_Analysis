# MPM vs AEX + HC classification from plasma proteomics

Feature selection and logistic regression (plus PySR symbolic regression) to separate **MPM** from **AEX + HC**
samples. Models are trained on the discovery cohort and tested on an independent validation cohort.
All runs are tracked with MLflow.

## Repository content

```
Data/                              input files (see below)
ML_Analysis.ipynb            1. runs the models and logs them to MLflow
ML_Export_Mlflow.ipynb       2. exports reports and figures from the MLflow runs
environment.yml                    software environment
```

## Data (`Data/`)

| File | Used by | Content |
|---|---|---|
| `Discovery_725.csv` | notebook 1 | discovery cohort, normalized (StandardScaler) |
| `Validation_725_noG067.csv` | notebook 1 | validation cohort, normalized, sample G067 removed |
| `protein_summarized.csv` | notebook 2 | discovery, raw values (for boxplots) |
| `protein_summarized_imputed_va.csv` | notebook 2 | discovery, imputed values (for boxplots) |
| `protein_summarized_histcohort_version2.csv` | notebook 2 | validation, raw values (for boxplots) |
| `protein_summarized_histcohort_imputed_va_version2.csv` | notebook 2 | validation, imputed values (for boxplots) |

Rows are samples (notebook 1) or proteins (notebook 2); the sample name starts or contains the group (`MPM`, `AEX`, `HC`).

## How to run

1. Create the environment:
   ```bash
   conda env create -f environment.yml
   conda activate mpm_aex_hc
   ```
2. Run `ML_Analysis.ipynb` from the repository folder (Run All). It selects proteins with five methods
   (univariate FDR, RFE, random forest, Boruta, mRMR) and with PySR, trains the logistic regression and logs
   everything to the MLflow experiment `MPM_AEX+HC`. PySR installs Julia the first time (needs internet) and is slow.
3. Run `ML_Export_Mlflow.ipynb` from the **same folder** (it reads the MLflow runs created in step 2).
   The gene-name lookup needs internet.

## Output

`reports/<method>/` for every method, containing `report.md`, the figures (ROC / precision-recall curves,
coefficients, VIF, protein boxplots) and `curve_data/` with the data to redraw the curves
(see `README_curve_data.md`).

MLflow results are stored in `mlflow.db` and `mlruns/`. View them with `mlflow ui`.

## Notes

- Random seed: 42.
- The stability filter threshold is set high (100), so no protein is removed.
- AUC confidence intervals are stratified bootstrap intervals on the validation cohort.
