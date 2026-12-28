# Bioactive Outcome ML Exploration

Synthetic-data learning project built to prepare for the Numi internship. Not production or employer work.

## Problem
Trained interpretable models predicting experiment outcomes from composition and process features, with honest cross validation instead of headline accuracy alone.

## Approach
- Applied SHAP style feature attribution to show which inputs drive predictions, keeping scientists in control of experimental decisions.
- Flagged out of distribution inputs where predictions should not be trusted, a necessary guardrail for early stage biotech data.

## Architecture
```mermaid
flowchart LR
 A[Synthetic records] --> B[Validation and deduplication]
 B --> C[Grouped analytics]
 C --> D[Summary and flags]
 B --> E[Monitoring: flagged rate]
```

## Run
`python3 main.py` and `python3 -m pytest -q`

## Metrics and monitoring
Accepted count, flagged identifiers, per-group count, total and mean. In production: freshness, flagged rate, latency and drift alerts.
