# Technical Walkthrough — E-commerce Analytics and Streaming Demo

This note documents the engineering decisions, data assumptions and known limitations behind the repository. It is intended as a technical design reference.

## Problem and scope

The project demonstrates a reproducible analytics workflow over Online Retail II transactions: data cleaning, customer-level aggregation, descriptive segmentation, exploratory inactivity classification, product association analysis and a separate Kafka/Spark streaming exercise.

The Streamlit dashboard consumes generated batch CSV files. It is not currently connected to the Kafka/Spark stream.

## Data source and preparation

The pipeline expects the Online Retail II CSV at `data/online_retail_II.csv`. The dataset is not committed. The cleaning stage normalizes selected column names, removes records without customer IDs, filters cancelled invoices and invalid quantities/prices, removes duplicates, parses dates and creates line revenue as quantity multiplied by unit price.

## Customer analytics

RFM aggregates are descriptive:
- **Recency:** days since the most recent observed purchase.
- **Frequency:** transaction-row count used as a purchase-frequency proxy.
- **Monetary:** total observed customer spend.

These are dataset-derived summaries, not causal explanations of customer behaviour.

## Historical inactivity classifier

The current Random Forest experiment labels a customer inactive when no purchase occurs in the final 90 days of the observed dataset. This is a retrospective classification task, not a validated forecast of future churn.

The same end-of-period recency value directly defines the label. Therefore, **Recency is deliberately excluded from model inputs** to avoid direct target leakage. The remaining customer aggregates are still calculated over the full observed period, so the experiment must not be presented as a prospective model. A future-facing churn model needs a historical feature cutoff, a later outcome window and chronological evaluation.

## Streaming demonstration

The producer replays historical cleaned transactions to the Kafka topic `retail_orders`. Spark Structured Streaming consumes the messages and calculates windowed aggregates. Current output is printed by the consumer; it is not persisted to the dashboard. This is a streaming technology demonstration, not a live checkout integration.

## Recommendation and insight methods

Apriori generates frequent itemsets and association rules. Support, confidence and lift describe co-occurrence patterns; they do not establish causation. The insight module uses deterministic rules and descriptive statistics, not an LLM.

## Validation

Run the repository checks from the root:

```bash
python -m compileall -q .
python -m pytest -q
```

The GitHub Actions workflow runs Python compilation and pytest on pushes and pull requests to `main`.

## Known limitations

- The inactivity target is retrospective and not a future churn forecast.
- The dashboard is batch-driven.
- Kafka events replay historical data.
- Streaming aggregates are not persisted to the dashboard.
- Dataset and generated artifacts must be supplied/generated locally.
- No measured revenue impact, £9.2M opportunity or production ROI is claimed by this repository.
