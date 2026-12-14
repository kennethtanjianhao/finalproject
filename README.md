
# Health Patterns in Individuals and Across US States

**Kenneth Tan**  
Harvard T.H. Chan School of Public Health  
BST260: Introduction to Data Science, Fall 2026

## Project Overview

This project presents two reproducible public health analyses using publicly available datasets encountered in BST260.

## Vignette 1: BMI and Systolic Blood Pressure

### Objective

To investigate the association between BMI and systolic blood pressure among adults aged 20 years and older using NHANES 2011–2012 data, accounting for age and sex.

### Key Findings

Each additional unit of BMI was associated with an increase of 0.339 mmHg in systolic blood pressure in the unadjusted model (95% CI: 0.251–0.426).

After adjustment for age and sex, the estimated association decreased to 0.281 mmHg (95% CI: 0.202–0.360), representing a 17.1% reduction in the regression coefficient.

The adjusted model explained 20.4% of the observed variation in systolic blood pressure, compared with 1.6% in the unadjusted model.

The cross-sectional design and educational sampling structure limit causal interpretation and population-level generalization.

[Read Vignette 1](articles/bmi-blood-pressure.html)

## Vignette 2: Changes in Homicide Mortality

### Objective

To investigate changes in age-adjusted homicide mortality across US states between 2019 and 2022, accounting for stable differences between states.

### Key Findings

The state fixed-effects regression estimated an average increase in homicide mortality of 1.57 deaths per 100,000 population between 2019 and 2022 (95% CI: 1.19–1.95; p < 0.001).

These findings provide evidence of increased average state-level homicide mortality under conventional model assumptions.

The estimated change represents an equally weighted average across included jurisdictions rather than a population-weighted national rate. The ecological study design does not establish causality.

[Read Vignette 2](articles/homicide-mortality.html)

## Statistical and Computational Methods

- Data wrangling and missing data management
- Reusable R functions
- Descriptive statistics
- Data visualization using ggplot2
- Multivariable linear regression
- State fixed-effects regression
- Confidence intervals and model diagnostics
- Reproducible reporting using Quarto
- Version control using Git and GitHub
- Website publication using pkgdown

## Reproducibility

Both analyses are presented as Quarto vignettes, with collapsible R code, academic references, and documented data sources.

## Acknowledgments

This project was developed as part of BST260 at Harvard T.H. Chan School of Public Health, taught by Professor Vincent Carey.

OpenAI ChatGPT was used to assist with literature identification, R programming, document organization, and statistical interpretation.

