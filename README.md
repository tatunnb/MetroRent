# What Factors Best Predict Rent Growth in Major US Metropolitan Areas?

ISA 401 Final Project, Fall 2026, Team [number], Section [A or B]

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
| Dashboard (Tableau Public or Power BI) | https://public.tableau.com/authoring/TatumJayRobertISA401Dashboard/RentGrowthMap/Story#1|
| Recorded technical presentation (YouTube, unlisted) | [link] |
| This repository | [link] |

## Team

| Member | What I built | Portfolio project entry |
|---|---|---|
| [First Last] | [for example: the API pulls and the merge] | [https://USERNAME.github.io/portfolio/#...] |
| [First Last] | [ ] | [ ] |
| [First Last] | [ ] | [ ] |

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
| U.S. Census Bureau – American Community Survey (ACS) | (https://api.census.gov/data.html) | API Access | [one listing on one date] | `markdowns/01_acquire.Rmd` |
| Federal Reserve Economic Data (FRED) | [url] | [ ] | [ ] | [ ] |
| [name] | [url] | [ ] | [ ] | [ ] |

## Pipeline

| Step | File | What it does |
|---|---|---|
| 1. Acquire | `markdowns/01_acquire.Rmd` | [ ] |
| 2. Clean and transform | `markdowns/02_clean.Rmd` | [ ] |
| 3. Merge | `markdowns/03_merge.Rmd` | [ ] |
| 4. Validate and summarize | `markdowns/04_validate.Rmd` | [ ] |

Raw files go in `data/raw/`; the cleaned and merged files go in `data/processed/`.

## How to Reproduce

1. R version: [4.x.x]. Packages: [list them, or point to the setup chunk that installs them].
2. API keys: create a `.Renviron` file in this folder with these names (values are your own):
   - `[KEY_NAME]=`
3. Knit the four files in `markdowns/` in order, 01 to 04.

## The Final Dataset

- File: `data/processed/[name].csv`
- One row is: [ ]
- Rows and columns: [ ]

| Column | Type | Description | Source |
|---|---|---|---|
| [ ] | [ ] | [ ] | [ ] |

## Data Issues and How We Handled Them

[Missing values, inconsistent formats, duplicate records, mismatched keys: what you found and what you did.]

## Validation Table

The observations that break an expected rule (impossible values, duplicates, invalid labels or
codes, failed joins). Produced in `markdowns/04_validate.Rmd`.

| Rule | Rows that break it | What we did |
|---|---|---|
| [ ] | [ ] | [ ] |

## Limitations

[Assumptions, gaps in the data, and what the dataset cannot answer.]
