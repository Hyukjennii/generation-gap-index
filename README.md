# Generation Gap Index (R)

![Status](https://img.shields.io/badge/status-in%20progress-yellow) ![Platform](https://img.shields.io/badge/platform-R-blue) ![Stack](https://img.shields.io/badge/stack-dplyr%20%7C%20ggplot2%20%7C%20chi--square-informational)

English | [한국어](README.ko.md)

Testing whether perception of a given social issue differs significantly across age groups, using Korean public social-survey microdata and chi-square testing.

---

## Table of contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Analysis pipeline](#analysis-pipeline)
- [Tech stack](#tech-stack)
- [Setup](#setup)
- [Results](#results)
- [Roadmap](#roadmap)
- [Background](#background)

---

## Overview

This project uses public social-survey microdata (e.g. Statistics Korea Social Survey, KOSIS) to test whether generations (20s–60s) differ significantly in their views on a chosen social issue. It moves from descriptive cross-tabs to formal statistical testing (chi-square, standardized residuals) to identify which generations diverge most.

**The goal:** go beyond "it looks different by age group" to a statistically validated answer, using R's built-in categorical-data testing tools.

---

## Architecture

### System overview

```mermaid
flowchart LR
    A[Raw Microdata] --> B[Variable Extraction]
    B --> C[Cross-tab / Frequency Table]
    C --> D[Chi-square Test]
    D --> E[Post-hoc: Standardized Residuals]
    E --> F[Visualization & Report]
```

The project is organized into three layers: data preparation, statistical testing, and reporting. Post-hoc results feed back into the visualization to highlight which generations diverge.

### Data pipeline architecture

```mermaid
flowchart TD
    subgraph Source
        S1[Statistics Korea Social Survey Microdata]
    end
    S1 --> E[dplyr: extract age group + issue response]
    E --> T[Frequency table by generation]
    T --> V[ggplot2: bar chart]
    T --> X[chisq.test]
```

- Data source: Statistics Korea (KOSIS) Social Survey microdata, or public opinion poll raw data (Gallup Korea, Hankook Research)
- Variables: age group, issue response (agree/disagree/neutral), optionally gender/region

---

## Analysis pipeline

```mermaid
flowchart LR
    A[Frequency table] --> B[Chi-square test]
    B --> C{Significant?}
    C -->|Yes| D[Standardized residual analysis]
    C -->|No| E[Report: no significant difference]
    D --> F[Identify divergent generations]
```

- **Data**: age group x issue response cross-tab
- **Test**: chi-square test of independence, `chisq.test()`
- **Post-hoc**: standardized residuals to identify which cells drive significance
- **Extension**: multivariate cross-tab with gender/region added

---

## Tech stack

| Category      | Tools                     |
| -------------- | -------------------------- |
| Data handling  | dplyr, tidyr               |
| Visualization  | ggplot2                    |
| Statistical test | stats (chisq.test), gmodels (CrossTable) |

---

## Setup

```r
# clone the repo
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>

# install dependencies
install.packages(c("dplyr", "ggplot2", "gmodels"))

# run analysis
source("src/run_analysis.R")
```

> Detailed steps documented under `/src` and `/data`.

---

## Results

> To be filled in as the project progresses — target: chi-square statistic, p-value, and which generation(s) diverge.

| Metric                        | Value |
| ------------------------------ | ----- |
| Chi-square statistic           | TBD   |
| p-value                        | TBD   |
| Most divergent generation      | TBD   |

---

## Roadmap

- [x] Project scope & architecture design
- [x] Diagram design
- [ ] Microdata acquisition & variable extraction
- [ ] Frequency table construction
- [ ] Chi-square test
- [ ] Post-hoc standardized residual analysis
- [ ] Multivariate extension (gender/region)
- [ ] Final report

---

## Background

This project is part of an individual coursework project for a Statistics & Data Science major, built to practice categorical data analysis end-to-end — from public microdata to hypothesis testing — using R.
