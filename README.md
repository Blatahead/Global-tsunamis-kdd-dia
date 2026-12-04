# 🌊 Global Historical Tsunamis (1900–2023)

Final project — *Programming for Data Science* (ESILV).
Knowledge Discovery in Databases (KDD) on a multidimensional dataset, **queried in SQL with DuckDB**: **NOAA/NCEI-WDS Global Historical Tsunami Database** (export of 2023-09-11, 1 443 events).

**Team:** FirstName FamilyName (team head) · FirstName FamilyName · FirstName FamilyName

## Dataset
| Dimension | Columns |
|---|---|
| Temporal | `Year`, `Mo`, `Dy`, `Hr`, `Mn`, `Sec` |
| Spatial | `Country`, `Location Name`, `Latitude`, `Longitude` |
| Analytical | cause, validity, earthquake magnitude, max water height, deaths, damage, houses destroyed… |

## Indicators
| # | Technique | Question answered |
|---|---|---|
| Q1 | Grouping (SQL `GROUP BY` on DuckDB) | Which countries suffered the most deaths / highest waves? |
| Q2 | Frequent pattern mining (SQL discretisation + Apriori association rules) | Which event characteristics co-occur (magnitude, wave height, deadliness…)? |
| Q3 | Temporal — SQL yearly series (`range` + `LEFT JOIN`) + forecasting (naive, SES, Holt, ARIMA, **Poisson trend regression**, rolling-origin evaluation) | How many events per year in the next 5 years? |
| Q4 | Spatial — SQL selection + DBSCAN (haversine) + SQL cluster summary | Where are the dense tsunami-source zones? |

## Repository content
```
├── familyNameLeader_notebook.ipynb   # full KDD pipeline, functions + main block (executed)
├── dashboard.html                    # static export of the dashboard (evidence)
├── data/tsunamis.csv                 # raw data
├── requirements.txt
└── README.md
```

## How to run
```bash
python -m venv .venv && source .venv/bin/activate     # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab familyNameLeader_notebook.ipynb            # Run All
```
The last cell (`main()`) runs the pipeline, exports `dashboard.html` and launches the **interactive Dash dashboard** on <http://127.0.0.1:8050> (year range + minimum validity filters).
Set `LAUNCH_DASH=0` to skip the live server.

## Notes
- Loading, cleaning (`create_events_table`), task-1 exploration (`SUMMARIZE`) and all indicator queries are SQL executed by an in-memory DuckDB database; Python only runs Apriori, the forecasting models, DBSCAN and the plots.
- The CSV export replaces every space by `Nan`; `clean_names()` restores readable names.
- Plain impact columns (`Deaths`, `Damage`) are caused by the tsunami only; `Total …` columns include the triggering earthquake. Both are used and explained in the notebook.
- Interactive plotly figures render in Jupyter/VS Code/nbviewer; open `dashboard.html` in a browser (needs internet for the plotly.js CDN).
