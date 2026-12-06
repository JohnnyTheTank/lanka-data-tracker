# Forecasts

Models retrained 2026-12-06 17:56 (Sri Lanka time) by the weekly forecast workflow. Forecasts are in [`data/forecasts_weather.csv`](data/forecasts_weather.csv) and [`data/forecasts_dengue.csv`](data/forecasts_dengue.csv).

Each model is scored on recent data it was **not** trained on and compared with two baselines: *persistence* (tomorrow = today) and *climatology* (the usual value for that city and month). **Skill** is the error reduction against the better baseline; negative skill means the model is worse than the baseline.

## Weather (26 cities)

Trained on 65,806 city-days (2020-01-01 to 2026-12-05); tested on 2025-12-06 to 2026-12-05.

| Target | Days ahead | Model MAE | Persistence MAE | Climatology MAE | Skill |
|---|---:|---:|---:|---:|---:|
| Max temperature (°C) | 1 | 0.82 | 0.92 | 1.35 | +10% |
| Max temperature (°C) | 2 | 0.96 | 1.09 | 1.35 | +12% |
| Min temperature (°C) | 1 | 0.54 | 0.60 | 0.82 | +10% |
| Min temperature (°C) | 2 | 0.64 | 0.75 | 0.82 | +15% |
| Rainfall (mm) | 1 | 4.36 | 4.88 | 5.22 | +11% |
| Rainfall (mm) | 2 | 4.95 | 5.98 | 5.23 | +5% |

## Dengue (26 districts, next week's cases)

Trained on 1,196 district-weeks (46 weeks); tested on 2026-W41, 2026-W42, 2026-W43, 2026-W44, 2026-W45, 2026-W46. The model predicts the week-on-week growth rate. Few weeks of history exist so far, so it is experimental: published forecasts use the model only while it beats *persistence* (next week = this week) on held-out weeks. **Currently publishing: persistence.**

| Target | Model MAE | Persistence MAE | Skill |
|---|---:|---:|---:|
| Cases next week (per district) | 17.5 | 14.2 | -23% |

## Live accuracy (published forecasts, last 30 days)

| Target | Days ahead | Forecasts | MAE |
|---|---:|---:|---:|
| Max temperature (°C) | 1 | 778 | 0.93 |
| Min temperature (°C) | 1 | 778 | 0.50 |
| Rainfall (mm) | 1 | 778 | 7.24 |
| Max temperature (°C) | 2 | 778 | 1.06 |
| Min temperature (°C) | 2 | 778 | 0.57 |
| Rainfall (mm) | 2 | 778 | 9.45 |

MAE = mean absolute error, in the target's units (°C, mm, cases).
