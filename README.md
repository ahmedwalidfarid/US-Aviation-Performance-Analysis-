# US Aviation Analysis | Airline Operations & Flight Delays

## Project Overview

This project analyzes U.S. airline operational performance using **1.67 million real flight records** covering January, February, and March 2026.

The objective is to investigate flight delays, compare airline performance, examine route-level patterns, and understand the operational factors associated with delays.

The project combines Python-based data preparation and validation with an interactive Power BI report to transform large-scale flight data into meaningful operational insights.

## Dataset Overview

The dataset was sourced from the **U.S. Bureau of Transportation Statistics (BTS)**.

| Attribute | Details |
|---|---|
| Data Coverage | January – March 2026 |
| Total Flight Records | 1,671,142 |
| Original Columns | 27 |
| Airlines | Major U.S. carriers |
| Data Source | Bureau of Transportation Statistics (BTS) |
| Data Type | Publicly available flight records |

The three monthly datasets were combined into one consolidated dataset for analysis.

## Business Objectives

- Evaluate airline operational performance across major U.S. carriers.
- Analyze departure and arrival delay patterns.
- Compare delay performance across airlines and time periods.
- Examine route-level operational performance.
- Investigate the distribution and contribution of different delay causes.
- Identify patterns that can support better operational monitoring and decision-making.

## Analytical Approach

### 1. Data Understanding & Validation

- Reviewed the original datasets and their structure.
- Combined the three monthly datasets into a unified dataset.
- Validated date fields, data types, and record consistency.
- Examined missing values, duplicate records, and unusual observations.
- Documented data-quality issues and potential outliers.

### 2. Data Cleaning & Transformation

- Prepared the data for analysis using Python.
- Created additional analytical features.
- Classified flights by operational status.
- Categorized departure times and day types.
- Created delay indicators for departure and arrival performance.
- Engineered route-level and delay-related metrics.

### 3. Exploratory Data Analysis

Investigated flight operations across several dimensions:

- Airline performance.
- Departure and arrival delays.
- Flight status and cancellation patterns.
- Route performance and flight distance.
- Time-of-day and day-of-week patterns.
- Delay causes and their contribution to overall delays.

## Key Dataset Observations

- The consolidated dataset contains **1,671,142 flight records**.
- A total of 1,611,874 flights were completed.
- 55,006 flights were cancelled.
- 4,262 flights were diverted.
- The dataset contains operational irregularities and extreme observations that were documented during validation rather than silently removed.

These figures describe the dataset and should not be interpreted as airline-wide annual performance statistics.

## Power BI Dashboard

The Power BI report provides an interactive analytical experience for exploring airline operations and flight performance.

The dashboard focuses on:

- Overall flight activity and operational status.
- Airline performance and delay comparisons.
- Departure and arrival delay analysis.
- Route-level operational analysis.
- Delay causes and operational patterns.

Users can download the Power BI report from this repository and explore the interactive visuals and filters using Microsoft Power BI Desktop.

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Microsoft Power BI
- DAX
- Power
