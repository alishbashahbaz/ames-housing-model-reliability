# How Reliable Is Linear Regression for Predicting House Prices? Evidence from the Ames Housing Data

**Author:** Alishba Shahbaz
**Repository:** https://github.com/alishbashahbaz/ames-housing-model-reliability

## 1. Research Question

How reliably can a linear regression model predict historical residential property sale prices using housing characteristics, and under what conditions does its predictive performance deteriorate?

The aim was not to maximise accuracy, but to assess data quality, validate the model honestly, and identify where its predictions can and cannot be trusted.

## 2. Data and Provenance

- **Source:** Ames Housing dataset (OpenIntro version), originally compiled by De Cock (2011) from Ames City Assessor's Office records.
- **Coverage:** 2,930 residential property sales in Ames, Iowa, from 2006 to July 2010; 82 variables.
- **Type:** real observational data. The documentation describes it as essentially the full population of sales in this period, not a random sample.
- **Target:** sale price in nominal US dollars (not adjusted for inflation).

## 3. Data Quality and Preprocessing

- **Loading error detected and corrected:** default CSV settings converted the valid category "None" (no masonry veneer) into missing values for 1,752 properties. Loading with explicit missing-value markers reduced total missing cells from 15,749 to 13,997 (5.83%).
- **Missingness is variable-specific:** missing pool quality (2,917 properties) and most missing garage attributes (157) indicate an absent feature; two garage records are genuinely incomplete.
- **No duplicate records** and no negative, zero or missing prices or living areas were found.
- **Unusual observations:** five properties exceed 4,000 sq ft. Three of them, all Partial sales of unfinished new homes in the Edwards neighbourhood, sold for $160,000–$184,750, far below the trend. The two lowest prices ($12,789 and $13,100) belong to quality-1 and quality-2 properties and were retained as plausible genuine sales.
- **No observations were removed.** All decisions are recorded in a cleaning-decisions log (Part 1).
- **Modelling preprocessing** (inside a scikit-learn pipeline, learned from training data only): median imputation for two missing numerical values; one-hot encoding for categorical predictors, grouping neighbourhoods with fewer than 10 training sales.

![Figure 3: Sale price vs living area](figures/fig3_area_vs_price.png)

*Figure 3. Sale price against above-ground living area for all 2,930 properties. Red points are the five properties above 4,000 sq ft; the three in the lower right are Partial sales far below the general trend.*

## 4. Exploratory and Statistical Findings

- Prices are right-skewed (median $160,000; mean $180,796; middle 50% between $129,500 and $213,500).
- Overall quality (Spearman ρ = 0.81) and living area (ρ = 0.72) have the strongest associations with price. Median prices rise from $50,150 at quality 1 to $451,950 at quality 10, with larger increases at higher ratings.
- Prices were stable between 2006 and 2010 (yearly medians $155,000–$165,125; no significant difference before and after 2008, p = 0.226).
- **Confounding:** within the same quality level, the area–price correlation falls to 0.42–0.70. Central air conditioning is associated with a $68,000 higher median price, but this difference is largely explained by other characteristics (Section 6).
- **Uncertainty:** the average price is estimated precisely (95% CI for the mean: $177,903–$183,689), but individual prices vary far more (standard deviation ≈ $80,000), so individual predictions are inherently uncertain.
- **Eight predictors** were selected: overall quality, living area, basement area, garage area, year built, lot area, neighbourhood and central air. Redundant variables (garage capacity, room count) and variables with unresolved data issues were excluded.

## 5. Validation Design and Baseline

- The data were split once (random seed 42) into a development set (2,344 properties) and a test set (586 properties). The test set was used only once, at the end, after all modelling decisions had been recorded.
- Models were compared using 5-fold cross-validation on the development set.
- **Baseline:** predicting the training median for every property (cross-validated MAE $54,123).

## 6. Linear Regression Models

| Model (5-fold cross-validation) | MAE (mean ± SD) | R² (mean ± SD) |
|---|---|---|
| Baseline (median) | $54,123 ± 2,385 | −0.06 ± 0.02 |
| Simple regression (living area) | $37,658 ± 1,074 | 0.48 ± 0.05 |
| Multiple regression (8 predictors) | $21,242 ± 1,620 | 0.80 ± 0.08 |
| **Final: quality as categorical** | **$19,926 ± 1,567** | **0.81 ± 0.10** |

- The least-squares coefficients from scikit-learn were verified with the matrix solution of (XᵀX)β = Xᵀy.
- Adding predictors changed coefficients substantially: the living-area effect fell from about $107 to $44 per sq ft, and the central-air difference from $68,000 to about $9,900, consistent with the confounding found in Section 4.
- Treating overall quality as categorical reduced error in every fold, reflecting its non-linear effect.
- Modelling log price reduced error in four of five folds but failed in the fold containing two Partial sales, predicting about $2.3 million for a property sold for $160,000. Back-transformed log predictions grow very rapidly when extrapolating to extreme properties, so this version was rejected.

## 7. Final Test Evaluation

| Model (586 test properties) | MAE | RMSE | R² | MAPE |
|---|---|---|---|---|
| Baseline (median) | $63,838 | $94,323 | −0.11 | 33.0% |
| Final model | $20,051 | $33,354 | 0.861 | 10.9% |
| Final model, properties ≤ 4,000 sq ft (n = 585) | $19,529 | $30,550 | 0.884 | 10.6% |

The test MAE is very close to the cross-validated estimate, so the model generalises well to unseen properties. The single test property above 4,000 sq ft, a Partial sale predicted at $510,223 but sold for $184,750, reduced R² from 0.884 to 0.861 on its own.

## 8. Where the Model Deteriorates

Out-of-fold errors on the development set (overall MAPE 12.3%) show that reliability depends strongly on the type of property:

- **Quality:** lowest error at quality 6–7 (MAPE 9.1–9.7%); much higher at quality 1–4 (25.6%, with systematic over-prediction) and 9–10 (19.1%).
- **Size:** lowest error at 1,000–1,499 sq ft (10.7%); very high above 3,000 sq ft (49.4%, or 19.1% excluding the Partial sales).
- **Neighbourhood:** MAPE ranges from about 7% (e.g. CollgCr, Gilbert) to 20–24% (e.g. Edwards, StoneBr, IDOTRR).
- **Error spread increases with price** (heteroscedasticity), so one overall error figure understates uncertainty for expensive properties.
- **Influential observations:** removing two Partial sales (0.1% of the training data) changed the living-area coefficient by about 18% but changed prediction accuracy by less than 4%. The model is more reliable for **prediction** than for **interpreting individual coefficients**.

![Figure 9: Prediction error by quality level](figures/fig9_error_by_quality.png)

*Figure 9. Cross-validated mean absolute percentage error by overall quality. Errors are lowest for mid-quality properties and highest at both extremes (U-shape).*

![Figure 7: Residuals vs predicted prices](figures/fig7_residuals_vs_predicted.png)

*Figure 7. Residuals against predicted prices (validation set, multiple regression). The spread of errors widens as predicted price increases (heteroscedasticity).*

**Scope:** the model is most reliable for typical properties (quality 5–7, about 1,000–2,000 sq ft; 57% of the data, MAPE ≈ 10%) and should be used with caution for very low- or high-quality properties, properties above about 3,000 sq ft, certain neighbourhoods, and non-standard sales.

## 9. Limitations

- **Generalisability:** one city, one period (2006–2010) and nominal prices; performance elsewhere or in other years is unknown.
- **Association, not causation:** coefficients describe associations among correlated predictors and are sensitive to a few observations.
- **Exploratory analysis used the full dataset:** the data audit and predictor selection (Parts 1–2) were carried out before the test set was separated. Modelling decisions after the split used only development data, but earlier choices may be slightly informed by the test properties.
- **Unequal error spread:** no prediction intervals were produced, so the uncertainty of individual predictions is not quantified.
- **Small subgroups:** results for extreme qualities, very large properties and some neighbourhoods are based on few observations.
- **Sale conditions:** non-standard sales (e.g. Partial sales) were not modelled explicitly.
- **Single random split:** the test result is based on one split of 586 properties.

## 10. Conclusion

A linear regression model with eight property characteristics predicts Ames sale prices with an average error of about $20,000 (about 11%) on unseen data, a 69% improvement over a naive baseline, and its cross-validated performance closely matched its final test performance. However, reliability is not uniform: errors are smallest for typical mid-quality, mid-sized properties and rise sharply for very low- and high-quality properties, very large properties, certain neighbourhoods and non-standard sales. A small number of unusual observations barely affects average accuracy but substantially changes the model's coefficients, and a log transformation that improves typical predictions can fail dramatically under extrapolation. Average performance metrics alone therefore conceal the conditions under which a linear model becomes unreliable.

**What would challenge these conclusions:** substantially larger errors on sales from other years or cities; subgroup error patterns that disappear with more data; or a model that reduces errors for extreme properties without increasing them for typical ones.

## Reproducibility

All analysis is in four notebooks (`notebooks/01`–`04`), which run from top to bottom with fixed random seeds (42). Data must be downloaded separately (see README).

## Reference

De Cock, D. (2011). Ames, Iowa: Alternative to the Boston Housing Data as an End of Semester Regression Project. *Journal of Statistics Education*, 19(3).