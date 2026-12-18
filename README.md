# Employee Attrition Analytics

A Power BI and Python portfolio project exploring employee turnover patterns and an experimental attrition classifier.

**Portfolio by [Hussain Ali](https://github.com/itshussainsprojects)**

## Project walkthrough

The problem is finding which groups warrant investigation without turning a descriptive result into an individual hiring decision. The workflow prepares the table, compares group-level turnover rates, and evaluates candidate classifiers on held-out data. The figure below is an original notebook output, not a Power BI screenshot.

![Notebook chart: group-level employee attrition patterns](images/notebook-analysis-01.png)

## What it covers

- Explore turnover by role, tenure and work-related characteristics.
- Compare model risk bands in aggregate.
- Use the classifier as an analytics exercise, not for individual employment decisions.

**Models compared:** Logistic regression, random forest and gradient boosting.

## What the analysis found

**Problem.** A single turnover rate hides which groups and working conditions are associated with exits.

**Approach.** Explore attrition by role and work conditions, then compare Logistic Regression, Random Forest and Gradient Boosting on a stratified 80/20 split. Use ROC-AUC to compare ranking performance and Power BI to communicate patterns and model risk bands in aggregate.

**Evidence.** In the stored run, Gradient Boosting achieved **0.849 ROC-AUC** versus **0.842** for Logistic Regression. Observed attrition was **51.5%** among overtime records and **45.5%** among non-overtime records. These are dataset associations, not causal findings or grounds for decisions about individuals.

## Power BI report pages

- Attrition Overview
- ML Risk Analysis

## Notebook analysis previews

The images below are exported analysis plots, not screenshots of Power BI.

![Notebook analysis output 1](images/notebook-analysis-01.png)

![Notebook analysis output 2](images/notebook-analysis-02.png)

## Repository contents

- [Analysis notebook](analysis/analysis.ipynb): Python data preparation, exploration, modelling and visualization. Saved notebook outputs were cleared from the source file.
- [Power BI report definitions](powerbi-report-source/definition): page and visual layouts exported from the original report. These are for inspection; the semantic model and data must be supplied separately to recreate a working report.

## Data and reproducibility

Employee attrition dataset; redistribution terms for the local files were not verified.

No row-level datasets, cached Power BI model, saved credentials or local connection files are included. To rerun the notebook, supply the source data it expects and adjust data paths for your environment.
