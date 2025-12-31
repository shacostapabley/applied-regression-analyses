## Project 05: Predicting College Football Win Rates from Performance Rankings

### Overview
This project investigates whether team performance rankings can be used to predict win rates in college football. Using team-level data from the 2023–2024 season, the analysis focuses on multiple regression modeling, multicollinearity assessment, and systematic variable selection.

### Data
The dataset contains team performance rankings and outcomes for the 2023–2024 college football season. The response variable is win rate, defined as the ratio of wins to total games played. Predictor variables include offensive, defensive, and situational performance rankings.

### Methods
The analysis includes:
- Fitting a full multiple linear regression model with all available performance rankings
- Assessment of multicollinearity using variance inflation factors (VIF)
- Variable selection using backward elimination with AIC
- Variable selection using backward and forward procedures with BIC
- Comparison of competing models based on fit, complexity, and interpretability
- 10-fold cross-validation to evaluate predictive performance of the final selected model

All analyses are conducted in R using standard regression and model selection tools.

### Key Findings
Team performance rankings explain a large proportion of variation in win rate, with adjusted R² values near 0.80 across models. Rankings related to offense, defense, turnovers, penalties, and first downs consistently emerge as important predictors. Backward elimination using AIC produces the final recommended model, balancing explanatory power and model complexity. Cross-validation results indicate strong generalization performance.

### Output
The complete analysis, model comparisons, and validation results are presented in `report.pdf`. The full modeling workflow and supporting code are documented in `analysis.Rmd`.
