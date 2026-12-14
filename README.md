**Data engineer** · Google Cloud, BigQuery, Python, SQL, dbt

I designed and built the reporting data platform of a media agency, then migrated it off a legacy
GCP project while the client dashboards kept running. I owned the architecture, every collector,
the silver and gold models, CI/CD, monitoring and the migration.

- 45 Cloud Functions and 8 Cloud Run jobs on 71 schedules, pulling Google Ads, DV360, CM360, Meta,
  TikTok, a regional ad network and Google Sheets
- BigQuery: 150 bronze, silver and gold tables, ~2.4 billion rows, 50+ SQL models
- Old and new pipelines ran side by side; ~90 bronze table pairs were reconciled before the cut-over
- 155 merged pull requests in five months; CI deploys only the packages a change reaches

**Selected work**

- [**adtech-data-platform**](https://github.com/mm7mm1/adtech-data-platform) - that platform's
  architecture, rebuilt from scratch on synthetic data: rolling-window rewrites, failed accounts
  skipped instead of cleared, models swapped in only after their checks pass
- [**zoho-bq-sync**](https://github.com/mm7mm1/zoho-bq-sync) - CRM to BigQuery sync whose checkpoint
  commits in the same transaction as the data; versioned MERGE, drift-safe pagination, additive
  schema evolution
- [**brand-pulse**](https://github.com/mm7mm1/brand-pulse) - one dbt project on DuckDB and BigQuery
  over a parquet lake, GCP managed with Terraform
- [**client-portal-api**](https://github.com/mm7mm1/client-portal-api) - multi-tenant FastAPI backend:
  Keycloak for identity, authorization owned by the app and scoped per organization
