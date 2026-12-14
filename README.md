### Hi, I'm Anastasiia

Data engineer. I designed and built the reporting data platform of a media agency on Google Cloud:
45 Cloud Functions and 8 Cloud Run jobs loading ad-platform data into BigQuery (~2.4 billion rows across its layers),
and migrated it off a legacy GCP project while the client dashboards kept running.

My pipelines fail loudly instead of writing half the data, are safe to rerun, and come with their
design decisions written down, including what each one costs.

#### Projects

| | |
|---|---|
| [adtech-data-platform](https://github.com/mm7mm1/adtech-data-platform) | Bronze/silver/gold reporting pipeline for paid media (Google Ads, Meta, TikTok, DV360, CM360). A from-scratch reimplementation of that production architecture that runs locally on a synthetic ad-tech world |
| [zoho-bq-sync](https://github.com/mm7mm1/zoho-bq-sync) | Zoho CRM to BigQuery incremental sync: checkpoints committed with the data, versioned MERGE, subforms as child tables, additive schema evolution |
| [brand-pulse](https://github.com/mm7mm1/brand-pulse) | Wikipedia pageviews to a parquet lake, a dbt medallion model on DuckDB or BigQuery and a Streamlit dashboard, with Terraform for GCP |
| [client-portal-api](https://github.com/mm7mm1/client-portal-api) | Multi-tenant client portal backend: FastAPI, PostgreSQL, Keycloak (PKCE), organization-scoped roles |

#### Stack

Python, SQL, BigQuery, dbt, DuckDB, Google Cloud (Cloud Run, Cloud Functions, Cloud Scheduler,
Workflows, Secret Manager), Terraform, FastAPI, PostgreSQL, Docker, GitHub Actions
