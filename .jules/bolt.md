## 2024-05-23 - AWS Athena Performance Optimization
**Learning:** For AWS Athena workloads, converting row-based formats (like CSV) to columnar formats (like Parquet) with compression (like Snappy) significantly reduces the amount of data scanned and query execution time. This can be achieved using a CTAS (Create Table As Select) query.
**Action:** When identifying performance bottlenecks in Athena SQL queries involving large CSV datasets, recommend migrating to Parquet/Snappy to optimize scan costs and speed.
