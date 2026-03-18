# Targeting High-Risk U.S. Counties Using Clustering and the CDC HI-5 Framework

## Overview
This project applies unsupervised machine learning to identify high-risk U.S. counties using chronic disease and behavioral health indicators from the CDC PLACES dataset, enriched with socioeconomic features from the American Community Survey (ACS).

The goal is to segment counties into meaningful health risk groups and connect those findings to scalable public health interventions using the CDC HI-5 framework.

## Problem Statement
Health outcomes vary significantly across U.S. counties due to socioeconomic, geographic, and behavioral differences. Rather than grouping counties only by rurality or income, this project uses clustering to identify counties with similar health-risk profiles so policymakers can target interventions more effectively.

## Business / Policy Value
This project demonstrates how public health stakeholders can use data science to:

- identify high-risk counties at scale
- prioritize communities for intervention
- connect health outcomes with income and insurance access
- support long-term monitoring through a repeatable data pipeline

## Data Sources
- CDC PLACES: Local Data for Better Health, County Data (2024 release)
- U.S. Census ACS 2018–2022 5-year estimates

### Features used for clustering
- Obesity prevalence
- Smoking prevalence
- Lack of physical activity
- Diagnosed diabetes
- Frequent mental distress

### Additional contextual features
- Median household income
- Uninsured rate
- County demographic data
- FIPS, county, state, latitude, longitude

## Methodology

### 1. Data Preparation
- cleaned missing values and duplicates
- pivoted PLACES data to county-level format
- merged CDC and ACS datasets using FIPS code
- standardized clustering features using `StandardScaler`

### 2. Modeling
- applied K-Means clustering
- used elbow method and silhouette scores to evaluate cluster count
- selected **k = 3** as the best-performing cluster solution

### 3. Interpretation
The resulting clusters were labeled as:

- **Risk Level 1**: Low risk
- **Risk Level 2**: Moderate risk
- **Risk Level 3**: Highest risk

## Key Results

### Cluster sizes
- Risk Level 1: 845 counties
- Risk Level 2: 1,426 counties
- Risk Level 3: 873 counties

### Average health indicators by cluster

| Cluster | Obesity | Smoking | Inactivity | Diabetes | Mental Distress |
|--------|---------|---------|------------|----------|-----------------|
| Risk Level 1 | 32.6 | 13.5 | 21.2 | 9.9 | 15.9 |
| Risk Level 2 | 38.3 | 17.5 | 26.7 | 12.1 | 17.7 |
| Risk Level 3 | 42.0 | 21.8 | 33.3 | 15.2 | 20.4 |

### Key insights
- High-risk counties were disproportionately concentrated in the Southeast and in smaller rural communities.
- Median income declined substantially as health risk increased.
- Uninsured rates and poorer health outcomes tended to move together.
- The analysis found a fairly strong inverse relationship between household income and health risk.

## Example County Comparisons
The project compared counties of similar population sizes across low-risk and high-risk groups to highlight disparities more clearly.

Examples include:
- Pierce County, WA vs Shelby County, TN
- Sonoma County, CA vs Cameron County, TX
- Hunterdon County, NJ vs Robeson County, NC
- Los Alamos County, NM vs Holmes County, MS

These comparisons showed that higher-risk counties generally had:
- lower income
- higher uninsured rates
- worse health outcomes across all five indicators

## Proposed Interventions
Interventions were mapped to the CDC HI-5 framework across three categories:

### Traditional Clinical Prevention
- expand Federally Qualified Health Centers (FQHCs)
- increase screening and education for chronic disease

### Innovative Clinical Prevention
- school-based physical activity programs
- employee wellness incentives

### Community-Wide Interventions
- tobacco control measures
- walkability / bike / transit infrastructure
- earned income tax credit support

## Data Engineering Concept
This project also outlines a basic annual refresh pipeline:

1. extract CDC PLACES and ACS data
2. transform and merge with FIPS as the key
3. load into a warehouse or analytics store
4. automate yearly refresh
5. publish dashboards / maps for stakeholders

This would allow public health teams to monitor whether counties move between risk levels over time.

## Tech Stack
- Python
- Pandas
- Scikit-learn
- Matplotlib / Seaborn
- Jupyter Notebook
- SQL
- Public health open datasets

## Repository Contents
- `notebooks/` for analysis workflow
- `src/` for reusable Python functions
- `outputs/` for charts and tables
- `docs/` for final project documentation

## Future Improvements
- add county-level choropleth mapping
- compare K-Means to hierarchical clustering
- incorporate additional social determinants of health
- productionize the data refresh pipeline with cloud storage and orchestration
- build an interactive dashboard for policymakers

## Author
**Tim Langan**  
M.S. Data Science, DePaul University
