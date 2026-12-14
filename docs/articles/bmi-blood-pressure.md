# Association Between BMI and Systolic Blood Pressure Among US Adults

## Abstract

Body mass index (BMI) is associated with blood pressure and is an
important variable in cardiovascular health research. This study
investigates the association between BMI and systolic blood pressure
among adults aged 20 years and older using the educational NHANES
2011–2012 dataset.

A complete-case analysis was conducted using 3443 observations.
Unadjusted and adjusted linear regression models were fitted, with age
and sex included as covariates in the adjusted model.

In the unadjusted model, each additional unit of BMI was associated with
an estimated difference in systolic blood pressure of 0.34 mmHg (95% CI:
0.25 to 0.43). After adjustment for age and sex, the estimated
difference was 0.28 mmHg (95% CI: 0.2 to 0.36).

These findings characterize the association between BMI and systolic
blood pressure in the study sample. However, the cross-sectional study
design does not establish causality.

## 1. Introduction

Elevated blood pressure is an important cardiovascular health concern.
Understanding its association with body mass index may help characterize
patterns of cardiovascular risk.

Previous population-based studies have identified a positive association
between BMI and blood pressure, including analyses of NHANES data ([Wu
et al. 2017](#ref-Wu2017)). Furthermore, research has demonstrated that
the relationship between BMI and hypertension varies across age groups
and that hypertension patterns differ by sex ([Chirinos et al.
2009](#ref-Chirinos2009)).

These findings motivate an investigation of the association between BMI
and systolic blood pressure, accounting for age and sex.

### Research question

Among US adults aged 20 years and older in the NHANES 2011–2012
educational sample, how is BMI associated with systolic blood pressure
after adjusting for age and sex?

## 2. Methods

### 2.1 Data source

This analysis uses the NHANES dataset provided by the NHANES R package.

The original National Health and Nutrition Examination Survey is
conducted by the National Center for Health Statistics of the US Centers
for Disease Control and Prevention.

Data documentation:

<https://cran.r-project.org/package=NHANES>

Original survey documentation:

<https://wwwn.cdc.gov/nchs/nhanes/>

The dataset used here is a resampled version of NHANES adapted for
educational purposes. Therefore, this analysis is not intended to
produce nationally representative estimates using the original complex
survey design.

### 2.2 Study population and variables

The study population consists of adults aged 20 years and older from the
2011–2012 survey cycle. The unit of analysis is an individual-level
survey observation.

| Variable | Role      | Definition                                         |
|----------|-----------|----------------------------------------------------|
| BMI      | Exposure  | Body mass index (kg/m²), continuous                |
| BPSysAve | Outcome   | Average systolic blood pressure (mmHg), continuous |
| Age      | Covariate | Age in years, continuous                           |
| Gender   | Covariate | Recorded sex, male or female                       |

Age and sex were selected before examining the results because of their
potential relationships with both BMI and blood pressure.

### 2.3 Missing data

Observations with missing values in any of the four analytical variables
were excluded. Both regression models were fitted using the same
complete-case dataset to facilitate comparison.

Show R code

``` r

missing_table <- data.frame(
  Variable = names(nh11),
  Missing = colSums(is.na(nh11)),
  Percent = round(
    colMeans(is.na(nh11)) * 100, 2
  )
)

knitr::kable(
  missing_table,
  caption = "Missing observations by variable"
)
```

|          | Variable | Missing | Percent |
|:---------|:---------|--------:|--------:|
| ID       | ID       |       0 |    0.00 |
| Age      | Age      |       0 |    0.00 |
| Gender   | Gender   |       0 |    0.00 |
| BMI      | BMI      |      31 |    0.86 |
| BPSysAve | BPSysAve |     118 |    3.29 |

Missing observations by variable {.table .caption-top}

Show R code

``` r

sample_table <- data.frame(
  Category = c(
    "Adult observations",
    "Excluded observations",
    "Complete observations"
  ),
  N = c(
    nrow(nh11),
    nrow(nh11) - nrow(df),
    nrow(df)
  )
)

knitr::kable(
  sample_table,
  caption = "Selection of analytical sample"
)
```

| Category              |    N |
|:----------------------|-----:|
| Adult observations    | 3587 |
| Excluded observations |  144 |
| Complete observations | 3443 |

Selection of analytical sample {.table .caption-top}

A total of 3587 adult observations were initially identified. After
excluding 144 observations with missing values, 3443 observations
remained for analysis.

### 2.4 Statistical analysis

Descriptive statistics were calculated for age, BMI, systolic blood
pressure, and sex.

Two linear regression models were fitted:

1.  Unadjusted model: systolic blood pressure as a function of BMI.
2.  Adjusted model: systolic blood pressure as a function of BMI, age,
    and sex.

The regression coefficients represent differences in expected systolic
blood pressure associated with a one-unit difference in BMI.

Conventional model-based 95% confidence intervals were calculated. A
nested-model F-test was used to compare the two regression models, and
residual plots were examined to assess model assumptions.

## 3. Results

### 3.1 Descriptive statistics

A reusable function was developed to calculate descriptive statistics.
The same function can be applied to the entire analytical sample or
different subsets of the data.

Show R code

``` r

describe <- function(data) {

  variables <- data[c("Age", "BMI", "BPSysAve")]

  data.frame(
    Variable = names(variables),
    N = sapply(variables, length),
    Mean = sapply(variables, mean),
    SD = sapply(variables, sd),
    Median = sapply(variables, median),
    Minimum = sapply(variables, min),
    Maximum = sapply(variables, max)
  )
}
```

Show R code

``` r

descriptive_table <- describe(df)

knitr::kable(
  descriptive_table,
  digits = 2,
  row.names = FALSE,
  caption = "Descriptive statistics of continuous variables"
)
```

| Variable |    N |   Mean |    SD | Median | Minimum | Maximum |
|:---------|-----:|-------:|------:|-------:|--------:|--------:|
| Age      | 3443 |  47.42 | 16.96 |   47.0 |    20.0 |    80.0 |
| BMI      | 3443 |  28.67 |  6.52 |   27.7 |    15.7 |    80.6 |
| BPSysAve | 3443 | 121.67 | 17.23 |  120.0 |    81.0 |   221.0 |

Descriptive statistics of continuous variables {.table .caption-top}

Show R code

``` r

sex_table <- df |>
  count(Gender) |>
  mutate(
    Percentage = round(n / sum(n) * 100, 2)
  )

knitr::kable(
  sex_table,
  caption = "Distribution of observations by recorded sex"
)
```

| Gender |    n | Percentage |
|:-------|-----:|-----------:|
| female | 1709 |      49.64 |
| male   | 1734 |      50.36 |

Distribution of observations by recorded sex {.table .caption-top}

The mean age of the analytical sample was 47.4 years. The mean BMI was
28.7 kg/m², and the mean systolic blood pressure was 121.7 mmHg.

### 3.2 Descriptive statistics by sex

The descriptive function was subsequently applied to male and female
observations separately.

Show R code

``` r

descriptive_by_sex <- bind_rows(
  lapply(split(df, df$Gender), describe),
  .id = "Gender"
)

knitr::kable(
  descriptive_by_sex,
  digits = 2,
  row.names = FALSE,
  caption = "Descriptive statistics stratified by sex"
)
```

| Gender | Variable |    N |   Mean |    SD | Median | Minimum | Maximum |
|:-------|:---------|-----:|-------:|------:|-------:|--------:|--------:|
| female | Age      | 1709 |  48.05 | 17.46 |  47.00 |    20.0 |    80.0 |
| female | BMI      | 1709 |  28.53 |  7.21 |  27.00 |    16.6 |    80.6 |
| female | BPSysAve | 1709 | 120.01 | 18.19 | 117.00 |    83.0 |   217.0 |
| male   | Age      | 1734 |  46.81 | 16.43 |  46.00 |    20.0 |    80.0 |
| male   | BMI      | 1734 |  28.81 |  5.77 |  28.05 |    15.7 |    63.3 |
| male   | BPSysAve | 1734 | 123.31 | 16.07 | 121.00 |    81.0 |   221.0 |

Descriptive statistics stratified by sex {.table .caption-top}

Stratifying the descriptive statistics by sex allows differences in age,
BMI, and systolic blood pressure to be examined between the two groups.
This provides additional context for including sex as a covariate in the
regression analysis.

### 3.3 Distribution of BMI

Show R code

``` r

ggplot(df, aes(x = BMI)) +
  geom_histogram(
    binwidth = 2,
    fill = "steelblue",
    color = "white"
  ) +
  labs(
    title = "Distribution of BMI among adults",
    x = "BMI (kg/m²)",
    y = "Number of observations"
  )
```

![](bmi-blood-pressure_files/figure-html/bmi-distribution-1.png)

The histogram illustrates the distribution of BMI in the analytical
sample and allows the spread, symmetry, and presence of extreme
observations to be examined.

### 3.4 Distribution of systolic blood pressure

Show R code

``` r

ggplot(df, aes(x = BPSysAve)) +
  geom_histogram(
    binwidth = 5,
    fill = "steelblue",
    color = "white"
  ) +
  labs(
    title = "Distribution of systolic blood pressure",
    x = "Systolic blood pressure (mmHg)",
    y = "Number of observations"
  )
```

![](bmi-blood-pressure_files/figure-html/sbp-distribution-1.png)

The distribution illustrates the variability in systolic blood pressure
among adults in the analytical sample.

### 3.5 Relationship between BMI and blood pressure

Show R code

``` r

ggplot(df, aes(x = BMI, y = BPSysAve)) +
  geom_point(
    alpha = 0.15,
    color = "steelblue"
  ) +
  geom_smooth(
    method = "lm",
    formula = y ~ x,
    color = "darkred",
    se = TRUE
  ) +
  labs(
    title = "Association between BMI and systolic blood pressure",
    x = "BMI (kg/m²)",
    y = "Systolic blood pressure (mmHg)"
  )
```

![](bmi-blood-pressure_files/figure-html/bmi-sbp-scatter-1.png)

The fitted regression line illustrates the average relationship between
BMI and systolic blood pressure. Individual observations vary around the
fitted line, indicating that BMI alone does not explain all variation in
blood pressure.

### 3.6 Relationship stratified by sex

Show R code

``` r

ggplot(
  df,
  aes(x = BMI, y = BPSysAve, color = Gender)
) +
  geom_point(alpha = 0.15) +
  geom_smooth(
    method = "lm",
    formula = y ~ x,
    se = TRUE
  ) +
  facet_wrap(~ Gender) +
  labs(
    title = "BMI and systolic blood pressure by sex",
    x = "BMI (kg/m²)",
    y = "Systolic blood pressure (mmHg)",
    color = "Sex"
  ) +
  theme(legend.position = "none")
```

![](bmi-blood-pressure_files/figure-html/stratified-scatter-1.png)

Stratifying the visualization by sex allows the relationship between BMI
and systolic blood pressure to be examined separately for males and
females.

### 3.7 Unadjusted linear regression

Show R code

``` r

model1 <- lm(BPSysAve ~ BMI, data = df)

summary(model1)
```


    Call:
    lm(formula = BPSysAve ~ BMI, data = df)

    Residuals:
        Min      1Q  Median      3Q     Max
    -37.938 -11.342  -2.021   8.354 102.536

    Coefficients:
                 Estimate Std. Error t value Pr(>|t|)
    (Intercept) 111.96294    1.31290  85.279  < 2e-16 ***
    BMI           0.33858    0.04465   7.583 4.31e-14 ***
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

    Residual standard error: 17.09 on 3441 degrees of freedom
    Multiple R-squared:  0.01644,   Adjusted R-squared:  0.01615
    F-statistic:  57.5 on 1 and 3441 DF,  p-value: 4.315e-14

Show R code

``` r

confint(model1)
```

                      2.5 %      97.5 %
    (Intercept) 109.3887997 114.5370778
    BMI           0.2510408   0.4261267

In the unadjusted model, each additional unit of BMI was associated with
an estimated difference of 0.34 mmHg in average systolic blood pressure
(95% CI: 0.25 to 0.43).

This estimate does not account for differences in age or sex.

### 3.8 Adjusted linear regression

Show R code

``` r

model2 <- lm(
  BPSysAve ~ BMI + Age + Gender,
  data = df
)

summary(model2)
```


    Call:
    lm(formula = BPSysAve ~ BMI + Age + Gender, data = df)

    Residuals:
        Min      1Q  Median      3Q     Max
    -48.968  -9.455  -1.000   8.062  99.015

    Coefficients:
                Estimate Std. Error t value Pr(>|t|)
    (Intercept) 91.32312    1.38940  65.729  < 2e-16 ***
    BMI          0.28092    0.04024   6.981 3.50e-12 ***
    Age          0.43014    0.01549  27.770  < 2e-16 ***
    Gendermale   3.76108    0.52483   7.166 9.39e-13 ***
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

    Residual standard error: 15.38 on 3439 degrees of freedom
    Multiple R-squared:  0.2037,    Adjusted R-squared:  0.203
    F-statistic: 293.2 on 3 and 3439 DF,  p-value: < 2.2e-16

Show R code

``` r

confint(model2)
```

                     2.5 %     97.5 %
    (Intercept) 88.5989965 94.0472526
    BMI          0.2020217  0.3598160
    Age          0.3997748  0.4605149
    Gendermale   2.7320584  4.7900930

After adjustment for age and sex, each additional unit of BMI was
associated with an estimated difference of 0.28 mmHg in average systolic
blood pressure (95% CI: 0.2 to 0.36).

This corresponds to an estimated difference of 1.4 mmHg for a five-unit
difference in BMI (95% CI: 1.01 to 1.8), holding age and sex constant.

The p-value for the adjusted BMI coefficient is 3.5e-12.

### 3.9 Comparison of regression models

Show R code

``` r

results <- data.frame(
  Model = c(
    "Unadjusted",
    "Adjusted for age and sex"
  ),
  Estimate = c(b1, b2),
  Lower_95 = c(ci1[1], ci2[1]),
  Upper_95 = c(ci1[2], ci2[2]),
  R_squared = c(
    summary(model1)$r.squared,
    summary(model2)$r.squared
  )
)

knitr::kable(
  results,
  digits = 3,
  caption = "Comparison of unadjusted and adjusted BMI coefficients"
)
```

| Model                    | Estimate | Lower_95 | Upper_95 | R_squared |
|:-------------------------|---------:|---------:|---------:|----------:|
| Unadjusted               |    0.339 |    0.251 |    0.426 |     0.016 |
| Adjusted for age and sex |    0.281 |    0.202 |    0.360 |     0.204 |

Comparison of unadjusted and adjusted BMI coefficients {.table
.caption-top}

Show R code

``` r

ggplot(results, aes(x = Model, y = Estimate)) +
  geom_hline(
    yintercept = 0,
    linetype = "dashed",
    color = "gray50"
  ) +
  geom_point(
    size = 4,
    color = "steelblue"
  ) +
  geom_errorbar(
    aes(
      ymin = Lower_95,
      ymax = Upper_95
    ),
    width = 0.15,
    color = "steelblue"
  ) +
  coord_flip() +
  labs(
    title = "Association between BMI and systolic blood pressure",
    subtitle = "Unadjusted and adjusted estimates with 95% confidence intervals",
    x = NULL,
    y = "Difference in systolic BP per unit of BMI (mmHg)"
  )
```

![](bmi-blood-pressure_files/figure-html/coefficient-plot-1.png)

The estimated BMI coefficient changed from 0.34 mmHg in the unadjusted
model to 0.28 mmHg in the adjusted model.

Comparing these estimates demonstrates how accounting for age and sex
influences the estimated association between BMI and systolic blood
pressure. A change in the coefficient may be consistent with
confounding, although it does not establish the absence of other sources
of bias.

### 3.10 Model fit

Show R code

``` r

anova(model1, model2)
```

    Analysis of Variance Table

    Model 1: BPSysAve ~ BMI
    Model 2: BPSysAve ~ BMI + Age + Gender
      Res.Df     RSS Df Sum of Sq      F    Pr(>F)
    1   3441 1005195
    2   3439  813817  2    191377 404.36 < 2.2e-16 ***
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

Show R code

``` r

fit_table <- data.frame(
  Model = c("Unadjusted", "Adjusted"),
  R_squared = c(
    summary(model1)$r.squared,
    summary(model2)$r.squared
  ),
  Residual_SD = c(
    summary(model1)$sigma,
    summary(model2)$sigma
  )
)

knitr::kable(
  fit_table,
  digits = 3,
  caption = "Comparison of regression model fit"
)
```

| Model      | R_squared | Residual_SD |
|:-----------|----------:|------------:|
| Unadjusted |     0.016 |      17.092 |
| Adjusted   |     0.204 |      15.383 |

Comparison of regression model fit {.table .caption-top}

The unadjusted model explained approximately 1.6% of the observed
variation in systolic blood pressure, compared with 20.4% in the
adjusted model.

The nested-model F-test evaluates whether including age and sex improves
model fit beyond BMI alone, under the conventional linear regression
assumptions.

### 3.11 Regression diagnostics

Show R code

``` r

par(mfrow = c(2, 2))

plot(model2)
```

![](bmi-blood-pressure_files/figure-html/regression-diagnostics-1.png)

Show R code

``` r

par(mfrow = c(1, 1))
```

The diagnostic plots provide information about the assumptions of the
adjusted linear regression model.

The residuals-versus-fitted plot is used to assess linearity. The Q-Q
plot evaluates approximate residual normality, while the scale-location
plot helps assess whether residual variance is approximately constant.

The residuals-versus-leverage plot helps identify potentially
influential observations.

These assumptions should be considered when interpreting the regression
estimates and confidence intervals.

## 4. Discussion

This study examined the association between BMI and systolic blood
pressure among adults using the NHANES 2011–2012 educational dataset.

After accounting for age and sex, each additional unit of BMI was
associated with an estimated difference of 0.28 mmHg in average systolic
blood pressure.

For a five-unit difference in BMI, this corresponds to an estimated
difference of 1.4 mmHg, holding age and sex constant.

The comparison between the unadjusted and adjusted regression models
illustrates the importance of considering relevant covariates when
investigating epidemiological associations.

Previous studies have documented positive associations between BMI and
blood pressure across different populations ([Wu et al.
2017](#ref-Wu2017)). Research has also highlighted the importance of age
and sex in understanding obesity-related hypertension ([Chirinos et al.
2009](#ref-Chirinos2009)).

The present analysis illustrates how descriptive statistics, data
visualization, and multivariable linear regression can be combined to
investigate an epidemiological research question using publicly
available data.

### 4.1 Limitations

There are several limitations to this analysis.

First, NHANES is cross-sectional, meaning that exposure and outcome
measurements are obtained within the same survey period. Therefore,
temporal relationships and causality cannot be established.

Second, although age and sex were included in the adjusted model, other
potentially important variables, such as physical activity, dietary
intake, smoking, and antihypertensive medication use, were not included.
Residual confounding may therefore remain.

Third, complete-case analysis may introduce selection bias if missing
observations differ systematically from included observations.

Fourth, the NHANES R package provides a resampled dataset for
educational purposes. The analytical dataset contains 3443 observations
and 2068 distinct participant IDs.

Repeated participant IDs may introduce dependence between observations.
The conventional regression confidence intervals do not account for this
dependence or the original complex survey design. Consequently, these
findings should not be interpreted as nationally representative
estimates or definitive population-level statistical inference.

Finally, the linear regression model assumes a linear relationship
between BMI and systolic blood pressure, as well as a common BMI slope
across age and sex groups.

### 4.2 Future directions

Future analyses could investigate whether the association between BMI
and systolic blood pressure differs across age groups or between males
and females.

Nonlinear regression methods, such as spline models, could also be
considered to determine whether the association changes across different
BMI ranges.

An analysis using the original NHANES survey data and appropriate survey
weights would allow more appropriate population-level estimates.

## 5. Conclusion

This analysis estimated the relationship between BMI and systolic blood
pressure in the educational NHANES 2011–2012 adult sample.

The adjusted regression coefficient was 0.28 mmHg per unit of BMI, with
a 95% confidence interval from 0.2 to 0.36 mmHg.

The comparison of unadjusted and adjusted regression models demonstrates
how epidemiological reasoning and statistical modeling can be combined
to investigate public health questions.

Further research using the original survey data, appropriate
survey-design methods, and additional covariates would provide a more
comprehensive assessment of the relationship between BMI and systolic
blood pressure.

## Acknowledgment of AI assistance

OpenAI ChatGPT was used to assist with organizing the Quarto vignette,
drafting R code, identifying relevant literature, and structuring the
statistical interpretation.

## References

Chirinos, Julio A., Stanley S. Franklin, Raymond R. Townsend, and
Leopoldo Raij. 2009. “Body Mass Index and Hypertension Hemodynamic
Subtypes in the Adult US Population.” *Archives of Internal Medicine*
169 (6): 580–86. <https://doi.org/10.1001/archinternmed.2008.611>.

Wu, Xiaoyan, Xue Yang, Ruiqi Shan, et al. 2017. “Potential Mediating
Biomarkers Underlying the Association of Body Mass Index or Waist
Circumference with Blood Pressure: Results from Three Population-Based
Studies.” *Scientific Reports* 7: 5364.
<https://doi.org/10.1038/s41598-017-05677-3>.
