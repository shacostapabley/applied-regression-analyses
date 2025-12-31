## Project 01: College Football Team Performance Analysis

### Overview
This project analyzes team-level statistics from the 2023 NCAA Football Bowl Subdivision (FBS) season to study offensive and defensive performance across conferences. The analysis focuses on descriptive summaries, conference-level comparisons, and formal hypothesis testing.

### Data
The dataset contains 130 observations, each representing one FBS team’s aggregated performance over the 2023 season. Variables include offensive efficiency and scoring measures, as well as defensive efficiency and scoring prevention. The data were sourced from a publicly available Kaggle dataset of college football team statistics.

### Methods
The analysis includes:
- Descriptive summaries and visualizations of key offensive and defensive variables
- Conference-level comparisons for the ACC, SEC, and Big Ten
- Two-sample Welch t-tests comparing average performance between the ACC and SEC
- Interpretation of estimates, variability, and uncertainty in context

All analyses were conducted in R using standard statistical functions and visualizations.

### Key Findings
Descriptive comparisons suggest that SEC teams tend to perform better offensively, while Big Ten teams show stronger defensive performance. However, formal hypothesis tests found no statistically significant differences between ACC and SEC teams across the analyzed variables at the 5% significance level.

### Output
The full analysis and results are presented in `report.pdf`. The complete analytical workflow is documented in `analysis.Rmd`.
