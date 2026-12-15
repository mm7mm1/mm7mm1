## Data Engineer

I design, build and operate data platforms on Google Cloud and Snowflake. My work spans API ingestion, warehouse modelling and production migrations.

I focus on what happens when a source revises last month’s data, a scheduled run fails or two warehouses disagree. My projects show how I handle backfills, recover failed loads and verify the results.

**Python · SQL · BigQuery · Snowflake · dbt**

### Selected projects

| Project | Engineering focus |
|---|---|
| [adtech-data-platform](https://github.com/mm7mm1/adtech-data-platform) | Recovering missed runs and preserving valid data when an ad account fails to load |
| [brand-pulse](https://github.com/mm7mm1/brand-pulse) | Shared dbt models for DuckDB, BigQuery and Snowflake with [cross-warehouse checks](https://github.com/mm7mm1/brand-pulse/blob/main/docs/reconciliation.md) |
| [zoho-bq-sync](https://github.com/mm7mm1/zoho-bq-sync) | Committing CRM changes and sync checkpoints in one BigQuery transaction |
| [client-portal-api](https://github.com/mm7mm1/client-portal-api) | Enforcing organization-specific roles with FastAPI and Keycloak |

### Production migration

I built and later migrated a media agency’s reporting platform on Google Cloud. Its BigQuery warehouse held **~2.4 billion rows across 150 tables**. I ran both pipelines in parallel and reconciled about 90 pairs of bronze tables before cutover. Client dashboards stayed online throughout.

[Migration case study and synthetic demo](https://github.com/mm7mm1/adtech-data-platform/blob/main/docs/migration.md)

**SnowPro® Core Certification (COF-C03)** · [LinkedIn](https://www.linkedin.com/in/anastasiia-kukhar-mm7mm1)
