## 2024-05-24 - [Athena Parquet format CTAS optimization]
**Learning:** For AWS Athena exercises using raw CSV files (like `heart.csv`), creating an optimized copy of the data in Parquet format with SNAPPY compression via a `CREATE TABLE AS SELECT` (CTAS) query provides a measurable performance improvement and lowers cost, as Athena charges per data scanned.
**Action:** When working on AWS Athena exercises, try to look for opportunities to convert the source dataset to Parquet before making queries.
