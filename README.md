# Cycling in Chicago (Project H3)

**Authors:** Henrik Peegel, Arne Kerik
Project for LTAT.02.002 Introduction to Data Science (autumn 2026), University of Tartu.

## Goals
1. **Goal 1:** analyze the effect of workdays, weekends, holidays, seasons and weather on bike usage patterns.
2. **Goal 2:** build a machine learning model that predicts the destination and the duration of a bike ride from the starting point, time and weather.

## Data
- **Divvy trips 2022:** 12 monthly files `2022MM-divvy-tripdata.csv` (5,667,717 rides), Kaggle `hansforstner/cyclistic-2022-data`, originally published under the Divvy Data License Agreement.
- **Weather:** `ilm.csv`, hourly ERA5 reanalysis from the Open-Meteo Historical Weather API for 41.862915, -87.64877 (UTC).
- The raw trip CSVs are git-ignored. Put them in the folder `fresh data/` (the notebooks look there). The CSVs in the repository root are only Git LFS pointer files, not real data.
- Data dictionary and known data problems (Estonian): `Andmesonastik.md`.

## Files
| File | Content |
| --- | --- |
| `Andmesonastik.md` | data sources, documentation problems, feature tables |
| `01_andmete_puhastamine.ipynb` | integrate, clean and construct features; writes `clean_trips.pkl` and `hourly_demand.pkl` |
| `02_jaotus_ja_baseline.ipynb` | day split stratified by month (train / validation / test), destination as Chicago community area, baselines |
| `03_mudelid_ja_hindamine.ipynb` | models for duration, destination and hourly demand, evaluation on all test-day rides |
| `04_graafikud.ipynb` | ten poster figures (`graafik_*.pdf` and `.png`), incl. community-area maps of flows, start/end heatmaps by time of day and weather |
| `Boundaries_-_Community_Areas_20261204.geojson` | boundaries of Chicago's 77 community areas (Chicago Data Portal), used to assign every start and end point to an area |
| `IDS2026_HW07.ipynb` | data understanding (earlier homework) |

## How to reproduce
1. Python 3 with `pandas`, `numpy`, `matplotlib`, `scikit-learn` and `jupyter`.
2. Run notebooks `01`, `02`, `03`, `04` in this order (Kernel > Restart & Run All). Each notebook finds its data folder automatically.
3. The intermediate files (`*.pkl`, `clean_trips.pkl` is about 1.4 GB) are written next to the raw data and are git-ignored.

## Main results (test data, 73 days and 1,083,629 rides not used for fitting)
- **Hourly demand** (RMSE in trips per hour): overall mean 342.5, day type x hour x user type 257.1, random forest with month 136.0, random forest with month and weather 106.7.
- **Duration:** random forest on `log(duration)` has MAE 9.57 min vs 10.40 for the median baseline.
- **Destination** (77 community areas + outside Chicago): random forest accuracy 44.0% and top-3 accuracy 77.0%, vs 42.8% / 74.6% for the strongest baseline ("most common destination from the start area, time window and user type"), 41.8% for "ride ends in the area where it started" and 17.9% for the most common area. The model gets 92% of rides that stay in an area right, but only 10% of rides that change area.

## Limitations
- One year of data (2022). Weather is a model reanalysis for a single point, not measurements.
- Days are split randomly (stratified by month), so neighbouring days appear in both train and test. The hourly-demand error is probably optimistic.
- Daylight-saving changes shift some durations by 60 minutes. E-bike coordinates are rounded to about 1 km.
