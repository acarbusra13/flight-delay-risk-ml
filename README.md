#Flight Delay ML

A machine learning and root-cause analysis project designed to classify flight delay risks and prioritize delay causes for operational decision support.

## Project Overview
- **Data Source:** U.S. BTS (Bureau of Transportation Statistics) — July 2025 flight dataset (~631k rows)
- **Model:** Random Forest classifier built with target leakage prevention
- **Risk Bands:** Prediction probabilities mapped to **High / Medium / Normal** operational risk bands
- **Root-Cause Analysis:** Pareto analysis of delay drivers (visualizing distributions such as `LateAircraftDelay`)

## Repository Contents
- `flight_delay_risk_ml.ipynb` — Data preparation, leakage-free feature engineering, modeling, and evaluation notebook
- `pareto_gecikme.png` — Pareto chart of delay causes
- `README.md` — Scope and methodology summary

## Data & Scope Notes
- Raw CSV files are excluded from the repository due to file size.
- This is a prototype built on public BTS data; it does not represent an airline's internal operational data or a production system.

## Next Steps
- Out-of-time validation using temporal splits and an additional month/period
- Decision threshold (`threshold`) and false-alarm vs. missed-delay cost analysis
- Lightweight decision-support interface (e.g., Streamlit)

## Key Visualization

### Pareto Analysis of Flight Delay Causes

![Pareto Analysis](pareto_gecikme.png)

