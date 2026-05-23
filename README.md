# ✈️ Global Civil Aviation Disruption Analysis — Iran-US Conflict 2026

![Status](https://img.shields.io/badge/Status-In%20Progress-yellow)
![Python](https://img.shields.io/badge/Python-3.x-blue)
![Tool](https://img.shields.io/badge/Tool-Jupyter-orange)

## Overview

Analyzing the operational and financial impact of the 2026 Iran-US conflict 
on global civil aviation across seven interconnected datasets covering airline 
losses, flight cancellations, reroutes, airspace closures, airport disruptions, 
and conflict events.

## Key Findings

- Gulf region carriers dominated financial losses, with Saudi Arabian Airlines 
  and Etihad Airways absorbing the highest absolute losses combined with revenue 
  loss percentages above 35%.
- Two distinct damage mechanisms emerged by geography: Gulf carriers suffered 
  through high-value route cancellations, while long-haul international carriers 
  accumulated costs through rerouting around closed airspace.
- The Middle East absorbed 16,621 disrupted flights, nearly 13x more than South 
  Asia, the second most impacted region.
- Iraq recorded the longest total airspace closure duration (~680 hours), 
  reflecting its role as a critical transit corridor between Iran and the 
  Mediterranean.
- K-Means clustering identified three distinct airline disruption profiles, 
  revealing that financial loss magnitude is not solely driven by cancellation 
  volume but by route value per flight.

## Tools

- Python, pandas, NumPy, matplotlib
- scikit-learn (K-Means clustering, Linear Regression)
- Jupyter Notebook

## Dataset

7 CSV files covering the 2026 Iran-US conflict period (synthetic dataset):
- `airline_losses.csv`
- `airline_losses_estimate.csv`
- `airport_disruptions.csv`
- `airspace_closures.csv`
- `conflict_events.csv`
- `flight_cancellations.csv`
- `flight_reroutes.csv`

## Limitations

- This analysis is based on a synthetic dataset generated to model the 2026 
  Iran-US conflict scenario. Findings should be interpreted as indicative 
  rather than reflective of real-world aviation data.
- `revenue_loss_pct` is a pre-calculated field provided in the dataset. 
  Underlying total revenue figures are not available for verification, so 
  percentage values cannot be independently confirmed.
- The lag effect hypothesis — that conflict events drive cancellations 1-2 
  days after the event rather than on the same day — could not be confirmed 
  with this dataset. The synthetic nature of the data likely limits the 
  day-by-day behavioral resolution needed to detect this effect.
- The regression model (R² = 0.65) is trained and tested on the same 33-airline 
  sample with no train/test split, so R² reflects in-sample fit rather than 
  predictive accuracy on unseen data.

## Future Work

- Validate findings against real-world aviation disruption data from conflict 
  periods to test whether the patterns observed here hold.
- Test the lag effect hypothesis on higher-resolution real-world data where 
  day-by-day behavioral responses to conflict events are more precisely recorded.
- Build a Power BI dashboard to communicate the key findings visually to 
  non-technical stakeholders.
- Expand the feature set for regression by incorporating macroeconomic variables 
  such as fuel prices and currency fluctuations during the conflict period.
