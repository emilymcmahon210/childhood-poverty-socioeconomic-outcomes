
# From Adversity to Adulthood
### Childhood Poverty and Socioeconomic Outcomes: A County-Level Econometric Analysis


An investigation into the relationship between childhood poverty, educational attainment, household income, violent crime, and drug overdose mortality across 3,133 U.S. counties and county equivalents.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?logo=scipy&logoColor=white)
![Statsmodels](https://img.shields.io/badge/Statsmodels-Econometrics-555555)
![Google Colab](https://img.shields.io/badge/Google_Colab-F9AB00?logo=googlecolab&logoColor=white)


## Project Overview

How does childhood economic disadvantage relate to broader socioeconomic outcomes?

Childhood poverty can limit access to educational opportunities, economic resources, and environments that support long-term socioeconomic mobility. These disadvantages may extend beyond childhood, shaping educational attainment, economic prosperity, and broader social outcomes. This research explores that question at the county level, examining the relationship between childhood poverty and educational attainment, household income, violent crime, and drug overdose mortality across U.S. communities.

This research examines four dimensions of socioeconomic well-being:

- **Educational attainment:** Bachelor's degree attainment as an indicator of adult educational achievement.
- **Economic attainment:** Median household income as a proxy for adult economic prosperity.
- **Social outcomes:** Violent crime rates as an indicator of community-level social conditions.
- **Public health outcomes:** Drug overdose mortality as an indicator of adverse community-level health outcomes.

The study uses county-level childhood poverty as a proxy for broader economic disadvantage and evaluates its statistical relationship with these outcomes through multivariate econometric modeling, nonlinear analysis, and geographic robustness testing.

I originally completed this research in December 2025 as part of a graduate econometrics course, analyzing a sample of 100 U.S. counties using Excel and EViews. In November 2026, I independently revisited the project, rebuilding the analysis in Python, expanding geographic coverage, and incorporating more advanced statistical methods to challenge and further explore my original findings.

The expanded research uses a cross-sectional, county-level dataset. It examines relationships between community characteristics rather than tracking individuals from childhood into adulthood.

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

## Data Acquisition and Preparation

I combined data from County Health Rankings & Roadmaps and the U.S. Census Bureau to build a county-level analytical dataset.

Educational attainment data was retrieved programmatically through the Census API and merged with County Health Rankings data using standardized five-digit county FIPS identifiers.

Data preparation included:

- API-based data acquisition and integration.
- Geographic reconciliation and one-to-one merge validation.
- Data cleaning and measurement standardization.
- Missing data assessment and validation of unusual observations.
- Logarithmic transformation of median household income.
- Development of a processed dataset and data dictionary.

### Data Integration

| Data Processing Stage | Observations |
|---|---:|
| Eligible County Health Rankings records | 3,142 |
| ACS county-level records | 3,222 |
| Successfully integrated records | 3,133 |
| County Health Rankings record retention | 99.71% |

Geographic boundary changes and differences in county-equivalent definitions account for unmatched observations.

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

The differences between the highest and lowest poverty quartiles were particularly noticeable in educational attainment, household income, and violent crime.

However, these comparisons are unadjusted and do not account for other socioeconomic or demographic characteristics that may differ between counties. Outcome-specific data availability also varies.

### Multivariate Correlation Analysis

Pearson and Spearman correlation analyses to examine relationships between variables, identify potential multicollinearity concerns, and inform the development of my regression models.

![Pearson Correlation Matrix](outputs/exploratory_analysis/figures/10_pearson_correlation_matrix.png)

### Nonparametric Relationship Analysis

I used Locally Weighted Scatterplot Smoothing (LOWESS) to investigate whether the relationship between childhood poverty and each socioeconomic outcome remained consistent across different poverty levels, without assuming the relationship followed a straight line.

![LOWESS Relationship Analysis](outputs/exploratory_analysis/figures/14_lowess_relationships.png)

Several patterns emerged from the exploratory analysis:

- Educational attainment declines sharply at lower poverty levels before gradually flattening.
- Log household income exhibits a negative relationship that becomes less steep as poverty increases.
- Violent crime initially increases before appearing to plateau at higher poverty levels.
- Drug overdose mortality exhibits a generally positive but more variable relationship.

These patterns suggested that a traditional linear regression might not fully capture the relationships, particularly for educational attainment, household income, and violent crime.

This informed my decision to introduce quadratic terms into the regression models.

## Econometric Modeling

### Linear and Nonlinear Regression

I evaluated five regression specifications for each of the four socioeconomic outcomes, resulting in 20 core econometric models:

1. Unadjusted linear regression.
2. Adjusted multivariate regression.
3. Quadratic regression.
4. Regional linear fixed-effects regression.
5. Regional quadratic fixed-effects regression.

I began with simpler models and progressively introduced socioeconomic and demographic controls, nonlinear terms, and geographic fixed effects.

This allowed me to examine how the estimated relationships changed as additional factors were taken into consideration.

![Linear and Quadratic Fitted Outcomes](outputs/econometric_modeling/figures/04_linear_quadratic_fitted_outcomes.png)

*Comparison of fitted linear and quadratic relationships across childhood poverty levels.*

### Marginal Association Analysis

Introducing a quadratic term allows the estimated relationship between childhood poverty and an outcome to change depending on the level of poverty.

Rather than interpreting a single regression coefficient as a constant relationship, I calculated marginal associations across observed childhood poverty levels.

![Marginal Associations Across Childhood Poverty Levels](outputs/econometric_modeling/figures/03_marginal_associations.png)

This provided a better understanding of not only the direction of each relationship, but also how its magnitude changes across the poverty distribution.

### Model Performance and Selection

I compared the regression models using several measures:

- R² and adjusted R².
- Root Mean Squared Error (RMSE).
- Akaike Information Criterion (AIC).
- Bayesian Information Criterion (BIC).
- Statistical significance and confidence intervals.
- Diagnostic results and robustness across alternative specifications.

Rather than selecting models solely based on R², I also considered whether each specification was statistically appropriate and whether the findings remained consistent under alternative modeling assumptions.

![Comprehensive Model Performance Comparison](outputs/econometric_modeling/figures/05_comprehensive_model_performance.png)

### Final Model Specifications

| Outcome | Preferred Specification | Observations | R² |
|---|---|---:|---:|
| Bachelor's degree attainment | Regional quadratic | 3,132 | 56.68% |
| Log median household income | Regional quadratic | 3,132 | 77.50% |
| Violent crime | Regional quadratic | 2,944 | 30.67% |
| Drug overdose mortality | Regional linear | 1,789 | 13.03% |

All primary specifications incorporate socioeconomic and demographic controls, Census region fixed effects, and HC3 heteroskedasticity-robust standard errors.

Reported R² values represent the proportion of observed variation explained by the full regression model, rather than childhood poverty alone. These values measure in-sample explanatory performance, not out-of-sample predictive accuracy.

## Diagnostics and Robustness

### Statistical Influence Analysis

Cook's distance, leverage, and residual-based diagnostics were evaluated to identify counties that may have had a disproportionate influence on the regression results. 

Rather than automatically removing unusual observations, I conducted sensitivity analyses to determine whether the estimated relationships changed substantially when influential counties or extreme poverty observations were excluded.

![Cook's Distance and Influence Diagnostics](outputs/diagnostic_and_robustness/figures/05_cooks_distance_diagnostics.png)


### Geographic Robustness and Statistical Inference

Counties within the same state may share economic conditions, policies, institutions, and other characteristics that influence socioeconomic outcomes.

To account for these differences, I evaluated alternative geographic specifications using state fixed effects and state-clustered standard errors.

State fixed effects allow the analysis to account for shared state-level characteristics, while clustered standard errors account for potential correlation between regression errors within the same state.

![Geographic Robustness and Coefficient Comparison](outputs/diagnostic_and_robustness/figures/final_geographic_coefficient_comparison.png)

The results showed that:

- Educational attainment and household income maintained statistically significant negative associations with childhood poverty across the geographic specifications.
- Violent crime remained positively and significantly associated with childhood poverty near the mean poverty rate, although the estimated magnitude decreased after introducing state fixed effects.
- Drug overdose mortality did not demonstrate a statistically significant relationship across the displayed geographic specifications.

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

Additional statistical procedures included:

- Welch's t-tests and standardized mean differences.
- Holm-Bonferroni multiple-testing correction.
- Variance inflation factors and condition numbers.
- Jarque-Bera residual normality testing.
- Breusch-Pagan and White heteroskedasticity tests.
- Ramsey RESET specification testing.
- Joint significance testing.
- Alternative educational control specifications.

The full statistical results and sensitivity analyses are documented in the accompanying notebooks.


## Data Sources

| Source | Application |
|---|---|
| [County Health Rankings & Roadmaps](https://www.countyhealthrankings.org/) | Childhood poverty, household income, violent crime, overdose mortality, education, and demographic indicators |
| [U.S. Census Bureau](https://www.census.gov/) | Educational attainment data |
| [American Community Survey — S1501](https://data.census.gov/table/ACSST5Y2022.S1501) | Bachelor's degree attainment |
| [Census Data API](https://api.census.gov/data/2022/acs/acs5/subject.html) | Programmatic data acquisition |

The analytical dataset integrates the 2022 County Health Rankings release with 2018–2022 American Community Survey estimates. Underlying measurement periods vary across indicators.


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



## Research Limitations

Although several relationships remained consistent throughout the analysis, there are important limitations to what can be concluded from this research.

- **Cross-sectional design:** The data does not track individuals over time. Contemporary childhood poverty is not a direct measure of the childhood experiences of today's adults, and the analysis cannot establish causality or temporal ordering.

- **County-level analysis:** Relationships observed across counties cannot automatically be generalized to individual outcomes.

- **Missing data:** Overdose mortality data is unavailable for approximately 42.9% of the integrated county observations. Differences in outcome-specific samples may introduce selection bias.

- **Model assumptions:** Some functional form concerns remain, and unconstrained OLS models produce a small number of infeasible fitted values.

- **Omitted variables and controls:** Unobserved factors may influence the estimated relationships. Some socioeconomic controls may also represent pathways through which poverty relates to socioeconomic outcomes.

- **Geographic representation:** Geographic boundary changes limit complete national coverage, and counties receive equal analytical weight regardless of population size. Geographic dependence may also remain.

### Future Research

If I were to extend this research further, I would be particularly interested in exploring:

- Historical childhood poverty exposure measures.
- Longitudinal and panel-data modeling.
- Population-weighted regression specifications.
- Spatial econometric modeling.
- More flexible nonlinear and generalized linear models.
- Alternative approaches to missing data and sample selection.

These approaches could address some of the limitations of the current research and provide a better understanding of how economic disadvantage relates to socioeconomic outcomes over time.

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
├── Reports/
│   └── original_econometrics_paper_2025.pdf
│
└── README.md
```

## Analytical Notebooks

The research is organized into four notebooks, each representing a different stage of the analytical process.

| Notebook | Description |
|---|---|
| [01 — Data Acquisition and Preparation](notebooks/01_Data_Acquisition_and_Preparation.ipynb) | API integration, data cleaning, transformation, geographic reconciliation, and validation |
| [02 — Exploratory Data Analysis](notebooks/02_Exploratory_Data_Analysis.ipynb) | Descriptive statistics, missing data assessment, correlations, distributions, and socioeconomic patterns |
| [03 — Econometric Modeling](notebooks/03_Econometric_Modeling.ipynb) | Regression modeling, nonlinear relationships, geographic fixed effects, and model comparison |
| [04 — Diagnostics and Robustness](notebooks/04_Diagnostics_and_Robustness.ipynb) | Model validation, diagnostic testing, sensitivity analysis, and final research findings |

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

## Reproducing the Analysis

The analytical notebooks were developed and executed in Google Colab.

To reproduce the analysis:

1. Download the repository and open the notebooks in Google Colab.
2. Obtain a Census API key from the [U.S. Census Bureau](https://api.census.gov/data/key_signup.html).
3. Store the API key in Colab Secrets under `CENSUS_API_KEY` and enable notebook access.
4. Upload the required source datasets and intermediate analytical files as referenced in each notebook.
5. Execute the notebooks sequentially, beginning with data acquisition and preparation.
6. Export the generated figures and statistical results.

The processed dataset and previously generated analytical outputs are included for independent review.

The notebooks retain their original Colab-based execution workflow. Automated execution directly from a cloned repository has not been validated.

## Original Research

I've included my original graduate econometrics paper to document how this project evolved from a 100-county analysis in Excel and EViews into a more comprehensive Python-based research project.

Revisiting this research gave me the opportunity to apply the technical and statistical skills I developed throughout my graduate education, challenge my original methodology, and explore questions that I was previously limited in my ability to answer.

[View Original Econometrics Research Paper — December 2025 (PDF)](Reports/original_econometrics_paper_2025.pdf)

*The original paper reflects the initial research methodology and findings. The expanded 2026 analysis represents the current research findings.*

---

## A Note from the Author

Thank you for making it this far and for taking an interest in my work.

I've always been interested in understanding the underlying factors that shape people's opportunities, decisions, and socioeconomic circumstances. What particularly drew me to this research was the question of how circumstances outside of someone's control during childhood may shape the opportunities available to them later in life.

My grandfather always used to tell me, *"You beat the statistics."* Well, I wanted to know what those statistics actually looked like.

What started as a graduate econometrics paper became a project I genuinely wanted to continue exploring. I wanted to see what I could uncover with more data, better technical skills, and a willingness to question my own findings.

This project gave me the opportunity to combine my interest in socioeconomic research with my passion for data analytics and complex problem-solving. It's also a reflection of how much I've grown as an analyst since I first began this research.

**Emily McMahon**

- M.S. in Business Analytics — University of Tampa 2026
- Master of Business Administration — University of Florida 2025
- United States Air Force Veteran

[LinkedIn](https://www.linkedin.com/in/emily-mcmahon1/) | [GitHub](https://github.com/emilymcmahon210)
