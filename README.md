# COVID-19 Reporting Pipeline on Azure Data Factory

End-to-end ETL pipeline built on Azure that ingests ECDC COVID-19 data, transforms it, and loads it into Azure SQL for reporting.

## Architecture
ECDC source → **Ingest** → ADLS Gen2 (raw) → **Process** (Mapping Data Flows) → ADLS Gen2 (processed) → **Sqlize** → Azure SQL Database

[Add architecture diagram screenshot: docs/architecture.png]

## Services used
- Azure Data Factory (pipelines, Mapping Data Flows, triggers)
- Azure Data Lake Storage Gen2
- Azure SQL Database
- GitHub (source control for ADF)

## Pipelines
| Folder | Pipelines |
|---|---|
| Ingest | `pl_ingest_ecdc_data`, `pl_ingest_population_data` |
| Process | `pl_process_cases_and_deaths_data`, `pl_process_hospital_admissions_data` |
| Sqlize | `pl_sqlize_cases_and_deaths_data`, `pl_sqlize_hospital_admissions_daily_data` |

## Orchestration
- `tr_ingest_ecd_data` (tumbling window, 24h) runs first.
- Process triggers depend on ingest; sqlize triggers depend on their process trigger.
- `tr_ingest_population_data` is a storage event trigger that fires when a file lands in storage.

## Problems solved
- **Backfill pile-up:** an old start date with a 15-minute recurrence created many windows at once. Fixed by recreating the trigger with a 24h recurrence, max concurrency 1 and retries.
- **Immutable settings:** tumbling window recurrence can't be edited, so I deleted and recreated the triggers.
- **Stuck dependency:** a sqlize window waited on a recreated process trigger. Fixed by re-adding the dependency.
- **Spark write failures:** parallel runs wrote to the same sink folder. Fixed by limiting concurrency.

## Screenshots
See the `docs/` folder: pipelines, triggers, Monitor runs.

## Notes
Built as a personal project . Secrets are not stored in this repo.
