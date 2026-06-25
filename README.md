# Alcohol, Music, Gender, and Oxytocin

A 3×2×2 factorial experiment using three-way ANOVA to study how alcohol type, music genre, and biological sex affect blood oxytocin levels.

## Overview

- **Course:** Stats 101B — Design and Analysis of Experiments, UCLA
- **Authors:** Manuela Lozano, Jayanth Enugula, Kaitlyn Nguyen, Atharv Panditrao
- **Tools:** R (`tidyverse`, `car`, `emmeans`, `ggplot2`, `effectsize`)
- **Date:** June 2025

## Experimental Design

**3×2×2 full factorial design** with the following factors:

| Factor | Levels |
|---|---|
| Alcohol | Water (control), Beer, Vodka |
| Music | Classical, Dance |
| Gender | Female, Male |

**Outcome:** Blood oxytocin level (pg/mL) measured after treatment exposure.

The design allows testing all main effects and their two-way and three-way interactions.

## Methods

- Fit a three-way ANOVA model: `Oxytocin ~ Alcohol × Music × Gender`
- Verified assumptions: residuals vs. fitted, Q-Q plot, residuals vs. factor levels
- Computed **effect sizes** (eta-squared) to assess practical significance
- Ran **Tukey HSD post-hoc tests** to identify specific pairwise differences

## Key Findings

- **Gender dominates:** Gender explained ~99% of the variance in oxytocin levels, dwarfing all other factors
- **Alcohol and music had no meaningful effects:** Neither alcohol type nor music genre showed statistically significant main or interaction effects on oxytocin
- **No significant three-way interaction** was detected
- Results suggest that biological sex is the primary driver of oxytocin response, while the environmental manipulations (drink type, music) had negligible impact under these experimental conditions

## Files

| File | Description |
|---|---|
| `STATS 101B Final Project Report.Rmd` | Full analysis: EDA, three-way ANOVA, diagnostics, Tukey HSD |
| `STATS-101B-Final-Project-Report.pdf` | Rendered report with results and interpretation |
| `Final Data Collection - Sheet1.csv` | Experimental data: oxytocin levels by treatment group |

## Full Report

[View on portfolio →](https://manuela-lozano.netlify.app/projects/alcohol-oxytocin.html)
