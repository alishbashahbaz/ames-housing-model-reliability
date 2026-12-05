# Ames Housing — Model Reliability Analysis

## Project Overview
This project investigates real residential property sales from Ames, Iowa, USA.
The focus is not only on prediction accuracy, but on data quality, validation and the conditions under which a linear regression model becomes unreliable.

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
1. Install Python 3 with `pandas`, `matplotlib` and `jupyter` (`sqlite3` is included with Python).
2. Open `notebooks/01_dataset_audit.ipynb`.
3. Select **Restart**, then **Run All**. The notebook should run from top to bottom without errors.

**Note on loading:** the CSV is read with `keep_default_na=False` and `na_values=["NA", ""]`, because the default settings convert the valid category "None" in `Mas.Vnr.Type` into missing values. See the Data Loading Note in the notebook.

## Repository Structure

    ames-housing-model-reliability/
    ├── data/raw/                   # raw data (not tracked by Git)
    ├── notebooks/
    │   └── 01_dataset_audit.ipynb  # Week 1: data audit, SQL and exploratory figures
    ├── .gitignore
    └── README.md

## Week 1 Findings (Data Audit and Exploration)
- **Loading error corrected:** default CSV settings turned 1,752 valid "None" values into missing values; correcting this reduced total missing cells from 15,749 to 13,997 (5.83%).
- **Missingness is variable-specific:** missing pool and most garage values mean the feature is absent; two garage records are genuinely incomplete.
- **No duplicates and no invalid prices or areas** were found.
- **Prices are right-skewed:** median $160,000, mean $180,796.
- **Strong associations** of price with overall quality, living area and neighbourhood; price spread increases at higher values.
- **Five properties above 4,000 sq ft:** three Partial sales lie far below the price trend and noticeably change a simple fitted slope.
- **Prices were broadly stable from 2006 to 2010.**
- All cleaning decisions are recorded in the **Cleaning-Decisions Log** at the end of the notebook.

## Current Progress
- ✅ Week 1: data quality audit, SQL analysis, exploratory figures, cleaning-decisions log
- ⏳ Week 2: descriptive and inferential statistics
- ⏳ Week 3: baseline and linear regression
- ⏳ Week 4: validation, error analysis and research report

## Technologies
Python, Pandas, Matplotlib, SQLite, Jupyter, Git/GitHub. Scikit-learn planned for Weeks 3–4.

  