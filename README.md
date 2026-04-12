# IPD-MA: Exercise Interventions and Depression in Older Adults with Cancer

An individual participant data meta-analysis (IPD-MA) examining whether exercise interventions improve depression outcomes in older adults with cancer, conducted as part of a university course in Epidemiology and Medical Data Science.

---

## Research Questions

**Primary:**
> Across randomized controlled trials, does participation in an exercise intervention (vs. control) improve depression outcomes in older adults with cancer?

**Secondary:**
1. Does participant age modify the effect of exercise on depression outcomes within individual studies?
2. Is the study-specific treatment effect of exercise on depression associated with intervention duration?
3. Is the study-specific treatment effect of exercise on depression associated with the country in which the study was conducted?

---

## Methods

The analysis uses a **two-stage IPD meta-analysis** approach:

- **Stage 1:** Fit a linear regression model within each study individually (adjusting for baseline depression)
- **Stage 2:** Pool the study-specific estimates using a random-effects meta-analysis (REML)

Effect modification by age (within-study interaction), intervention duration (study-level meta-regression), and country (study-level meta-regression) was also investigated.

---

## Data

`scenario_10_data.csv` — Simulated individual participant data from 27 randomized controlled trials.

| Variable | Description |
|---|---|
| `study_id` | Study identifier |
| `patient_id` | Patient identifier |
| `treatment` | 0 = Control, 1 = Exercise |
| `age` | Participant age (years) |
| `sex` | Participant sex |
| `depression_baseline` | Depression score at baseline |
| `depression_followup` | Depression score at follow-up |
| `country` | Country where the study was conducted |
| `cancer_type` | Type of cancer |
| `intervention_type` | Type of exercise intervention |
| `duration_weeks` | Intervention duration in weeks |

---

## Repository Structure

```
.
├── README.md
├── Case_Study_Code.qmd       # Quarto analysis file (R)
└── scenario_10_data.csv      # Simulated IPD dataset
```

---

## Requirements

This project uses **R** with the following packages:

- [`metafor`](https://www.metafor-project.org/) — meta-analysis
- [`dplyr`](https://dplyr.tidyverse.org/) — data manipulation
- [`ggplot2`](https://ggplot2.tidyverse.org/) — visualization
- [`gt`](https://gt.rstudio.com/) — table formatting
- [`knitr`](https://yihui.org/knitr/) / [`kableExtra`](https://haozhu233.github.io/kableExtra/) — table rendering
- [`broom`](https://broom.tidymodels.org/) — model tidying

Install all at once:

```r
install.packages(c("metafor", "dplyr", "ggplot2", "gt", "knitr", "kableExtra", "broom"))
```

---

## Rendering the Report

The analysis is written in [Quarto](https://quarto.org/). To render it to HTML:

```bash
quarto render Case_Study_Code.qmd
```

Or open `Case_Study_Code.qmd` in RStudio and click **Render**.

---

## Key Findings

- Exercise interventions significantly reduced depression symptoms compared to control (pooled effect = −0.30, 95% CI [−0.51, −0.09], *p* = .005)
- High heterogeneity was observed across studies (I² = 87%), motivating exploration of effect modifiers
- Participant **age** was a significant effect modifier (β = 0.02, *p* = .003)
- **Intervention duration** was not significantly associated with treatment effect (QM(1) = 0.02, *p* = .893)
- **Country** was a significant study-level moderator (QM(4) = 16.68, *p* = .002)
