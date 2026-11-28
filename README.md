# Atmospheric CO2 Forecasting

Weekly atmospheric CO2 measurements from Mauna Loa, 1958–2001 (statsmodels CO2 dataset). Objective: forecast next-week concentration using historical observations.

Source: https://www.statsmodels.org/stable/datasets/generated/co2.html

## Run
Install requirements, open analysis.ipynb and run all cells. results.csv contains computed outputs.

## Interpretation and limitations
The metrics compare forecasting approaches on the same observed weeks. Persistence is a meaningful benchmark because CO2 changes gradually. The lowest test MAE is descriptive, not an independently validated model selection result. Missing readings, seasonal variation and historical coverage limit generalization. This is not an electricity-demand forecast.