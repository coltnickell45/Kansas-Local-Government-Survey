# Workforce Challenges and Fiscal Conditions in Kansas Local Governments

**Author:** Colt Nickell  
**Course:** Data Mining | Johnson County Community College  
**Completed:** December 2026

## Project Overview

This project examines workforce challenges, fiscal conditions, and emergency service availability across Kansas local governments by integrating two independently administered surveys:

- 2023 ARISE Kansas Local Government Survey
- 2025 CivicPulse Kansas Local Government Survey

The primary objective was to determine whether meaningful comparisons could be made between the two surveys despite differences in question wording, response scales, and survey populations.

## Research Questions

- How do reported workforce challenges differ between the two surveys?
- Is fiscal condition associated with workforce challenges?
- Do differences persist when comparing cities represented in both surveys?
- How does emergency service availability differ between survey populations?
- Does fiscal condition remain a significant predictor of workforce challenges after accounting for survey source?

## Dataset Overview

| Metric | Count |
|---|---:|
| ARISE respondents | 309 |
| CivicPulse respondents | 135 |
| Combined observations | 444 |
| Harmonized variables | 20 |
| Shared survey constructs | 9 |
| Cities represented in both surveys | 56 |

## Tools and Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Statsmodels

## Methodology

1. Inspected and cleaned both survey datasets.
2. Identified overlapping survey constructs.
3. Developed a harmonization crosswalk to standardize response categories.
4. Integrated the surveys into a single analytical dataset.
5. Conducted exploratory data analysis and visualization.
6. Performed statistical hypothesis testing.
7. Conducted a matched-city sensitivity analysis.
8. Developed an ordered logistic regression model to examine predictors of workforce challenges.

## Key Findings

- High workforce challenges were reported by 54.9% of ARISE municipal respondents compared with 36.7% of CivicPulse municipal respondents.
- Approximately 71% of respondents reporting poor fiscal conditions also reported high workforce challenges, compared with approximately 46% of those reporting good fiscal conditions.
- Differences in workforce challenges persisted when restricting the analysis to cities represented in both surveys.
- Emergency service comparisons were sensitive to differences in survey question wording and service provider definitions.
- Ordered logistic regression identified a statistically significant negative association between fiscal condition and workforce challenges.

## Statistical Modeling

An ordered logistic regression model was developed using workforce challenge severity as the dependent variable.

| Predictor | Odds Ratio | P-value |
|---|---:|---:|
| Fiscal condition | 0.659 | <0.001 |
| CivicPulse survey source | 0.414 | 0.001 |
| Civil service leader | 1.141 | 0.748 |

Each one-category improvement in fiscal condition was associated with approximately 34% lower odds of reporting a higher level of workforce challenges, holding the other modeled variables constant.

## Visualizations

### Workforce Challenges by Fiscal Condition

![Workforce by Fiscal Condition](Fig3_Workforce_by_Fiscal.png)

### Matched-City Analysis

![Matched Cities](Fig5_Matched_Cities.png)

### Predicted Workforce Challenge Probabilities

![Regression Predictions](Fig6_Regression_Predictions.png)

## Project Deliverables

- Final research report
- Research poster
- Python analysis notebook
- Harmonization crosswalk
- Data dictionary
- Six analytical visualizations
- Harmonized analytical dataset (restricted access)

## Limitations

The surveys differ in sampling methodology, respondent composition, question wording, and service provider definitions. Observations from the same jurisdiction may not be statistically independent. Consequently, observed differences should not be interpreted as definitive changes over time or evidence of causation.

## Future Research

Future analysis could incorporate external public datasets, including Census demographic information, local government financial records, labor market statistics, and rural-urban classifications using geographic identifiers.

## Data Confidentiality

The underlying survey data are subject to data use restrictions. Access and redistribution must comply with the applicable data use agreement.

## Skills Demonstrated

Data cleaning | Data integration | Data harmonization | Exploratory data analysis | Statistical inference | Regression modeling | Data visualization | Research communication | Data documentation
