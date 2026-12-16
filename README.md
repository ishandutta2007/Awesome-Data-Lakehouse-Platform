# Awesome-Data-Lakehouse-Platform

## Top Data Lakehouse Platform Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Open ACID Table Formats (Iceberg, Delta, Hudi), Distributed SQL Query Engines, Open Lakehouse Catalogs, Streaming Ingestion & Sovereign Storage*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Data Lakehouse Platforms**. These platforms unite the low-cost, open-format scalability of cloud object storage with the ACID transactional guarantees, schema enforcement, time travel, governance, and high-concurrency SQL/AI performance of enterprise data warehouses.



**Examples** include Databricks Lakehouse Platform, Snowflake, Microsoft Fabric, Google BigQuery, Dremio Cloud, Starburst Galaxy, Amazon Redshift, Cloudera Data Platform, Teradata VantageCloud, and MotherDuck (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for open ACID lakehouse table formats (`Apache Iceberg`, `Delta Lake`, `Apache Hudi`, `Apache Paimon`), distributed & in-process SQL query engines (`Trino`, `Presto`, `DuckDB`, `StarRocks`, `Apache Doris`, `ClickHouse`), open REST & federated lakehouse catalogs (`Apache Polaris`, `Unity Catalog OSS`, `Project Nessie`, `Apache Gravitino`), and distributed compute & S3 storage engines (`Apache Spark`, `Apache Flink`, `MinIO`, `LakeFS`) — ideal for data architects, platform engineers, and analytics teams building open, zero-lock-in lakehouses.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform | Description | Starting Price | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- |
| **[Databricks Lakehouse Platform](https://databricks.com)** | Unified cloud lakehouse platform combining Apache Spark, Delta Lake, Unity Catalog governance, Databricks SQL, Mosaic AI, and Lakehouse Apps on open cloud object storage. | $0.07/DBU (AI Functions/Model Serving); $0.15/DBU (Jobs/Data Engineering); $0.22/DBU (SQL Classic) | 28-day (4-week) free trial with up to $400 in usage credits; also offers a forever-free Free Edition (1 serverless workspace with usage caps) |
| **[Snowflake AI Data Cloud](https://snowflake.com)** | Multi-cloud elastic data warehouse and lakehouse platform featuring separated storage and compute, native Apache Iceberg tables, Snowpark, Cortex AI, and zero-copy Data Sharing. | $2.00/credit (Standard Edition, on-demand US regions) | 30-day free trial with $400 in free usage credits |
| **[Microsoft Fabric](https://microsoft.com)** | All-in-one SaaS analytics and lakehouse platform built around OneLake (open Parquet/Delta), Synapse Data Engineering, Real-Time Intelligence, Power BI, and Copilot. | $0.36/hour ($0.18/CU-hour for F2 capacity, ~$262.80/month continuous) | 60-day free trial (provisioned with F4 or F64 capacity) |
| **[Google BigQuery (BigLake)](https://google.com)** | Serverless, petabyte-scale data warehouse and lakehouse engine uniting BigLake Apache Iceberg tables, BigQuery ML, Vertex AI, and multi-cloud Omni querying. | $6.25/TiB queried (On-Demand US regions) | Forever-free monthly tier: 1 TiB of query processing/month and 10 GiB of active logical storage/month |
| **[Dremio Cloud](https://dremio.com)** | Self-service Apache Iceberg lakehouse platform featuring Apache Arrow acceleration, automated Reflections query caching, Git-like Nessie catalog management, and semantic views. | $0.20/DCU ($6.40/hour for XS 32-DCU engine) | Forever-free Cloud Standard tier: capped at Small (S) engines, 200 tables, 1,000 views, and 10 users |
| **[Starburst Galaxy](https://starburst.io)** | Fully managed distributed SQL and Iceberg lakehouse platform powered by Trino enabling federated queries and cross-cloud analytics without data movement. | $0.50/credit (Pro tier) | 30-day Enterprise free trial with $500 in compute credits; downgrades to forever-free tier (max 3 active free clusters) |
| **[Amazon Redshift](https://amazon.com)** | Cloud data warehouse and lakehouse analytics service integrating directly with Amazon S3 open table formats (Redshift Spectrum), zero-ETL database syncs, and SageMaker AI. | $0.375/RPU-hour ($1.50/hour minimum for 4 RPUs Serverless) | 90-day free trial with $300 in Serverless usage credits for new accounts |
| **[Cloudera Data Platform (CDP)](https://cloudera.com)** | Hybrid and multi-cloud enterprise data lakehouse platform integrating Apache Iceberg, Spark, Hive, Impala, NiFi, and Ranger security across on-premises and cloud infrastructure. | $0.07/CCU-hour (Public Cloud Data Engineering base rate) | 60-day free trial for CDP Private Cloud Base; 5-day to 60-day guided Test Drives for select Public Cloud services |
| **[Teradata VantageCloud](https://teradata.com)** | Enterprise hybrid and multi-cloud analytics and lakehouse platform uniting high-concurrency SQL, ClearScape Analytics AI/ML, and open object-store integration. | $4.80/hour (public cloud rate card); $23/TB-month storage | 30-day web-based Vantage Trial sandbox preloaded with sample datasets (no credit card required) |
| **[MotherDuck](https://motherduck.com)** | Serverless cloud data warehouse and lakehouse built around open-source DuckDB enabling hybrid local-and-cloud SQL execution, instant Parquet/Iceberg querying, and easy sharing. | $250/month (Business Plan + usage; Pulse compute ~$0.60/hour) | Forever-free Lite Plan: 10 CU-hours/month (Pulse), 10 GB storage/month, 3 internal users, 2 service accounts |



## Open-Source GitHub Projects



- **[Apache Iceberg](https://github.com)**  

  The industry-standard open table format for huge analytic datasets bringing ACID transactions, hidden partitioning, schema evolution, and time travel to S3/GCS/ADLS object storage.



- **[Delta Lake](https://github.com)**  

  Open-source ACID transactional storage layer for data lakes providing time travel, Liquid Clustering, unified batch/streaming reads and writes, and multi-engine interoperability.



- **[Trino](https://github.com)**  

  High-performance distributed SQL query engine engineered for fast interactive analytics across Iceberg/Delta data lakes and federated relational/NoSQL databases.



- **[DuckDB](https://github.com)**  

  Blazing-fast in-process analytical SQL database serving as the premier single-node lakehouse engine for querying Parquet, Iceberg, Delta, and S3 files at memory bandwidth speeds.



- **[Apache Spark](https://github.com)**  

  The foundational unified analytics engine for large-scale data engineering, distributed SQL, streaming processing, and machine learning across cloud lakehouses.



- **[StarRocks](https://github.com)** & **[Apache Doris](https://github.com)**  

  Next-generation MPP analytical databases and lakehouse query accelerators delivering sub-second BI concurrency over Apache Iceberg, Hudi, Delta Lake, and Hive tables.



- **[Apache Polaris (Incubating)](https://github.com)**  

  Vendor-neutral open-source catalog implementation for Apache Iceberg supporting the Iceberg REST Catalog protocol, credential vending, and fine-grained RBAC.



- **[Unity Catalog (Open Source)](https://github.com)**  

  Open, multi-modal catalog for data and AI governing tabular datasets (Delta, Iceberg, UniForm), unstructured files, AI functions, and Delta Sharing across compute engines.



- **[Apache Hudi](https://github.com)**  

  Open-source transactional data lake platform specializing in streaming upserts, incremental data processing, record-level indexing, and automated table compaction.



- **[Apache Paimon](https://github.com)**  

  Lakehouse storage format built for real-time streaming updates and high-throughput Flink/Spark CDC ingestion with primary-key LSM-tree merges.



- **[Project Nessie](https://github.com)**  

  Git-like transactional catalog for Apache Iceberg enabling multi-table atomic commits, zero-copy data branching, tagging, and CI/CD isolation across lakehouse tables.



- **[Apache Gravitino](https://github.com)**  

  High-performance federated metadata lake managing relational, lakehouse (Iceberg/Hudi/Paimon), messaging, and AI/fileset catalogs under a single unified namespace.



- **[ClickHouse](https://github.com)**  

  Ultra-fast open-source columnar OLAP database capable of real-time ingestion and sub-second analytical SQL queries over trillions of rows and S3 Iceberg/Parquet tables.



- **[Presto (PrestoDB)](https://github.com)**  

  Distributed SQL query engine created at Meta for low-latency, interactive ad-hoc analytics over petabyte-scale data lakes and heterogeneous data sources.



- **[MinIO](https://github.com)** & **[LakeFS](https://github.com)**  

  High-performance Kubernetes-native S3 object storage (`MinIO`) paired with Git-like data version control (`LakeFS`) for sovereign, reproducible lakehouse storage.



- **[Apache Flink](https://github.com)**  

  Stateful stream-processing framework powering continuous real-time lakehouse ingestion, streaming ETL, and event-driven analytics pipelines.



- **[Apache XTable (formerly OneTable)](https://github.com)**  

  Omnidirectional metadata translator providing zero-copy interoperability across Apache Iceberg, Delta Lake, and Apache Hudi table formats.



- **[Apache DataFusion](https://github.com)**  

  Extensible, high-speed query execution engine written in Rust on top of Apache Arrow, powering modern cloud-native lakehouse engines and custom analytical systems.



### Additional Strong Open-Source Options



- **[dbt Core](https://github.com)** and **[SQLMesh](https://github.com)** for modular SQL transformations, testing, and Virtual Data Environments atop lakehouse engines.

- **[Apache Arrow & Parquet](https://github.com)** as the universal open columnar in-memory and storage standards underpinning the modern lakehouse ecosystem.

- **[Apache Superset](https://github.com)** and **[Metabase](https://github.com)** for self-service BI dashboards and SQL exploration directly over Trino, StarRocks, ClickHouse, and DuckDB.

- **[DataHub](https://github.com)** and **[OpenMetadata](https://github.com)** for enterprise data discovery, column-level lineage, and glossary governance.

- **[Airbyte](https://github.com)** and **[Debezium](https://github.com)** for batch ELT and real-time Change Data Capture (CDC) ingestion into lakehouse tables.



**Frameworks for building custom systems**: Combine **MinIO + LakeFS** (S3 object storage & data versioning), **Apache Iceberg / Delta Lake** (open ACID tables), **Apache Polaris / Unity Catalog** (REST catalog & governance), **Trino / StarRocks / DuckDB** (distributed & embedded SQL query engines), **dbt Core / SQLMesh** (transformations), and **Apache Superset** (BI) for a sovereign Data Lakehouse Platform.



## How to Contribute



1. Fork the repo.
