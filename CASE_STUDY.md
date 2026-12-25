
# Diabetes Risk Factors and Population Health Analysis in the United States

## 1. Project Overview

Diabetes is a major public health concern associated with demographic, behavioral, socioeconomic, and health-related factors.

This project explores diabetes prevalence and associated factors using a development sample from the 2024 Behavioral Risk Factor Surveillance System (BRFSS).

The goal is to demonstrate how health informatics and data analytics can support population health assessment, identify potential health disparities, and inform public health decision-making.

## 2. Public Health Questions

- How does diabetes prevalence vary across demographic groups?
- How are BMI and physical activity associated with diabetes prevalence?
- How does diabetes prevalence differ by education and household income?
- How can these findings inform public health interventions and health equity initiatives?

## 3. Dataset

- Data source: CDC Behavioral Risk Factor Surveillance System (BRFSS), 2024
- Development sample: 1,000 respondents
- Data type: Cross-sectional health survey data
- Key variables: Diabetes status, sex, age, BMI, physical activity, education, and household income

The development sample was used to establish and demonstrate a complete analytical workflow.

## 4. Tools and Technical Skills

| Tool | Application |
|---|---|
| R | Data cleaning, transformation, and exploratory analysis |
| ggplot2 | Statistical data visualization |
| SQL | Data validation, aggregation, and subgroup analysis |
| Google BigQuery | Cloud-based data storage and analysis |
| Tableau | Interactive dashboard development |
| GitHub | Version control and project documentation |

## 5. Analytical Process

The project follows the Google Data Analytics framework:

### Ask
Defined public health questions and analytical objectives.

### Prepare
Obtained BRFSS 2024 survey data and reviewed the data documentation.

### Process
Cleaned and transformed the development sample, recoded categorical variables, and prepared the dataset for analysis.

### Analyze
Conducted exploratory data analysis in R and subgroup analysis using SQL in Google BigQuery.

### Share
Developed seven visualizations and published an interactive Tableau dashboard.

### Act
Translated analytical findings into public health recommendations and identified opportunities for future research.

## 6. Key Findings

### Overall Diabetes Prevalence

Among the 1,000 respondents, 275 (27.5%) reported having diabetes.

### BMI and Diabetes

Diabetes prevalence increased across the normal weight, overweight, and obese categories:

- Normal weight: 21.1%
- Overweight: 26.9%
- Obese: 36.1%

### Physical Activity

Respondents reporting no physical activity had a higher diabetes prevalence than physically active respondents:

- Physically active: 24.9%
- No physical activity: 31.7%

### Education

Respondents with less than a high school education had the highest observed diabetes prevalence among the education groups, at 37.0%.

### Household Income

Diabetes prevalence was higher among respondents in lower-income groups:

- Less than $25,000: 34.8%
- $25,000–$49,999: 29.4%
- $50,000–$99,999: 23.5%
- $100,000 or more: 20.3%

These descriptive findings highlight potential relationships between diabetes, behavioral factors, and social determinants of health.

## 7. Public Health Recommendations

Based on the exploratory findings, potential public health priorities include:

- Supporting healthy weight management programs.
- Promoting accessible physical activity opportunities.
- Strengthening diabetes screening and prevention initiatives.
- Improving health literacy and diabetes education.
- Addressing socioeconomic barriers to preventive healthcare.

These recommendations should be evaluated using additional evidence and representative population data before implementation.

## 8. Interactive Dashboard

The Tableau dashboard presents seven visualizations covering diabetes status, demographic characteristics, behavioral factors, and socioeconomic conditions.

[View Interactive Tableau Dashboard](https://public.tableau.com/app/profile/xun.jian/viz/DiabetesRiskFactorsandPopulationHealthAnalysisintheUnitedStates/Dashboard1)

## 9. Limitations

- The analysis uses a development sample of 1,000 respondents rather than the complete BRFSS dataset.
- Survey weights were not applied.
- Missing data resulted in different valid sample sizes across variables.
- The findings are exploratory and should not be generalized to the U.S. population.
- Observed associations do not establish causation.

## 10. Future Work

Future analysis could include:

- Analysis of the complete BRFSS dataset.
- Application of survey weights.
- Further assessment of missing data.
- Multivariable logistic regression.
- Expanded health equity and social determinants of health analysis.

## 11. Project Deliverables

- Cleaned analytical dataset
- R data cleaning and exploratory analysis scripts
- SQL analysis scripts
- Seven data visualizations
- Interactive Tableau dashboard
- Tableau packaged workbook
- Academic analysis report in Word and PDF formats
- GitHub project documentation

[View Complete GitHub Repository](https://github.com/xunbaby4baby/brfss-2024-diabetes-risk-analysis)

## 12. Professional Skills Demonstrated

- Health informatics and population health analysis
- Data cleaning and preparation
- Exploratory data analysis
- SQL and cloud-based analytics
- Data visualization and dashboard development
- Health disparities and health equity assessment
- Evidence-informed public health recommendations
- Technical documentation and data storytelling

## Project Status

Completed — Development Sample Analysis

This project demonstrates an end-to-end public health data analytics workflow, from defining research questions to communicating findings and developing actionable recommendations.
