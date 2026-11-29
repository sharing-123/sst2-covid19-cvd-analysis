<p align="center">
  <img src="docs/banner.svg" width="100%" alt="sST2 after COVID-19 with an animated isometric biomarker study illustration">
</p>

# sST2 after COVID-19

<p><em>Elevated Soluble ST2 Three Months After COVID-19 Infection in Patients With Cardiovascular Comorbidities</em></p>

<p>
  <a href="https://sharing-123.github.io/sst2-covid19-cvd-analysis/">Explore interactive results</a> &nbsp;·&nbsp;
  <a href="#primary-results">Primary results</a> &nbsp;·&nbsp;
  <a href="#primary-analysis">Analysis workflow</a> &nbsp;·&nbsp;
  <a href="#data-source-and-analysis-code">Study data</a>
</p>

This study compares sST2 concentrations three months after COVID-19 hospitalisation in patients with cardiovascular comorbidities with concentrations in cardiovascular controls and healthy individuals. The repository provides analysis workflows and reported group-level results.

## Study at a glance

| Study element | Description |
| --- | --- |
| Design | Cross-sectional clinical study |
| Setting | National Cardiovascular Centre Harapan Kita, Jakarta |
| Participants | 100 cases, 31 cardiovascular controls, and 31 healthy controls |
| Primary measurement | sST2 concentration, reported in pg/mL |
| Primary methods | Welch ANOVA, pairwise comparisons with Bonferroni correction, and multiple linear regression |
| Public materials | SPSS syntax, Python analysis code, and group-level results |

## Analysis notebook

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sharing-123/sst2-covid19-cvd-analysis/blob/master/notebooks/sst2_post_covid_analysis.ipynb)

The [English analysis notebook](notebooks/sst2_post_covid_analysis.ipynb) includes reported study summaries, exploratory plots, inferential calculations, and a full participant-level analysis workflow. The private-input workflow includes regression diagnostics, leakage checks, preprocessing, training, tuning, nested cross-validation, final testing, and exports.

Use `sst2_post_covid_study_data.xlsx` or the corresponding CSV as the participant-level input filename. The saved public outputs use reported group-level summaries. Participant-level model training runs after the original study file is loaded into the notebook.

The notebook is public on GitHub and can be opened in Colab. Running a Colab runtime normally requires a Google account. Individual records stay in the runtime rather than being published to this repository.

## Primary results

| Group | n | sST2, pg/mL, mean ± SD |
| --- | --- | --- |
| Cardiovascular comorbidities with previous COVID-19 | 100 | 2786 ± 73 |
| Cardiovascular comorbidities without previous COVID-19 | 31 | 2666 ± 162 |
| Healthy controls | 31 | 2517.15 ± 321 |

The overall Welch ANOVA gave p < 0.001. Bonferroni-corrected pairwise p values were 0.001 for cases versus cardiovascular controls, <0.001 for cases versus healthy controls, and 0.078 for cardiovascular versus healthy controls. The [interactive results page](https://sharing-123.github.io/sst2-covid19-cvd-analysis/) presents the primary tables and supplementary analyses.

The study team confirms that the study uses original clinical research data. Individual clinical records remain under the study team's custody and the study's ethics and data-sharing arrangements.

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
docs/banner.svg                       animated repository banner
docs/index.html                       companion page and interactive primary results
docs/supplementary_summary_stats.json  supplementary group-level results
syntax/primary_analysis.sps            primary SPSS workflow
syntax/supplementary_analysis.sps      supplementary SPSS workflow
analysis/rcs_and_roc.py                 spline and ROC calculations
```

## Citation

Please cite the associated manuscript once published. Citation details will be added when available.
