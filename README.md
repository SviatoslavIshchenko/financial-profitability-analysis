# Business Financial Performance and Profitability Analysis

![Python](https://img.shields.io/badge/Python-Data%20Analysis-3776AB?logo=python&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white) ![Statistics](https://img.shields.io/badge/Statistics-OLS%20%26%20Diagnostics-087F80) ![Status](https://img.shields.io/badge/Status-Portfolio%20Project-2F4B66)

**Financial data analysis | Econometric modeling | Regression diagnostics | Sensitivity and robustness assessment**

[Executive Summary (PDF)](reports/Financial_Profitability_Executive_Summary.pdf) · [Full Jupyter Notebook](notebooks/Financial_Profitability_Analysis_Final.ipynb) · [Dataset documentation](data/README.md)

## Executive Overview

This project investigates business profitability and financial leverage using cross-sectional financial data for 150 businesses across 40 U.S. geographic regions, including Washington, D.C. It combines exploratory data analysis, regional benchmarking, econometric modeling and a structured evaluation of model reliability.

The central finding is that the available financial predictors provide negligible explanatory power for profitability. Extreme observations substantially affect descriptive statistics and regression estimates. The project demonstrates how diagnostic testing and sensitivity analysis can prevent misleading business conclusions, even when a model can be fitted successfully.

| Project metric | Scope |
|---|---:|
| Business observations | 150 |
| Geographic regions | 40 |
| Financial indicators | 6 |
| Numbered analytical sections | 16 |
| Predictor-based regression specifications | 6 |
| Intercept-only baseline | 1 |
| Core models assessed for robustness | 3 |
| Sensitivity scenarios | 4 |
| Robustness indicators per core model | 11 |

## Business Context

Financial analysts use profitability, leverage and business size indicators to evaluate performance and support decisions. However, extreme values, uneven regional samples, multicollinearity and unstable estimates can undermine conventional financial assessments. This project evaluates those risks rather than assuming that financial indicators necessarily predict profitability.

## Project Objectives

- Assess data quality, distributions and potential outliers.
- Investigate associations between financial leverage and profitability.
- Compare regional profitability while accounting for sample size and extreme observations.
- Compare alternative OLS specifications against an intercept-only baseline.
- Diagnose regression assumptions, multicollinearity and influential observations.
- Evaluate sensitivity and robustness across alternative sample compositions.

## Dataset Description

The input file is `business_financial_data.csv`, containing eight variables.

| Variable | Analytical role |
|---|---|
| Business ID | Identifier |
| Business State | Geographic grouping |
| Total Long-term Debt | Candidate predictor |
| Total Equity | Candidate predictor |
| Debt to Equity | Candidate predictor |
| Total Liabilities | Candidate predictor |
| Total Revenue | Candidate predictor |
| Profit Margin | Response variable |

Debt to Equity is defined as long-term debt divided by total equity. Profit Margin and Debt to Equity are recorded as ratios; percentage presentations are derived where appropriate. The original provider, reporting period, currency, monetary scale and sampling design remain unverified. Financial amounts are retained in their original recorded units.

**Data availability:** The original CSV is not distributed in this repository because its redistribution license could not be verified. Saved notebook outputs are available for review. See [dataset documentation](data/README.md).

## Technologies & Tools

| Technology | Application |
|---|---|
| Python | Computational workflow |
| Jupyter Notebook / Google Colab | Interactive analysis and documentation |
| pandas | Data validation, aggregation and analytical tables |
| NumPy | Numerical calculations |
| Matplotlib / Seaborn | Statistical visualization |
| SciPy | Correlation analysis and statistical tests |
| statsmodels | OLS estimation, inference and diagnostics |
| scikit-learn | Regression error metrics |

## Analytical Workflow

1. Data loading, validation and financial consistency checks.
2. Descriptive statistics, distributions and Tukey IQR outlier detection.
3. Pearson and Spearman correlation analysis and significance testing.
4. Regional profitability benchmarking and sample-size sensitivity.
5. Simple and multiple OLS regression, VIF and information criteria.
6. Residual diagnostics, normality tests, heteroscedasticity tests and influence analysis.
7. Re-estimation across four sample scenarios.
8. Multidimensional robustness classification and business recommendations.

## Exploratory Data Analysis & Outlier Detection

The dataset contains 150 unique observations with no missing values, duplicate records, zero values or infinite financial values. Seven businesses report negative equity and eleven report negative profit margins. Financial distributions exhibit substantial heterogeneity and asymmetry.

![Distribution of financial indicators](images/01_financial_distributions.png)

*Distributions of six financial indicators using histograms and kernel density estimation.*

![Financial indicators and potential outliers](images/02_financial_outliers.png)

*Potential outliers identified using Tukey's 1.5 × IQR criterion; unusual observations are not automatically treated as errors.*

![Impact of an extreme outlier](images/03_outlier_impact.png)

| Profitability statistic | Original sample | Excluding observation 42 |
|---|---:|---:|
| Businesses | 150 | 149 |
| Mean profit margin | -55.78% | 25.87% |
| Median profit margin | 26.87% | 27.16% |

Observation 42 has a profit margin of approximately -12,222.11%. Its exclusion changes the mean by 81.65 percentage points, while the median changes by only 0.29 percentage points. The alternative sample is a sensitivity experiment, not a correction of a confirmed data error.

## Correlation & Financial Relationship Analysis

![Pearson correlation matrix](images/04_correlation_matrix.png)

Strong correlations among liabilities, long-term debt and equity indicate potential multicollinearity. Profit margin exhibits negligible linear correlations with the available financial indicators in the original sample.

![Financial leverage and profitability](images/05_leverage_profitability.png)

| Debt-to-equity vs. profit margin | Pearson r |
|---|---:|
| Original sample | 0.0243 |
| Excluding observation 42 | -0.0321 |

Neither association is statistically significant at the 5% level. Across four sample configurations, none of the eight Pearson and Spearman tests reaches statistical significance. These results do not establish the absence of an underlying economic relationship.

## Regional Profitability Analysis

![Regional profitability](images/06_regional_profitability.png)

Top five regions by unweighted mean business profit margin, restricted to regions with at least five observations in the original sample:

| Region | Mean profit margin |
|---|---:|
| Wisconsin | 48.33% |
| Massachusetts | 35.35% |
| Colorado | 34.60% |
| Minnesota | 33.32% |
| New York | 31.57% |

Twenty-two regions contain only one or two businesses; only twelve contain at least five. The minimum sample-size criterion is descriptive and does not establish representativeness. Rankings apply to the observed businesses, not entire regional economies.

## Regression Modeling & Diagnostics

Six predictor-based OLS specifications and an intercept-only baseline were evaluated. Three specifications were retained for detailed analysis: M1 (Simple), M2 (Full), and M3 (Reduced).

![Alternative regression specifications](images/07_regression_comparison.png)

| Diagnostic | M1 — Simple | M2 — Full | M3 — Reduced |
|---|---:|---:|---:|
| Maximum VIF (original sample) | 1.00 | 19.47 | 3.46 |

Removing Total Liabilities reduces the maximum VIF substantially but does not materially improve explanatory power. Across the twelve core model–scenario combinations, R² ranges from approximately 0.0006 to 0.0037, and adjusted R² remains negative.

![Influence diagnostics](images/08_influence_diagnostics.png)

Observation 42 is predominantly residual-driven; observation 105 is predominantly leverage-driven in the multiple regression models. Residual normality tests reject normality across the three core specifications. Breusch–Pagan and White tests do not reject homoscedasticity, but this does not establish constant variance. Observation-order diagnostics cannot establish independence between cross-sectional businesses.

## Sensitivity & Model Robustness Analysis

| Scenario | Sample composition | Observations |
|---|---|---:|
| S0 | Original | 150 |
| S1 | Exclude index 42 | 149 |
| S2 | Exclude index 105 | 149 |
| S3 | Exclude both | 148 |

![Regression error metrics across sample scenarios](images/09_sensitivity_analysis.png)

Excluding observation 42 substantially reduces in-sample estimation errors. This is not evidence of improved out-of-sample forecasting accuracy.

![Overall regression model robustness](images/10_model_robustness.png)

| Robustness classification | M1 | M2 | M3 |
|---|---:|---:|---:|
| High | 5 (45.45%) | 5 (45.45%) | 5 (45.45%) |
| Moderate | 0 | 0 | 0 |
| Low | 6 (54.55%) | 6 (54.55%) | 6 (54.55%) |

High stability is observed for R², adjusted R², significance classifications and AIC/BIC rankings. Low stability is observed for RMSE, MAE, coefficient magnitudes and signs, standard errors and confidence interval widths.

Stable low R² and stable non-significance do not establish model quality. The classifications use study-specific thresholds and are not probabilities or independent measures of model reliability.

## Key Findings & Final Conclusions

- Extreme observations materially distort mean profitability and regression error metrics.
- Financial leverage alone has negligible explanatory power for profitability in the investigated sample.
- Regional comparisons require sample-size and outlier sensitivity checks.
- Additional predictors do not deliver meaningful explanatory improvements.
- M1 is relatively preferred among the three retained models, but the intercept-only baseline has lower AIC and BIC in the original sample.
- No investigated model is established as a reliable explanatory or validated forecasting tool.

## Business Implications & Recommendations

| Analytical finding | Recommended action |
|---|---|
| Extreme financial values | Validate unusual records against underlying accounting information. |
| Mean sensitivity | Report medians and interquartile ranges alongside averages. |
| Weak leverage association | Avoid relying on debt-to-equity as a standalone profitability predictor. |
| Uneven regional samples | Report sample sizes and assess ranking sensitivity. |
| Limited explanatory information | Collect operating costs, cash flow, liquidity, industry and productivity indicators. |
| Unstable regression estimates | Use diagnostic testing, sensitivity analysis and appropriate robust methods. |
| Unverified forecasting performance | Conduct cross-validation and independent out-of-sample testing before deployment. |

These are proposed improvements, not measured business outcomes.

## Research Limitations

The study is limited by sample size and unverified representativeness, cross-sectional data, restricted explanatory variables, unverified accounting definitions, influential observations, linear OLS specifications and limitations of conventional inference. Robustness findings are conditional on the selected models, scenarios and thresholds. No causal identification or independent predictive validation is claimed.

## Repository Structure

```text
financial-profitability-analysis/
├── data/
│   └── README.md
├── images/
│   └── 10 analytical PNG visualizations
├── notebooks/
│   └── Financial_Profitability_Analysis_Final.ipynb
├── reports/
│   └── Financial_Profitability_Executive_Summary.pdf
├── .gitignore
├── README.md
└── requirements.txt
```

## Installation & Usage

The saved notebook and PDF can be viewed directly on GitHub without installing Python. To prepare a local environment, run:

```bash
git clone https://github.com/SviatoslavIshchenko/financial-profitability-analysis.git
cd financial-profitability-analysis
python -m venv .venv
```

Activate the environment on Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

On macOS or Linux:

```bash
source .venv/bin/activate
```

Install dependencies and launch Jupyter:

```bash
python -m pip install -r requirements.txt
jupyter notebook
```

Open `notebooks/Financial_Profitability_Analysis_Final.ipynb`. To rerun the analysis, you must independently obtain the original CSV with appropriate permission and set `DATA_PATH` in the configuration cell to its actual location. The current notebook uses `DATA_PATH = 'business_financial_data.csv'`, relative to the kernel working directory. Package versions are not pinned, and full reproduction has not been verified in a clean environment. Without the original dataset, the saved results can be reviewed but the original analysis cannot be fully reproduced.

## Project Deliverables

- [Executive Summary — PDF report](reports/Financial_Profitability_Executive_Summary.pdf)
- [Complete Jupyter Notebook](notebooks/Financial_Profitability_Analysis_Final.ipynb)
- [Analytical visualizations](images/)
- [Dataset documentation](data/README.md)
- [Python dependencies](requirements.txt)

## Author

**Sviatoslav Ishchenko** — Data Analyst | Financial & Statistical Analysis

[GitHub profile](https://github.com/SviatoslavIshchenko)

This project is presented as an analytical portfolio case study for educational and demonstration purposes.
