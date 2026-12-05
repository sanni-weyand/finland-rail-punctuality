# finland-rail-punctuality
Portfolio Project

End-to-end batch data pipeline that turns Finnish rail data from Digitraffic into a punctuality dashboard.

<!-- Add a dashboard screenshot here once it exists -->

## What it answers

- Average delay by station, line and month
- Share of trains on time
- How punctuality changes in winter
- Cancellation rates

## Architecture

<!-- Add the architecture diagram image here -->

Digitraffic REST API -> raw JSON on S3 -> DuckDB (dev) / Snowflake (prod) -> dbt (staging, star schema) -> Dagster -> Streamlit

## Tech stack

| Layer | Tool | Why |
|---|---|---|
| Ingestion | Python (`requests`) | <reason> |
| Raw storage | AWS S3 | <reason> |
| Warehouse | DuckDB (dev), Snowflake (prod) | <reason> |
| Transformation | dbt | Tested, documented SQL models |
| Orchestration | Dagster | <reason> |
| Dashboard | Streamlit | <reason> |
| CI | GitHub Actions | <reason> |

## Data model

Star schema: a stop-event fact table with station, date and train dimensions.
See [docs/schema.md](docs/schema.md).

## Design decisions

- <decision and one-line reason>
- <decision and one-line reason>

More in [docs/decisions.md](docs/decisions.md).

## How to run

```bash
# prerequisites: <Python version>, <Docker>, <accounts needed>
git clone <repo url>
cd finland-rail-punctuality
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # fill in your values
# <commands to run extract, dbt and dashboard>
```

## Testing and data quality

- <what pytest covers>
- <what dbt tests cover>
- <what CI runs>

## Cost

<short note on how the project is run cheaply>

## Data source and attribution

Train data from [Digitraffic](https://www.digitraffic.fi/en/), provided by Fintraffic under the CC BY 4.0 license. <Check the Digitraffic docs for their preferred attribution wording and use it here.>

## License

<your code license>

## Limitations and next steps

- <honest limitation>
- <planned improvement>
