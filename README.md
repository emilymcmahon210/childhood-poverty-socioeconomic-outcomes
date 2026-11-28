
# From Adversity to Adulthood
### Childhood Poverty and Socioeconomic Outcomes: A County-Level Econometric Analysis

An empirical investigation of the relationship between childhood poverty and educational attainment, household income, violent crime, and drug overdose mortality across 3,133 U.S. counties and county equivalents.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?logo=scipy&logoColor=white)
![Statsmodels](https://img.shields.io/badge/Statsmodels-Econometrics-555555)
![Google Colab](https://img.shields.io/badge/Google_Colab-F9AB00?logo=googlecolab&logoColor=white)


## Project Overview

To what extent is childhood economic disadvantage associated with socioeconomic outcomes in adulthood?

Childhood poverty can limit access to educational opportunities, economic resources, and environments that support long-term socioeconomic mobility. These disadvantages may extend beyond childhood, shaping educational attainment, economic prosperity, and broader social outcomes.

This research examines four dimensions of socioeconomic well-being:

- **Educational attainment:** Bachelor's degree attainment as an indicator of adult educational achievement.
- **Economic attainment:** Median household income as a proxy for adult economic prosperity.
- **Social outcomes:** Violent crime rates as an indicator of community-level social conditions.
- **Public health outcomes:** Drug overdose mortality as an indicator of adverse community-level health outcomes.

The study uses county-level childhood poverty as a proxy for broader economic disadvantage and evaluates its statistical relationship with these outcomes through multivariate econometric modeling, nonlinear analysis, and geographic robustness testing.

Originally developed as graduate econometrics research, the project was subsequently expanded from a 100-county sample into a comprehensive Python-based analysis covering 3,133 counties and county equivalents across 49 states and the District of Columbia.

The cross-sectional research design evaluates community-level associations rather than tracking individual outcomes from childhood into adulthood.

### Project Scope

| Metric | Coverage |
|---|---:|
| County-level observations | 3,133 |
| Geographic coverage | 49 states + Washington, D.C. |
| Documented variables | 14 |
| Socioeconomic outcomes | 4 |
| Core econometric models | 20 |
| Validated coefficient estimates | 136 |
| Analytical notebooks | 4 |
| Analytical visualizations | 28 |
| Analytical deliverables | 140 |

## Key Findings

- **Educational attainment:** Childhood poverty demonstrates a consistent negative conditional association with bachelor's degree attainment across model specifications.
- **Household income:** Median household income exhibits a strong negative relationship with childhood poverty, with the preferred model explaining approximately 77.5% of observed variation in log income.
- **Violent crime:** Childhood poverty exhibits a positive conditional association with violent crime near the mean poverty rate, although the relationship varies across the poverty distribution.
- **Drug overdose mortality:** Estimated relationships are sensitive to model specification, sample composition, and geographic dependence. The evidence remains inconclusive following robustness testing.

These findings represent county-level statistical associations rather than causal effects.

## Exploratory Data Analysis

### Socioeconomic Disparities Across Poverty Quartiles

Counties in the highest childhood poverty quartile exhibit substantial socioeconomic disparities relative to counties in the lowest quartile.

| Socioeconomic Indicator | Lowest Poverty Quartile | Highest Poverty Quartile | Difference |
|---|---:|---:|---:|
| Bachelor's degree attainment | 31.61% | 16.86% | -14.75 pp |
| Average county median household income | $73,383 | $43,862 | -40.23% |
| Violent crime per 100,000 | 177.37 | 336.02 | +89.45% |
| Overdose deaths per 100,000 | 20.19 | 28.25 | +39.93% |

![Socioeconomic Outcomes by Poverty Quartile](outputs/exploratory_analysis/figures/15_poverty_quartile_outcomes.png)

*Unadjusted socioeconomic outcome comparisons across childhood poverty quartiles. Outcome-specific data availability varies.*

### Multivariate Correlation Analysis

Pearson and Spearman correlation analyses were conducted to evaluate relationships between socioeconomic outcomes and explanatory variables, identify potential multicollinearity, and inform subsequent model specifications.

![Pearson Correlation Matrix](outputs/exploratory_analysis/figures/10_pearson_correlation_matrix.png)

### Nonparametric Relationship Analysis

Locally Weighted Scatterplot Smoothing (LOWESS) was applied to investigate potential nonlinear relationships without imposing a predetermined functional form.

The exploratory results informed the development of quadratic regression specifications and subsequent marginal association analysis.

![LOWESS Relationship Analysis](outputs/exploratory_analysis/figures/14_lowess_relationships.png)

## Econometric Modeling

### Linear and Nonlinear Regression

Five econometric specifications were evaluated for each of the four socioeconomic outcomes:

1. Unadjusted linear regression.
2. Adjusted multivariate regression.
3. Quadratic regression.
4. Regional linear fixed-effects regression.
5. Regional quadratic fixed-effects regression.

Quadratic specifications were developed to evaluate whether estimated socioeconomic relationships vary across the childhood poverty distribution.

![Linear and Quadratic Fitted Outcomes](outputs/econometric_modeling/figures/04_linear_quadratic_fitted_outcomes.png)

*Comparison of fitted linear and quadratic relationships, illustrating the importance of functional form in econometric modeling.*

### Marginal Association Analysis

Marginal association analysis evaluates how the estimated relationship between childhood poverty and socioeconomic outcomes changes across observed poverty levels.

Rather than assuming a constant relationship, nonlinear specifications allow the estimated marginal association to vary with childhood poverty.

![Marginal Associations Across Childhood Poverty Levels](outputs/econometric_modeling/figures/03_marginal_associations.png)

*Marginal associations provide a more nuanced interpretation of nonlinear regression results than individual coefficient estimates alone.*

### Model Performance and Selection

Competing specifications were evaluated using explanatory performance, information criteria, statistical significance, model diagnostics, and robustness across alternative specifications.

![Comprehensive Model Performance Comparison](outputs/econometric_modeling/figures/05_comprehensive_model_performance.png)

### Final Model Specifications

| Outcome | Preferred Specification | Observations | R² |
|---|---|---:|---:|
| Bachelor's degree attainment | Regional quadratic | 3,132 | 56.68% |
| Log median household income | Regional quadratic | 3,132 | 77.50% |
| Violent crime | Regional quadratic | 2,944 | 30.67% |
| Drug overdose mortality | Regional linear | 1,789 | 13.03% |

All primary specifications incorporate socioeconomic and demographic controls, Census region fixed effects, and HC3 heteroskedasticity-robust standard errors.

Reported R² values represent in-sample explanatory performance rather than out-of-sample predictive accuracy.

## Diagnostics and Robustness

### Statistical Influence Analysis

Cook's distance, leverage, and residual-based diagnostics were evaluated to identify potentially influential observations.

Sensitivity analyses examined whether estimated relationships were disproportionately driven by influential counties or extreme childhood poverty observations.

![Cook's Distance and Influence Diagnostics](outputs/diagnostic_and_robustness/figures/05_cooks_distance_diagnostics.png)

*Influence diagnostics were used to evaluate model sensitivity rather than automatically exclude unusual observations.*

### Geographic Robustness and Statistical Inference

Alternative geographic specifications were evaluated using state fixed effects and state-clustered standard errors.

These analyses assess the sensitivity of estimated relationships to geographic heterogeneity and potential within-state error dependence.

![Geographic Robustness and Coefficient Comparison](outputs/diagnostic_and_robustness/figures/final_geographic_coefficient_comparison.png)

Educational attainment, household income, and violent crime retain statistically significant conditional associations near the mean childhood poverty rate under state-clustered inference.

Drug overdose mortality does not demonstrate a consistently significant conditional association across preferred robustness specifications.

For quadratic models, the displayed centered linear coefficient represents the marginal association at the centering value rather than a constant association across all poverty levels.

### Diagnostic Summary

| Diagnostic | Assessment |
|---|---|
| Multicollinearity | All calculated VIF values below 5 |
| Heteroskedasticity | Detected; HC3 robust inference applied |
| Residual normality | Departures from normality identified |
| Functional form | Remaining specification concerns acknowledged |
| Influential observations | Evaluated through sensitivity analysis |
| Sample selection | Outcome-specific and common-sample comparisons |
| Geographic dependence | State-clustered inference evaluated |
| Model reconstruction | 20 core models and 136 coefficient estimates validated |

## Research Objectives

- Evaluate the relationship between childhood poverty and four socioeconomic outcomes.
- Assess the sensitivity of estimated relationships to socioeconomic and demographic controls.
- Identify nonlinear relationships and geographic differences.
- Evaluate model reliability through statistical diagnostics and alternative specifications.
- Communicate findings within the limitations of observational data.

## Analytical Methodology

### Phase 1 — Data Acquisition and Preparation

- Programmatic data acquisition through the U.S. Census Bureau API.
- Integration of independent datasets using standardized five-digit county FIPS identifiers.
- Geographic reconciliation and one-to-one merge validation.
- Data cleaning, numeric conversion, and measurement standardization.
- Missing data assessment and unusual observation validation.
- Logarithmic transformation of median household income.
- Development of a structured analytical dataset and data dictionary.

### Phase 2 — Exploratory Data Analysis

- Descriptive statistics and distribution analysis.
- Missing data and sample selection assessment.
- Pearson and Spearman correlation analysis.
- Welch's t-tests and standardized mean differences.
- Multiple-testing adjustments.
- LOWESS smoothing and bivariate relationship analysis.
- Poverty quartile comparisons.
- Geographic and regional analysis.

### Phase 3 — Econometric Modeling

- Ordinary Least Squares regression.
- Multivariate regression with socioeconomic and demographic controls.
- Centered quadratic regression specifications.
- Geographic fixed effects.
- HC3 heteroskedasticity-robust standard errors.
- Confidence intervals and hypothesis testing.
- Holm-Bonferroni multiple-testing correction.
- Marginal association analysis.
- Joint significance testing.
- R², adjusted R², RMSE, AIC, and BIC comparisons.

### Phase 4 — Diagnostics and Robustness

- Variance inflation factors and condition numbers.
- Jarque-Bera residual normality testing.
- Breusch-Pagan and White heteroskedasticity tests.
- Ramsey RESET specification testing.
- Residual and fitted-value diagnostics.
- Cook's distance and influence analysis.
- Extreme-observation sensitivity analysis.
- Common-sample robustness comparisons.
- Alternative educational control specifications.
- State fixed effects.
- State-clustered standard errors.
- Independent model reconstruction and coefficient validation.

## Data Sources

| Source | Application |
|---|---|
| [County Health Rankings & Roadmaps](https://www.countyhealthrankings.org/) | Childhood poverty, household income, violent crime, overdose mortality, education, and demographic indicators |
| [U.S. Census Bureau](https://www.census.gov/) | Educational attainment data |
| [American Community Survey — S1501](https://data.census.gov/table/ACSST5Y2022.S1501) | Bachelor's degree attainment |
| [Census Data API](https://api.census.gov/data/2022/acs/acs5/subject.html) | Programmatic data acquisition |

The analytical dataset integrates the 2022 County Health Rankings release with 2018–2022 American Community Survey estimates.

Underlying measurement periods vary across indicators.

### Data Integration

| Data Processing Stage | Observations |
|---|---:|
| Eligible County Health Rankings records | 3,142 |
| ACS county-level records | 3,222 |
| Successfully integrated records | 3,133 |
| County Health Rankings record retention | 99.71% |
| Geographic coverage | 49 states + Washington, D.C. |

Geographic boundary changes and differences in county-equivalent definitions account for unmatched observations.

### Analytical Variables

| Variable | Description | Model Role |
|---|---|---|
| Childhood poverty | Percentage of children living in poverty | Primary explanatory variable |
| Bachelor's degree attainment | Percentage of adults aged 25+ with a bachelor's degree or higher | Dependent variable |
| Median household income | Natural logarithm of median household income | Dependent variable |
| Violent crime | Violent crime rate per 100,000 population | Dependent variable |
| Drug overdose mortality | Overdose mortality rate per 100,000 population | Dependent variable |
| High school completion | Adult high school completion rate | Control variable |
| Single-parent households | Percentage of children in single-parent households | Control variable |
| Non-Hispanic Black population | Percentage of county population | Control variable |
| Hispanic population | Percentage of county population | Control variable |
| High school graduation | High school graduation rate | Alternative control |

Complete variable definitions, measurement units, and source information are available in the [data dictionary](data/processed/data_dictionary.csv).

## Repository Structure

```
childhood-poverty-socioeconomic-outcomes/
│
├── data/
│   ├── raw/
│   │   └── analytic_data2022.csv
│   │
│   └── processed/
│       ├── county_socioeconomic_2022.csv
│       ├── data_dictionary.csv
│       └── model_sample_summary.csv
│
├── notebooks/
│   ├── 01_Data_Acquisition_and_Preparation.ipynb
│   ├── 02_Exploratory_Data_Analysis.ipynb
│   ├── 03_Econometric_Modeling.ipynb
│   └── 04_Diagnostics_and_Robustness.ipynb
│
├── outputs/
│   ├── exploratory_analysis/
│   │   ├── figures/
│   │   └── tables/
│   │
│   ├── econometric_modeling/
│   │   ├── figures/
│   │   └── tables/
│   │
│   └── diagnostics_and_robustness/
│       ├── figures/
│       └── tables/
│
└── README.md
```

## Analytical Notebooks

| Notebook | Description |
|---|---|
| [01 — Data Acquisition and Preparation](notebooks/01_Data_Acquisition_and_Preparation.ipynb) | API integration, data cleaning, transformation, geographic reconciliation, and validation |
| [02 — Exploratory Data Analysis](notebooks/02_Exploratory_Data_Analysis.ipynb) | Descriptive statistics, missingness, correlations, distributions, and geographic patterns |
| [03 — Econometric Modeling](notebooks/03_Econometric_Modeling.ipynb) | Regression modeling, nonlinear relationships, geographic fixed effects, and model comparison |
| [04 — Diagnostics and Robustness](notebooks/04_Diagnostics_and_Robustness.ipynb) | Model validation, diagnostic testing, sensitivity analysis, and final research conclusions |

## Analytical Deliverables

The repository includes generated analytical figures, statistical tables, model coefficients, diagnostic results, and supporting documentation.

| Research Phase | Figures | Other Analytical Deliverables |
|---|---:|---:|
| Data acquisition and preparation | — | 3 |
| Exploratory data analysis | 16 | 26 |
| Econometric modeling | 6 | 43 |
| Diagnostics and robustness | 6 | 40 |
| **Total** | **28** | **112** |

### Explore the Results

- [Processed datasets and documentation](data/processed/)
- [Exploratory analysis figures](outputs/exploratory_analysis/figures/)
- [Exploratory analysis tables](outputs/exploratory_analysis/tables/)
- [Econometric modeling figures](outputs/econometric_modeling/figures/)
- [Econometric modeling results](outputs/econometric_modeling/tables/)
- [Diagnostic and robustness figures](outputs/diagnostics_and_robustness/figures/)
- [Diagnostic and robustness results](outputs/diagnostics_and_robustness/tables/)

## Tools and Technologies

| Category | Technologies |
|---|---|
| Programming | Python |
| Data acquisition | REST API, Requests |
| Data manipulation | pandas, NumPy |
| Statistical analysis | SciPy, statsmodels |
| Data visualization | Matplotlib, seaborn |
| Development environment | Google Colab, Jupyter Notebook |
| Version control | GitHub |

## Reproduction Instructions

The analytical notebooks were developed and executed in Google Colab.

To reproduce the analysis:

1. Download the repository and open the notebooks in Google Colab.
2. Obtain a Census API key from the [U.S. Census Bureau](https://api.census.gov/data/key_signup.html).
3. Store the API key in Colab Secrets under `CENSUS_API_KEY` and enable notebook access.
4. Upload the required source datasets and intermediate analytical files into the Colab runtime as referenced by each notebook.
5. Execute the notebooks sequentially, beginning with data acquisition and preparation.
6. Export the generated figures, tables, and analytical deliverables.

The processed dataset and previously generated analytical outputs are included for independent review.

The notebooks retain their original Colab-based execution workflow. Automated execution from a cloned repository has not been validated.

## Research Limitations

- The cross-sectional research design does not establish causality or temporal ordering.
- Contemporary childhood poverty is not a direct measure of historical individual childhood exposure.
- County-level associations cannot be directly generalized to individual outcomes.
- Geographic boundary changes limit complete national coverage.
- Overdose mortality data are unavailable for approximately 42.90% of integrated county observations.
- Outcome-specific samples may introduce selection bias.
- Socioeconomic controls may represent mechanisms through which poverty is associated with subsequent outcomes.
- Functional form testing identifies remaining specification concerns.
- Unconstrained OLS models produce a small number of infeasible fitted values.
- Counties receive equal analytical weight regardless of population size.
- Geographic dependence and omitted variable bias remain potential limitations.

## Future Research

Potential extensions of this analysis include:

- Longitudinal and panel-data econometric modeling.
- Historical childhood poverty exposure measures.
- Population-weighted regression specifications.
- Spatial econometric modeling.
- Flexible nonlinear and generalized linear models.
- Alternative missing data sensitivity methods.
- Additional socioeconomic and institutional explanatory variables.

## Conclusion

The findings identify persistent county-level associations between childhood poverty, educational attainment, household income, and violent crime. The strength and functional form of these relationships vary across socioeconomic outcomes and model specifications.

Educational attainment and household income demonstrate the most consistent conditional relationships, while overdose mortality remains inconclusive following robustness testing.

This project demonstrates an integrated analytical approach encompassing data acquisition, data engineering, exploratory analysis, econometric modeling, statistical validation, and research communication.


## Research Evolution

This project originated as a graduate econometrics research paper completed in December 2025. The original study examined a sample of 100 U.S. counties using Excel and EViews.

In November 2026, I independently revisited the research, rebuilding the analytical framework in Python, expanding geographic coverage, and incorporating more advanced econometric methods, statistical diagnostics, and robustness testing.

The original paper is included to document the evolution of the research and my development as an analyst.

[View Original Econometrics Research Paper — December 2025 (PDF)](reports/original_econometrics_paper_2025.pdf)

*The original paper reflects the initial research methodology and findings. The expanded 2026 analysis represents the current research findings.*



## A Note from the Author

Thank you for making it this far and for taking an interest in my work.

I have always been interested in understanding the underlying factors that shape people's opportunities, decisions, and socioeconomic circumstances. What particularly drew me to this research was the question of how circumstances beyond an individual's control during childhood may influence their opportunities in adulthood.

My grandfather always used to tell me, *"You beat the statistics."* Well, I wanted to know what those statistics actually looked like.

What began as a graduate econometrics research paper evolved into an independent project driven by my desire to explore this question more comprehensively, challenge my original findings, and strengthen my analytical capabilities.

Beyond the technical application of econometrics and data analytics, this project reflects my interest in using data to better understand complex societal challenges, question assumptions, and uncover relationships that may otherwise go unnoticed.


## Author

**Emily McMahon, MBA**

- M.S. in Business Analytics Candidate — University of Tampa
- Master of Business Administration — University of Florida
- United States Air Force Veteran

[LinkedIn](https://www.linkedin.com/in/emily-mcmahon1/) | [GitHub](https://github.com/emilymcmahon210)
