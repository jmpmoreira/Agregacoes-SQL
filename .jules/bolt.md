## 2024-05-22 - Athena Data Format Optimization
**Learning:** AWS Athena charges by data scanned. Using columnar formats like Parquet with Snappy compression instead of CSV significantly reduces costs and improves query performance for analytical workloads.
**Action:** Always recommend converting raw CSV data to Parquet/ORC for Athena tables, especially in educational material to teach best practices.
