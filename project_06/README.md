## Project 06: Predicting Postseason Qualification in Division I Basketball

### Overview
This project analyzes Division I college basketball team statistics to identify factors associated with postseason qualification. Using team-level data from the 2024 season, the analysis applies logistic regression to model the probability of reaching the postseason and evaluates model performance using classification metrics.

### Data
The dataset contains 362 Division I teams with variables capturing offensive and defensive efficiency, shooting percentages, rebounding, turnovers, tempo, and overall team strength. A binary indicator identifies whether each team qualified for the postseason. Key variables include Adjusted Offensive Efficiency (ADJOE), Adjusted Defensive Efficiency (ADJDE), BARTHAG, and Wins Above Bubble (WAB).

### Methods
The analysis includes:
- Descriptive and graphical comparisons between postseason and non-postseason teams
- Fitting a full logistic regression model with team performance variables
- Interpretation of log-odds and odds ratios for significant predictors
- Backward variable selection using BIC to obtain a parsimonious model
- Evaluation of classification performance using a 0.5 probability cutoff
- Assessment of predictive accuracy via misclassification error, ROC curve, and AUC

All analyses are conducted in R using standard generalized linear modeling tools.

### Key Findings
Postseason teams exhibit substantially stronger offensive efficiency, defensive efficiency, shooting performance, and WAB values. After variable selection, the final logistic regression model retains only BARTHAG and WAB as predictors. Wins Above Bubble is a highly significant positive predictor, with each one-unit increase approximately doubling the odds of postseason qualification. Despite its counterintuitive sign, BARTHAG remains significant when conditioned on WAB, likely reflecting correlation between team quality metrics.

The final model correctly classifies approximately 90% of teams and achieves an AUC of 0.93, indicating excellent predictive performance for a low-dimensional model.

### Output
The complete analysis, model selection results, and classification diagnostics are presented in `report.pdf`. The full analytical workflow and supporting code are documented in `analysis.Rmd`.
