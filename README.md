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
| `02_jaotus_ja_baseline.ipynb` | split by days (train / validation / test), K-means destination regions, baselines |
| `03_mudelid_ja_hindamine.ipynb` | models for duration, destination and hourly demand, evaluation on test data |
| `04_graafikud.ipynb` | three figures for the poster (`graafik_*.png`) |
| `IDS2026_HW07.ipynb` | data understanding (earlier homework) |

## How to reproduce
1. Python 3 with `pandas`, `numpy`, `matplotlib`, `scikit-learn` and `jupyter`.
2. Run notebooks `01`, `02`, `03`, `04` in this order (Kernel > Restart & Run All). Each notebook finds its data folder automatically.
3. The intermediate files (`*.pkl`, `clean_trips.pkl` is about 1.3 GB) are written next to the raw data and are git-ignored. The cleaned table needs about 2.8 GB of memory.

## Main results (test data, 73 days not used for fitting)
- **Hourly demand** (RMSE in trips per hour): overall mean 350.2, day type x hour x user type 272.6, random forest with month 154.1, random forest with month and weather 105.7. Weather explains a large part of demand beyond the season.
- **Duration:** random forest RMSE 31.7 min vs 32.7 for the mean baseline; MAE is worse than the median baseline (11.3 vs 10.8). Duration cannot be predicted reliably from start point, time and weather.
- **Destination** (8 K-means regions): accuracy 64.9% vs 64.2% for "ride ends in the region where it started" and 36.6% for the most common region. The model does not beat the simple rule.

## Limitations
- One year of data (2022). Weather is a model reanalysis for a single point, not measurements.
- Days are split randomly, so neighbouring days appear in both train and test. The reported hourly-demand error is probably optimistic.
- Daylight-saving changes shift some durations by 60 minutes. E-bike coordinates are rounded to about 1 km.
