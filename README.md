**Data engineer** · Google Cloud, BigQuery, Snowflake, Python, SQL, dbt

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/anastasiia-kukhar-mm7mm1)

I build data platforms end to end: ingestion from ad platforms and SaaS APIs, warehouse modelling,
orchestration, CI/CD and monitoring.

**Recent work: reporting platform for a media agency.** I designed and built it, then migrated it
off a legacy GCP project while the client dashboards kept running.

- 45 Cloud Functions and 8 Cloud Run jobs pulling Google Ads, DV360, CM360, Meta, TikTok,
  a regional ad network and Google Sheets
- BigQuery: 150 bronze, silver and gold tables, ~2.4 billion rows, 50+ SQL models
- Old and new pipelines ran side by side; ~90 table pairs were reconciled before the cut-over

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
