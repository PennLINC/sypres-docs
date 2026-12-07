---
layout: single
title: "Reproducibility Guide: Meta-analysis on Psilocybin for Depression"
output:
  md_document:
    variant: markdown_github
    preserve_yaml: true
---

This document provides a comprehensive walk-through of the meta-analysis
investigating the efficacy of psilocybin for treating depression
symptoms, using data extracted for the SYPRES project. The analysis
includes both continuous (depression symptom severity scores) and
dichotomous (response/remission rates) outcomes, along with extensive
subgroup and sensitivity analyses.

Our database for this analysis can be accessed through the R package
`metapsyData`. It can also be downloaded directly as a CSV file
[here](https://github.com/metapsy-project/data-depression-psiloctr/blob/master/data.csv).
Documentation on `metapsyData` is available
[here](https://data.metapsy.org).

The meta-analytic portion of this script primarily uses the R package
`metapsyTools`. Documentation on `metapsyTools` is available
[here](https://tools.metapsy.org).

This walk-through has some code chunks hidden for clarity. Full source
code for this analysis is available
[here](https://github.com/pennlinc/sypres-docs/blob/main/analysis/psilodep/psilodep-meta-analysis.Rmd).

## Overview

This meta-analysis synthesizes evidence from randomized controlled
trials examining the efficacy of psilocybin for treating depression. The
analysis employs meta-analytic methods to provide robust estimates of
treatment effects while accounting for study heterogeneity and potential
biases.

### Key Features of This Analysis

-   **Comprehensive outcome assessment**: Both continuous (depression
    symptom severity) and dichotomous (response/remission) outcomes
-   **Time course analysis**: Three-level hierarchical models to examine
    treatment effects over time
-   **Robustness testing**: Extensive sensitivity and subgroup analyses
-   **Publication bias assessment**: Multiple methods to evaluate
    potential bias
-   **Transparent reporting**: Complete code and methodology
    documentation

## Methods

### Key statistical specifications:

-   **Effect size**: Hedges’ g for continuous outcomes, log RR for
    dichotomous outcomes
-   **Heterogeneity estimator**: REML for random-effects models
-   **Confidence intervals**: Q-Profile method for heterogeneity,
    Knapp-Hartung adjustment for effect sizes
-   **Significance testing**: Knapp-Hartung adjustment for small sample
    sizes

### Quality Assessment

We conduct sensitivity analyses excluding studies with high risk of bias
evaluated using the Cochrane Risk of Bias tool. Publication bias is
evaluated using a funnel plot and Egger’s test.

### Load Required Packages

We begin by loading the necessary R packages for data manipulation,
meta-analysis, and visualization:

-   **Data manipulation**: `readr` and `tidyverse` for data loading and
    manipulation
-   **Meta-analysis**: `meta` and `metafor` for conducting meta-analytic
    calculations
-   **Effect sizes**: `esc` for effect size calculation utilities
-   **Specialized tools**: `metapsyTools` for specific meta-analysis
    functions and `dmetar` for additional meta-analysis tools

``` r
library(readr)
library(tidyverse)
library(meta)
library(metafor)
library(metapsyTools)
library(metapsyData)
library(gt)
library(dmetar)
library(bayesmeta)
```

### Data Loading and Quality Checks

The sypres database `depression-psiloctr` is downloaded using the
`metapsyData` package. Before proceeding with the analysis, we perform
quality checks to ensure data integrity and identify potential issues.

``` r
# Load data using metapsyData
d <- getData("depression-psiloctr")
data <- d$data


# Check data format with checkDataFormat
checkDataFormat(data)

# Check conflicts with checkConflicts
checkConflicts(data,
  vars.for.id = c(
    "study", "outcome_type",
    "instrument", "study_time_point",
    "time_weeks",
    "rating"
  )
)
```

### Data Preparation and Filtering

We prepare the data for analysis by applying several filters to create
our primary analysis dataset:

1.  **Primary outcomes**: Select only the primary instrument and
    timepoint for each study
2.  **Study design**: Exclude post-crossover data to avoid
    double-counting
3.  **Outcome type**: Include only endpoint data (mean/SD or imputed
    mean/SD)
4.  **Dosing**: Exclude medium-dose arm (10 mg psilocybin) from
    multi-arm study (Goodwin 2022)
5.  **Comparator**: For Mertens 2026, keep only the first-phase
    comparison of 25 mg psilocybin vs. nicotinamide (the 5 mg psilocybin
    comparator is used in the alternate dosing sensitivity analysis)
6.  **Study exclusions**: Remove specific studies (Krempien 2023,
    Carhart-Harris 2021) based on predefined criteria; Grob 2011 reports
    only post-crossover data, so it is removed by the crossover filter

The resulting `data_main` dataframe contains the filtered data ready for
our primary meta-analysis.

``` r
data_main <- data %>%
  filterPoolingData(
    primary_instrument == "1",
    primary_timepoint == "1",
    is.na(post_crossover) | !Detect(post_crossover, "1"),
    outcome_type == "msd" | outcome_type == "imsd",
    !(Detect(study, "Goodwin 2022") & (!is.na(multi_arm1)) & Detect(multi_arm1, "10 mg")),
    !(Detect(study, "Goodwin 2022") & (!is.na(multi_arm2)) & Detect(multi_arm2, "10 mg")),
    # Mertens 2026: 25 mg vs nicotinamide, first phase
    !(study == "Mertens 2026" & !(multi_arm1 == "Psilocybin 25 mg then 25 or 5 mg" & condition_arm2 == "nicotinamide")),
    !Detect(study, "Krempien 2023"),
    !Detect(study, "Carhart-Harris 2021")
  )
```

## Results

### Primary Meta-Analysis

We conduct the main meta-analysis using the `runMetaAnalysis` function
from `metapsyTools`. This analysis pools all studies in our filtered
dataset to estimate the overall effect of psilocybin on depression
severity.

**Key specifications:**

-   **Effect size**: Hedges’ g (standardized mean difference)

-   **Model**: Random-effects meta-analysis using REML estimator

-   **Adjustments**: Knapp-Hartung adjustment for significance tests

-   **Additional analyses**: Outlier detection and removal

The results include the pooled effect size, confidence intervals,
heterogeneity statistics, and the meta-analysis model object.

``` r
main_results <- runMetaAnalysis(data_main,

  # Specify models to run
  which.run = c("overall", "outliers"),
  which.influence = "overall",
  which.outliers = "overall",

  # Specify statistical parameters
  es.measure = "g", # Hedges' g
  method.tau = "REML",
  method.tau.ci = "Q-Profile",
  hakn = TRUE, # Knapp-Hartung adjustment

  # Specify variables
  study.var = "study",
  arm.var.1 = "condition_arm1",
  arm.var.2 = "condition_arm2",
  measure.var = "instrument",
  w1.var = "n_arm1",
  w2.var = "n_arm2",
  time.var = "time_weeks",
  round.digits = 2
)

summary(main_results$model.overall)
```

    ##                      g             95%-CI %W(random)
    ## Back 2024      -1.4215 [-2.2271; -0.6160]        4.0
    ## Davis 2021     -2.4807 [-3.5637; -1.3976]        2.3
    ## Goodwin 2022   -0.7536 [-1.0765; -0.4308]       15.8
    ## Griffiths 2016 -1.2731 [-1.8827; -0.6635]        6.4
    ## Lewis 2025     -1.7297 [-2.7230; -0.7365]        2.7
    ## Luquiens 2025  -0.3347 [-1.0987;  0.4294]        4.4
    ## Mertens 2026   -0.7083 [-1.1253; -0.2913]       11.4
    ## Novick 2026    -1.4093 [-2.4013; -0.4174]        2.7
    ## Raison 2023    -0.8700 [-1.2941; -0.4459]       11.2
    ## Rieser 2025    -0.3806 [-1.0314;  0.2701]        5.8
    ## Rosenblat 2024 -0.1417 [-0.8599;  0.5765]        4.9
    ## Ross 2016      -0.7940 [-1.5967;  0.0086]        4.0
    ## Ross 2025      -0.8275 [-1.5562; -0.0988]        4.7
    ## Rucker 2026    -1.0131 [-1.5560; -0.4701]        7.7
    ## von Rotz 2023  -0.9384 [-1.5120; -0.3648]        7.1
    ## Yngwe 2026     -0.9936 [-1.7081; -0.2792]        4.9
    ## 
    ## Number of studies: k = 16
    ## 
    ##                                 g             95%-CI     t  p-value
    ## Random effects model (HK) -0.8862 [-1.1133; -0.6590] -8.31 < 0.0001
    ## Prediction interval               [-1.2437; -0.5286]               
    ## 
    ## Quantifying heterogeneity (with 95%-CIs):
    ##  tau^2 = 0.0206 [0.0000; 0.5720]; tau = 0.1435 [0.0000; 0.7563]
    ##  I^2 = 41.3% [0.0%; 67.5%]; H = 1.31 [1.00; 1.75]
    ## 
    ## Test of heterogeneity:
    ##      Q d.f. p-value
    ##  25.56   15  0.0429
    ## 
    ## Details of meta-analysis methods:
    ## - Inverse variance method
    ## - Restricted maximum-likelihood estimator for tau^2
    ## - Q-Profile method for confidence interval of tau^2 and tau
    ## - Calculation of I^2 based on Q
    ## - Hartung-Knapp adjustment for random effects model (df = 15)
    ## - Prediction interval based on t-distribution (df = 15)

``` r
# Create simple forest plot of results

meta::forest(
  main_results$model.overall,
  sortvar = main_results$model.overall$data$year,
  layout = "JAMA"
)
```

![](/analysis/psilodep/knitfigs/primary-meta-analysis-1.png)

The primary meta-analysis on continuous outcomes in the 16 studies
included in the main model showed a statistically significant reduction
in depression scores with psilocybin treatment as compared to control
conditions, with small to moderate between-study heterogeneity.

### Publication Bias Assessment

We assess potential publication bias using both visual (funnel plot) and
statistical (Egger’s test) methods.

``` r
# Run Egger's test

eggers.test(main_results$model.overall)
```

    ## Eggers' test of the intercept 
    ## ============================= 
    ## 
    ##  intercept       95% CI      t         p
    ##     -1.593 -3.38 - 0.19 -1.749 0.1022246
    ## 
    ## Eggers' test does not indicate the presence of funnel plot asymmetry.

``` r
png(filename = file.path(basedir, "analysis/psilodep/paperfigs/SI_Fig_01.png"), res = 315, width = 2500, height = 1500)
funnel(main_results$model.overall,
  studlab = TRUE, # can also use vector with study labels
  cex.studlab = 0.7, # adjust size of study labels
  cex = 0.7, # axis tick labels and point size
  cex.axis = 0.7, # axis number label size
  cex.lab = 0.7, # axis title (xlab, ylab) size
  cex.main = 0.95, # main title size
  xlim = c(-3, 0.2),
  col = "steelblue",
  pch = 19, # bold solid circle
  bg = "white",
  xlab = "Standardized Mean Difference (SMD)",
  ylab = "Standard Error (SE)",
  main = "Funnel Plot of Main Model Continuous Outcomes",
  las = 1
)
dev.off()
```

![](/analysis/psilodep/paperfigs/SI_Fig_01.png) Visual inspection of the
funnel plot reveals limited asymmetry, and the Egger’s test did not find
small study effects, implying minimal evidence of publication bias.

### Three-level correlated and hierarchical effects (CHE) meta-analysis

We conduct a three-level correlated and hierarchical effects (CHE)
meta-analysis to examine how the effect of psilocybin changes over time.
This approach accounts for the hierarchical structure of the data
(multiple timepoints within studies) and potential correlations between
timepoints. The model uses the same arms and studies as the primary
model, but includes every timepoint measured on the primary instrument
after dosing (`dose_days > 0`), excluding pre-dose and post-crossover
timepoints.

``` r
# Select data for the CHE meta-analysis

data_time <- data %>%
  filter(
    is.na(multi_arm1) | !str_detect(multi_arm1, "10 mg"),
    is.na(multi_arm2) | !str_detect(multi_arm2, "10 mg"),
    !str_detect(study, "Krempien 2023"),
    !str_detect(study, "Carhart-Harris 2021"),
    !(study == "Mertens 2026" & !(multi_arm1 %in% "Psilocybin 25 mg then 25 or 5 mg" & condition_arm2 == "nicotinamide"))
  ) %>%
  filterPoolingData(
    primary_instrument == "1",
    dose_days > 0,
    post_crossover == 0 | is.na(post_crossover),
    outcome_type == "msd" | outcome_type == "imsd"
  )

# Run meta-analysis

time_results <- runMetaAnalysis(data_time,
  which.run = "threelevel.che",
  # Specify statistical parameters
  es.measure = "g", # Hedges' g
  method.tau = "REML",
  method.tau.ci = "Q-Profile", # N/A for three-level models
  # i2.ci.boot = TRUE, # Need to use bootstrapping to get het. CI on three-level
  hakn = TRUE, # Knapp-Hartung adjustment

  # Specify variables
  study.var = "study",
  arm.var.1 = "condition_arm1",
  arm.var.2 = "condition_arm2",
  measure.var = "instrument",
  w1.var = "n_arm1",
  w2.var = "n_arm2",
  time.var = "time_days",
  round.digits = 2
)

time_results$model.threelevel.che
```

    ## 
    ## Multivariate Meta-Analysis Model (k = 49; method: REML)
    ## 
    ## Variance Components:
    ## 
    ##             estim    sqrt  nlvls  fixed       factor 
    ## sigma^2.1  0.0605  0.2460     16     no        study 
    ## sigma^2.2  0.0400  0.2000     49     no  study/es.id 
    ## 
    ## Test for Heterogeneity:
    ## Q(df = 48) = 112.0398, p-val < .0001
    ## 
    ## Model Results:
    ## 
    ## estimate      se     tval  df    pval    ci.lb    ci.ub      
    ##  -0.8642  0.1000  -8.6453  48  <.0001  -1.0651  -0.6632  *** 
    ## 
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

The three-level CHE model reveals an overall significant decrease in
depression scores under psilocybin compared to control conditions.

The CHE model assumes that there is a known correlation “rho” between
effect sizes in the same study; and that “rho” has the same value within
and across all studies in our meta-analysis (the “constant sampling
correlation” assumption, J. E. Pustejovsky and Tipton 2021). While these
authors have reported that “meta-regression coefficient estimates were
largely insensitive to assuming different values of rho between 0.0 and
0.8”, our default choice of rho = 0.6 in metapsyTools is nonetheless, a
guess. It is therefore generally recommended to run sensitivity analyses
for varying values of rho:

``` r
# sweep rho in the CHE model for r = seq(0, 1, 0.1)
rho_seq <- seq(0, 1, 0.1)
i <- 1
g_sweep <- numeric(length(rho_seq))
g_ci_lwr <- numeric(length(rho_seq)) # Initialize the vector
g_ci_upr <- numeric(length(rho_seq)) # Initialize the vector

for (rho in rho_seq) {
  time_results_sweep <- runMetaAnalysis(data_time,
    which.run = "threelevel.che",
    # Specify statistical parameters
    es.measure = "g", # Hedges' g
    method.tau = "REML",
    method.tau.ci = "Q-Profile", # N/A for three-level models
    hakn = TRUE, # Knapp-Hartung adjustment
    rho.within.study = rho,
    # Specify variables
    study.var = "study",
    arm.var.1 = "condition_arm1",
    arm.var.2 = "condition_arm2",
    measure.var = "instrument",
    w1.var = "n_arm1",
    w2.var = "n_arm2",
    time.var = "time_days",
    round.digits = 2
  )

  g_sweep[i] <- time_results_sweep$summary$g[2]
  g_ci <- as.numeric(
    strsplit(gsub("\\[|\\]", "", time_results_sweep$summary$g.ci[2]), ";")[[1]]
  )
  g_ci_lwr[i] <- g_ci[1]
  g_ci_upr[i] <- g_ci[2]
  i <- i + 1
}
```

``` r
png(filename = file.path(basedir, "analysis/psilodep/paperfigs/SI_Fig_02.png"), res = 315, width = 2500, height = 1500)
# plot the results (base R with shaded CI ribbon)
y_vals <- c(g_ci_lwr, g_ci_upr, g_sweep)
y_finite <- y_vals[is.finite(y_vals)]
y_range <- suppressWarnings(range(y_finite))
if (!all(is.finite(y_range))) y_range <- c(-1, 1)

{
  plot(rho_seq, g_sweep,
    type = "n",
    xlab = "rho", ylab = "Hedges' g",
    xlim = range(rho_seq, na.rm = TRUE),
    ylim = y_range
  )

  mask_ci <- is.finite(g_ci_lwr) & is.finite(g_ci_upr) & is.finite(rho_seq)
  if (sum(mask_ci) >= 2) {
    polygon(c(rho_seq[mask_ci], rev(rho_seq[mask_ci])),
      c(g_ci_lwr[mask_ci], rev(g_ci_upr[mask_ci])),
      col = grDevices::adjustcolor("red", alpha.f = 0.2),
      border = NA
    )
  }

  lines(rho_seq, g_sweep, col = "blue", lwd = 2)
  lines(rho_seq, g_ci_lwr, col = "red", lty = 2)
  lines(rho_seq, g_ci_upr, col = "red", lty = 2)
}
dev.off()
```

![](/analysis/psilodep/paperfigs/SI_Fig_02.png)

#### Meta-Regression

We perform meta-regression to examine the relationship between time
since final dose and treatment effect.

``` r
reg <- metaRegression(time_results$model.threelevel.che, ~dose_days)
reg
```

    ## 
    ## Multivariate Meta-Analysis Model (k = 49; method: REML)
    ## 
    ## Variance Components:
    ## 
    ##             estim    sqrt  nlvls  fixed       factor 
    ## sigma^2.1  0.0675  0.2599     16     no        study 
    ## sigma^2.2  0.0346  0.1861     49     no  study/es.id 
    ## 
    ## Test for Residual Heterogeneity:
    ## QE(df = 47) = 103.1813, p-val < .0001
    ## 
    ## Test of Moderators (coefficient 2):
    ## F(df1 = 1, df2 = 47) = 5.0695, p-val = 0.0291
    ## 
    ## Model Results:
    ## 
    ##            estimate      se     tval  df    pval    ci.lb    ci.ub      
    ## intrcpt     -0.9280  0.1052  -8.8179  47  <.0001  -1.1397  -0.7163  *** 
    ## dose_days    0.0017  0.0008   2.2516  47  0.0291   0.0002   0.0033    * 
    ## 
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

``` r
png(filename = file.path(basedir, "analysis/psilodep/paperfigs/SI_Fig_03.png"), res = 315, width = 3000, height = 2200)
regplot(reg, mod = "dose_days", xlab = "Time since final dose (days)", ylab = "Hedges' g")
dev.off()
```

![](/analysis/psilodep/paperfigs/SI_Fig_03.png)

Adding time since final dose as a continuous predictor to our model
reveals a large and significant effect size favoring psilocybin
immediately following dosing. The effect attenuated over time by
approximately 0.17 Hedges’ g per 100 days after the final dose, although
data beyond 100 days are sparse (two timepoints at ~6 months and one at
12 months).

Because so few timepoints lie beyond 100 days, we check how much the
slope depends on the single 12-month timepoint (Yngwe 2026) by refitting
the three-level model and meta-regression without it.

``` r
data_time_no12m <- data_time %>%
  filter(!(study == "Yngwe 2026" & dose_days > 300))
cat("Effect sizes removed:", nrow(data_time) - nrow(data_time_no12m), "\n")
```

    ## Effect sizes removed: 1

``` r
time_results_no12m <- time_results
data(time_results_no12m) <- data_time_no12m
time_results_no12m <- rerun(time_results_no12m)

reg_no12m <- metaRegression(time_results_no12m$model.threelevel.che, ~dose_days)
reg_no12m
```

    ## 
    ## Multivariate Meta-Analysis Model (k = 48; method: REML)
    ## 
    ## Variance Components:
    ## 
    ##             estim    sqrt  nlvls  fixed       factor 
    ## sigma^2.1  0.0673  0.2595     16     no        study 
    ## sigma^2.2  0.0362  0.1902     48     no  study/es.id 
    ## 
    ## Test for Residual Heterogeneity:
    ## QE(df = 46) = 103.0704, p-val < .0001
    ## 
    ## Test of Moderators (coefficient 2):
    ## F(df1 = 1, df2 = 46) = 2.0754, p-val = 0.1565
    ## 
    ## Model Results:
    ## 
    ##            estimate      se     tval  df    pval    ci.lb    ci.ub      
    ## intrcpt     -0.9287  0.1084  -8.5664  46  <.0001  -1.1470  -0.7105  *** 
    ## dose_days    0.0018  0.0012   1.4406  46  0.1565  -0.0007   0.0043      
    ## 
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

Without the 12-month timepoint, the slope is nearly unchanged (0.0018
Hedges’ g per day) but no longer significant (95% CI -0.0007 to 0.0043;
p = 0.16). The 12-month timepoint therefore adds precision rather than
shifting the estimate, and the evidence for attenuation rests largely on
it.

### Subgroup and Sensitivity Analyses

We conduct comprehensive subgroup and sensitivity analyses to examine
the robustness of our findings and explore potential moderators of
treatment effects.

These analyses include:

**Subgroup Analyses:**

-   MDD as primary diagnosis

-   Study design (parallel vs. crossover)

-   Exclusion of open-label studies

-   Exclusion of high risk-of-bias studies

**Sensitivity Analyses:**

-   Alternate dosing: in Goodwin 2022, replace the high-dose
    intervention (25 mg) with the medium-dose intervention (10 mg); in
    Mertens 2026, replace the nicotinamide comparator with the 5 mg
    psilocybin comparator

-   Expanded inclusion criteria

-   Clinician-rated vs. self-report outcomes

-   Exclusion of outlier studies

-   Fixed-effects model

``` r
# Build a dataframe for each subgroup and sensitivity analysis

data_dep <- data_main %>%
  filterPoolingData(
    diagnosis == "mdd" | diagnosis == "trd"
  )

data_excol <- data_main %>%
  filterPoolingData(
    !Detect(blinding, "open-label"),
  )

data_rob <- data_main %>%
  filterPoolingData(
    !Detect(rob, "High"),
  )

data_parallel <- data_main %>%
  filterPoolingData(
    design == "parallel"
  )

data_crossover <- data_main %>%
  filterPoolingData(
    design == "crossover"
  )

data_expanded <- data %>%
  filterPoolingData(
    primary_instrument == "1",
    primary_timepoint == "1",
    outcome_type == "msd" | outcome_type == "imsd",
    !(Detect(study, "Goodwin 2022") & (!is.na(multi_arm1)) & Detect(multi_arm1, "10 mg")),
    !(Detect(study, "Goodwin 2022") & (!is.na(multi_arm2)) & Detect(multi_arm2, "10 mg")),
    !(Detect(study, "Krempien 2023") & (!is.na(multi_arm1)) & Detect(multi_arm1, "12 mg")),
    !(Detect(study, "Krempien 2023") & (!is.na(multi_arm2)) & Detect(multi_arm2, "12 mg")),
    # Mertens 2026: 25 mg vs nicotinamide, first phase
    !(study == "Mertens 2026" & !(multi_arm1 == "Psilocybin 25 mg then 25 or 5 mg" & condition_arm2 == "nicotinamide")),
  )

data_outliers <- data_main %>%
  filterPoolingData(
    !Detect(study, "Davis 2021")
  )

data_fixed <- data_main

data_g10_m5 <- data %>%
  filterPoolingData(
    primary_instrument == "1",
    primary_timepoint == "1",
    is.na(post_crossover) | !Detect(post_crossover, "1"),
    outcome_type == "msd" | outcome_type == "imsd",
    !(Detect(study, "Goodwin 2022") & (!is.na(multi_arm1)) & Detect(multi_arm1, "25 mg")),
    !(Detect(study, "Goodwin 2022") & (!is.na(multi_arm2)) & Detect(multi_arm2, "25 mg")),
    # Mertens 2026: 25 mg vs 5 mg
    !(study == "Mertens 2026" & !(multi_arm1 == "Psilocybin 25 mg then 25 or 5 mg" & condition_arm2 == "psil")),
    !Detect(study, "Krempien 2023"),
    !Detect(study, "Carhart-Harris 2021")
  )

data_clinician <- data %>%
  filterPoolingData(
    primary_timepoint == "1",
    is.na(post_crossover) | !Detect(post_crossover, "1"),
    !(Detect(study, "Goodwin 2022") & (!is.na(multi_arm1)) & Detect(multi_arm1, "10 mg")),
    !(Detect(study, "Goodwin 2022") & (!is.na(multi_arm2)) & Detect(multi_arm2, "10 mg")),
    # Mertens 2026: 25 mg vs nicotinamide, first phase
    !(study == "Mertens 2026" & !(multi_arm1 == "Psilocybin 25 mg then 25 or 5 mg" & condition_arm2 == "nicotinamide")),
    !Detect(study, "Krempien 2023"),
    !Detect(study, "Carhart-Harris 2021"),
    rating == "clinician",
    Detect(instrument_symptom, "depression"),
    outcome_type != "response",
    outcome_type != "remission",
    outcome_type != "change"
  ) %>%
  filterPriorityRule(instrument = c("madrs", "grid-ham-d", "ham-d-17"))

data_selfreport <- data %>%
  filterPoolingData(
    primary_timepoint == "1",
    is.na(post_crossover) | !Detect(post_crossover, "1"),
    !(Detect(study, "Goodwin 2022") & (!is.na(multi_arm1)) & Detect(multi_arm1, "10 mg")),
    !(Detect(study, "Goodwin 2022") & (!is.na(multi_arm2)) & Detect(multi_arm2, "10 mg")),
    !(study == "Mertens 2026" & !(multi_arm1 == "Psilocybin 25 mg then 25 or 5 mg" & condition_arm2 == "nicotinamide")),
    !Detect(study, "Krempien 2023"),
    !Detect(study, "Carhart-Harris 2021"),
    rating == "self-report",
    Detect(instrument_symptom, "depression"),
    outcome_type != "response",
    outcome_type != "remission",
    outcome_type != "change"
  ) %>%
  filterPriorityRule(instrument = c("bdi-ii", "bdi-1a", "bdi", "qids-sr", "madrs-sr", "hads-d", "smdds", "hads"))
```

Now we can use `metapsyTools` for quickly looking at subgroup and
sensitivity results.

``` r
# Run the main "overall" model for comparison

main <- runMetaAnalysis(data_main,

  # Specify statistical parameters
  which.run = "overall", # inverse variance random effects
  es.measure = "g", # Hedges' g
  method.tau = "REML",
  method.tau.ci = "Q-Profile",
  hakn = TRUE, # Knapp-Hartung adjustment

  # Specify variables
  study.var = "study",
  arm.var.1 = "condition_arm1",
  arm.var.2 = "condition_arm2",
  measure.var = "instrument",
  w1.var = "n_arm1",
  w2.var = "n_arm2",
  time.var = "time_weeks",
  round.digits = 2
)

# Use metapsyTools' replacement and rerun functions for quickly changing parameters

dep <- main # copy the main model
data(dep) <- data_dep # replace the dataframe in the new model
dep <- rerun(dep) # re-run the model
dep
```

    ## Model results ------------------------------------------------ 
    ## Model       k     g g.ci           p         i2 i2.ci      prediction.ci    nnt
    ## .85 [-1.13; -0.57] <0.001  46.8 [0; 75.33] [-1.06; -0.65]  3.29

``` r
excol <- main
data(excol) <- data_excol
excol <- rerun(excol)
excol
```

    ## Model results ------------------------------------------------ 
    ## Model       k     g g.ci           p         i2 i2.ci      prediction.ci    nnt
    ## .85 [-1.01; -0.69] <0.001     0 [0; 56.59] [-1.02; -0.68]   3.3

``` r
rob <- main
data(rob) <- data_rob
rob <- rerun(rob)
rob
```

    ## Model results ------------------------------------------------ 
    ## Model       k     g g.ci           p         i2 i2.ci      prediction.ci    nnt
    ## 0.9 [-1.12; -0.68] <0.001  33.0 [0; 65.37] [-1.08; -0.72]  3.09

``` r
parallel <- main
data(parallel) <- data_parallel
parallel <- rerun(parallel)
parallel
```

    ## Model results ------------------------------------------------ 
    ## Model       k     g g.ci          p         i2 i2.ci     prediction.ci    nnt
    ## .87 [-1.1; -0.64] <0.001  16.7 [0; 57.9] [-1.08; -0.66]  3.21

``` r
crossover <- main
data(crossover) <- data_crossover
crossover <- rerun(crossover)
crossover
```

    ## Model results ------------------------------------------------ 
    ## Model       k     g g.ci           p        i2 i2.ci          prediction.ci   nnt
    ## .96 [-1.71; -0.21] 0.022  66.1 [18.92; 85.83] [-2.5; 0.58]   2.88

``` r
expanded <- main
data(expanded) <- data_expanded
expanded <- rerun(expanded)
expanded
```

    ## Model results ------------------------------------------------ 
    ## Model       k     g g.ci          p         i2 i2.ci        prediction.ci    nnt
    ## .88 [-1.1; -0.65] <0.001  45.3 [6.3; 68.07] [-1.36; -0.39]  3.19

``` r
outliers <- main
data(outliers) <- data_outliers
outliers <- rerun(outliers)
outliers
```

    ## Model results ------------------------------------------------ 
    ## Model       k     g g.ci           p         i2 i2.ci      prediction.ci   nnt
    ## .84 [-1.02; -0.66] <0.001  17.1 [0; 54.37] [-1; -0.67]    3.35

``` r
fixed <- main
method.tau(fixed) <- "FE" # for this sensitivity analysis, we keep data the same but change parameters
hakn(fixed) <- FALSE
fixed <- rerun(fixed)
fixed
```

    ## Model results ------------------------------------------------ 
    ## Model       k     g g.ci           p         i2 i2.ci      prediction.ci    nnt
    ## .87 [-1.02; -0.72] <0.001  41.3 [0; 67.53] [-1.24; -0.53]  3.22

``` r
g10_m5 <- main
data(g10_m5) <- data_g10_m5
g10_m5 <- rerun(g10_m5)
g10_m5
```

    ## Model results ------------------------------------------------ 
    ## Model       k     g g.ci           p         i2 i2.ci          prediction.ci   nnt
    ## .86 [-1.15; -0.56] <0.001  63.1 [36.82; 78.46] [-1.74; 0.02]  3.26

``` r
clinician <- main
data(clinician) <- data_clinician
clinician <- rerun(clinician)
clinician
```

    ## Model results ------------------------------------------------ 
    ## Model       k     g g.ci           p         i2 i2.ci   prediction.ci    nnt
    ## .94 [-1.22; -0.66] <0.001  45.6 [0; 73] [-1.37; -0.51]  2.95

``` r
selfreport <- main
data(selfreport) <- data_selfreport
selfreport <- rerun(selfreport)
selfreport
```

    ## Model results ------------------------------------------------ 
    ## Model       k     g g.ci          p         i2 i2.ci          prediction.ci   nnt
    ## .89 [-1.28; -0.5] <0.001  61.1 [28.68; 78.74] [-1.78; 0]     3.13

We summarize these subgroup and sensitivity analyses in **Figure 3**
below. ![](/analysis/psilodep/paperfigs/Fig_03.png) Our series of
subgroup and sensitivity analyses produced results largely in line with
our main model results. Hedges’ g values did not differ greatly from the
main model, and 11/11 of the subgroup and sensitivity analyses produced
significant results. Between-study heterogeneity (tau²) drops to near
zero when excluding open-label studies, excluding crossover studies,
excluding high risk-of-bias studies, or restricting to studies with a
primary diagnosis of MDD/TRD. Heterogeneity increases when analyzing
crossover studies on their own, looking exclusively at self-report
outcomes, and using the alternate dosing comparisons.

#### Bayesian implementation

As a final sensitivity analysis, we implement our main model using a
bayesian framework. We do this using the `bayesmeta` package using
“weakly informative prior distributions”.

Parameters:

-   A normal prior distribution with a 95% probability that the pooled
    estimate falls between -2 and 2.
-   A half-normal prior distribution for tau, with an s.d. of 0.5

``` r
bayes <- bayesmeta(
  data_main$.g,
  data_main$.g_se,
  mu.prior = c("mean" = 0, "sd" = 1), # asserts a 95% prior b/n -2 and 2
  tau.prior = function(t) dhalfnormal(t, scale = 0.5)
)
bayes
```

    ##  'bayesmeta' object.
    ## 
    ## 16 estimates:
    ## 01, 02, 03, 04, 05, 06, 07, 08, 09, 10, ...
    ## 
    ## tau prior (proper):
    ## function (t) 
    ## dhalfnormal(t, scale = 0.5)
    ## <bytecode: 0xa3f752388>
    ## 
    ## mu prior (proper):
    ## normal(mean=0, sd=1)
    ## 
    ## ML and MAP estimates:
    ##                     tau         mu
    ## ML joint     0.00000000 -0.8685525
    ## ML marginal  0.13101266 -0.8861916
    ## MAP joint    0.00000000 -0.8636373
    ## MAP marginal 0.08760948 -0.8789006
    ## 
    ## marginal posterior summary:
    ##                  tau         mu
    ## mode      0.08760948 -0.8789006
    ## median    0.17984446 -0.8845412
    ## mean      0.20090924 -0.8881236
    ## sd        0.13965150  0.1023655
    ## 95% lower 0.00000000 -1.0947784
    ## 95% upper 0.45958334 -0.6889813
    ## 
    ## (quoted intervals are shortest credible intervals.)

Above we can see the characteristics of the marginal posterior
distributions of tau and mu (the pooled estimate). The model finds that
the 95% interval of the true effect lies between -1.09 and -0.69.

We can visualize each posterior probability distribution (solid line),
along with the priors (dashed) below:
![](/analysis/psilodep/paperfigs/SI_Fig_07.png)

### Dichotomous Outcomes Analysis

In addition to continuous depression severity scores, we also analyze
dichotomous outcomes including response and remission rates. These
analyses provide complementary information about the clinical
significance of psilocybin treatment.

#### Response Rate Analysis

We first analyze response rates, defined as the proportion of
participants achieving a clinically meaningful reduction in depression
symptoms.

``` r
# Get response data

data_response <- data %>%
  filterPoolingData(
    primary_instrument == "1",
    primary_timepoint == "1",
    outcome_type == "response",
    !(Detect(study, "Goodwin 2022") & (!is.na(multi_arm1)) & Detect(multi_arm1, "10 mg")),
    !(Detect(study, "Goodwin 2022") & (!is.na(multi_arm2)) & Detect(multi_arm2, "10 mg")),
    !(study == "Mertens 2026" & !(multi_arm1 == "Psilocybin 25 mg then 25 or 5 mg" & condition_arm2 == "nicotinamide")),
    !Detect(study, "Krempien 2023"),
    !Detect(study, "Carhart-Harris 2021")
  )
data_response <- data_response[order(data_response$year), ]

# Run meta-analysis

response_results <- runMetaAnalysis(data_response,
  which.run = "overall",
  es.measure = "RR", # risk ratio
  es.type = "raw",
  method.tau = "PM",
  method.tau.ci = "Q-Profile",
  hakn = TRUE, # Knapp-Hartung adjustement

  # Specify variables
  study.var = "study",
  arm.var.1 = "condition_arm1",
  arm.var.2 = "condition_arm2",
  measure.var = "instrument",
  w1.var = "n_arm1",
  w2.var = "n_arm2",
  time.var = "time_weeks",
  round.digits = 2
)

# Create simple forest plot of response results

meta::forest(
  response_results$model.overall,
  sortvar = response_results$model.overall$data$year,
  xlab = "Log RR (95% CI)",
  leftlabs = c("Study", "Log RR"),
  layout = "JAMA"
)
```

![](/analysis/psilodep/knitfigs/response%20model-1.png)

Our meta-analysis shows statistically significant greater treatment
response with psilocybin compared to control conditions.

#### Remission Rate Analysis

We also analyze remission rates, defined as the proportion of
participants achieving full remission of depressive symptoms.

``` r
# Get remission data

data_remission <- data %>%
  filterPoolingData(
    primary_instrument == "1",
    primary_timepoint == "1",
    outcome_type == "remission",
    !(Detect(study, "Goodwin 2022") & (!is.na(multi_arm1)) & Detect(multi_arm1, "10 mg")),
    !(Detect(study, "Goodwin 2022") & (!is.na(multi_arm2)) & Detect(multi_arm2, "10 mg")),
    !(study == "Mertens 2026" & !(multi_arm1 == "Psilocybin 25 mg then 25 or 5 mg" & condition_arm2 == "nicotinamide")),
    !Detect(study, "Krempien 2023"),
    !Detect(study, "Carhart-Harris 2021")
  )
data_remission <- data_remission[order(data_remission$year), ]

# Run meta-analysis

remission_results <- runMetaAnalysis(data_remission,
  which.run = "overall",
  es.measure = "RR", # risk ratio
  es.type = "raw",
  method.tau = "PM",
  method.tau.ci = "Q-Profile",
  hakn = TRUE, # Knapp-Hartung adjustement

  # Specify variables
  study.var = "study",
  arm.var.1 = "condition_arm1",
  arm.var.2 = "condition_arm2",
  measure.var = "instrument",
  w1.var = "n_arm1",
  w2.var = "n_arm2",
  time.var = "time_weeks",
  round.digits = 2
)

# Create simple forest plot of remission results

meta::forest(
  remission_results$model.overall,
  sortvar = remission_results$model.overall$data$year,
  xlab = "Log RR (95% CI)",
  leftlabs = c("Study", "Log RR"),
  layout = "JAMA"
)
```

![](/analysis/psilodep/knitfigs/remission%20model-1.png)

Our meta-analysis shows statistically significant higher remission rates
with psilocybin compared to control conditions.

As a sensitivity analysis, we also run a fixed-effects meta-analysis on
the response and remission results.

``` r
# Fixed response
method.tau(response_results) <- "FE"
hakn(response_results) <- FALSE
rerun(response_results)
```

    ## Model results ------------------------------------------------ 
    ## Model       k    rr rr.ci        p         i2 i2.ci     prediction.ci   nnt
    ## .89 [2.18; 3.83] <0.001     0 [0; 64.8] [1.95; 3.77]   3.22

``` r
# Fixed remission
method.tau(remission_results) <- "FE"
hakn(remission_results) <- FALSE
rerun(remission_results)
```

    ## Model results ------------------------------------------------ 
    ## Model       k    rr rr.ci       p         i2 i2.ci      prediction.ci   nnt
    ## .58 [3.1; 6.77] <0.001     0 [0; 62.37] [2.82; 6.94]   3.31

Our fixed effects models yielded results that were in line with the main
model, showing statistically significant higher response and remission
rates with psilocybin compared to control conditions.

### Summary and Conclusions

This comprehensive meta-analysis provides promising evidence regarding
the efficacy of psilocybin for treating depression, but should be
interpreted with caution.

The analysis includes:

1.  **Primary analysis** of continuous depression severity outcomes
    using standardized mean differences
2.  **Time course analysis** examining how treatment effects evolve over
    time
3.  **Publication bias assessment** using multiple methods
4.  **Extensive subgroup and sensitivity analyses** to examine
    robustness and moderators
5.  **Dichotomous outcomes analysis** of response and remission rates

The results demonstrate consistent evidence for the efficacy of
psilocybin in reducing depression severity, with effects persisting over
the weeks following dosing (with some attenuation at longer follow-up)
and showing robustness across various sensitivity analyses. However,
given the small number of studies eligible to include in our
meta-analysis and limitations such as the potential for functional
unblinding and expectancy effects, results should be interpreted with
caution.

### Correspondence Figure 1a: published vs. updated estimates

For the Nature Mental Health correspondence on this update, Figure 1a
compares the pooled estimates reported in the published review (database
version 25.1.2) with those from this update. Published values are
entered by hand from the published results; updated values are read from
the models fitted above.

``` r
# Published estimates (database v25.1.2; Singleton et al. 2026, Nature Mental Health)
published <- tribble(
  ~analysis,           ~hedges_g, ~lower_ci, ~upper_ci, ~N_studies,
  "Primary model",         -0.90,     -1.26,     -0.55,         12,
  "Three-level model",     -0.82,     -1.08,     -0.57,         12,
  "Expanded criteria",     -0.88,     -1.21,     -0.56,         15,
  "Outliers removed",      -0.81,     -1.07,     -0.55,         11,
  "Fixed effect",          -0.84,     -1.02,     -0.67,         12,
  "Bayesian",              -0.88,     -1.17,     -0.60,         12,
  "Self-report",           -1.00,     -1.68,     -0.31,          9,
  "Clinician-rated",       -1.02,     -1.60,     -0.44,          7,
  "MDD subgroup",          -0.93,     -1.87,      0.01,          5
) %>%
  mutate(version = "Published (v25.1.2)")

# Updated estimates from this analysis
# time_results$summary also holds a plain "Overall" row; use the CHE row only
che_summary <- time_results$summary["Three-Level Model (CHE)", ]
che_ci <- parse_ci(che_summary$g.ci)

updated <- full_subgroup_summary %>%
  mutate(subgroup = as.character(subgroup)) %>%
  filter(subgroup %in% c(
    "Primary model", "Expanded inclusion criteria", "Excluding outliers",
    "Fixed Effects model", "Self-report outcomes", "Clinician-rated outcomes",
    "Diagnosis of MDD"
  )) %>%
  transmute(
    analysis = recode(subgroup,
      "Expanded inclusion criteria" = "Expanded criteria",
      "Excluding outliers" = "Outliers removed",
      "Fixed Effects model" = "Fixed effect",
      "Self-report outcomes" = "Self-report",
      "Clinician-rated outcomes" = "Clinician-rated",
      "Diagnosis of MDD" = "MDD subgroup"
    ),
    hedges_g, lower_ci, upper_ci, N_studies
  ) %>%
  bind_rows(
    tibble(
      analysis = "Three-level model",
      hedges_g = che_summary$g,
      lower_ci = che_ci[1],
      upper_ci = che_ci[2],
      N_studies = n_distinct(data_time$study)
    ),
    tibble(
      analysis = "Bayesian",
      hedges_g = round(bayes$summary["median", "mu"], 2),
      lower_ci = round(bayes$summary["95% lower", "mu"], 2),
      upper_ci = round(bayes$summary["95% upper", "mu"], 2),
      N_studies = bayes$k
    )
  ) %>%
  mutate(version = "Update (v26.1.0)")

# Combine; published sits just above updated within each analysis
fig1a_order <- published$analysis
fig1a_data <- bind_rows(published, updated) %>%
  mutate(
    version = factor(version, levels = c("Published (v25.1.2)", "Update (v26.1.0)")),
    row = length(fig1a_order) - match(analysis, fig1a_order) + 1,
    y = row + if_else(version == "Published (v25.1.2)", 0.17, -0.17)
  )

print(fig1a_data %>% arrange(desc(row), version) %>% select(analysis, version, hedges_g, lower_ci, upper_ci, N_studies))

fig1a <- ggplot(fig1a_data, aes(x = hedges_g, y = y, color = version)) +
  geom_vline(xintercept = 0, linetype = "dashed", color = "grey50") +
  geom_errorbarh(aes(xmin = lower_ci, xmax = upper_ci), height = 0, linewidth = 0.8) +
  geom_point(shape = 15, size = 2.5) +
  geom_text(aes(x = 0.35, label = N_studies), hjust = 1, size = 3.5, show.legend = FALSE) +
  annotate("text", x = 0.35, y = length(fig1a_order) + 0.7, label = "Trials",
           hjust = 1, size = 3.5, fontface = "bold", family = "Arial") +
  scale_color_manual(values = c("Published (v25.1.2)" = "grey65", "Update (v26.1.0)" = "#000080")) +
  scale_x_continuous(
    limits = c(-2, 0.4),
    breaks = seq(-2, 0, by = 0.5),
    expand = c(0, 0),
    name = "Hedges' g (95% CI)"
  ) +
  scale_y_continuous(
    breaks = seq_along(fig1a_order),
    labels = rev(fig1a_order),
    limits = c(0.5, length(fig1a_order) + 0.9),
    expand = c(0, 0)
  ) +
  labs(y = NULL, color = NULL) +
  theme(
    text = element_text(family = "Arial"),
    panel.background = element_rect(fill = "white", color = NA),
    plot.background = element_rect(fill = "white", color = NA),
    panel.grid = element_blank(),
    axis.line.x = element_line(color = "black"),
    axis.line.y = element_blank(),
    axis.ticks.x = element_line(color = "black"),
    axis.ticks.y = element_blank(),
    axis.text = element_text(size = 11, color = "black"),
    axis.title.x = element_text(size = 11),
    legend.position = "top",
    legend.justification = "left",
    legend.text = element_text(size = 11)
  )

fig1a
```

![](/analysis/psilodep/knitfigs/correspondence%20figure%201a-1.png)

``` r
open_pdf(file.path(basedir, "analysis/psilodep/paperfigs/correspondence_fig1a.pdf"),
         width = 7, height = 4.5)
print(fig1a)
close_pdf()
```
