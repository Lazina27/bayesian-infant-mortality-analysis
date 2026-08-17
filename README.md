# Bayesian Analysis of Infant Mortality Rates

## Project Overview

This project investigates how socioeconomic and regional factors influence infant mortality rates using Bayesian statistical modeling. The analysis focuses on **income, oil-exporting status, and regional variability** and compares three Bayesian models to identify the most appropriate model for explaining and predicting infant mortality.

## Research Question

**How do income levels and oil-exporting status influence infant mortality rates across countries?**

## Models

Three Bayesian regression models were developed and compared:

### Model 1 – Baseline Model
Examines the relationship between **income and infant mortality**.

### Model 2 – Oil-Export Model
Extends the baseline model by including **oil-exporting status** as an additional predictor.

### Model 3 – Hierarchical Model
Adds **regional random effects** to account for unobserved differences between geographic regions.

## Key Findings

- Higher **income levels are associated with lower infant mortality rates**.
- **Oil-exporting status showed little additional effect** after accounting for income.
- Including **regional effects improved the model**, highlighting important geographic differences.
- The **hierarchical model performed best** in terms of predictive performance.
- Posterior predictive checks and MCMC diagnostics were used to assess model adequacy and convergence.

## Methods

- Bayesian Regression
- Hierarchical Bayesian Modeling
- Random Effects
- Prior and Posterior Analysis
- MCMC Sampling
- Posterior Predictive Checks
- Model Comparison
- LOO Cross-Validation
- WAIC

## Tools & Technologies

- Python
- PyMC
- ArviZ
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib

## Repository Contents

| File | Description |
|---|---|
| `Bayesian_Project_Code.ipynb` | Complete Bayesian analysis and model implementation |
| `Bayesian_Project_Report.pdf` | Detailed project report |
| `Leinhardt.csv` | Dataset used for the analysis |

## Project Structure

```text
bayesian-infant-mortality-analysis/
│
├── Bayesian_Project_Code.ipynb
├── Bayesian_Project_Report.pdf
├── Leinhardt.csv
└── README.md
