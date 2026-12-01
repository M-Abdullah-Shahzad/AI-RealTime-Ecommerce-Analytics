# E-commerce Customer Analytics and Streaming Demo

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python) ![Streamlit](https://img.shields.io/badge/Dashboard-Streamlit-FF4B4B) ![Kafka](https://img.shields.io/badge/Streaming-Kafka-black) ![Spark](https://img.shields.io/badge/Processing-Spark-E25A1C) ![CI](https://github.com/M-Abdullah-Shahzad/AI-RealTime-Ecommerce-Analytics/actions/workflows/ci.yml/badge.svg)

A Python analytics project exploring the **Online Retail II** transaction dataset through batch processing, RFM customer segmentation, an exploratory inactivity classifier, association-rule recommendations and a separate Kafka/Spark streaming demonstration.

> **Scope:** The Streamlit dashboard reads generated batch CSV files; it is not connected to the Kafka stream. This is an educational project, not a production retail platform.

## Implemented components

| Component | Purpose |
|---|---|
| Batch processing | Data cleaning and feature creation |
| EDA / visualization | Sales, product, country and time-based analysis |
| RFM analysis | Recency, frequency and monetary customer segmentation |
| Churn model | Exploratory Random Forest inactivity classifier |
| Insights | Rule-based descriptive business insights |
| Recommendations | Apriori itemsets and association rules |
| Streaming demo | Kafka producer and Spark Structured Streaming consumer |
| Dashboard | Streamlit views of precomputed batch outputs |

## Architecture

### Batch analytics

```mermaid
flowchart TD
 A[Online Retail II CSV] --> B[Batch cleaning and features]
 B --> C[Clean transaction data]
 C --> D[RFM analysis]
 C --> E[EDA and visualization]
 D --> F[Inactivity model]
 D --> G[Business insights]
 C --> H[Apriori recommendations]
 E --> I[Generated outputs]
 F --> I
 G --> I
 H --> I
 I --> J[Streamlit dashboard]
```

### Separate streaming demonstration

```mermaid
flowchart LR
 A[Clean transaction CSV] --> B[Kafka producer]
 B --> C[Kafka topic retail_orders]
 C --> D[Spark Structured Streaming]
 D --> E[Windowed console aggregates]
```

Streaming output is currently printed by the consumer; it is not shown in the dashboard.

## Requirements
- Python 3.9+.
- Java 11+ for Spark streaming.
- Kafka broker for the streaming demo.
- Online Retail II CSV dataset, downloaded separately.

## Dataset setup
Create a local `data/` directory and place the dataset at:

```text
data/online_retail_II.csv
```

The path can be overridden using `RETAIL_DATASET_PATH`. Do not commit source datasets or generated outputs.

## Installation

```bash
git clone https://github.com/M-Abdullah-Shahzad/AI-RealTime-Ecommerce-Analytics.git
cd AI-RealTime-Ecommerce-Analytics
python -m venv .venv
```

Activate:

```powershell
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
```

```bash
# macOS/Linux
source .venv/bin/activate
```

Install:

```bash
pip install -r requirements.txt
```

For development and notebook tools:

```bash
pip install -r requirements-dev.txt
```

Copy `.env.example` to `.env` if configuring dataset path or Kafka broker. Process environment variables take precedence.

## Run batch pipeline

Run from the repository root:

```bash
python batch_processing.py
python visualization.py
python rfm_analysis.py
python churn_model.py
python ai_insights.py
python recommendation.py
streamlit run dashboard.py
```

Run the batch scripts before launching the dashboard because it reads generated files from `outputs/`.

## Run Kafka and Spark demo
Start Kafka and configure `KAFKA_BROKER`. In separate terminals, start the consumer before the producer:

```bash
python spark_streaming.py
python producer.py
```

The producer replays historical transactions; this is not a live integration with an online store.

## Docker Compose

```bash
docker compose up --build
```

Open `http://localhost:8501`. Stop services with:

```bash
docker compose down
```

## Validation and test cases

Run the same checks used by the GitHub Actions workflow:

```bash
python -m compileall -q .
python -m pytest -q
```

The CI workflow runs compilation and pytest on pushes and pull requests to `main`. Suggested data/integration checks:

| Test | Expected result |
|---|---|
| Dataset path | Missing dataset produces a clear error |
| Batch cleaning | Cleaned transaction output is generated |
| RFM | Customer-level RFM output is generated |
| Churn model | Model trains on the documented feature/label split |
| Recommendations | Frequent itemsets/rules are produced |
| Dashboard | Loads generated outputs |
| Kafka producer | Events are published to configured topic |
| Spark consumer | Windowed aggregates appear in console |

## Modelling limitations
The inactivity label is defined as no purchase in the final 90 days of the observed dataset. This is retrospective classification, not a validated future-churn forecast. Recency is excluded from Random Forest inputs because it defines the label. A future prediction model needs a historical feature cutoff, a future label window and time-based validation. No business ROI claim is made.

## Repository hygiene
Do not commit datasets, credentials, local environments, generated charts, logs or trained model artifacts unless intentionally versioned.

## License
See repository for licensing terms.
