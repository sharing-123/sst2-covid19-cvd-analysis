<img src="assets/banner.svg" alt="Elevated sST2 after COVID-19" width="100%">

# Elevated sST2 After COVID-19 in Patients With Cardiovascular Comorbidities

Companion analysis repository for *Elevated Soluble ST2 Three Months After COVID-19 Infection in Patients With Cardiovascular Comorbidities*.

The study team confirms that the study uses original clinical research data. This repository publishes the statistical analysis code and reported group-level results. Individual clinical records remain under the study team's custody and the study's ethics and data-sharing arrangements.

Explore the results on the [companion page](https://sharing-123.github.io/sst2-covid19-cvd-analysis/).

## Data source and analysis code

The underlying data are the original clinical study data identified by the study team. SPSS syntax and Python scripts implement the statistical methods described in the manuscript and its supplementary analysis. The code files document calculations; the clinical dataset and the software implementation have distinct roles.

The data were collected under approval from the National Cardiovascular Centre Harapan Kita Hospital Medicine Ethics Committee. The public repository contains aggregate results and analysis code, while individual records follow the study's data-access policy.

## Primary analysis

[`syntax/primary_analysis.sps`](syntax/primary_analysis.sps) contains the SPSS analysis workflow for Tables 1–3: normality assessment, descriptive statistics, categorical comparisons, group comparisons, within-case associations, and multivariable linear regression. Set its input path to the study dataset and check variable coding before execution.

The primary results on the companion page follow the revised manuscript tables. The group comparison is reported as Welch ANOVA, with Bonferroni correction for three pairwise comparisons. The two case-versus-control comparisons remain significant; the cardiovascular-control versus healthy comparison has a Bonferroni-corrected p value of 0.078.

The `ONEWAY` block in the SPSS workflow performs ordinary ANOVA and its standard Bonferroni post-hoc procedure. That block is an alternative analysis option; the revised Welch ANOVA and pairwise Welch results are reported separately in the manuscript tables and on the companion page.

## Supplementary analysis

[`syntax/supplementary_analysis.sps`](syntax/supplementary_analysis.sps) covers ANCOVA with age, sex, diabetes, hypertension, coronary artery disease, and obesity as covariates; regression diagnostics; a log-transformed sensitivity analysis; threshold analysis; additional biomarker correlations; and multiple-imputation sensitivity analysis.

[`analysis/rcs_and_roc.py`](analysis/rcs_and_roc.py) implements spline and ROC calculations in Python using a local study-data extract. [`docs/supplementary_summary_stats.json`](docs/supplementary_summary_stats.json) supplies the supplementary group-level values displayed by the companion page. ANCOVA means control for the listed covariates; Bonferroni correction controls for multiple comparisons. These are statistical procedures applied to the study data.

The provenance update does not rerun the supplementary analyses or change their numerical values. Execution requires the study dataset and the software packages named in the scripts.

## Repository layout

```text
assets/banner.svg                     repository banner
docs/index.html                       companion page and interactive primary results
docs/supplementary_summary_stats.json  supplementary group-level results
syntax/primary_analysis.sps            primary SPSS workflow
syntax/supplementary_analysis.sps      supplementary SPSS workflow
analysis/rcs_and_roc.py                 spline and ROC calculations
```

## Citation

Please cite the associated manuscript once published. Citation details will be added when available.
