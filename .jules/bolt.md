## 2026-03-03 - [AWS Athena CTAS Parquet Optimization]
**Learning:** For AWS Athena SQL exercises, querying raw CSV data is slow and expensive. Converting the raw CSV data to Parquet format (using SNAPPY compression) via `CREATE TABLE AS SELECT` (CTAS) queries significantly improves performance and reduces scanned data size.
**Action:** Always implement a CTAS step to create an optimized Parquet table before running analytical queries on raw CSV data in AWS Athena.
