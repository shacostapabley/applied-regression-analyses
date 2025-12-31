## Project 07: Predictive Factors in Higher Education and Air Travel Satisfaction

### Overview
This project consists of two applied statistical analyses that examine predictive factors in distinct real-world settings. The first study analyzes institutional characteristics associated with college graduation rates using multiple linear regression. The second study investigates determinants of airline passenger satisfaction using logistic regression and classification diagnostics.

Together, these analyses integrate model building, multicollinearity assessment, interaction effects, model selection, and diagnostic evaluation.

### Data
Two independent datasets are used:

**College Graduation Analysis**
- Data on 331 U.S. colleges
- Variables include graduation rate, institutional type, admissions patterns, enrollment composition, tuition, faculty credentials, student faculty ratio, and alumni donation rates

**Airline Passenger Satisfaction Analysis**
- Passenger-level airline survey data
- Variables include satisfaction outcome, travel class, flight distance, delay categories, and multiple service quality ratings measured on a 0–5 scale

Each dataset is analyzed independently with methods appropriate to the response type.

### Methods
The analysis includes:

**College Graduation Rates**
- Descriptive summaries and scatterplot matrices
- Multiple linear regression modeling
- Assessment of multicollinearity using variance inflation factors
- Interaction modeling between institutional type and application volume
- Backward variable selection using BIC
- Regression diagnostics for model assumptions and influence

**Airline Passenger Satisfaction**
- Logistic regression modeling for binary satisfaction outcomes
- Construction of categorical delay variables
- Interpretation of log-odds and odds ratios
- Interaction modeling between travel class and flight distance
- Backward variable selection using AIC
- Evaluation of classification performance using ROC curves and AUC

All analyses are conducted in R using standard regression and generalized linear modeling tools.

### Key Findings
For college graduation rates, institutional type, application patterns, part-time enrollment, tuition, alumni giving, and their interactions explain a substantial portion of variation in graduation outcomes. Interaction effects show that the relationship between applications and graduation rate differs between public and private institutions.

For airline passenger satisfaction, travel class and service quality ratings are strong predictors of satisfaction. The effect of flight distance differs by class, increasing satisfaction for business-class passengers while decreasing it for economy passengers. The final logistic model demonstrates excellent classification performance with an AUC of approximately 0.91.

### Output
The complete analyses, model comparisons, interaction interpretations, and diagnostic results are presented in `report.pdf`. The full analytical workflows and supporting code are provided in `analysis.Rmd`.
