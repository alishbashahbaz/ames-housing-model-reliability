# Ames Housing — Model Reliability Analysis

## Project Overview
This project investigates real residential property sales from Ames, Iowa, USA.
The focus is not only on prediction accuracy, but on data quality, validation and the conditions under which a linear regression model becomes unreliable.

**Full research report:** [REPORT.md](REPORT.md)

## Problem Statement
Predicting house prices is challenging because property values depend on multiple characteristics, such as location, size, age, and condition.

Statistical modelling can help estimate house prices by analysing relationships between these characteristics and historical sale prices.

However, missing data, overfitting, and inappropriate validation methods can affect model performance or lead to misleading estimates of prediction accuracy.

## Research Question
How reliably can a linear regression model predict historical residential property sale prices using housing characteristics, and under what conditions does its predictive performance deteriorate?

## Research Objectives
1. Investigate dataset quality and missing values.
2. Explore relationships between property characteristics and selling prices.
3. Develop and evaluate linear regression models against a simple baseline.
4. Document assumptions, limitations, and reproducible results.

## Data Source and Provenance
- **Dataset:** Ames Housing (OpenIntro version): https://www.openintro.org/data/index.php?data=ames
- **Original source:** De Cock, D. (2011). Ames, Iowa: Alternative to the Boston Housing Data as an End of Semester Regression Project. *Journal of Statistics Education*, 19(3).
- **Variable documentation:** http://jse.amstat.org/v19n3/decock/DataDocumentation.txt
- **Origin of the records:** Ames City Assessor's Office; residential property sales from 2006 to 2010 (2010: January–July only).
- **Size:** 2,930 observations, 82 variables.
- **Type:** real observational data (not synthetic).

## Getting the Data
The raw data file is **not included** in this repository (`data/raw/` is listed in `.gitignore`), so that the original file is always obtained unchanged from its source.

To reproduce the analysis:
1. Download `ames.csv` from the OpenIntro link above.
2. Save it as `data/raw/ames.csv`.

## How to Run
1. Install Python 3 (tested with 3.14.7), then install the packages with `pip install -r requirements.txt` (`sqlite3` is included with Python; Jupyter or VS Code is needed to open the notebooks).
2. Open `notebooks/01_dataset_audit.ipynb`.
3. Select **Restart**, then **Run All**. The notebook should run from top to bottom without errors.

**Note on loading:** the CSV is read with `keep_default_na=False` and `na_values=["NA", ""]`, because the default settings convert the valid category "None" in `Mas.Vnr.Type` into missing values. See the Data Loading Note in the notebook.

## Repository Structure

    ames-housing-model-reliability/
    ├── data/raw/                                     # raw data (not tracked by Git)
    ├── figures/                                      # key figures used in REPORT.md
    ├── notebooks/
    │   ├── 01_dataset_audit.ipynb                    # Part 1: data audit, SQL and exploratory figures
    │   ├── 02_statistical_analysis.ipynb             # Part 2: statistics, correlation, uncertainty, tests
    │   ├── 03_regression_model.ipynb                 # Part 3: baseline, linear regression, residuals, sensitivity
    │   └── 04_validation_and_final_evaluation.ipynb  # Part 4: cross-validation, improvements, final test
    ├── .gitignore
    ├── README.md
    ├── REPORT.md                                     # final research report
    └── requirements.txt                              # package versions

## Week 1 Findings (Data Audit and Exploration)
- **Loading error corrected:** default CSV settings turned 1,752 valid "None" values into missing values; correcting this reduced total missing cells from 15,749 to 13,997 (5.83%).
- **Missingness is variable-specific:** missing pool and most garage values mean the feature is absent; two garage records are genuinely incomplete.
- **No duplicates and no invalid prices or areas** were found.
- **Prices are right-skewed:** median $160,000, mean $180,796.
- **Strong associations** of price with overall quality, living area and neighbourhood; price spread increases at higher values.
- **Five properties above 4,000 sq ft:** three Partial sales lie far below the price trend and noticeably change a simple fitted slope.
- **Prices were broadly stable from 2006 to 2010.**
- All cleaning decisions are recorded in the **Cleaning-Decisions Log** at the end of the Part 1 notebook.

## Week 2 Findings (Statistical Analysis)
- **Strongest associations with price:** overall quality (Spearman 0.81) and living area (0.72).
- **Confounding:** the area–price association weakens, but remains positive, within the same quality level.
- **Sensitivity:** three Partial sales (0.1% of the data) noticeably change the Pearson correlation between area and price.
- **Uncertainty:** average prices are estimated precisely, but individual prices vary widely, so individual predictions will be much less precise.
- **Tests:** central air is associated with a much higher median price (confounded); no evidence of a price change after 2008.
- **Eight predictors selected** for modelling, with documented reasons for inclusion and exclusion.

## Week 3 Findings (Linear Regression)
- **Data split:** 64% training, 16% validation, 20% test (held out until Part 4); random seed 42.
- **Performance (validation set):** multiple regression with 8 predictors: MAE $19,288, R² 0.853, compared with a baseline MAE of $52,288.
- **Confounding visible in coefficients:** living area $107 → $44 per sq ft once quality and location are included.
- **Where the model deteriorates:** errors grow with price (heteroscedasticity); cheapest properties have the largest percentage errors; top-quality properties are under-predicted (non-linearity).
- **Sensitivity:** two unusual properties (0.1% of training data) change the living-area coefficient by about 18% but barely change prediction accuracy.

## Week 4 Findings (Validation and Final Evaluation)
- **Cross-validation (5-fold):** final model MAE $19,926 ± 1,567; the single validation split in Part 3 was optimistic.
- **Improvements:** treating overall quality as categorical reduced error in every fold; modelling log price failed badly under extrapolation (a $2.3 million prediction for a $160,000 property) and was rejected.
- **Final test (586 unseen properties, evaluated once):** MAE $20,051, R² 0.861, MAPE 10.9%, close to the cross-validated estimate.
- **Reliability varies by property type:** about 10% error for typical properties, but much higher for very low- or high-quality properties, properties above 3,000 sq ft and some neighbourhoods.

## Current Progress
- ✅ Week 1: data quality audit, SQL analysis, exploratory figures, cleaning-decisions log
- ✅ Week 2: descriptive statistics, correlation, confounding, confidence intervals, hypothesis tests, predictor selection
- ✅ Week 3: baseline, simple and multiple linear regression, residual analysis, sensitivity analysis
- ✅ Week 4: cross-validation, model improvements, subgroup error analysis, final test evaluation and research report

## Technologies
Python, Pandas, NumPy, SciPy, Matplotlib, scikit-learn, SQLite, Jupyter, Git/GitHub.