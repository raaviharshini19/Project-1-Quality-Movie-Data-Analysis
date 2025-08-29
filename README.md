# Project-1-Quality-Movie-Data-Analysis
Project 1: Quality Movie Data Analysis
process and Ingest Only Quality Movies into Redshift Data Warehouse

# Tech Stack
- Amazon S3
- AWS Glue (Crawler, Catalog, Data Quality, Low Code ETL)
- Amazon Redshift
- Amazon EventBridge
- Amazon SNS

# Architecture Flow
1. Upload raw movie data to **S3**.
2. Use **Glue Crawler** to detect schema and register in **Glue Catalog**.
3. Run **Glue Data Quality** rules to filter *quality* movies.
4. Transform data with **Glue ETL** (low-code).
5. Load curated data into **Redshift** tables.
6. Schedule jobs using **EventBridge**.
7. Send pipeline success/failure notifications using **SNS**.


## 🛠️ Steps to Run
1. Create S3 bucket & upload data .
2. Run Glue crawler .
3. Apply Data Quality rules.
4. Run ETL Job .
5. Load final data into Redshift .
6. Schedule with EventBridge & set up SNS alerts.

---
