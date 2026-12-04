# Chennai Metro Ridership Analysis & Phase 2 Demand Forecasting

Data pipeline that cleans and feature-engineers Chennai Metro Rail Limited (CMRL) ridership data — built to lay the groundwork for predicting demand at **Phase 2 stations before they even open**.

## Why this project

Chennai Metro's Phase 2 expansion adds **134 new stations** across corridors that are currently under construction. None of them have ridership history, which means CMRL and CUMTA have no data-backed way to plan train frequency, feeder-bus routes, parking, or fare-media kiosks before launch day.

This project turns raw operational data from Phase 1 into a clean, feature-rich dataset that can be used to forecast how these upcoming stations will actually perform — instead of planning on guesswork.

## What's in here

- **`data/raw/`** — daily station-wise boarding counts, hourly system ridership, 39 months of monthly system trends, ticket-mix data (tokens, cards, NCMC, QR, UPI), station geojson + alignment maps, and 5-dimensional urban catchment features (population density, nearby POIs, bus connectivity) for all 134 stations
- **`data/processed/`** — cleaned, feature-engineered hourly ridership dataset, ready to feed into a model
- **`notebooks/01_data_understanding.ipynb`** — the full analysis pipeline

## Key Insights

**Ridership has a clear two-peak pattern** — mornings (7–8 AM) and evenings (5–6 PM) consistently see almost 2x the ridership of the rest of the day. This is exactly the kind of signal a demand model needs to size train frequency correctly for new stations.

![Hourly ridership pattern](assets/hourly_ridership_pattern.png)

**Digital ticketing is taking over** — NCMC card ridership has grown from near-zero in Apr-23 to roughly half of total monthly ridership by 2026, while overall system traffic has grown steadily too. Fare-media planning for Phase 2 stations needs to assume NCMC-first, not token/QR-first.

![Monthly ridership and NCMC adoption](assets/monthly_trend_ncmc.png)

**Not all Phase 2 stations are equal** — using the catchment features (population density, POIs, bus connectivity), the benchmark model predicts some upcoming stations like Adyar Junction and Greenways Road will see 2–3x the ridership of others. That's a direct input for where CMRL should prioritize feeder-bus routes and parking first.

![Top 10 Phase 2 stations by predicted ridership](assets/phase2_predicted_ridership.png)

## How it was built

1. **Data Understanding** — audited every raw file: schema, dtypes, row counts, date coverage
2. **Quality Check** — flagged missing values, duplicate date-hour rows, invalid hours, negative boarding counts
3. **EDA** — hourly and day-of-week ridership curves, peak vs off-peak split, IQR-based outlier detection, correlation between system variables
4. **Cleaning** — deduplicated records, fixed data types, confirmed full date-hour coverage
5. **Feature Engineering** — weekday/weekend flags, time-of-day buckets, peak-hour and rush-hour indicators, cyclical hour encoding (sin/cos) for model-readiness

**Stack:** Python, pandas, numpy, matplotlib, Jupyter

## Impact

- Gives CMRL/CUMTA a reusable, clean foundation to forecast ridership for stations that don't exist in operation yet
- Supports real planning decisions — train frequency, feeder-bus allocation, fare-media rollout — ahead of Phase 2 going live
- The repo already includes benchmark ridership-potential predictions for Phase 2 stations; this pipeline is the first step toward building a model that improves on that benchmark using the catchment features

## Future scope

- Train a demand-forecasting model (gradient boosting / regression) on the catchment features to predict per-station ridership for each Phase 2 station, and validate against the existing benchmark predictions
- Build a simple dashboard — pick a Phase 2 station, see projected daily ridership with a confidence range
- Add external signals (weather, nearby events, fuel prices) to sharpen forecast accuracy
- Reuse the same pipeline for Phase 3 once it's announced
