# Cycling in Chicago (Project H3)

**Authors:** Henrik Peegel, Arne Kerik
Project for LTAT.02.002 Introduction to Data Science (autumn 2026), University of Tartu.

## Goals
1. **Goal 1:** analyze the effect of workdays, weekends, holidays, seasons and weather on bike usage patterns.
2. **Goal 2:** build a machine learning model that predicts the destination and the duration of a bike ride from the starting point, time and weather.

## Data
- **Divvy trips 2022:** 12 monthly files `2022MM-divvy-tripdata.csv` (5,667,717 rides), Kaggle `hansforstner/cyclistic-2022-data`, originally published under the Divvy Data License Agreement.
- **Weather:** `ilm.csv`, hourly ERA5 reanalysis from the Open-Meteo Historical Weather API for 41.862915, -87.64877 (UTC).
- The raw trip CSVs and intermediate `*.pkl` files are git-ignored due to size. Download the 12 monthly CSVs into the repository root (or `fresh data/`) before running the notebooks.
- Data dictionary and known data problems (Estonian): `Andmesonastik.md`.

## Repository structure
| Path | Content |
| --- | --- |
| `01_andmete_puhastamine.ipynb` | Data cleaning, timezone alignment, calendar/weather feature engineering (`clean_trips.pkl`, `hourly_demand.pkl`) |
| `02_jaotus_ja_baseline.ipynb` | Month-stratified 60/20/20 day split, 8 K-means destination regions (v1), and baselines |
| `03_mudelid_ja_hindamine.ipynb` | Duration, destination (v1), and hourly demand models evaluated on all 73 test days |
| `04_graafikud.ipynb` | Exploratory and evaluation figures (`graafik_*.pdf` / `.png`) |
| `05_postri_graafikud.ipynb` | Final English A0 poster figures (`poster/`) |
| `ennustamine_v2/` | Extended Goal 2 analysis (`01`–`04` + GeoJSON) using **77 official Chicago community areas**, 500k/100k destination sample, top-3 accuracy, and spatial flow maps |
| `poster/` | Final A0 poster PDF (`Andmeteaduse_poster.pdf`), LaTeX source (`main.tex`), and poster graphics |
| `Andmesonastik.md` | Data sources, data quality issues, and feature tables |

## How to reproduce
1. Python 3 with `pandas`, `numpy`, `matplotlib`, `scikit-learn`, and `jupyter`.
2. Place the 12 `2022MM-divvy-tripdata.csv` files in the repository root (or `fresh data/`).
3. Run `01`, `02`, `03`, `04`, `05` in order (*Kernel → Restart & Run All*).
4. To reproduce the 77-community-area Goal 2 pipeline separately (without overwriting root pickles), run `ennustamine_v2/01`,`02`,`03`, `04` in order.

## Main results (test data, 73 days and 1,083,629 rides not used for fitting)
- **Hourly demand** (RMSE in trips per hour): overall mean 342.5, day type x hour x user type 257.1, random forest with month 136.0, random forest with month and weather 106.7.
- **Duration:** random forest on `log(duration)` has MAE 9.57 min vs 10.40 for the median baseline.
- **Destination** (77 community areas + outside Chicago): random forest accuracy 44.0% and top-3 accuracy 77.0%, vs 42.8% / 74.6% for the strongest baseline ("most common destination from the start area, time window and user type"), 41.8% for "ride ends in the area where it started" and 17.9% for the most common area. The model gets 92% of rides that stay in an area right, but only 10% of rides that change area.

## Limitations
- One year of data (2022). Weather is a model reanalysis for a single point, not measurements.
- Days are split randomly (stratified by month), so neighbouring days appear in both train and test. The hourly-demand error is probably optimistic.
- Daylight-saving changes shift some durations by 60 minutes. E-bike coordinates are rounded to about 1 km.

## Use of AI
Generative AI tools (Claude, Gemini) were used for coding assistance and language editing.
