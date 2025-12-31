## Project 04: Income and Commuting Patterns Across U.S. Metropolitan Areas

### Overview
This project examines the relationship between household income and commuting patterns across U.S. metropolitan areas using data from the 2022 American Community Survey (ACS). The analysis explores how this relationship differs between small and large metropolitan regions.

### Data
The dataset includes over 500 U.S. metropolitan areas with variables capturing median household income, population size, commuting behavior, unemployment, poverty, health insurance coverage, and educational attainment. Metropolitan areas are classified as small or large based on a population threshold of 500,000.

### Methods
The analysis includes:
- Descriptive summaries and visualizations of income, commuting, and socioeconomic variables
- Comparison of small and large metropolitan areas using two-sample Welch t-tests
- Multiple linear regression modeling of household income for large metropolitan areas
- Regression diagnostics to assess model assumptions and influential observations
- Parallel regression modeling and diagnostics for small metropolitan areas
- Comparison of model structure and predictors across metropolitan size groups

All analyses are conducted in R using standard multiple regression and diagnostic tools.

### Key Findings
Large metropolitan areas exhibit higher median household incomes and longer average commute times than small metros. In regression models, commuting time is not a statistically significant predictor of income in large metros once other socioeconomic factors are controlled for, but it is a strong and positive predictor in small metros. Poverty rates and educational attainment consistently emerge as key predictors of income across both groups.

### Output
The full analysis, regression diagnostics, and interpretations are presented in `report.pdf`. The complete analytical workflow is documented in `analysis.Rmd`.
