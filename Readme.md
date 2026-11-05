# OSS Health Tracker

A daily data product that scores the health of open-source GitHub repos,
so engineers can compare libraries before adopting them.

**Status:** 🚧 Phase 0: exploring raw data

## Planned stack
GH Archive → MinIO (bronze/silver/gold) → PySpark → dbt-duckdb → Metabase + FastAPI, orchestrated by Airflow.

## Progress log
See [LOG.md](Log.md)
