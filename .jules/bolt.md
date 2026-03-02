## 2024-05-24 - [AWS Athena Optimization]
**Learning:** For AWS Athena exercises using raw CSV files, performance can be significantly improved by converting the dataset to a columnar format (like Parquet) with compression (like SNAPPY). This reduces the amount of data scanned and speeds up subsequent queries.
**Action:** Implement a `CREATE TABLE AS SELECT` (CTAS) step to create an optimized version of the table (`heartattack_optimized`) and update subsequent queries to use this new table instead of the raw `heartattack` table.
