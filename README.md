# Mapping the Missing

An Exploratory Data Analysis of Demographic and Spatial Patterns in NamUs Missing Persons Records.

## Description

This project combines missing persons case data from NamUs with a range of 
geographical, demographic anc crime related information to identify factors associated with missing persons 
outcomes at the county level.

## Project structure
```
1000_data/          # Data collection and feature engineering
  1001_outputs/     # Generated datasets
  1100_NAMUS_scrape.ipynb
  1200_socioeconomic_data.ipynb
2000_cleaning/      # Data cleaning and preprocessing
3000_analysis/      # Modelling and analysis
```

## Data sources

### NamUs (`1100_NAMUS_scrape.ipynb`)
Missing persons case data collected from the [NamUs public API](https://www.namus.gov/api). 
Fetches all cases across every US state with pagination, batch requests, and automatic 
retries. Output: `1001_outputs/1101_NAMUS_data.json`.

## Setup
```bash
git clone <https://csgitlab.ucd.ie/djc_ds_proj/missing_persons_proj.git>
cd missing_persons_proj
python -m venv .venv
.venv\Scripts\activate   # Windows
pip install -r requirements.txt
```

## Authors

Danny, Josie, Cole