# COM7064 CW1 – Is Oxford getting warmer?

**Student:** Tanver Hossain 
**Student ID:** 22527590 
**Module:** COM7064 Programming for Data Science, Buckinghamshire New University

Analysis of Met Office monthly weather records for Oxford (1853–2025), comparing 1961–1990 with 1991–2020 and measuring the warming trend.

## How to run
1. Click **Code → Download ZIP** and unzip the folder.
2. Open `COM7064_CW1_22527590.ipynb` in Jupyter Notebook (or upload it to Google Colab).
3. Click **Run all**. The notebook downloads the data directly from the Met Office and saves all results in the `outputs` folder. If the website is unavailable, it uses the backup copy `outputs/oxforddata.txt`.

Required libraries: pandas, numpy, matplotlib, seaborn, scipy, requests.

## Files
- `COM7064_CW1_22527590.ipynb` – full notebook: code, results, charts and report
- `outputs/oxforddata.txt` – raw Met Office data (backup copy)
- `outputs/*.csv` – cleaned data and statistical results
- `outputs/*.png` – Figures 1–8

## Data source
Met Office (2026) Oxford historic station data: https://www.metoffice.gov.uk/pub/data/weather/uk/climate/stationdata/oxforddata.txt
