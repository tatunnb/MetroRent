# What Factors Best Predict Rent Growth in Major US Metropolitan Areas?

ISA 401 Final Project, Fall 2026, Team 7, Section A

<!--
How to use this template (delete this comment block once your team is set up):

1. One teammate clicks "Use this template" > "Create a new repository" on GitHub.
   Owner: that teammate. Name: something descriptive (for example, ohio-housing-affordability).
   Visibility: Public.
2. That teammate opens Settings > Collaborators and adds every other team member.
3. Every team member clones the new repository in GitHub Desktop (File > Clone repository)
   to M:\isa401\ and opens project.Rproj in RStudio.
4. Replace every [bracketed] placeholder below. Keep the headings: they follow the
   Project page on Canvas, and this README is the index of your final submission.

Never commit API keys. Keep them in a .Renviron file in this folder (already in .gitignore).
-->

## Submission

| Item | Link |
|---|---|
| Dashboard (Tableau Public or Power BI) | [https://public.tableau.com/authoring/TatumJayRobertISA401Dashboard/RentGrowthMap/Story#1](https://public.tableau.com/app/profile/jay.dietz/viz/TatumJayRobertISA401Dashboard/Story1)|
| Recorded technical presentation (YouTube, unlisted) | [link] |
| This repository | https://github.com/tatunnb/MetroRent |

## Team

| Member | What I built | Portfolio project entry |
|---|---|---|
| Robert Kindle | Acquired the FRED, ACS, and FHSA data. Created a lot of the presentation. | https://github.com/rkindle2022-coder/MetroRent |
| Tatum Buhiru | Acquired the Zillow data, performed data cleaning and validation, merged the datasets, and worked on the presentation |  https://github.com/tatunnb/MetroRent |
| Jay Dietz | Created the tableau for the project | [ https://public.tableau.com/app/profile/jay.dietz/viz/TatumJayRobertISA401Dashboard/Story1] |

Each member adds this project to their own portfolio site, in their own words, with a link
back to this repository and the dashboard, and updates the Skills section of their portfolio
and of their `business_intelligence` README with skills they used in this project.

## The Question

What factors best predict rent growth in major U.S. metropolitan areas?


This project investigates the relationship between rent growth and economic factors such as population growth, income growth, unemployment, mortgage rates, inflation, and housing prices. The goal is to identify which factors are most strongly associated with changes in rent across major U.S. metropolitan areas.

Housing affordability is an important economic issue for individuals, households, and communities. Understanding the factors associated with rent growth can help explain why rental costs increase at different rates across metropolitan areas. Rather than relying on an existing pre-packaged dataset, this project combines information from multiple real-world sources to build a dataset specifically for investigating rent growth.

## Data Sources

The project combines Census ACS, FRED, Zillow, and FHFA data. Census and FRED data are collected through API access, while Zillow data are obtained from downloadable research files and FHFA was obtained through LLM extraction.

| Source | Link | Method | One row is | Code |
|---|---|---|---|---|
| U.S. Census Bureau – American Community Survey (ACS) | (https://api.census.gov/data.html) | API Access | Austin-Round Rock-Georgetown, TX Metro Area	2022	2421115	94604	2.919922	9.330868 | `markdowns/01_acquire.Rmd` |
| Federal Reserve Economic Data (FRED) | https://fred.stlouisfed.org/docs/api/fred/ | API Access | 2021	5.4	2.96	270.973	665.3	4.680981 | `markdowns/01_acquire.Rmd` |
| Zillow Research – Observed Rent Index (ZORI) | https://www.zillow.com/research/data/ | Downloadable CSV | 394913	1	New York, NY	msa	NY	2190.5945	2205.3379	2218.6139	2227.7147	2231.3184 | `markdowns/01_acquire.Rmd` |
| Federal Housing Finance Agency (FHFA) – House Price Index | https://www.fhfa.gov/data/hpi | LLM Extraction | 1975Q1 | `markdowns/01_acquire.Rmd` |

## Pipeline

| Step | File | What it does |
|---|---|---|
| 1. Acquire | `markdowns/01_acquire.Rmd` | Collects Census ACS, FRED, Zillow, and FHFA data from their respective sources. |
| 2. Clean and transform | `markdowns/02_clean.Rmd` | Standardizes variable formats, handles invalid values, calculates population growth, income growth, rent growth, and annual housing price measures. |
| 3. Merge | `markdowns/03_merge.Rmd` | Combines the different data sources using metropolitan area identifiers and year. The intended final structure is one row per metro per year. |
| 4. Validate and summarize | `markdowns/04_validate.Rmd` | Checks impossible values, missing observations, duplicate records, geographic categories, and failed joins. Also produces descriptive statistics and exploratory summaries. |

Raw files go in `data/raw/`; the cleaned and merged files go in `data/processed/`.

## How to Reproduce

1. R version: [4.6.1]. Packages: Packages used include httr2, jsonlite, dplyr, tidyr, tibble, purrr, stringr, readr, readxl, and ggplot2. Also used broom for regression and visualization.
2. API keys: create a `.Renviron` file in this folder with these names (values are your own):
   - `[KEY_NAME]=`
3. Knit the four files in `markdowns/` in order, 01 to 04.

## The Final Dataset

- File: `data/processed/[name].csv`
- One row is: Abilene, TX Metro Area	2022	8.759322948	1146.0964	1.329167786	15.957584618	3.7	5.326667	7.990833	300.3250
- Rows and columns: 

| Column | Type | Description | Source |
|---|---|---|---|
| [metro]         | [chr] | [Metro Area]                    | [ACS]      |
| [year]          | [num] | [Year]                          | [Derived]  |
| [rent_growth]   | [num] | [Rent Growth Rate]              | [Zillow]   |
| [avg_rent]      | [num] | [Average Rent]                  | [Zillow]   |
| [pop_growth]    | [num] | [Population Growth Rate]        | [ACS]      |
| [income_growth] | [num] | [Income Growth Rate]            | [ACS]      |
| [unemployment]  | [num] | [Unemployment Rate]             | [FRED]     |
| [mortgage_rate] | [num] | [Mortgage Interest Rate]        | [FRED]     |
| [inflation]     | [num] | [Inflation Rate]                | [FRED]     |
| [hpi]           | [num] | [Home Price Index]              | [FHFA]     |
| [population]    | [num] | [Population]                    | [ACS]      |
| [income]        | [num] | [Median Household Income]       | [ACS]      |
| [cbsa_code]     | [chr] | [CBSA Code]                     | [Census]   |

## Data Issues and How We Handled Them

Several data-quality issues were identified during the cleaning and merging process.

Missing values: Some metropolitan areas did not have complete observations across all sources. Missing values were retained as NA rather than automatically replaced with zero or an average.

Inconsistent metro names: Different sources use different naming conventions for metropolitan areas. Matching keys were created to standardize names and assist with joining datasets.

Mismatched keys: The initial Zillow-to-Census matching process identified 362 unmatched Zillow metro records. These records require further investigation to distinguish naming inconsistencies from differences in geographic coverage.

Invalid values: Negative population and income values were checked and handled during Census data cleaning. Invalid values were converted to missing values where appropriate.

Duplicate records: The merged dataset was checked for duplicate metro-year combinations. The validation check identified zero duplicate records.

Geographic categories: One Zillow record was identified as a non-MSA category and flagged for exclusion from the metropolitan analysis.

Incomplete observations were not automatically deleted from the final dataset. Observations missing variables required for regression analysis will be evaluated when preparing the regression sample.

## Validation Table

The observations that break an expected rule (impossible values, duplicates, invalid labels or
codes, failed joins). Produced in `markdowns/04_validate.Rmd`.

| Rule | Rows that break it | What we did |
|---|---|---|
| [ ] | [ ] | [ ] |

## Limitations

Several limitations should be considered when interpreting the results.

Geographic matching: Zillow and Census use different metropolitan naming conventions and may not cover exactly the same geographic areas. The 362 unmatched records indicate that the geographic matching process requires further investigation.

Missing observations: Not all metropolitan areas have complete information across every source and year. This reduces the number of observations available for certain analyses, particularly regression.

National economic indicators: FRED unemployment, mortgage rates, and inflation measures are national indicators rather than metro-specific measures. As a result, they do not capture differences in local economic conditions across metropolitan areas.

Time coverage: The sources may cover different years and reporting periods. The final analysis must use a consistent time range across the variables included.

Annual aggregation: Monthly Zillow rent observations and quarterly FHFA housing price observations are aggregated to annual values. This may hide shorter-term changes in rent and housing prices.

Association versus causation: Correlations and regression coefficients identify relationships between variables but do not prove that a particular economic factor causes rent growth.

Regression sample: Observations with missing required model variables cannot be used in the corresponding complete-case regression. The resulting model may represent a smaller subset of metropolitan areas than the original dataset.
