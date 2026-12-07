# Finland Rail Punctuality Pipeline

Portfolio data engineering project using Digitraffic rail data (https://rata.digitraffic.fi/api/v1). Data is CC BY 4.0: keep attribution in the README and dashboard.

## Stack
Python 3.11+, requests, DuckDB (dev), Snowflake (prod), dbt, Dagster, Docker, pytest, GitHub Actions.

## Layout
- extract/       ingestion scripts (raw JSON per day)
- dbt/           models (staging, reporting) and tests
- orchestration/ Dagster code
- infra/         Terraform
- docs/          plan.md, schema.md, decisions.md (read these first)

## Rules
- Always send the Digitraffic-User header (project name) and handle HTTP 429 with backoff.
- Raw files are immutable: never edit them; always store an ingestion timestamp.
- Every dbt model needs tests (unique, not_null, relationships where relevant).
- Keep models adapter-agnostic so DuckDB and Snowflake both work.
- No secrets in the repo. Use environment variables and .env.example.
- Check the Digitraffic docs before using an endpoint; do not guess fields.

## Commands
- Run extract: python -m extract.run --date YYYY-MM-DD
- Run tests: pytest
- dbt: cd dbt && dbt build

## Workflow
- Small commits, one change per commit.
- Update docs/decisions.md when making a design choice and say why.
- Ask before adding paid services or new dependencies.
