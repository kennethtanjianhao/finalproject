# Changes in Homicide Mortality Across US States, 2019–2022

## Abstract

Homicide mortality is an important public health concern in the United
States, with considerable variation across geographical locations. This
study investigates changes in age-adjusted homicide mortality between
2019 and 2022.

Data were obtained from the Centers for Disease Control and Prevention
(CDC). A paired analysis was conducted among 49 states and jurisdictions
with available mortality rates in both years.

The average state-level homicide mortality rate was 6.36 deaths per
100,000 population in 2019 and 7.93 in 2022.

A linear regression model with state fixed effects estimated an average
within-state change of 1.57 deaths per 100,000 population (95% CI: 1.19
to 1.95).

Mortality rates increased in 44 jurisdictions and decreased in 5
jurisdictions.

These findings characterize temporal and geographical patterns in
homicide mortality but do not establish the causal effects of specific
policies or events.

## 1. Introduction

Homicide is a significant public health concern that contributes to
premature mortality in the United States.

Recent research has documented substantial increases in firearm-related
homicide mortality between 2018 and 2022 ([Degli Esposti et al.
2025](#ref-DegliEsposti2025)). Previous research has also demonstrated
considerable geographical variation in homicide mortality, suggesting
that national averages may obscure important local differences ([GBD US
Health Disparities Collaborators 2025](#ref-GBD2025)).

These findings motivate an investigation of changes in homicide
mortality across US states between 2019 and 2022.

Examining changes within individual states provides additional
information beyond comparing national averages alone.

### Research question

Among US states and Washington, DC, how did age-adjusted homicide
mortality rates change between 2019 and 2022, accounting for stable
differences between states?

## 2. Methods

### 2.1 Data source

This analysis uses the `cdcmurd` dataset provided in the BST260 final
project R package.

The underlying data originate from the CDC National Center for Health
Statistics and were previously introduced in BST260 Problem Set 3.

Original data source:

<https://www.cdc.gov/nchs/state-stats/deaths/homicide.html>

Course reference:

<https://vjcitn.github.io/2026vjc/psets2026/pset-03-various.html>

The CDC reports age-adjusted homicide mortality rates per 100,000
population. Age adjustment improves comparability between populations
with different age distributions.

### 2.2 Study population and variables

The unit of analysis is a state-year observation.

The study includes the 50 US states and Washington, DC, subject to the
availability of mortality rates in both years.

| Variable | Role | Definition |
|----|----|----|
| YEAR | Exposure | Calendar year, 2019 or 2022 |
| Death.Rate | Outcome | Age-adjusted homicide deaths per 100,000 population |
| Location | Adjustment variable | State or Washington, DC |
| Region | Descriptive variable | US Census region |

Calendar year is treated as a categorical variable, with 2019 as the
reference category.

State fixed effects were selected to account for stable differences
between states. These may include persistent geographical, demographic,
economic, and contextual characteristics.

This adjustment does not account for factors that change within states
over time.

### 2.3 Missing data

Show R code

``` r

missing_table <- df |>
  group_by(YEAR) |>
  summarise(
    Available_records = n(),
    Missing_rates = sum(is.na(Death.Rate)),
    Absent_records = 51 - n(),
    Valid_rates = sum(!is.na(Death.Rate)),
    .groups = "drop"
  )

knitr::kable(
  missing_table,
  caption = "Availability of homicide mortality data by year"
)
```

| YEAR | Available_records | Missing_rates | Absent_records | Valid_rates |
|-----:|------------------:|--------------:|---------------:|------------:|
| 2019 |                51 |             1 |              0 |          50 |
| 2022 |                51 |             2 |              0 |          49 |

Availability of homicide mortality data by year {.table .caption-top}

Missing mortality rates were not replaced with zero, because unavailable
or suppressed rates do not necessarily indicate an absence of homicide
deaths.

The paired analysis was restricted to jurisdictions with valid mortality
rates in both years.

Show R code

``` r

excluded <- setdiff(
  c(state.name, "District of Columbia"),
  state_changes$Location
)

knitr::kable(
  data.frame(
    Category = c(
      "Potential jurisdictions",
      "Included jurisdictions",
      "Excluded jurisdictions"
    ),
    N = c(51, n_states, length(excluded))
  ),
  caption = "Selection of analytical sample"
)
```

| Category                |   N |
|:------------------------|----:|
| Potential jurisdictions |  51 |
| Included jurisdictions  |  49 |
| Excluded jurisdictions  |   2 |

Selection of analytical sample {.table .caption-top}

Show R code

``` r

cat(
  "Excluded jurisdictions:",
  if (length(excluded) == 0) "None"
  else paste(excluded, collapse = ", ")
)
```

    Excluded jurisdictions: Vermont, Wyoming

A total of 49 jurisdictions were included in the paired analysis.

### 2.4 Statistical analysis

Descriptive statistics were calculated separately for 2019 and 2022.

Absolute changes in mortality rates were calculated for each
jurisdiction as the 2022 rate minus the 2019 rate.

A positive difference represents an increase in homicide mortality,
while a negative difference represents a decrease.

A linear regression model with state fixed effects was fitted to
estimate the average within-state change between the two years:

``` math
Y_{it} = \alpha_i + \beta I(t=2022) + \epsilon_{it}
```

where:

- $`Y_{it}`$ represents the homicide mortality rate for state $`i`$ in
  year $`t`$.
- $`\alpha_i`$ represents the state-specific intercept.
- $`\beta`$ represents the average within-state change between 2019 and
  2022.

Conventional model-based 95% confidence intervals were calculated.

Each jurisdiction contributes equally to the analysis, regardless of
population size.

## 3. Results

### 3.1 Descriptive statistics by year

A reusable function was developed to summarize the distribution of
mortality rates.

Show R code

``` r

describe_rates <- function(x) {
  data.frame(
    N = length(x),
    Mean = mean(x),
    SD = sd(x),
    Median = median(x),
    Minimum = min(x),
    Maximum = max(x)
  )
}
```

Show R code

``` r

year_summary <- bind_rows(
  lapply(
    split(paired$Death.Rate, paired$YEAR),
    describe_rates
  ),
  .id = "Year"
)

knitr::kable(
  year_summary,
  digits = 2,
  caption = "Descriptive statistics of homicide mortality"
)
```

| Year |   N | Mean |   SD | Median | Minimum | Maximum |
|:-----|----:|-----:|-----:|-------:|--------:|--------:|
| 2019 |  49 | 6.36 | 4.07 |    5.7 |     1.7 |    21.3 |
| 2022 |  49 | 7.93 | 4.84 |    7.2 |     1.8 |    23.7 |

Descriptive statistics of homicide mortality {.table .caption-top}

The average state-level mortality rate was 6.36 deaths per 100,000
population in 2019, compared with 7.93 in 2022.

The absolute difference between these averages was 1.57 deaths per
100,000 population.

### 3.2 Distribution of homicide mortality

Show R code

``` r

ggplot(
  paired,
  aes(x = YEAR, y = Death.Rate, fill = YEAR)
) +
  geom_boxplot(alpha = 0.6) +
  geom_jitter(
    width = 0.12,
    alpha = 0.6,
    size = 2
  ) +
  scale_fill_manual(
    values = c("steelblue", "indianred")
  ) +
  labs(
    title = "Distribution of homicide mortality by year",
    x = "Year",
    y = "Age-adjusted deaths per 100,000 population"
  ) +
  theme(legend.position = "none")
```

![](homicide-mortality_files/figure-html/mortality-distribution-1.png)

The boxplots illustrate the distribution of state-level mortality rates
in each year.

Individual points represent jurisdictions, allowing geographical
variability to be examined alongside the overall distributions.

### 3.3 Changes within states

Show R code

``` r

ggplot(
  paired,
  aes(
    x = YEAR,
    y = Death.Rate,
    group = Location,
    color = Region
  )
) +
  geom_line(alpha = 0.5) +
  geom_point(size = 2, alpha = 0.8) +
  labs(
    title = "Within-state changes in homicide mortality",
    subtitle = "Each line represents one jurisdiction",
    x = "Year",
    y = "Age-adjusted deaths per 100,000 population",
    color = "Region"
  ) +
  theme(legend.position = "bottom")
```

![](homicide-mortality_files/figure-html/paired-state-plot-1.png)

Connecting observations from the same jurisdiction allows changes within
individual states to be visualized directly.

Mortality increased in 44 jurisdictions, decreased in 5, and remained
unchanged in 0.

This illustrates why examining paired state-level changes is useful
rather than relying exclusively on comparisons of overall averages.

### 3.4 Geographical variation in mortality changes

Show R code

``` r

ggplot(
  state_changes,
  aes(
    x = reorder(Location, Change),
    y = Change,
    fill = Change > 0
  )
) +
  geom_col() +
  geom_hline(
    yintercept = 0,
    color = "gray30"
  ) +
  scale_fill_manual(
    values = c(
      "FALSE" = "steelblue",
      "TRUE" = "indianred"
    )
  ) +
  coord_flip() +
  labs(
    title = "Change in homicide mortality by state",
    subtitle = "2022 rate minus 2019 rate",
    x = NULL,
    y = "Change in deaths per 100,000 population"
  ) +
  theme(legend.position = "none")
```

![](homicide-mortality_files/figure-html/state-change-plot-1.png)

The plot ranks jurisdictions according to their absolute change in
homicide mortality.

Differences in the magnitude and direction of changes illustrate
geographical heterogeneity during the study period.

### 3.5 Largest increases

Show R code

``` r

state_changes |>
  filter(Change > 0) |>
  arrange(desc(Change)) |>
  head(5) |>
  knitr::kable(
    digits = 2,
    caption = "Jurisdictions with the largest increases"
  )
```

| Location     | Region        | Rate_2019 | Rate_2022 | Change |
|:-------------|:--------------|----------:|----------:|-------:|
| Mississippi  | South         |      15.4 |      20.7 |    5.3 |
| Louisiana    | South         |      14.7 |      19.8 |    5.1 |
| South Dakota | North Central |       3.6 |       6.9 |    3.3 |
| Georgia      | South         |       8.1 |      11.3 |    3.2 |
| Arizona      | West          |       5.9 |       9.0 |    3.1 |

Jurisdictions with the largest increases {.table .caption-top}

### 3.6 Largest decreases

Show R code

``` r

state_changes |>
  filter(Change < 0) |>
  arrange(Change) |>
  head(5) |>
  knitr::kable(
    digits = 2,
    caption = "Jurisdictions with the largest decreases"
  )
```

| Location      | Region    | Rate_2019 | Rate_2022 | Change |
|:--------------|:----------|----------:|----------:|-------:|
| New Hampshire | Northeast |       2.8 |       1.8 |   -1.0 |
| Alaska        | West      |      10.8 |      10.2 |   -0.6 |
| Oklahoma      | South     |       8.8 |       8.3 |   -0.5 |
| Rhode Island  | Northeast |       2.5 |       2.0 |   -0.5 |
| Utah          | West      |       2.6 |       2.2 |   -0.4 |

Jurisdictions with the largest decreases {.table .caption-top}

These tables identify jurisdictions with the most pronounced changes in
mortality.

However, differences in mortality rates alone cannot identify the
underlying reasons for these changes.

### 3.7 Comparison across geographical regions

The descriptive function developed earlier was also applied to changes
within each Census region.

Show R code

``` r

regional_summary <- bind_rows(
  lapply(
    split(state_changes$Change, state_changes$Region),
    describe_rates
  ),
  .id = "Region"
)

knitr::kable(
  regional_summary,
  digits = 2,
  caption = "Summary of within-state changes by region"
)
```

| Region        |   N | Mean |   SD | Median | Minimum | Maximum |
|:--------------|----:|-----:|-----:|-------:|--------:|--------:|
| North Central |  12 | 1.52 | 0.96 |    1.5 |     0.2 |     3.3 |
| Northeast     |   8 | 0.65 | 1.18 |    0.6 |    -1.0 |     2.8 |
| South         |  17 | 2.04 | 1.51 |    2.1 |    -0.5 |     5.3 |
| West          |  12 | 1.57 | 1.23 |    1.9 |    -0.6 |     3.1 |

Summary of within-state changes by region {.table .caption-top}

Show R code

``` r

ggplot(
  state_changes,
  aes(
    x = Region,
    y = Change,
    fill = Region
  )
) +
  geom_boxplot(alpha = 0.6) +
  geom_jitter(
    width = 0.12,
    alpha = 0.7
  ) +
  geom_hline(
    yintercept = 0,
    linetype = "dashed"
  ) +
  labs(
    title = "Changes in homicide mortality by region",
    x = "US Census region",
    y = "Change in deaths per 100,000 population"
  ) +
  theme(legend.position = "none")
```

![](homicide-mortality_files/figure-html/regional-plot-1.png)

The regional comparison provides additional context for understanding
geographical patterns.

The results represent equally weighted changes among included
jurisdictions rather than population-weighted regional mortality
estimates.

### 3.8 Linear regression with state fixed effects

Show R code

``` r

model <- lm(
  Death.Rate ~ YEAR + factor(Location),
  data = paired
)

summary(model)$coefficients["YEAR2022", ]
```

        Estimate   Std. Error      t value     Pr(>|t|)
    1.571429e+00 1.886895e-01 8.328117e+00 7.062659e-11 

Show R code

``` r

confint(model, "YEAR2022")
```

                2.5 %   97.5 %
    YEAR2022 1.192043 1.950814

Show R code

``` r

regression_table <- data.frame(
  Comparison = "2022 versus 2019",
  Estimate = estimate,
  Lower_95 = ci[1],
  Upper_95 = ci[2],
  P_value = format.pval(
    summary(model)$coefficients[
      "YEAR2022", "Pr(>|t|)"
    ],
    digits = 3,
    eps = 0.001
  )
)

knitr::kable(
  regression_table,
  digits = 4,
  row.names = FALSE,
  caption = "Estimated change in homicide mortality"
)
```

| Comparison       | Estimate | Lower_95 | Upper_95 | P_value |
|:-----------------|---------:|---------:|---------:|:--------|
| 2022 versus 2019 |   1.5714 |    1.192 |   1.9508 | \<0.001 |

Estimated change in homicide mortality {.table .caption-top}

After accounting for stable differences between states, the estimated
average change in homicide mortality was 1.57 deaths per 100,000
population.

The 95% confidence interval ranged from 1.19 to 1.95.

The p-value for the year coefficient was 7.06e-11.

Under conventional model assumptions, the confidence interval excludes
zero.

The coefficient represents an average within-state difference rather
than a comparison between different sets of states.

### 3.9 Interpretation of the regression estimate

Show R code

``` r

ggplot(
  regression_table,
  aes(x = Comparison, y = Estimate)
) +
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
    aes(ymin = Lower_95, ymax = Upper_95),
    width = 0.15,
    color = "steelblue"
  ) +
  coord_flip() +
  labs(
    title = "Estimated within-state change in homicide mortality",
    subtitle = "Linear regression estimate and 95% confidence interval",
    x = NULL,
    y = "Change in deaths per 100,000 population"
  )
```

![](homicide-mortality_files/figure-html/coefficient-plot-1.png)

Because the analysis includes the same jurisdictions in both years, the
state fixed-effects coefficient corresponds to the mean of the
individual within-state differences.

Show R code

``` r

mean(state_changes$Change)
```

    [1] 1.571429

Show R code

``` r

estimate
```

    YEAR2022
    1.571429 

Show R code

``` r

all.equal(
  mean(state_changes$Change),
  unname(estimate)
)
```

    [1] TRUE

This demonstrates how a regression model can summarize a paired
comparison while accounting for stable differences between observational
units.

### 3.10 Distribution of within-state changes

Show R code

``` r

ggplot(state_changes, aes(x = Change)) +
  geom_histogram(
    bins = 15,
    fill = "steelblue",
    color = "white"
  ) +
  geom_vline(
    xintercept = 0,
    linetype = "dashed"
  ) +
  labs(
    title = "Distribution of within-state mortality changes",
    x = "Change in deaths per 100,000 population",
    y = "Number of jurisdictions"
  )
```

![](homicide-mortality_files/figure-html/change-distribution-1.png)

Show R code

``` r

qqnorm(
  state_changes$Change,
  main = "Normal Q-Q plot of within-state changes"
)

qqline(
  state_changes$Change,
  col = "red"
)
```

![](homicide-mortality_files/figure-html/qq-plot-1.png)

The histogram and Q-Q plot allow the distribution of within-state
differences to be examined for asymmetry, extreme observations, and
departures from approximate normality.

These features are relevant when interpreting the conventional
confidence interval for the average change.

## 4. Discussion

This study investigated temporal and geographical changes in homicide
mortality across US states between 2019 and 2022.

The average state-level mortality rate changed from 6.36 to 7.93 deaths
per 100,000 population.

The state fixed-effects regression estimated an average within-state
change of 1.57 deaths per 100,000 population.

Mortality increased in 44 of the 49 included jurisdictions, illustrating
the distribution of changes across the country.

Previous research documented substantial changes in US homicide
mortality during this period ([Degli Esposti et al.
2025](#ref-DegliEsposti2025)). Other research has highlighted
considerable geographical variation in homicide mortality ([GBD US
Health Disparities Collaborators 2025](#ref-GBD2025)).

The present analysis complements these studies by examining changes at
the state level using a straightforward paired analytical approach.

The use of state fixed effects helps account for stable differences
between states. However, it does not establish why homicide mortality
changed over time.

### 4.1 Limitations

First, this is an ecological analysis based on aggregated state-level
data. Associations observed at the state level cannot necessarily be
extended to individuals.

Second, the analysis compares only two years. It does not characterize
the full temporal trajectory of homicide mortality.

Third, although state fixed effects account for stable differences
between states, time-varying factors such as economic conditions,
demographic changes, and policy changes were not included.

Fourth, missing or suppressed mortality rates may affect which
jurisdictions are represented in the analytical sample.

Fifth, each jurisdiction contributes equally to the analysis, regardless
of population size. Therefore, the estimated average change should not
be interpreted as a change in the national population-wide homicide
mortality rate.

Finally, the confidence interval relies on conventional regression
assumptions, including independence of errors across jurisdictions.
Geographical dependence and differences in the precision of reported
mortality rates were not explicitly modeled.

Because the analysis covers available jurisdictions rather than a random
sample of states, the confidence interval should be interpreted as
model-based uncertainty rather than uncertainty from sampling states
from the United States.

### 4.2 Future directions

Future analyses could incorporate additional years to examine mortality
trends more comprehensively.

Separate analyses of firearm-related and non-firearm-related homicide
could help characterize different patterns of mortality.

Additional information on socioeconomic conditions, demographic
characteristics, and firearm legislation could also support more
detailed epidemiological investigations.

More advanced statistical approaches could account for spatial
dependence and uncertainty in state-level mortality rates.

## 5. Conclusion

This analysis examined changes in age-adjusted homicide mortality across
US states between 2019 and 2022.

The estimated average within-state change was 1.57 deaths per 100,000
population, with a 95% confidence interval ranging from 1.19 to 1.95.

Combining descriptive statistics, geographical comparisons, data
visualization, and linear regression provides a reproducible approach to
investigating patterns in public health data.

The observed changes describe temporal and geographical associations and
should not be interpreted as the causal effects of specific policies or
events.

## Acknowledgment of AI assistance

OpenAI ChatGPT was used to assist with organizing the Quarto vignette,
drafting R code, identifying relevant literature, and structuring the
statistical interpretation.

## References

Degli Esposti, Michelle, Terry L. Schell, and Rosanna Smart. 2025. “The
Recent Rise in Homicide: An Analysis of Weekly Mortality Data, United
States, 2018–2022.” *Epidemiology* 36 (2): 174–82.
<https://doi.org/10.1097/EDE.0000000000001815>.

GBD US Health Disparities Collaborators. 2025. “Homicide Rates Across
County, Race, Ethnicity, Age, and Sex in the US: A Global Burden of
Disease Study.” *JAMA Network Open* 8 (2): e2462069.
<https://doi.org/10.1001/jamanetworkopen.2024.62069>.
