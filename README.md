# Mapping the Missing

An exploratory data analysis of demographic and spatial patterns in NamUs missing persons records across US counties.

**Team:** Cole Ternullo, Josephine Burke, Danny Dowling


---

## Research Questions

1. Which demographic factors are highest indicators of a missing person status?
2. Are there different combinations of demographic, location, or crime rate indicators for high rates of missing persons cases per race?
3. Can regional environmental and political boundaries predict the concentration of missing persons cases?
4. Does proximity to natural terrain features and municipal locations relate to the spatial distribution of missing persons cases?
5. Does the dominant crime category in a given area predict the volume of missing persons cases reported there?
6. Do high crime environments deprioritise missing persons cases?

---

## Project Structure

```
missing_persons_proj/
├── 1000_data/
│   ├── 1100_raw_data/          # Source CSVs (NamUS, CHR, CDC, Census)
│   │   ├── master_dataset.csv          # 26,312 cases × 71 cols (cases + county demographics)
│   │   ├── demographic_dataset.csv     # 3,222 counties × 35 cols (county-level only)
│   │   ├── MissingPersons_clean.csv    # Cleaned NamUS scrape
│   │   ├── analytic_data2025_v3.csv    # County Health Rankings 2025 (source)
│   │   └── Dementia_deaths_2018-2024.csv  # CDC WONDER dementia deaths (source)
│   ├── 1200_NAMUS_scrape.ipynb     # NamUS API scraper
│   └── 1300_demographic_data.ipynb # Demographic data pipeline (Census, CHR, CDC, SVI)
├── 2000_cleaning/
│   └── 2100_clean_NamUS.ipynb      # NamUS data cleaning
├── 3000_analysis/
│   └── analysis.ipynb              # Exploratory analysis
├── requirements.txt
└── venv/
```

---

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

---

## Setup

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### Running the data pipeline

Run notebooks in order:

1. `1000_data/1200_NAMUS_scrape.ipynb` — scrapes NamUS API
2. `2000_cleaning/2100_clean_NamUS.ipynb` — cleans NamUS cases
3. `1000_data/1300_demographic_data.ipynb` — fetches all demographic sources and builds `master_dataset.csv` and `demographic_dataset.csv`

> Note: The demographic notebook fetches data from the Census API, CDC, and OMB at runtime. An internet connection is required. The Census TIGER shapefile (~83MB) is cached locally after first download.

---




