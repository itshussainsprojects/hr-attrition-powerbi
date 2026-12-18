# Employee Attrition Analytics

A Power BI and Python portfolio project exploring employee turnover patterns and an experimental attrition classifier.

**Portfolio by [Hussain Ali](https://github.com/itshussainsprojects)**

## What it covers

- Explore turnover by role, tenure and work-related characteristics.
- Compare model risk bands in aggregate.
- Use the classifier as an analytics exercise, not for individual employment decisions.

**Models compared:** Logistic regression, random forest and gradient boosting.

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
