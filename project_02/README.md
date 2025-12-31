## Project 02: Applications of Simple Linear Regression

### Overview
This project presents three applied examples of simple linear regression, each drawn from a different real-world context. The analyses demonstrate how regression models can be used to quantify relationships, conduct inference on model parameters, and generate predictions.

### Data
Three separate datasets are analyzed:
- **Housing market data** capturing the relationship between mortgage loan delinquency and changes in home prices
- **Invoice processing data** relating workload (number of invoices) to total processing time
- **American Community Survey (ACS) data** examining the association between educational attainment and median family income across U.S. states

Each dataset is aggregated at an appropriate observational level and analyzed independently.

### Methods
The analysis includes:
- Fitting simple linear regression models
- Interpretation of slope and intercept parameters
- Confidence intervals for regression coefficients and mean responses
- Hypothesis tests on model parameters
- Point and interval prediction

All analyses are conducted in R using standard regression and inference tools.

### Key Findings
Mortgage delinquency is a statistically significant negative predictor of housing price changes. Invoice processing time increases linearly with workload, with evidence of a baseline startup time and approximately 0.01 hours per additional invoice. Educational attainment is strongly and positively associated with median family income across U.S. states.

### Output
Complete results and interpretations are provided in `report.pdf`. The full analytical workflow is documented in `analysis.Rmd`.
