(no subject)
Inbox

raffaela Toro <tororaffaela6@gmail.com>
10:27 AM (0 minutes ago)
to me

# NYC 311 Service Request & Infrastructure ELT Pipeline

End-to-end ELT data pipeline ingesting daily NYC 311 service requests via Python & Airflow into AWS S3 and Snowflake, transformed with dbt into a star schema.

## Architecture
`NYC Open Data 311 API` ➔ `Python & PySpark` ➔ `AWS S3 (Parquet)` ➔ `Snowflake (Raw)` ➔ `dbt (Staging & Marts)`

## Project Structure
```text
nyc-311-pipeline/
├── airflow/
│ ├── dags/
│ │ └── nyc_311_elt_dag.py # Orchestrates API fetch -> S3 -> Snowflake -> dbt
│ └── docker-compose.yml # Local Airflow setup
├── src/
│ ├── extract_311.py # Pulls daily NYC 311 JSON via API & saves Parquet
│ └── spark_clean.py # PySpark deduplication & schema enforcement
├── dbt_project/
│ ├── models/
│ │ ├── staging/
│ │ │ └── stg_311_requests.sql # Standardizes timestamps, boroughs, agency codes
│ │ ├── intermediate/
│ │ │ └── int_resolution_times.sql # Calculates open-to-close duration in hours
│ │ └── marts/
│ │ ├── fct_service_requests.sql # Core fact table
│ │ ├── dim_agencies.sql # Agency lookup dimension
│ │ ├── dim_locations.sql # Borough / ZIP / community board dimension
│ │ └── mart_borough_sla.sql # Aggregated SLA compliance by complaint type
│ └── models/schema.yml # 18 tests (unique, not_null, accepted_values)
├── requirements.txt
└── README.md
```

## Tech Stack
* **Orchestration:** Apache Airflow (Dockerized)
* **Ingestion & Processing:** Python (`requests`, `pandas`), PySpark
* **Cloud Storage & Warehouse:** AWS S3, Snowflake
* **Transformation & Testing:** dbt (Star Schema modeling + 18 data quality tests)

## Quick Start
1. Clone the repository:
```bash
git clone https://github.com
cd Nyc-311-pipeline
```
2. Configure environment variables for AWS S3 and Snowflake in `.env`.
3. Start Airflow via Docker Compose:
```bash
docker-compose up -d
```
4. Run dbt transformations and tests:
```bash
cd dbt_project && dbt run && dbt test
```

