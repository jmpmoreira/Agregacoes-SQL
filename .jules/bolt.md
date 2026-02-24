## 2024-05-23 - [Athena CSV to Parquet Optimization]
**Learning:** Querying CSV directly in Athena (Presto) is significantly slower than columnar formats like Parquet due to row-based scanning and lack of compression/indexing.
**Action:** Always recommend or implement a CTAS (Create Table As Select) step to convert raw CSV data to Parquet for analytical workloads, even for simple exercises.
