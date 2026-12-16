<div align="center">

![Awesome Data Lakehouse Platform Banner](assets/banner.svg)

<p>
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/wAwesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=whtte" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Data-Lakehouse-Platform/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Data-Lakehouse-Platform?style=flat-square&color=gold" alt="GitHub_Stars"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Data-Lakehouse-Platform/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Data-Lakehouse-Platform?style=flat-square&color=blue" alt="GitHub Forks"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

</div>

# 🏔️ Awesome Data Lakehouse Platform

## 🌐 Top Data Lakehouse Platform Ecosystem

**Curated List of Enterprise SaaS Lakehouse Platforms & Open-Source GitHub Projects**  
*Focused on Open ACID Table Formats (Apache Iceberg, Delta Lake, Apache Hudi, Apache Paimon), Distributed SQL Query Engines (Trino, DuckDB, ClickHouse, StarRocks), Open Lakehouse Catalogs (Apache Polaris, Unity Catalog, Nessie, Gravitino), Streaming Ingestion & Sovereign Storage*

**Last updated: December 2026**

This repository tracks the leading **cloud data lakehouse SaaS platforms** and **open-source data lakehouse projects**. Modern Data Lakehouse Platforms unite the low-cost, open-format scalability of cloud object storage (S3, GCS, ADLS) with the ACID transactional guarantees, schema enforcement, time travel, governance, and high-concurrency SQL/AI performance of enterprise data warehouses.

Contributions welcome! Open a PR to add or update entries. Keep descriptions factual and link to official sites or repositories.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [📜 Disclaimer](#-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The global **Data Lakehouse Platform** market was valued at approximately **$11.4 billion in 2024** and is projected to reach **$17.1 billion by 2026** (growing at a **20.8%–23.2% CAGR**), fueled by enterprise Generative AI data pipelines and real-time analytics. The sector is **moderately consolidated at the top**—with hyperscalers (AWS, Google Cloud, Microsoft), Databricks, and Snowflake capturing the largest share of platform spend—while remaining **highly fragmented across the open-source ecosystem** of table formats, query engines, catalogs, and ingestion tools.

---

## ☁️ SaaS / Hosted Platforms

*Sorted by company size (annual revenue / valuation, descending).*

| Platform | Description | Company Size (Revenue / Valuation) | Starting Price | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[Amazon Redshift](https://amazon.com)** | Cloud data warehouse and lakehouse analytics service integrating directly with Amazon S3 open table formats (Redshift Spectrum), zero-ETL database syncs, and SageMaker AI. | ~$638B+ annual revenue / ~$2.3T+ market cap (Amazon) | $0.375/RPU-hour ($1.50/hour minimum for 4 RPUs Serverless) | 90-day free trial with $300 in Serverless usage credits for new accounts |
| **[Google BigQuery (BigLake)](https://google.com)** | Serverless, petabyte-scale data warehouse and lakehouse engine uniting BigLake Apache Iceberg tables, BigQuery ML, Vertex AI, and multi-cloud Omni querying. | ~$350B+ annual revenue / ~$2.2T+ market cap (Alphabet) | $6.25/TiB queried (On-Demand US regions) | Forever-free monthly tier: 1 TiB of query processing/month and 10 GiB of active logical storage/month |
| **[Microsoft Fabric](https://microsoft.com)** | All-in-one SaaS analytics and lakehouse platform built around OneLake (open Parquet/Delta), Synapse Data Engineering, Real-Time Intelligence, Power BI, and Copilot. | ~$260B+ annual revenue / ~$3.1T+ market cap (Microsoft) | $0.36/hour ($0.18/CU-hour for F2 capacity, ~$262.80/month continuous) | 60-day free trial (provisioned with F4 or F64 capacity) |
| **[Databricks Lakehouse Platform](https://databricks.com)** | Unified cloud lakehouse platform combining Apache Spark, Delta Lake, Unity Catalog governance, Databricks SQL, Mosaic AI, and Lakehouse Apps on open cloud object storage. | $7B+ revenue run-rate / $190B valuation | $0.07/DBU (AI Functions/Model Serving); $0.15/DBU (Jobs/Data Engineering); $0.22/DBU (SQL Classic) | 28-day (4-week) free trial with up to $400 in usage credits; also offers a forever-free Free Edition (1 serverless workspace with usage caps) |
| **[Snowflake AI Data Cloud](https://snowflake.com)** | Multi-cloud elastic data warehouse and lakehouse platform featuring separated storage and compute, native Apache Iceberg tables, Snowpark, Cortex AI, and zero-copy Data Sharing. | $4.68B FY26 revenue / ~$55B+ market cap | $2.00/credit (Standard Edition, on-demand US regions) | 30-day free trial with $400 in free usage credits |
| **[Teradata VantageCloud](https://teradata.com)** | Enterprise hybrid and multi-cloud analytics and lakehouse platform uniting high-concurrency SQL, ClearScape Analytics AI/ML, and open object-store integration. | $1.7B annual revenue / ~$2.5B+ market cap | $4.80/hour (public cloud rate card); $23/TB-month storage | 30-day web-based Vantage Trial sandbox preloaded with sample datasets (no credit card required) |
| **[Cloudera Data Platform (CDP)](https://cloudera.com)** | Hybrid and multi-cloud enterprise data lakehouse platform integrating Apache Iceberg, Spark, Hive, Impala, NiFi, and Ranger security across on-premises and cloud infrastructure. | ~$900M est. annual revenue / $5.3B buyout valuation | $0.07/CCU-hour (Public Cloud Data Engineering base rate) | 60-day free trial for CDP Private Cloud Base; 5-day to 60-day guided Test Drives for select Public Cloud services |
| **[Starburst Galaxy](https://starburst.io)** | Fully managed distributed SQL and Iceberg lakehouse platform powered by Trino enabling federated queries and cross-cloud analytics without data movement. | $100M+ ARR / $3.35B valuation | $0.50/credit (Pro tier) | 30-day Enterprise free trial with $500 in compute credits; downgrades to forever-free tier (max 3 active free clusters) |
| **[Dremio Cloud](https://dremio.com)** | Self-service Apache Iceberg lakehouse platform featuring Apache Arrow acceleration, automated Reflections query caching, Git-like Nessie catalog management, and semantic views. | ~$50M est. annual revenue / $2B valuation | $0.20/DCU ($6.40/hour for XS 32-DCU engine) | Forever-free Cloud Standard tier: capped at Small (S) engines, 200 tables, 1,000 views, and 10 users |
| **[MotherDuck](https://motherduck.com)** | Serverless cloud data warehouse and lakehouse built around open-source DuckDB enabling hybrid local-and-cloud SQL execution, instant Parquet/Iceberg querying, and easy sharing. | ~$10M–$13M est. annual revenue / $400M valuation | $250/month (Business Plan + usage; Pulse compute ~$0.60/hour) | Forever-free Lite Plan: 10 CU-hours/month (Pulse), 10 GB storage/month, 3 internal users, 2 service accounts |

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub Stars_Count (descending).*

- **[Apache Superset](https://github.com/apache/superset)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/superset?style=social&color=white)](https://github.com/apache/superset/stargazers)  
  Modern, enterprise-ready business intelligence and data exploration web application supporting Trino, StarRocks, ClickHouse, DuckDB, and BigQuery.

- **[MinIO](https://github.com/minio/minio)** [![GitHub Repo stars](https://img.shields.io/github/stars/minio/minio?style=social&color=white)](https://github.com/minio/minio/stargazers)  
  High-performance, S3-compatible object storage engine built for private cloud and sovereign data lakehouse deployments.

- **[ClickHouse](https://github.com/ClickHouse/ClickHouse)** [![GitHub Repo stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers)  
  Column-oriented DBMS for real-time analytical queries with native Iceberg, Delta Lake, and S3 object storage integration.

- **[Metabase](https://github.com/metabase/metabase)** [![GitHub Repo stars](https://img.shields.io/github/stars/metabase/metabase?style=social&color=white)](https://github.com/metabase/metabase/stargazers)  
  Simple, self-service BI and analytics platform for querying and visualizing lakehouse tables without writing SQL.

- **[Apache Spark](https://github.com/apache/spark)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/spark?style=social&color=white)](https://github.com/apache/spark/stargazers)  
  The foundational unified analytics engine for large-scale data engineering, distributed SQL, streaming processing, and machine learning across cloud lakehouses.

- **[DuckDB](https://github.com/duckdb/duckdb)** [![GitHub Repo stars](https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white)](https://github.com/duckdb/duckdb/stargazers)  
  Blazing-fast in-process analytical SQL database serving as the premier single-node lakehouse engine for querying Parquet, Iceberg, Delta, and S3 files at memory bandwidth speeds.

- **[Apache Flink](https://github.com/apache/flink)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/flink?style=social&color=white)](https://github.com/apache/flink/stargazers)  
  Stateful stream processing and unified batch/streaming compute engine for real-time lakehouse ingestion into Iceberg, Hudi, and Paimon.

- **[Airbyte](https://github.com/airbytehq/airbyte)** [![GitHub Repo stars](https://img.shields.io/github/stars/airbytehq/airbyte?style=social&color=white)](https://github.com/airbytehq/airbyte/stargazers)  
  Open-source data integration platform for batch ELT pipelines syncing hundreds of sources into cloud object storage and lakehouse tables.

- **[Apache Arrow](https://github.com/apache/arrow)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/arrow?style=social&color=white)](https://github.com/apache/arrow/stargazers)  
  Universal columnar in-memory format and zero-copy IPC standard underpinning modern lakehouse query engines and vectorized execution.

- **[Apache Doris](https://github.com/apache/doris)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/doris?style=social&color=white)](https://github.com/apache/doris/stargazers)  
  High-performance, real-time MPP analytical database and lakehouse query engine supporting Apache Iceberg, Hudi, Delta Lake, and Hive.

- **[OpenMetadata](https://github.com/open-metadata/OpenMetadata)** [![GitHub Repo stars](https://img.shields.io/github/stars/open-metadata/OpenMetadata?style=social&color=white)](https://github.com/open-metadata/OpenMetadata/stargazers)  
  Unified metadata platform for data discovery, column-level lineage, data quality, and governance across lakehouse catalogs.

- **[dbt Core](https://github.com/dbt-labs/dbt-core)** [![GitHub Repo stars](https://img.shields.io/github/stars/dbt-labs/dbt-core?style=social&color=white)](https://github.com/dbt-labs/dbt-core/stargazers)  
  Modular SQL transformation framework enabling version-controlled data modeling, testing, and documentation atop lakehouse engines.

- **[Trino](https://github.com/trinodb/trino)** [![GitHub Repo stars](https://img.shields.io/github/stars/trinodb/trino?style=social&color=white)](https://github.com/trinodb/trino/stargazers)  
  High-performance distributed SQL query engine engineered for fast interactive analytics across Iceberg/Delta data lakes and federated relational/NoSQL databases.

- **[Debezium](https://github.com/debezium/debezium)** [![GitHub Repo stars](https://img.shields.io/github/stars/debezium/debezium?style=social&color=white)](https://github.com/debezium/debezium/stargazers)  
  Distributed Change Data Capture (CDC) platform streaming row-level database changes into Kafka and lakehouse tables in real time.

- **[DataHub](https://github.com/datahub-project/datahub)** [![GitHub Repo stars](https://img.shields.io/github/stars/datahub-project/datahub?style=social&color=white)](https://github.com/datahub-project/datahub/stargazers)  
  Extensible metadata platform for enterprise data discovery, end-to-end lineage, and governance across modern data stacks.

- **[StarRocks](https://github.com/StarRocks/starrocks)** [![GitHub Repo stars](https://img.shields.io/github/stars/StarRocks/starrocks?style=social&color=white)](https://github.com/StarRocks/starrocks/stargazers)  
  Next-generation MPP analytical database and lakehouse query accelerator delivering sub-second BI concurrency over Apache Iceberg, Hudi, Delta Lake, and Hive tables.

- **[Apache DataFusion](https://github.com/apache/datafusion)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/datafusion?style=social&color=white)](https://github.com/apache/datafusion/stargazers)  
  Extensible, high-speed query execution engine written in Rust on top of Apache Arrow, powering modern cloud-native lakehouse engines and custom analytical systems.

- **[Apache Iceberg](https://github.com/apache/iceberg)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/iceberg?style=social&color=white)](https://github.com/apache/iceberg/stargazers)  
  The industry-standard open table format for huge analytic datasets bringing ACID transactions, hidden partitioning, schema evolution, and time travel to S3/GCS/ADLS object storage.

- **[Delta Lake](https://github.com/delta-io/delta)** [![GitHub Repo stars](https://img.shields.io/github/stars/delta-io/delta?style=social&color=white)](https://github.com/delta-io/delta/stargazers)  
  Open-source ACID transactional storage layer for data lakes providing time travel, Liquid Clustering, unified batch/streaming reads and writes, and multi-engine interoperability.

- **[Apache Hudi](https://github.com/apache/hudi)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/hudi?style=social&color=white)](https://github.com/apache/hudi/stargazers)  
  Streaming data lakehouse platform providing record-level upserts, incremental pulls, and ACID transactions on cloud object storage.

- **[lakeFS](https://github.com/treeverse/lakeFS)** [![GitHub Repo stars](https://img.shields.io/github/stars/treeverse/lakeFS?style=social&color=white)](https://github.com/treeverse/lakeFS/stargazers)  
  Git-like data version control for object storage enabling zero-copy branching, atomic commits, and rollbacks on data lakes.

- **[Unity Catalog (Open Source)](https://github.com/unitycatalog/unitycatalog)** [![GitHub Repo stars](https://img.shields.io/github/stars/unitycatalog/unitycatalog?style=social&color=white)](https://github.com/unitycatalog/unitycatalog/stargazers)  
  Open, multi-modal catalog for data and AI governing tabular datasets (Delta, Iceberg, UniForm), unstructured files, AI functions, and Delta Sharing across compute engines.

- **[Apache Gravitino](https://github.com/apache/gravitino)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/gravitino?style=social&color=white)](https://github.com/apache/gravitino/stargazers)  
  High-performance, geo-distributed, and federated metadata lakehouse catalog managing Iceberg, Hive, relational, and unstructured assets.

- **[Apache Paimon](https://github.com/apache/paimon)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/paimon?style=social&color=white)](https://github.com/apache/paimon/stargazers)  
  Lake format designed for high-speed streaming updates and real-time OLAP queries with Apache Flink and Spark.

- **[SQLMesh](https://github.com/TobikoData/sqlmesh)** [![GitHub Repo stars](https://img.shields.io/github/stars/TobikoData/sqlmesh?style=social&color=white)](https://github.com/TobikoData/sqlmesh/stargazers)  
  Next-generation data transformation framework with Virtual Data Environments, column-level lineage, and zero-copy blue/green deployments.

- **[Apache Polaris (Incubating)](https://github.com/apache/polaris)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/polaris?style=social&color=white)](https://github.com/apache/polaris/stargazers)  
  Vendor-neutral open-source catalog implementation for Apache Iceberg supporting the Iceberg REST Catalog protocol, credential vending, and fine-grained RBAC.

- **[Project Nessie](https://github.com/projectnessie/nessie)** [![GitHub Repo stars](https://img.shields.io/github/stars/projectnessie/nessie?style=social&color=white)](https://github.com/projectnessie/nessie/stargazers)  
  Transactional catalog for Apache Iceberg data lakes bringing Git-inspired branching, tagging, and multi-table atomic commits.

---

**Frameworks for building custom systems**: Combine **MinIO + lakeFS** (S3 object storage & data versioning), **Apache Iceberg / Delta Lake** (open ACID tables), **Apache Polaris / Unity Catalog** (REST catalog & governance), **Trino / StarRocks / DuckDB** (distributed & embedded SQL query engines), **dbt Core / SQLMesh** (transformations), and **Apache Superset** (BI) for a sovereign Data Lakehouse Platform.

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add your entry to the appropriate section (alphabetical or sorted by company size / GitHub_Stars).
3. Ensure descriptions are concise, factual, and free of marketing hype.
4. Submit a Pull Request!

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Data-Lakehouse-Platform&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Data-Lakehouse-Platform&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Data Lakehouse Platform**! If you found this curated list helpful:

- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize or contribute new lakehouse tools
- 📢 **Share** it with your data engineering and analytics community

If you'd like to support my open-source work and curated lists, consider buying me a coffee via my **[GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)**!

---

## 📜 Disclaimer

All product names, logos, and brands are property of their respective owners. Pricing, company valuations, and Stars_Counts are based on publicly available data as of December 2026 and are subject to change.
