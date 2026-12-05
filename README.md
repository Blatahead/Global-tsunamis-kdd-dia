# Global Historical Tsunamis (1900-2023)

Final project for the Programming for Data Science course (ESILV).
We apply the KDD process (Knowledge Discovery in Databases) on the NOAA/NCEI-WDS Global Historical Tsunami Database (export of 11/09/2023, 1443 events). The queries are written in SQL and run with DuckDB.

## Team
- Tom Ringot (team head)
- Antonin Biron
- Loïs Halmaert
- Nathanaël Blais
- Alexandre Lartigue
- Cyriaque Preveraud de Vaumas

## Dataset
- Temporal dimension: Year, Mo, Dy, Hr, Mn, Sec
- Spatial dimension: Country, Location Name, Latitude, Longitude
- Analytical dimension: cause, validity, earthquake magnitude, max water height, deaths, damage, houses destroyed...

## Indicators
- Q1 - Grouping (SQL GROUP BY): which countries had the most deaths and the highest waves?
- Q2 - Frequent pattern mining (Apriori association rules): which characteristics of the events appear together (magnitude, wave height, deaths...)?
- Q3 - Temporal (yearly series + forecasting with naive, SES, Holt, ARIMA and Poisson regression): how many events per year in the next 5 years?
- Q4 - Spatial (DBSCAN with haversine distance): where are the zones with the most tsunami sources?

## Files
```
Ringot_notebook.ipynb     notebook with all the functions and the main (already executed)
Ringot_dashboard.html     static export of the dashboard
data/tsunamis.csv         raw data
requirements.txt
README.md
```

## How to run
```bash
python -m venv .venv
.venv\Scripts\activate          # Linux/Mac: source .venv/bin/activate
pip install -r requirements.txt
jupyter lab Ringot_notebook.ipynb
```
Then Run All. The last cell (main) runs everything, exports Ringot_dashboard.html and launches the Dash dashboard on http://127.0.0.1:8050 (filters on the years and the minimum validity).
To not launch the Dash server, set the environment variable LAUNCH_DASH=0.

## Notes
- In the CSV every space was replaced by "Nan", the cleaning step puts the spaces back.
- Deaths and Damage only count the tsunami, the "Total ..." columns also count the earthquake. Both are used in the notebook.
- The dashboard HTML file contains plotly.js so it opens without internet.
