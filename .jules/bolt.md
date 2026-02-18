## 2024-05-22 - S3 Data Layout for Athena Performance
**Learning:** When optimizing Athena tables using CTAS to a subfolder (e.g., `/optimized`), ensure the source table points to a specific subfolder (e.g., `/raw`) rather than the bucket root. Otherwise, the source table might recursively read the optimized files, causing format errors.
**Action:** Always structure S3 buckets with `raw/` and `optimized/` prefixes (or similar) when defining external tables to isolate data formats.
