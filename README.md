# HealthOps 360 – Hospital Operations & Performance Analytics

## Project Overview

HealthOps 360 is an interactive, three-page Power BI dashboard developed to analyse hospital-level reporting coverage, measure availability, and geographical distribution across healthcare conditions and states.

The project uses hospital data published by the Centers for Medicare & Medicaid Services (CMS) to explore reporting patterns, identify reporting gaps, and present hospital-level insights through interactive visualisations.

## Project Objectives

- Analyse hospital distribution across states.
- Examine hospital coverage across healthcare conditions and performance measures.
- Identify measure-wise hospital reporting gaps.
- Compare reporting coverage across different measures.
- Develop an interactive dashboard for exploring hospital-level data.

## Dataset Source

**Source:** Centers for Medicare & Medicaid Services (CMS)

**Dataset:** Timely and Effective Care – Hospital

**Source Link:** https://data.cms.gov/

The dataset contains hospital identification and location details, healthcare conditions, measure names, scores, sample information, and reporting periods.

## Tools & Technologies

- Microsoft Power BI
- Power Query
- DAX (Data Analysis Expressions)
- Data Modelling
- Data Transformation
- Data Visualisation

## Data Preparation & Transformation

Data preparation was performed using Power Query.

Key activities included:

- Imported and examined the CMS hospital dataset.
- Reviewed column quality, completeness, and data types.
- Standardised reporting date columns using locale-specific date conversion.
- Preserved unavailable, non-numeric, and missing values rather than treating them as numerical zeroes.
- Checked for exact duplicate records.
- Created reference tables to support dimensional modelling.

## Data Modelling

Developed a relational data model with three tables:

- **Fact Table:** Hospital measure records.
- **DimHospital:** Contains distinct hospital and facility information.
- **DimMeasure:** Contains distinct measure and condition information.

Established one-to-many relationships between the dimension tables and the fact table to support structured analysis and filtering.

## DAX Measures

Developed DAX measures to calculate:

- Total Hospitals
- Total States
- Total Measures
- Hospital Coverage Percentage
- Hospital Coverage Ranking
- Hospitals Not Reporting
- Hospital Reporting Percentage

These measures support hospital-level reporting coverage analysis and comparison across measures.

## Dashboard Pages

### 1. Hospital Operations Dashboard

Provides an overview of hospital distribution and reporting across states, healthcare conditions, and measures.

Includes:
- KPI cards for hospitals, states, and measures.
- Hospital distribution across states.
- Hospital coverage by condition.
- Hospital coverage by measure.
- State-wise and condition-wise hospital coverage matrix.
- Interactive state filtering.

### 2. Hospital Coverage Analysis

Focuses on measure-wise reporting coverage and reporting gaps.

Includes:
- Overall hospital reporting coverage.
- Hospital reporting coverage by measure.
- Measure-wise hospital reporting gap analysis.
- Interactive pie chart comparing reporting and non-reporting hospitals.
- Measure selection slicer with customised visual interactions.

### 3. About & Data Notes

Documents the project overview, dataset source, tools and technologies, data preparation, data modelling, DAX methodology, analytical scope, and data limitations.

## Key Analytical Focus

- Hospital-level reporting coverage across measures.
- Geographic distribution of hospitals.
- Reporting gaps across healthcare measures.
- Comparison of reporting availability across measures.
- Interactive exploration using Power BI filters and slicers.

## Limitations

- The dataset contains hospital-level records, not individual patient-level journey information.
- Reporting coverage indicates the availability of hospital reporting records and does not independently establish clinical quality.
- Scores across different measures may use different units or definitions and should not be directly aggregated.
- Analysis is limited to the available CMS dataset and its reporting periods.

**Data Attribution & Disclaimer**

This project uses publicly available hospital data published by the Centers for Medicare & Medicaid Services (CMS). The dataset is used for educational and portfolio purposes. Data source: https://data.cms.gov/

The analysis and visualizations in this project are independently developed and do not represent official CMS findings, recommendations, or endorsements. CMS is not affiliated with or responsible for this project.

## Project Disclaimer

This dashboard is developed for educational purposes and exploratory data analysis. Findings reflect the available CMS dataset and should not be interpreted as clinical recommendations or definitive measures of hospital quality.

## Project File

The `.pbix` file contains the complete interactive Power BI report, including data model, Power Query transformations, DAX measures, and all three dashboard pages.

---

**Developed using Microsoft Power BI | Power Query | DAX**
