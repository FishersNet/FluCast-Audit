# FluCast Audit

**Calibrated, auditable forecasts of U.S. influenza hospital admissions**
Independent research project · PropEdge Research · 2026–27 respiratory season

## Research question

How well do public probabilistic forecasts of flu hospital admissions hold up in each state,
especially around turning points (onset, peak, decline)? Can a lightweight, transparent model
with a tamper-evident forecast log match or beat the CDC FluSight ensemble?

## Why it matters

Hospitals and health departments plan beds, staffing and messaging from these forecasts.
Forecast accuracy is known to drop during rapid changes in admissions, which is exactly when
decisions matter most. This project measures that gap state by state and tests ways to close it.

## Data (all free and public)

| Source | Used for |
|---|---|
| CDC NHSN weekly hospital admissions (laboratory-confirmed influenza) | Ground truth ("settlement") |
| FluSight forecast hub (GitHub) | Every submitted model's quantile forecasts, including the CDC ensemble |
| CDC FluView / NSSP emergency department visit percentages | Leading indicators |
| Delphi Epidata API (CMU) | Historical seasons and data revisions |

## Methods

1. **Ingest pipeline.** Weekly pulls of observed admissions and all hub forecasts, versioned
   so that data revisions ("backfill") are kept, not overwritten.
2. **Forecast log.** Every forecast this project makes is hashed and timestamped before the
   target week is observed, so out-of-sample performance can be checked independently.
3. **Model.** A small ensemble (time-series baseline + ED-visit leading-indicator model),
   producing quantile forecasts 1–4 weeks ahead for 50 states, DC and national.
4. **Scoring.** Weighted interval score (WIS), prediction-interval
