## Project 03: Experience, Performance, and Earnings in Major League Baseball

### Overview
This project examines how career experience and performance jointly influence salaries of Major League Baseball players. Using player-level data, the analysis explores whether the relationship between experience and earnings differs between early-career players and veterans.

### Data
The dataset includes salary information (measured in thousands of dollars) and career statistics for Major League Baseball hitters. Key variables include annual salary, total career home runs, and years of experience. Observations with missing salary values were removed prior to analysis.

### Methods
The analysis includes:
- Descriptive summaries and visualizations of salary, performance, and experience
- Multiple linear regression modeling with salary as the response
- Inclusion of a binary dummy variable to distinguish veterans from non-veterans
- Separate regression models fitted for early-career players and veterans
- Interpretation of coefficients across career stages

All analyses are conducted in R using standard linear regression tools.

### Key Findings
Career home runs are a strong and consistently significant predictor of salary across all models. Years of experience shows a positive association with salary for non-veteran players but a negative association for veterans, suggesting diminishing or declining returns to experience later in a player’s career.

### Output
The complete analysis and results are presented in `report.pdf`. The full modeling workflow and supporting code are provided in `analysis.Rmd`.
