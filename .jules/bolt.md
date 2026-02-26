## 2025-05-23 - Athena Parquet Optimization
**Learning:** For analytical workloads on AWS Athena (Presto), converting row-based formats (like CSV) to columnar formats (like Parquet) significantly improves performance and reduces costs by scanning only necessary columns.
**Action:** Always recommend or implement CTAS (Create Table As Select) to Parquet for raw data ingestion before running heavy analytical queries.
