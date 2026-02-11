## 2024-05-23 - AWS Athena CSV vs Parquet
**Learning:** Athena charges and performs based on data scanned. Row-based formats like CSV force full scans. Columnar formats like Parquet allow column pruning and compression.
**Action:** Always suggest CTAS to Parquet for analytical workloads in Athena.
