# Mapping the Missing

An Exploratory Data Analysis of Demographic and Spatial Patterns in NamUs Missing Persons Records.

## Description

This project combines missing persons case data from NamUs with a range of 
geographical, demographic anc crime related information to identify factors associated with missing persons outcomes at the county level.

## Research Questions

1. Which demographic factors are highest indicators of a missing person status?
2. Are there different combinations of demographic, location, or crime rate indicators for high rates of missing persons cases per race?
3. Can regional environmental and political boundaries predict the concentration of missing persons cases?
4. Does proximity to natural terrain features and municipal locations relate to the spatial distribution of missing persons cases?
5. Does the dominant crime category in a given area predict the volume of missing persons cases reported there?
6. Do high crime environments deprioritise missing persons cases?

## Project structure

Naming convention: Our project is split into three main folders; data gathering (1000_data), data cleaning (2000_cleaning) and data analysis (3000_analysis). Inside each of these folders, subfolders will follow the naming covention of 1xxx for 1000_data, 2xxx for 2000_cleaning and 3xxx for 3000_analysis. This is to ensure we can easily determine which folder each subfolder belongs to. Many of these subfolders/files (e.g. 1200_NAMUS_scrape.ipynb) generate an output, which will be stored in each folders outputs folder (which follows the above naming convention, e.g. 1100_outputs is in 1000_data). These outputs are stored with a similar naming convention to allow us to easily remember which file they were generated from. For example, 1300_demographic_data.ipynb generates several files such as 1301_tl_2022_us_county.zip and 1302_analytic_data2025_v3.csv. 1200_NAMUS_scrape.ipynb generates 1201_NAMUS_data.json. Using this convention, we can pinpoint that the file beginning with 12 and residing in an outputs folder must be stored in 1000_data and created in 1200_NAMUS_scrape.ipynb.


```
1000_data/                          # Data collection and feature engineering
  1100_outputs/                     # Generated datasets
    1201_NAMUS_data.json
    1301_example.csv
    1302_example.csv

  1200_NAMUS_scrape.ipynb
  1300_demographic_dataset.ipynb

2000_cleaning/                      # Data cleaning and preprocessing
  2100_outputs/
    2201_NAMUS_data_clean.csv

  2200_clean_NamUS.ipynb

3000_analysis/                      # Modelling and analysis
```

## Data Sources

| Source | Variables | Coverage |
|--------|-----------|----------|
| NamUS Public API | Missing persons cases | 26,312 active cases |
| Census ACS 5-Year (2022) | Population, income, poverty, race/ethnicity, education, unemployment, median age, population density | ~3,222 counties |
| CDC Social Vulnerability Index (2022) | Composite SVI score (0–1) | All US counties |
| OMB Metro Delineations (2023) | Urban/Micro/Rural classification, CBSA title | All US counties |
| County Health Rankings (2025) | Mental health providers, suicide rate, drug overdose rate, housing, food insecurity, disability, % female, and more | ~3,150 counties |
| CDC WONDER (2018–2024) | Dementia death rate per 100k | ~3,142 counties |
| Census TIGER (2022) | County boundaries (spatial join), land area (population density) | All US counties |

## Setup
```bash
git clone <https://csgitlab.ucd.ie/djc_ds_proj/missing_persons_proj.git>
cd missing_persons_proj
python -m venv .venv
.venv\Scripts\activate   # Windows
pip install -r requirements.txt
```

### Running the data pipeline

Run notebooks in order:

1. `1000_data/1200_NAMUS_scrape.ipynb` — scrapes NamUS API
2. `2000_cleaning/2100_clean_NamUS.ipynb` — cleans NamUS cases
3. `1000_data/1300_demographic_data.ipynb` — fetches all demographic sources and builds `master_dataset.csv` and `demographic_dataset.csv`

> Note: The demographic notebook fetches data from the Census API, CDC, and OMB at runtime. An internet connection is required. The Census TIGER shapefile (~83MB) is cached locally after first download.

## Authors

Danny, Josie, Cole